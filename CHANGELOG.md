# Change Log

All notable changes to `@homebridge/hap-client` will be documented in this file. This project tries to adhere to [Semantic Versioning](http://semver.org/).

## v5.6.1 (Pending Release)

### Changed

- fix: log one warning per bridge which can not be reached, with the error code, instead of an error for each of its services
- chore(deps): dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.4.1-beta`

## v5.6.0 (2026-12-16)

### Changed

- feat: add ios 27 camera services and characteristics
- chore(deps): dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.4.0-beta`

## v5.5.0 (2026-11-27)

### Changed

- chore(deps-dev): bump the packages group across 1 directory with 4 updates
- fix: report a write to a write-only characteristic as done instead of failing on the read back
- fix: reject a write the bridge refused instead of reporting it as done
- fix: log an error of the mDNS socket instead of letting it crash the process
- fix: drop a discovery probe that finishes after a stop or reset and register a bridge only once
- fix: notice a changed configuration number or port of a known bridge while discovery runs
- fix: turn on tcp keep-alive for the monitor so a connection to a vanished bridge gets closed
- fix: give up on a request to a bridge after 15 seconds, or 30 for a camera snapshot
- fix: stop two services sharing a uniqueId and keep the old id as legacyUniqueId
- fix: name the pin when a bridge answers the monitor subscription with 470
- fix: send no stray bytes after the body of the monitor subscription request
- fix: leave ConfiguredName out of a write of several characteristics as the check intended
- perf: build no stack trace for a debug line while debug logging is off
- perf: read the accessories of every bridge at the same time instead of one after another
- refactor: replace the borrowed http message parser with a small typed one
- refactor: drop the axios fields from the raw packet logging and build http errors in one place
- refactor: handle a failed write or resource request in one place instead of three
- refactor: drop a second browser start, needless bind calls and a hand-written ipv4 pattern
- refactor: drop an unused field and a commented-out line from the monitor request builder
- refactor(types): type the client's logger, config, errors and answers and correct its public types
- refactor(types): type the monitor and its request builder without any
- build: turn on typescript strict mode
- refactor(types): type the events of the client and the monitor
- docs: correct stale and misplaced comments and warn that getService takes a non-unique iid
- docs(examples): limit the example to its bridge with instanceAllowList, the option that exists
- docs(readme): correct the examples and describe the options, methods, errors and events
- build: type-check the test files with a new typecheck script
- build: stop publishing source maps which point at source files the package does not hold
- build: drop the decorator options and the excluded folders which nothing uses from the tsconfig
- build: state the supported node.js versions in the engines field
- chore: fix on save with eslint instead of tslint in the editor settings
- test: run the client against a real hap-nodejs bridge on the loopback address
- docs(changelog): list the dependabot update which had no entry
- feat: export HapCharacteristicError and give it the aid, iid and status of the characteristic
- fix: log that the monitor is connected when the socket has connected, not when it starts to
- fix: emit no service-update for an event which names no known characteristic
- fix: use instanceDenyList and instanceBlacklist together so an empty one does not hide the other
- fix: reopen a closed monitor connection after a wait instead of only on the next discovery run
- fix: follow a known bridge to a new address when the old one stopped working
- build: keep the doc comments in the published type files
- build: run the typecheck before the tests and before a publish
- ci: keep the npm publish token to the publish job, stay on npm 11 and pass refs as env
- ci: pin the third-party actions to a commit
- ci: publish with node 24, as the other homebridge repos do
- chore: use the same homepage and issues urls as the other homebridge packages
- fix: resolve a write that worked when the read back finds the accessory not responding
- fix: open no connection from a monitor after finish() was called
- fix: give the characteristics of a service with an empty name the same name as the service
- docs: make the monitor once in the readme example and name the moved bridge and finish()
- fix: refuse a write to a characteristic which is not part of the given service
- chore(deps): dependency updates
- feat: add instance.displayName, the bridge's advertised mDNS name, as instance.name holds the model

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.3.1-beta`

## v5.4.0 (2026-10-31)

### Breaking Changes

- Retired the usage of axios for making HTTP requests. Now uses fetch instead.
- `getCharacteristic()` and `refreshServiceCharacteristics()` now set `status` on each characteristic and throw a `HapCharacteristicError` (check `error.name`) when it is nonzero, leaving `value` at its last good reading. Before, they only logged the error, so a stale `value` looked current.

### Changed

- feat: `debugRawPackets` option (with `debug: true`) logs raw event-monitor packets and `getValue()` exchanges. They can contain the bridge PIN
- feat: when a service's `StatusActive` changes, refresh its other characteristics before emitting `service-update`
- fix: fix empty HAP characteristic write responses (#95) (@dnicolson)
- fix: remember a refused pin on the client, so an unregistered bridge is named once, not every cycle
- feat: take the list of our own bridges, so another homebridge's refused pin logs at debug, not warn
- fix: add a bridge that registers after the monitor started to it, so it gets live updates too
- chore: run the type generator with tsx instead of ts-node
- chore(deps): dependency updates
- chore: prepare v5.4.0 changelog and drop unused axios
- fix: restore 5.3.0 behaviour for getResource errors and failed monitor syncs
- ci: add a publish summary to the release workflow
- chore: publish only dist, README, LICENSE and CHANGELOG to npm
- fix: sort the files allowlist for lint, and stop emitting source maps

## v5.3.0 (2026-08-31)

### Changed

- feat: hand-maintained registry of plugin-defined custom types
- chore: dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.2.3`

## v5.2.2 (2026-08-23)

### Changed

- fix: name a refused pin once per bridge, not on every discovery cycle
- chore(deps): dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.2.3`

## v5.2.1 (2026-08-16)

### Changed

- fix: only mention the pin for homebridge bridges, not every homekit device on the network

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.2.2`

## v5.2.0 (2026-08-16)

### Changed

- feat: accept a pin per bridge, so a child bridge with its own pin is not dropped

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.2.2`

## v5.1.3 (2026-08-15)

### Changed

- chore(deps): dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.2.2`

## v5.1.2 (2026-08-15)

### Changed

- fix: keep probing the remaining addresses when one answers without an accessories list
- fix: stop skipping the instance after one removed from the pool mid-refresh
- chore(deps): dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.2.1`

## v5.1.1 (2026-07-27)

### Changed

- chore: update `actions/checkout` to `v7`
- fix: resolve the hostname when bonjour-service reports no addresses, so child bridges sharing a hostname are no longer dropped (#40)
- chore(deps): dependency updates
- docs(changelog): list every unreleased commit in the pending section

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.9`

## v5.1.0 (2026-07-11)

### Changed

- feat: add `SelectedSessionKeepaliveConfigurationList` and `SupportedSessionKeepaliveConfigurationList` characteristics
- chore: remove `unicorn/no-useless-spread` eslint rule
- chore: dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.8`

## v5.0.0 (2026-05-27)

### Changed

- feat: include `homebridge-lib` custom Services and Characteristics in generated HAP type mappings
- chore: dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.7`

## v4.0.6 (2026-05-26)

### Changed

- fix: default-import `bonjour-service` for its CJS export shape

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.7`

## v4.0.5 (2026-05-26)

### Changed

- fix: guard against missing username in HAP advertisement
- fix: skip splice when failing instance is no longer in pool
- fix: tear down previous monitor before replacing in monitorCharacteristics
- fix: clear stale startDiscoveryTimeout in resetInstancePool
- fix: clear pending resetInstancePoolTimeout before reassigning
- fix: null-check browser before stopping in resetInstancePool
- fix: handle null Name characteristic value when deriving serviceName
- fix: skip unmatched or value-less entries in characteristic refresh response
- fix: guard getCharacteristic against empty or value-less response
- fix: skip empty PUT when setCharacteristicsByTypes payload is filtered out
- fix: remove browser listeners on discovery stop
- fix: guard against undefined socket in refreshMonitorConnection
- fix: route HapMonitor errors to logger.error
- fix: use byte length for Content-Length in evented HTTP client
- fix: parse full body when Content-Length missing in httpParser
- fix: surface refreshInstances browser.update errors
- fix: parse multiple HTTP messages per TCP chunk in monitor
- chore: add and format eslint rules for test files
- chore: remove unused `tslint.json` file
- fix: harden httpParser request-line regex against ReDoS
- chore: lint whole repo via `"eslint ."` and apply autofix formatting
- chore: dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.7`

## v4.0.4 (2026-05-06)

### Changed

- Fixed the `instanceBlacklist` implementation so that blacklisted usernames are blocked correctly.
- Tweaked the `monitor-refresh` implementation to handle restart scenarios where the client port does not change.

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.3`
  
## v4.0.3 (2026-04-12)

### Changed

- update dependencies

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.2`

## v4.0.2 (2026-03-29)

### Changed

- update dependencies

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.1`

## v4.0.1 (2026-03-21)

### Changed

- update dependencies

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.0`

## v4.0.0 (2026-03-15)

### Changed

- feat: migrate repository to es module

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.0`

## v3.5.0 (2026-03-15)

### Changed

- chore: update dependencies, apply new lint rules
- feat: migrate from jest to vitest

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.0`

## v3.4.0 (2026-03-04)

### Changed

- feat: added more granular control for discovery (#32) (@kovapatrik)
- docs: added new discovery-stopped event to README (#33) (@kovapatrik)
- fix: restore map in monitor to fix service-update events
- feat: add `nameBasedUniqueId` for stable device identification (#35) (@copilot)
- update gen script to adhere to new linting rules
- chore: dependency updates

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.0`

## v3.3.0 (2026-02-14)

### Changed

- bump `axios` from `v1.13.4` to `v1.13.5` (#30) (@dependabot)
- update lint and code style + eslint dependencies

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.0`

## v3.2.0 (2026-02-08)

### Changed

- update dependencies
- regenerate types from `hap-nodejs` in `hap-types.ts`

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.1.0`

## v3.1.3 (2026-02-07)

### Changed

- updated dependencies
- update release script for oidc releases

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.0.2`

## v3.1.2 (2025-09-13)

### Changed

- update dependencies

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.0.1`

## v3.1.1 (2025-07-23)

### Changed

- update dependencies

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.0.1`

## v3.1.0 (2025-06-19)

### Changed

- export an enums constant in the hap-types file

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.0.0`

## v3.0.0 (2025-06-18)

### Changed

- update `@homebridge/hap-nodejs` to v2
- modernise `tsconfig.json` file
- update `jest` to `v30` and required migration steps
- update `eslint` to `v9` and required migration steps
- update `axios`, regenerate lock file

### Homebridge Dependencies

- `@homebridge/hap-nodejs` @ `v2.0.0`

## v2.2.0 (2025-05-26)

### Changed

- Updated dependencies
- Return `validValues` in characteristic structure

## v2.1.0 (2025-04-22)

### Changed

- Added setCharacteristicsByTypes to support multiple characteristic updates to a single device.  Which resolves, https://github.com/NorthernMan54/node-red-contrib-homebridge-automation/issues/152
- Added initial framework and dependencies to support the creation of test cases.

## v2.0.6 (2025-03-22)

### Changed

- updated dependencies

## v2.0.5 (2024-12-04)

### Changed

- updated dependencies
- Added refresh of 'values' field when refreshServiceCharacteristics or getCharacteristic is used
- Added new setCharacteristic option, setCharacteristicByType which finds characteristic by type for setting.
- Added new getResource request to retrieve snapshot images from camera's
- Minor tweak to serviceName, and if the name is blank, use the name value from Accessory Information
- Fixed issue of error handler triggering an error when attempting to connect to a homebridge instance that is down
- Added restart of monitor when client connections close
- Added console logging if a logger is not provided

## v2.0.4 (2024-11-07)

### Changed

- Added public method destroy, to be used for testing
- Update public method monitorCharacteristics to allow passing of a filtered services array.

## v2.0.2 (2024-08-31)

### Changed

- updated dependencies

## v2.0.1 (2024-07-22)

### Changed

- updated dev dependencies

## v2.0.0 (2024-07-13)

### Breaking Changes

- HAP-NodeJS v1.0.0 is included in this release. In v1.0.0 we have removed old deprecated code.
  - Some examples can be found on the HAP-NodeJS [v1.0.0 Release Notes](https://github.com/homebridge/HAP-NodeJS/releases/tag/v1.0.0).

### Changed

- update dependencies (`axios`)
- update dev dependencies
- update dependencies (`hap-nodejs`)

## v1.10.2 (2024-04-19)

### Changed

- update dev dependencies

## v1.10.1 (2024-04-03)

### Other Changes

- create CHANGELOG file
- update LICENSE to standardise with other hb repos
- update README to standardise with other hb repos
- update dependencies

## v1.10.0 (2024-03-31)

### Other Changes

- Publish as `@homebridge/hap-client` (#9)
