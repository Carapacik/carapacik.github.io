---
title: "Dart templates for Android Studio"
summary: "Live templates for BLoC, Freezed DTOs, and json_serializable"
date: 2026-11-01T12:00:00+03:00
lastmod: 2026-11-10T12:00:00+03:00
draft: false
author: ["Carapacik"]
tags: ["dart", "flutter"]
---

## How to add templates

1. Open **Settings → Editor → Live Templates → Dart**.
2. Copy an XML template below, select the **Dart** group in the template list,
   and paste it with **⌘V** on macOS or **Ctrl+V** on Windows/Linux. Click
   **Apply**.
3. In an empty `.dart` file, type the abbreviation and press **Tab**. Enter
   `ClassName`; `class_name` is calculated with `snakeCase(ClassName)`.

![Dart live templates in Android Studio settings](/templates.webp)

The examples use Dart 3.13+ and Freezed 4. The BLoC and Freezed DTO templates
use [primary constructors][primary].
Events and states use [abbreviated factory constructors][constructors].
The project needs `bloc`, `freezed_annotation`, and `json_annotation`, with
`build_runner`, `freezed`, and `json_serializable` as dev dependencies,
depending on the templates you use.

For BLoC, create all three files below in the same directory and use the same
`ClassName` in each template.

## Freezed BLoC — `frzbloc`

{{< live-template "frzbloc" >}}

Result: `ClassName = Counter`, `counter_bloc.dart`.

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

Result: `ClassName = Counter`, `counter_event.dart`.

```dart
part of 'counter_bloc.dart';

@Freezed(copyWith: false)
sealed class CounterEvent with _$CounterEvent {
  const factory start() = _CounterStarted;
}
```

## Freezed BLoC state — `frzstate`

{{< live-template "frzstate" >}}

Result: `ClassName = Counter`, `counter_state.dart`.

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

Result: `ClassName = UserDto`, `user_dto.dart`.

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

Result: `ClassName = UserDto`, `user_dto.dart`.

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

After creating the files, generate the `.freezed.dart` and `.g.dart` parts:

```sh
dart run build_runner build
```

[primary]: https://dart.dev/language/primary-constructors
[constructors]: https://dart.dev/language/constructors
