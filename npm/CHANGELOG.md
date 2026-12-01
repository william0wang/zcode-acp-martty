# Changelog

## [0.3.1-zcode.2](https://github.com/william0wang/zcode-acp-martty/compare/v0.3.1-zcode.1...v0.3.1-zcode.2) (2026-12-01)


### Bug Fixes

* register a session/fork answer as a session so the fork's first prompt is routed ([#8](https://github.com/william0wang/zcode-acp-martty/issues/8)) ([4bd92da](https://github.com/william0wang/zcode-acp-martty/commit/4bd92da127004dd72fc96d2773193d7f0dd8ddb1))

## [0.3.1-zcode.1](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39-zcode.6...v0.3.1-zcode.1) (2026-10-12)


### Features

* **acp:** gate additionalDirectories on the agent capability ([#139](https://github.com/william0wang/zcode-acp-martty/issues/139)) ([f7a8289](https://github.com/william0wang/zcode-acp-martty/commit/f7a828934dc369b4daf90097fd9f576b248137b6))


### Bug Fixes

* integrate pi-acp beta compatibility and OpenMA package ([#130](https://github.com/william0wang/zcode-acp-martty/issues/130)) ([8b7938d](https://github.com/william0wang/zcode-acp-martty/commit/8b7938dcb7240024b133e814a9d5a37743b77325))


### Miscellaneous Chores

* **release:** retarget the fork series at upstream v0.3.1 ([5a31156](https://github.com/william0wang/zcode-acp-martty/commit/5a311565a0aca9e15f4a4b0af7106a3de26b9f93))

## [0.2.39-zcode.6](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39-zcode.5...v0.2.39-zcode.6) (2026-09-28)


### Bug Fixes

* martty effort picker reads the switched model's levels ([a8eb14d](https://github.com/william0wang/zcode-acp-martty/commit/a8eb14d40506b8fe907d373e0908103ab2a93e93))

## [0.2.39-zcode.5](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39-zcode.4...v0.2.39-zcode.5) (2026-09-17)


### Features

* add DSH_TUI_STATS per-segment config for the composer dock stats line ([01b17ca](https://github.com/william0wang/zcode-acp-martty/commit/01b17ca66780f2d2a7b612190eeda8acf6f9e331))

## [0.2.39-zcode.4](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39-zcode.3...v0.2.39-zcode.4) (2026-09-16)


### Features

* let incubated windows exit on remote session close ([8932280](https://github.com/william0wang/zcode-acp-martty/commit/8932280775dd11451623e4a44631f3e656033f06))


### Bug Fixes

* dismiss stale ask dialogs on $/zcode/ask_settled ([39685d5](https://github.com/william0wang/zcode-acp-martty/commit/39685d52d38c2031dcd3b73c5204ad9525c26109))
* queue submits behind remote-driven turns by folding $/zcode/turnState ([efdf39f](https://github.com/william0wang/zcode-acp-martty/commit/efdf39f1e7e63b513584f23163d5333bd73c1e3e))

## [0.2.39-zcode.3](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39-zcode.2...v0.2.39-zcode.3) (2026-09-14)


### Bug Fixes

* keep Cargo.lock in step so tagged builds pass --locked ([d88f081](https://github.com/william0wang/zcode-acp-martty/commit/d88f0811069aa2450a57def78a15f7562b4c05a0))

## [0.2.39-zcode.2](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39-zcode.1...v0.2.39-zcode.2) (2026-09-14)


### Bug Fixes

* render the full permission request in the approval popup ([6316bfb](https://github.com/william0wang/zcode-acp-martty/commit/6316bfb94f665568470d091da3f5ab26558e1670))

## [0.2.39-zcode.1](https://github.com/william0wang/zcode-acp-martty/compare/v0.2.39...v0.2.39-zcode.1) (2026-09-14)


### Bug Fixes

* dismiss pending ask overlays on agent cancellation and show model display names ([c2a82fc](https://github.com/william0wang/zcode-acp-martty/commit/c2a82fc96bc6c6f9dc02d93255bd8e5fe91c2bdb))
