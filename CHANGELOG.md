## [Unreleased]
- Widen `analyzer` constraint to `>=8.4.1 <15.0.0` (supports analyzer 14 used by freezed 4.x), and widen `build` to `>=4.0.2 <6.0.0` and `http` to `>=1.2.0 <2.0.0` so projects with newer toolchains resolve without `dependency_overrides` (no source changes)

## [0.3.5]
- Upgrade packages to latest
- Merged PR [#22](https://github.com/rinlv/easy_localization_generator/pull/22)

## [0.3.3]
- Upgrade packages to latest
- Merged PR [#14](https://github.com/rinlv/easy_localization_generator/pull/14) and [#16](https://github.com/rinlv/easy_localization_generator/pull/16)

## [0.3.2]
- Upgrade packages to latest

## [0.3.1]
- Upgrade Dart version to v3.0
- Upgrade packages to latest

## [0.3.0]
- Recover the ability to use translation keys instead of ready translations
- Add the generation bool parameter to inject (or not) generation DateTime
- Use a local CSV file if Google sheet id is not provided

## [0.2.0]
- Use named-arg function to translate arg-string and plural-string

## [0.1.0]
- The default is to use tr() to translate

## [0.0.3]
- upgrade flutter to 3.0.5

## [0.0.1]
- initial release