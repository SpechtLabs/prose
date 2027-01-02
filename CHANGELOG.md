# Changelog

## [0.0.5](https://github.com/SpechtLabs/prose/compare/v0.0.4...v0.0.5) (2027-01-02)


### Bug Fixes

* **deps:** update go modules ([#255](https://github.com/SpechtLabs/prose/issues/255)) ([43b6129](https://github.com/SpechtLabs/prose/commit/43b612986f2c894138b5623a1d4211bc0a6b20b5))

## [0.0.4](https://github.com/SpechtLabs/prose/compare/v0.0.3...v0.0.4) (2026-12-26)


### Bug Fixes

* **deps:** update go modules ([#219](https://github.com/SpechtLabs/prose/issues/219)) ([9a8a9af](https://github.com/SpechtLabs/prose/commit/9a8a9afea727fb04176c02c4f58e9994e005d133))
* **deps:** update go modules ([#237](https://github.com/SpechtLabs/prose/issues/237)) ([fcb2b38](https://github.com/SpechtLabs/prose/commit/fcb2b380d364915a55b97ece1a0999f93ae8cccd))
* **deps:** update go modules to v0.37.2 ([#101](https://github.com/SpechtLabs/prose/issues/101)) ([f395d16](https://github.com/SpechtLabs/prose/commit/f395d1630052ad74eab28cf463fdebbef4ed995d))
* **deps:** update go modules to v0.37.3 ([#183](https://github.com/SpechtLabs/prose/issues/183)) ([5a90f45](https://github.com/SpechtLabs/prose/commit/5a90f451d26fbcc9e911a8d103ada0fe87c0a487))
* **deps:** update go modules to v1.48.0 ([#203](https://github.com/SpechtLabs/prose/issues/203)) ([fabf155](https://github.com/SpechtLabs/prose/commit/fabf1554f250884bf2c7590b53c7195864d0abba))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.34.0 ([#118](https://github.com/SpechtLabs/prose/issues/118)) ([a2649c6](https://github.com/SpechtLabs/prose/commit/a2649c6bbe26a11dba966776f5be5e39f705afda))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.35.0 ([#195](https://github.com/SpechtLabs/prose/issues/195)) ([bbfab0c](https://github.com/SpechtLabs/prose/commit/bbfab0c10f2f07300f32841d96602b5165f35a10))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.37.0 ([#228](https://github.com/SpechtLabs/prose/issues/228)) ([c3afc92](https://github.com/SpechtLabs/prose/commit/c3afc920e49a63bf4682a8ac7a4cadf534773147))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.3 ([#159](https://github.com/SpechtLabs/prose/issues/159)) ([228067b](https://github.com/SpechtLabs/prose/commit/228067bd55336529ab897699b9b97c427ef15fa6))

## [0.0.3](https://github.com/SpechtLabs/prose/compare/v0.0.2...v0.0.3) (2026-10-12)


### Bug Fixes

* **deps:** update go modules ([#25](https://github.com/SpechtLabs/prose/issues/25)) ([8194c13](https://github.com/SpechtLabs/prose/commit/8194c132d9c53f11761308b6186d9251c2495639))

## [0.0.2](https://github.com/SpechtLabs/prose/compare/v0.0.1...v0.0.2) (2026-10-06)


### Features

* **samples:** add operator-sdk wormhole comparison ([2011d58](https://github.com/SpechtLabs/prose/commit/2011d58bec3df33036e9076e7faca0360584faf0))

## 0.0.1 (2026-06-04)


### Features

* implement the prose pipeline framework and wormhole-operator demo ([21cd3bf](https://github.com/SpechtLabs/prose/commit/21cd3bf9de63e343c2944ca7cd61649acdfd82ce))
* **tracing:** name the reconcile root span per controller ([bdbab7a](https://github.com/SpechtLabs/prose/commit/bdbab7aa502ca92afa8aff8305107514fcac70b1))
* **wormhole:** close the relay saturation loop ([8a2db81](https://github.com/SpechtLabs/prose/commit/8a2db816f4bb8edafbf7666e6d650879102e5c61))


### Bug Fixes

* **observability:** set service.namespace and put outcome on spans ([47c2cfc](https://github.com/SpechtLabs/prose/commit/47c2cfcc83d485d8b3557d64277a19e55b92775a))
* **tracing:** mark the reconcile root span SERVER for per-service RED ([43e00cc](https://github.com/SpechtLabs/prose/commit/43e00cc4420d59bb78b82e9f7557c9b7ec0d3147))
* **tracing:** wrap each reconcile in a single root span ([afb1fb4](https://github.com/SpechtLabs/prose/commit/afb1fb46b10847115122dc1a6fe815a7a564d906))
