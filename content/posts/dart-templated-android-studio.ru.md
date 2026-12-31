---
title: "Dart-шаблоны для Android Studio"
summary: "Live Templates для BLoC, Freezed DTO и json_serializable"
date: 2026-11-01T12:00:00+03:00
lastmod: 2026-11-10T12:00:00+03:00
draft: false
author: ["Carapacik"]
tags: ["dart", "flutter"]
---

## Как добавить шаблоны

1. Откройте **Settings → Editor → Live Templates → Dart**.
2. Скопируйте XML нужного шаблона ниже, выберите группу **Dart** в списке
   шаблонов и вставьте его через **⌘V** на macOS или **Ctrl+V** на
   Windows/Linux. Нажмите **Apply**.
3. В пустом `.dart`-файле введите сокращение и нажмите **Tab**. Укажите
   `ClassName`; `class_name` вычисляется через `snakeCase(ClassName)`.

![Dart Live Templates в настройках Android Studio](/templates.webp)

Примеры используют Dart 3.13+ и Freezed 4. В шаблонах BLoC и Freezed DTO
используются [primary constructors][primary].
События и состояния используют [сокращённую запись фабричных
конструкторов][constructors].
В зависимости от выбранных шаблонов проекту нужны `bloc`, `freezed_annotation` и
`json_annotation`, а в dev dependencies — `build_runner`, `freezed` и
`json_serializable`.

Для BLoC создайте все три файла ниже в одной папке и укажите одинаковый
`ClassName` в каждом шаблоне.

## Freezed BLoC — `frzbloc`

{{< live-template "frzbloc" >}}

Результат: `ClassName = Counter`, `counter_bloc.dart`.

```dart
import 'package:bloc/bloc.dart';
import 'package:freezed_annotation/freezed_annotation.dart';

part 'counter_bloc.freezed.dart';
part 'counter_event.dart';
part 'counter_state.dart';

final class CounterBloc() extends Bloc<CounterEvent, CounterState> {
  this : super(const CounterState.idle()) {
    on<_CounterStarted>(_start);
  }

  void _start(_CounterStarted event, Emitter<CounterState> emitter) {}
}
```

## Freezed BLoC event — `frzevent`

{{< live-template "frzevent" >}}

Результат: `ClassName = Counter`, `counter_event.dart`.

```dart
part of 'counter_bloc.dart';

@Freezed(copyWith: false)
sealed class CounterEvent with _$CounterEvent {
  const factory start() = _CounterStarted;
}
```

## Freezed BLoC state — `frzstate`

{{< live-template "frzstate" >}}

Результат: `ClassName = Counter`, `counter_state.dart`.

```dart
part of 'counter_bloc.dart';

@Freezed()
sealed class CounterState with _$CounterState {
  const factory idle() = CounterIdle;

  const factory processing() = CounterProcessing;

  const factory success() = CounterSuccess;

  const factory failure() = CounterFailure;
}
```

## Freezed DTO — `frzdto`

{{< live-template "frzdto" >}}

Результат: `ClassName = UserDto`, `user_dto.dart`.

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_dto.freezed.dart';
part 'user_dto.g.dart';

@Freezed(fromJson: false, toJson: false)
@JsonSerializable(explicitToJson: true)
class const UserDto({
  required final String id,
  final String? name,
}) with _$UserDto {
  factory UserDto.fromJson(Map<String, Object?> json) =>
      _$UserDtoFromJson(json);

  Map<String, Object?> toJson() => _$UserDtoToJson(this);
}
```

## json_serializable DTO — `jsondto`

{{< live-template "jsondto" >}}

Результат: `ClassName = UserDto`, `user_dto.dart`.

```dart
import 'package:json_annotation/json_annotation.dart';

part 'user_dto.g.dart';

@JsonSerializable(explicitToJson: true)
class UserDto {
  const UserDto({
    required this.id,
    this.name,
  });

  factory UserDto.fromJson(Map<String, Object?> json) =>
      _$UserDtoFromJson(json);

  final String id;
  final String? name;

  Map<String, Object?> toJson() => _$UserDtoToJson(this);
}
```

После создания файлов сгенерируйте части `.freezed.dart` и `.g.dart`:

```sh
dart run build_runner build
```

[primary]: https://dart.dev/language/primary-constructors
[constructors]: https://dart.dev/language/constructors
