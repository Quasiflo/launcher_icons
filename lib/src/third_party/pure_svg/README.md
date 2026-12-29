# pure_svg 0.2.0

Temporary copy of `lib/` from [pure_svg 0.2.0](https://pub.dev/packages/pure_svg/versions/0.2.0)
for [#117](https://github.com/Quasiflo/launcher_icons/issues/117).
The published package pins `xml` to 6.x. The renderer works with both XML 6 and 7.
Local changes: package import paths, formatting, and three explicit null assertions
after null checks in `parser.dart` for Dart 3.0 language compatibility.

Archive SHA-256: `0b440fbdd8487db70b247429328a2c8e35ef6c667d9390b61323c20bc3c67d16`.
See `LICENSE` and `LICENSE.flutter` for attribution.

When upstream publishes a compatible release, restore `package:pure_svg/svg.dart`
in `utils.dart`, replace the direct `path_parsing`, `pure_ui` and `xml`
dependencies with `pure_svg`, remove this directory and its lint exclusions,
and run the SVG tests with both XML major versions.
