# Development

## Code organization

- `Sources/cakectl/Commands/` – CLI command handlers
- `Sources/caked/Commands/` and `Sources/caked/Handlers/` – daemon command and runtime handlers
- `Sources/cakedlib/` – shared utilities, config, and core abstractions

## Tests

Primary test locations:

- `Tests/CakerTests/`
- `Caker/CakerTests/`
- `integration/tests/`

## Contribution workflow

1. create a branch from `swiftui`
2. implement focused changes
3. run relevant tests/build checks
4. open a pull request with clear context

## Useful scripts

- `Scripts/build-signed-debug.sh`
- `Scripts/build-signed-release.sh`
- `Scripts/act.sh`
