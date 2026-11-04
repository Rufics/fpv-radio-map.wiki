# FPV Radio Map documentation

FPV Radio Map answers one question before you fly: will the control and video link reach the target, and if not, why?

This folder is the project's documentation. It is reviewed in pull requests like code, and every change on `main` is published to the [wiki](https://github.com/Rufics/fpv-radio-map/wiki) automatically. Edit the files here, not the wiki pages.

## Using it

- [Glossary](Glossary): the radio terms the app uses, in plain words.
- [FAQ](FAQ): questions that come up again and again.
- [Command-line client](Command-line-client-rfmap): calculations and data from the server for scripts, CI and other services.
- [Field reports](Field-reports): flights that were compared with a prediction.

## Running it

- [Quick start](https://github.com/Rufics/fpv-radio-map/blob/main/README.md#quick-start)
- [Production server, step by step](Production-server-step-by-step)
- [Deployment](Deploying-FPV-Radio-Map)
- [Building map data](Building-map-data-rfmap-tiles-builder)
- [Offline regions](Offline-regions)
- [How map layers reach the browser](How-map-layers-reach-the-browser)
- [How the tiles builder generates map data](How-the-tiles-builder-generates-map-data)
- [How the weather forecast reaches the pilot](How-the-weather-forecast-reaches-the-pilot)

## Extending it

- [Writing a module](Writing-an-rfmap-module)
- [HTTP API (OpenAPI)](https://github.com/Rufics/fpv-radio-map/blob/main/docs/api/openapi.yaml)
- [Database migrations](Database-migrations): how the schema and the data move to a new version, and how
  to write a migration.
- [Fuzz testing](Fuzz-testing): how the C++ input parsers are fuzzed.
- [SonarQube Cloud](SonarQube-Cloud): what the static analysis covers and how it is set up.
- [Performance and load tests](https://github.com/Rufics/fpv-radio-map/blob/main/tools/perf/README.md): the perf toolchain for the C++ code and
  the fixed terrain dataset for load tests.
- [Contributing](https://github.com/Rufics/fpv-radio-map/blob/main/CONTRIBUTING.md)
- [Repository settings](Repository-settings-for-maintainers): the GitHub settings the CI and the review rules rely on.

## Where to ask

- Questions and ideas: [Discussions](https://github.com/Rufics/fpv-radio-map/discussions).
- Bugs and wrong equipment data: [Issues](https://github.com/Rufics/fpv-radio-map/issues/new/choose).
- Security problems: [report privately](https://github.com/Rufics/fpv-radio-map/security/advisories/new).
