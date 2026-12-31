---
title: "Swagger Parser 2.0 — from OpenAPI to a Dart client"
summary: "I compare Swagger Parser 1.x with 2.5.1 and generate a Dio client in the web editor and on the command line."
description: "I'll use Station API to show how to generate a Dio client in the browser and reproduce the result on the command line."
date: 2026-11-10T12:00:00+03:00
lastmod: 2026-12-31T02:30:00+03:00
author: ["Carapacik"]
translationKey: "swagger-parser-2-0"
tags: ["dart", "flutter", "openapi", "swagger-parser"]
---

I spent more than two years working on the second version of Swagger Parser.
Throughout that time, I kept maintaining the first version, fixing bugs and
adding features.

Here's what changed between 1.x and [Swagger Parser 2.5.1][package],
the version I used to test the examples below.

## What I removed

- **Kotlin generation.** The generator now targets Dart only.
- **Single-file output.** Each client now has its own folder with its models.
  Import `api.dart` to access all of them.
- **Models without serialization.** If you need classes without `fromJson`
  and `toJson`, you can write a [custom template][templates].

## What I added

- **Two HTTP clients.** Alongside Retrofit with Dio, you can now choose
  standalone Dio or `package:http`.
- **Plain Dart serialization.** The generator writes `fromJson` and `toJson`
  for you. Pair these models with Dio or `package:http` to skip `build_runner`.
- **Separate request and response models.** If the server assigns an `id` and
  the schema marks it as `readOnly`, the response includes it, but you don't
  have to send it when creating an object.
- **Typed HTTP responses.** Set `response_mode: all_statuses` to handle a
  `200` and a `404` in the same `switch`. Each case has its own payload type.
- **JSON Lines and streaming downloads.** You can process records one at a time
  and read large files in chunks.

## What changed

- **Parser.** I moved parsing into `swagger_parser_core`. It reads Swagger 2.0
  and OpenAPI 3.0–3.2 in JSON or YAML. You can use it on its own to validate a
  schema and resolve `$ref` references.
- **Configuration.** You can now pick the HTTP client and serializer
  independently. The defaults are Retrofit with Dio and plain Dart models.
  When upgrading from 1.x, check your settings against the
  [configuration reference][config]. The new keys use `snake_case`.
- **Templates.** I moved Mustache templates and helper files into
  `swagger_parser_templates`. That package has its own CLI.
- **Web editor.** I rebuilt the editor with Dart and Jaspr. You can load a
  schema, adjust the settings and download the generated files as a ZIP.
- **Required fields.** If the schema omits `required`, all properties are
  optional by default. Set `infer_missing_required: true` to make a field
  required when it has no default and the schema disallows `null`.
- **Decoding `null`.** Suppose `limit` is an optional integer with a default
  of `20`. The schema disallows `null`, so decoding `{"limit": null}` fails.
  Set `optional_null_handling: treat_as_missing` to treat the field as absent
  and use `20` instead.
- **Checking `oneOf`.** If one branch accepts only `null` and another also
  accepts `null`, the generator reports `unreachableOneOfVariant`. Decoding
  that value fails because exactly one branch must match.
- **Dart SDK.** The generator requires Dart 3.13 or later in the 3.x series.

## Try it in the browser

The [web editor][web] includes a sample called Station API. It has a single
endpoint, `GET /stations/{id}`. We'll turn it into a `getStation` method and a
`Station` model with two fields, `id` and `name`.

1. On the **Generator** tab, click **Load example** to put the Station API
   document in the **OpenAPI schema** field.
2. Click **Check schema**. You should see
   `Station API · 3.2.1 · Schema parsed.` The number is the OpenAPI version.
3. Set **HTTP client** to **Dio** and leave **Serialization** set to
   **Plain fromJson / toJson**.
4. Click **Generate ZIP** and extract the archive into `lib/generated/`.

[![Station API and generation settings in the web editor][editor]][editor]

To try your own API, paste JSON or YAML into the editor or click **Load file**.
The generator runs in your browser. The editor accepts a single document and
resolves internal references such as `#/components/schemas/Station`. If a
`$ref` points to another file, use the CLI or the [Dart API][guide].

Use the [Templates tab][templates] to customize the generated Dart files or add
your own. The [Configuration tab][config] explains the settings with examples.
If you already have a CLI config, switch from **Form** to **YAML**, paste it
and click **Apply YAML**. The editor still reads the schema from the
**OpenAPI schema** field.

## Inside the ZIP

For Station API, the generator produces four files.

```text
lib/generated/
  api.dart
  exports.dart
  stations/
    stations_client.dart
    models/
      station.dart
```

The `Stations` tag gives the client its name. The method name comes from
`operationId: getStation`. You only need to import `api.dart`. It exposes
both the client and the model through `exports.dart`.

Run `dart pub add dio`. In `lib/stations.dart`, you can now write a function
that takes a configured Dio instance and looks up a station's name by ID.

```dart
import 'package:dio/dio.dart';

import 'generated/api.dart';

Future<String> stationName(Dio dio, String id) async {
  final api = Api(dio);
  final station = await api.stations.getStation(id: id);
  return station.name;
}
```

Calling `getStation(id: '42')` sends `GET /stations/42` and decodes the JSON
response into a `Station`. The editor provides the API description only.
Set `dio.options.baseUrl` to your own server's address to make a real request.

## Generate the same client from the CLI

When the schema changes with your app, it helps to keep the schema and the
generator settings in the same repository. Copy the YAML from **OpenAPI schema**
into `api/stations.yaml`.

Add [Swagger Parser][package] to `pubspec.yaml`. If you already added Dio,
keep your installed version if it satisfies `^5.11.1`.

```yaml
dependencies:
  dio: ^5.11.1

dev_dependencies:
  swagger_parser: ^2.5.1
```

Create `swagger_parser.yaml` in the project root. Use the same settings you
chose in the editor.

```yaml
swagger_parser:
  schema_path: api/stations.yaml
  output_directory: lib/generated
  generation:
    http_client: dio
    serializer: plain
```

Run these commands from the project root.

```sh
dart pub get
dart run swagger_parser validate
dart run swagger_parser
dart run swagger_parser --check
```

`validate` checks the schema strictly. During generation, the parser can recover
from some errors. For example, if a path parameter lacks `required: true`, the
generator makes it required and prints a warning. An unresolved `$ref` stops
generation.

If you commit generated code, add the last command to CI. It compares the
files in your repository with what the generator would produce and reports
differences without writing to disk.

If you use Retrofit or a package serializer (`json_serializable`, Freezed or
`dart_mappable`), add the [required dependencies][guide] and run
`dart run build_runner build`.

You can [try the example in your browser][web] or explore the source for the
parser, generator and editor in the [GitHub repository][repository].

[web]: https://carapacik.github.io/swagger_parser/
[editor]: /swagger-parser-web-editor.webp
[templates]: https://carapacik.github.io/swagger_parser/template/
[config]: https://carapacik.github.io/swagger_parser/config/
[package]: https://pub.dev/packages/swagger_parser
[guide]: https://github.com/Carapacik/swagger_parser/blob/2.5.1/swagger_parser/GUIDE.md
[repository]: https://github.com/Carapacik/swagger_parser
