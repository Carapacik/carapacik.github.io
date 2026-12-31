---
title: "Swagger Parser 2.0 — от OpenAPI до клиента на Dart"
summary: "Сравниваю Swagger Parser 1.x и 2.5.1 и показываю, как сгенерировать клиент на Dio в браузере и через CLI."
description: "На примере Station API покажу, как сгенерировать клиент на Dio в браузере и повторить те же шаги в командной строке."
date: 2026-11-10T12:00:00+03:00
lastmod: 2026-12-31T02:30:00+03:00
author: ["Carapacik"]
translationKey: "swagger-parser-2-0"
tags: ["dart", "flutter", "openapi", "swagger-parser"]
---

Больше двух лет я работал над второй версией Swagger Parser. Всё это время
я продолжал поддерживать первую — исправлял баги и добавлял новые функции.

Расскажу, что поменялось по сравнению с 1.x. За основу я взял
[Swagger Parser 2.5.1][package] и на нём проверил примеры.

## Что я убрал

- **Генерацию кода на Kotlin.** Теперь генератор поддерживает только Dart.
- **Генерацию в один файл.** Теперь у каждого клиента своя папка с моделями.
  Чтобы использовать их в приложении, достаточно импортировать `api.dart`.
- **Генерацию моделей без сериализации.** Если нужны классы без `fromJson`
  и `toJson`, их можно описать в [собственном шаблоне][templates].

## Что я добавил

- **Два HTTP-клиента.** Помимо Retrofit с Dio, теперь можно выбрать Dio
  напрямую или `package:http`.
- **Сериализацию на чистом Dart.** Генератор сам пишет `fromJson` и `toJson`.
  С Dio или `package:http` такой код можно использовать без `build_runner`.
- **Отдельные модели для запроса и ответа.** Например, если сервер сам
  назначает `id` и в схеме поле помечено как `readOnly`, оно будет в ответе,
  а при создании объекта передавать его не придётся.
- **Типы для разных HTTP-статусов.** В режиме `response_mode: all_statuses`
  ответы `200` и `404` можно обработать в одном `switch`. У каждого варианта
  будет свой тип данных.
- **Поддержку JSON Lines и потоковую загрузку файлов.** Теперь можно
  обрабатывать записи по одной и читать большие файлы частями.

## Что изменилось

- **Парсер.** Я вынес разбор схем в `swagger_parser_core`. Пакет читает
  Swagger 2.0 и OpenAPI 3.0–3.2 в JSON и YAML. Его можно использовать
  отдельно, например чтобы проверить схему и разрешить ссылки `$ref`.
- **Настройки.** HTTP-клиент и способ сериализации теперь выбираются
  независимо друг от друга. По умолчанию генератор использует Retrofit с Dio
  и сериализацию на чистом Dart. При переходе с 1.x сверьте старые настройки
  со [справочником][config]. В новой конфигурации ключи пишутся в `snake_case`.
- **Шаблоны.** Шаблоны Mustache и вспомогательные файлы я перенёс
  в `swagger_parser_templates`. У этого пакета своя утилита командной строки.
- **Веб-редактор.** Я переписал его на Dart и Jaspr. Теперь можно загрузить
  схему, выбрать настройки и скачать сгенерированные файлы в ZIP-архиве.
- **Обязательные поля.** Если в схеме нет списка `required`, все поля
  объекта по умолчанию необязательны. С `infer_missing_required: true`
  генератор считает обязательными поля без значения по умолчанию,
  для которых схема запрещает `null`.
- **Обработка `null`.** Допустим, `limit` — необязательное целое число
  со значением по умолчанию `20`. Если сервер пришлёт `{"limit": null}`,
  хотя схема запрещает `null`, декодер выдаст ошибку. С настройкой
  `optional_null_handling: treat_as_missing` он воспримет поле как
  пропущенное и подставит `20`.
- **Проверка `oneOf`.** Если один вариант допускает только `null`,
  а другой тоже принимает `null`, генератор выдаст предупреждение
  `unreachableOneOfVariant`. Такой ответ нельзя однозначно разобрать,
  ведь значение должно подходить ровно одному варианту.
- **Версия Dart.** Для генерации нужен Dart 3.13 или новее в пределах ветки 3.x.

## Как попробовать в браузере

В [веб-редакторе][web] есть пример Station API с одним запросом —
`GET /stations/{id}`. По его описанию генератор создаст метод `getStation`
и модель `Station` с полями `id` и `name`.

1. На вкладке **Generator** нажмите **Load example**.
   В поле **OpenAPI schema** появится схема Station API.
2. Нажмите **Check schema**. Под редактором появится сообщение
   `Station API · 3.2.1 · Schema parsed.` Число 3.2.1 — версия OpenAPI.
3. В списке **HTTP client** выберите **Dio**. В поле **Serialization**
   оставьте **Plain fromJson / toJson**.
4. Нажмите **Generate ZIP** и распакуйте архив в `lib/generated/`.

[![Пример Station API и настройки генерации в веб-редакторе][editor]][editor]

Чтобы попробовать свой API, вставьте JSON или YAML в редактор или нажмите
**Load file**. Код генерируется прямо в браузере. Редактор работает с одним
документом и понимает внутренние ссылки вроде `#/components/schemas/Station`.
Если `$ref` указывает на другой файл, используйте CLI или [Dart API][guide].

На вкладке [Templates][templates] можно изменить шаблоны Dart-файлов или
добавить свои. На вкладке [Configuration][config] я собрал описания настроек
и примеры. Если у вас уже есть конфигурация для CLI, переключитесь с **Form**
на **YAML**, вставьте её и нажмите **Apply YAML**. Схему редактор всё равно
возьмёт из поля **OpenAPI schema**.

## Что лежит в архиве

Для Station API генератор создаёт четыре файла.

```text
lib/generated/
  api.dart
  exports.dart
  stations/
    stations_client.dart
    models/
      station.dart
```

Тег `Stations` в схеме задаёт имя клиента, а `operationId: getStation` —
имя метода. Из всех сгенерированных файлов достаточно импортировать `api.dart`.
Он экспортирует клиент и модель через `exports.dart`.

Добавьте Dio командой `dart pub add dio`. В `lib/stations.dart` можно
написать функцию, которая принимает настроенный экземпляр Dio и возвращает
название станции по её идентификатору.

```dart
import 'package:dio/dio.dart';

import 'generated/api.dart';

Future<String> stationName(Dio dio, String id) async {
  final api = Api(dio);
  final station = await api.stations.getStation(id: id);
  return station.name;
}
```

При вызове `getStation(id: '42')` клиент отправит `GET /stations/42`
и преобразует JSON из ответа в `Station`. В редакторе есть только описание API.
Для реального запроса укажите адрес своего сервера в `dio.options.baseUrl`.

## Как повторить генерацию через CLI

Когда схема меняется вместе с проектом, удобнее хранить её в репозитории
рядом с настройками генератора. Для примера скопируйте YAML из поля
**OpenAPI schema** в `api/stations.yaml`.

Добавьте [Swagger Parser][package] в `pubspec.yaml`. Если вы уже добавили
Dio, оставьте установленную версию, совместимую с `^5.11.1`.

```yaml
dependencies:
  dio: ^5.11.1

dev_dependencies:
  swagger_parser: ^2.5.1
```

В корне проекта создайте `swagger_parser.yaml` с теми же настройками,
которые выбрали в редакторе.

```yaml
swagger_parser:
  schema_path: api/stations.yaml
  output_directory: lib/generated
  generation:
    http_client: dio
    serializer: plain
```

Запустите команды из корня проекта.

```sh
dart pub get
dart run swagger_parser validate
dart run swagger_parser
dart run swagger_parser --check
```

`validate` строго проверяет схему. При генерации некоторые ошибки можно
исправить автоматически. Например, если в описании параметра пути пропустили
`required: true`, генератор сделает параметр обязательным и выведет
предупреждение. Если не удаётся найти схему по `$ref`, генерация остановится.

Последнюю команду удобно добавить в CI, если вы храните сгенерированный код
в Git. Она сравнит файлы с тем, что получилось бы при повторной генерации,
и сообщит о расхождениях. Файлы на диске останутся без изменений.

Если вы выбрали Retrofit или один из пакетов для сериализации
(`json_serializable`, Freezed или `dart_mappable`), добавьте
[нужные зависимости][guide] и запустите `dart run build_runner build`.

Для начала можно [сгенерировать клиент в браузере][web]. Если хотите посмотреть,
как устроены парсер, генератор и сам редактор, их исходники лежат
[в одном репозитории][repository].

[web]: https://carapacik.github.io/swagger_parser/
[editor]: /swagger-parser-web-editor.webp
[templates]: https://carapacik.github.io/swagger_parser/template/
[config]: https://carapacik.github.io/swagger_parser/config/
[package]: https://pub.dev/packages/swagger_parser
[guide]: https://github.com/Carapacik/swagger_parser/blob/2.5.1/swagger_parser/GUIDE.md
[repository]: https://github.com/Carapacik/swagger_parser
