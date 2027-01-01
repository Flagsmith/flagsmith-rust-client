# Changelog

## [3.5.2](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.5.1...v3.5.2) (2027-01-01)


### CI

* Update sdk-spec to v0.10.1 ([#97](https://github.com/Flagsmith/flagsmith-rust-client/issues/97)) ([3203f2a](https://github.com/Flagsmith/flagsmith-rust-client/commit/3203f2a73cf06831009bba6ca8f40b9c636f1e6a))


### Dependency Updates

* Update Rust crate flagsmith-flag-engine to 0.7.2 ([#96](https://github.com/Flagsmith/flagsmith-rust-client/issues/96)) ([f87922d](https://github.com/Flagsmith/flagsmith-rust-client/commit/f87922d383d8349b506ad5f0b0b281eff711d114))
* Update Rust crate flagsmith-flag-engine to 0.7.3 ([#101](https://github.com/Flagsmith/flagsmith-rust-client/issues/101)) ([01cb3ed](https://github.com/Flagsmith/flagsmith-rust-client/commit/01cb3ed8f7dfa06ebd7cf299968a7fd26ee2be9d))
* Update Rust crate serde_json to v1.0.157 [SECURITY] ([#99](https://github.com/Flagsmith/flagsmith-rust-client/issues/99)) ([30e194c](https://github.com/Flagsmith/flagsmith-rust-client/commit/30e194c4f4b62134a4f6975fc1afdfe45dce8514))

## [3.5.1](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.5.0...v3.5.1) (2026-12-04)


### CI

* Add explicit GITHUB_TOKEN permissions to workflows ([#95](https://github.com/Flagsmith/flagsmith-rust-client/issues/95)) ([4f11a4b](https://github.com/Flagsmith/flagsmith-rust-client/commit/4f11a4bf6abedf5b1508137333da4a9bb5ecfb09))
* **Releasing:** OIDC + version pinning + release environment ([#91](https://github.com/Flagsmith/flagsmith-rust-client/issues/91)) ([b67dbef](https://github.com/Flagsmith/flagsmith-rust-client/commit/b67dbef17fb09bebac6cb9ef7d9c430de001f310))


### Dependency Updates

* Update Rust crate url to v2.5.9 [SECURITY] ([#93](https://github.com/Flagsmith/flagsmith-rust-client/issues/93)) ([266bce0](https://github.com/Flagsmith/flagsmith-rust-client/commit/266bce08102f466dc9c4b4d715d2a397a3e79b33))


### Other

* remove release-please workflow ([#89](https://github.com/Flagsmith/flagsmith-rust-client/issues/89)) ([57e942b](https://github.com/Flagsmith/flagsmith-rust-client/commit/57e942be02f8c89e1f4717cbcbd24888f313b98f))
* Use the shared Renovate preset ([#92](https://github.com/Flagsmith/flagsmith-rust-client/issues/92)) ([189f4f1](https://github.com/Flagsmith/flagsmith-rust-client/commit/189f4f1f2781c0eebbf9598f3e8f3298d860dd4e))

## [3.5.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.4.0...v3.5.0) (2026-11-23)


### Features

* Every SDK includes `reason` in responses for identity and environment flags ([#87](https://github.com/Flagsmith/flagsmith-rust-client/issues/87)) ([8e9c3b3](https://github.com/Flagsmith/flagsmith-rust-client/commit/8e9c3b32d43a8a48e711ddc1232f50e04cf4dd91))

## [3.4.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.3.0...v3.4.0) (2026-11-13)


### Features

* Retry event delivery and flush on close ([#84](https://github.com/Flagsmith/flagsmith-rust-client/issues/84)) ([848e08c](https://github.com/Flagsmith/flagsmith-rust-client/commit/848e08cf2955a09741a5fc2f5868d81ce1e56215))

## [3.3.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.2.0...v3.3.0) (2026-11-10)


### Features

* **Experiments:** Get experiment flags, and track events and exposures ([#83](https://github.com/Flagsmith/flagsmith-rust-client/issues/83)) ([23b6a53](https://github.com/Flagsmith/flagsmith-rust-client/commit/23b6a53afd76c446ef032859640d33d51ca6fed5))


### Other

* Let Renovate keep updating spec bumps the webhook handler commits to ([#79](https://github.com/Flagsmith/flagsmith-rust-client/issues/79)) ([de1d8e8](https://github.com/Flagsmith/flagsmith-rust-client/commit/de1d8e8864748ddec62718b89e04452e57d9e890))

## [3.2.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.1.2...v3.2.0) (2026-11-02)


### Features

* **CI:** Set up CodSpeed ([#71](https://github.com/Flagsmith/flagsmith-rust-client/issues/71)) ([5351191](https://github.com/Flagsmith/flagsmith-rust-client/commit/5351191603e9881899789049b5d1f179672eb40e))
* **Flag Dependency:** Evaluate flags that depend on other flags ([#74](https://github.com/Flagsmith/flagsmith-rust-client/issues/74)) ([a1a22e6](https://github.com/Flagsmith/flagsmith-rust-client/commit/a1a22e666a266b2c9c430c65bf3fd8672e0f1502))


### CI

* Build CodSpeed benchmarks outside the simulation ([#77](https://github.com/Flagsmith/flagsmith-rust-client/issues/77)) ([6649750](https://github.com/Flagsmith/flagsmith-rust-client/commit/66497506aa20222a2ace11c8b47a2b939c09d5c9))
* Bump flagsmith-flag-engine's minimum version via Renovate ([#72](https://github.com/Flagsmith/flagsmith-rust-client/issues/72)) ([b8bfa11](https://github.com/Flagsmith/flagsmith-rust-client/commit/b8bfa1184b3eed610a530cc54390b34f8e1db1f1))
* Label Renovate's SDK spec bump PRs ([#67](https://github.com/Flagsmith/flagsmith-rust-client/issues/67)) ([1d1a2bb](https://github.com/Flagsmith/flagsmith-rust-client/commit/1d1a2bb9541ab9c143a8209f92c929a445acc8e9))
* Run CodSpeed benchmarks in simulation on GitHub-hosted runners ([#75](https://github.com/Flagsmith/flagsmith-rust-client/issues/75)) ([f438520](https://github.com/Flagsmith/flagsmith-rust-client/commit/f4385209f8a32eb04937f51bda155822ec901346))
* Run the Flagsmith SDK behavioural spec ([#65](https://github.com/Flagsmith/flagsmith-rust-client/issues/65)) ([9e00b4d](https://github.com/Flagsmith/flagsmith-rust-client/commit/9e00b4d85f91441e5f9f38fea685c1e4fba068cc))


### Dependency Updates

* Update flagsmith-flag-engine to 0.6.1 ([#73](https://github.com/Flagsmith/flagsmith-rust-client/issues/73)) ([4bf93a4](https://github.com/Flagsmith/flagsmith-rust-client/commit/4bf93a47f47bdffaf29c06472b0f20bb8e426a8d))

## [3.1.2](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.1.1...v3.1.2) (2026-09-25)


### Bug Fixes

* keep the datastore lock out of network requests and parse the environment document fallibly ([#62](https://github.com/Flagsmith/flagsmith-rust-client/issues/62)) ([8ea9ffa](https://github.com/Flagsmith/flagsmith-rust-client/commit/8ea9ffa34f35e952513a0e4c55b6954300fd8903))

## [3.1.1](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.1.0...v3.1.1) (2026-08-27)


### Bug Fixes

* **analytics:** Infinite unbound loop in analytics processor ([#57](https://github.com/Flagsmith/flagsmith-rust-client/issues/57)) ([f7e79c5](https://github.com/Flagsmith/flagsmith-rust-client/commit/f7e79c55b34791800b5b09b6c86ca105fdeca407))

## [3.1.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v3.0.0...v3.1.0) (2026-08-26)


### Features

* **ci:** add a format and msrv step ([#52](https://github.com/Flagsmith/flagsmith-rust-client/issues/52)) ([f646bd6](https://github.com/Flagsmith/flagsmith-rust-client/commit/f646bd65093e0ad0a9154034c6c1633d2023261f))


### Bug Fixes

* improve http error details ([#53](https://github.com/Flagsmith/flagsmith-rust-client/issues/53)) ([88d1c6b](https://github.com/Flagsmith/flagsmith-rust-client/commit/88d1c6bbf02db85cff93f1fa71b51a6307a13bd3))

## [3.0.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v2.1.1...v3.0.0) (2026-08-11)


### ⚠ BREAKING CHANGES

* declare MSRV 1.86 and enforce it in CI ([#50](https://github.com/Flagsmith/flagsmith-rust-client/issues/50))

### Features

* declare MSRV 1.86 and enforce it in CI ([#50](https://github.com/Flagsmith/flagsmith-rust-client/issues/50)) ([294eb0c](https://github.com/Flagsmith/flagsmith-rust-client/commit/294eb0c902e5107adf1e17058c50f74e74067116))

## [2.1.1](https://github.com/Flagsmith/flagsmith-rust-client/compare/v2.1.0...v2.1.1) (2026-07-21)


### CI

* setup Renovate for flagsmith-flag-engine tracking ([#47](https://github.com/Flagsmith/flagsmith-rust-client/issues/47)) ([1d98fff](https://github.com/Flagsmith/flagsmith-rust-client/commit/1d98fff619deb2db51c53870099fa7feeb2da065))


### Other

* **deps:** bump flagsmith-flag-engine to 0.6 ([#48](https://github.com/Flagsmith/flagsmith-rust-client/issues/48)) ([fd04f5a](https://github.com/Flagsmith/flagsmith-rust-client/commit/fd04f5a498fb3dcf23bbcecd8636b1316e16e79e))
* Remove amannn/action-semantic-pull-request workflow ([#44](https://github.com/Flagsmith/flagsmith-rust-client/issues/44)) ([c925c5d](https://github.com/Flagsmith/flagsmith-rust-client/commit/c925c5d43a813f7545b5f34d3db71238a6134e62))

## [2.1.0](https://github.com/Flagsmith/flagsmith-rust-client/compare/v2.0.0...v2.1.0) (2025-12-02)


### Features

* add User-Agent header to all outbound HTTP requests ([#37](https://github.com/Flagsmith/flagsmith-rust-client/issues/37)) ([8606c34](https://github.com/Flagsmith/flagsmith-rust-client/commit/8606c34ce2ddfff0ff02b11e88bcdce706b11566))
* migrate to new flag engine with context value support ([#39](https://github.com/Flagsmith/flagsmith-rust-client/issues/39)) ([19a235b](https://github.com/Flagsmith/flagsmith-rust-client/commit/19a235b5a7e5f0bdb93a12c3b8be84f036aadcf2))


### CI

* add release please configuration ([#27](https://github.com/Flagsmith/flagsmith-rust-client/issues/27)) ([1656952](https://github.com/Flagsmith/flagsmith-rust-client/commit/16569521e20bafdec1e9889da1f57c3fd5d78687))


### Docs

* removing hero image from SDK readme ([#29](https://github.com/Flagsmith/flagsmith-rust-client/issues/29)) ([2b60f22](https://github.com/Flagsmith/flagsmith-rust-client/commit/2b60f22ce1b61262de4b17c7e6e253d7d317fe77))


### Dependency Updates

* bump flagsmith-flag-engine to 0.5.1 ([#41](https://github.com/Flagsmith/flagsmith-rust-client/issues/41)) ([2f8fe7e](https://github.com/Flagsmith/flagsmith-rust-client/commit/2f8fe7e807592ca8d862f27f511eb1ef145fefc8))


### Other

* add root CODEOWNERS ([#35](https://github.com/Flagsmith/flagsmith-rust-client/issues/35)) ([288364a](https://github.com/Flagsmith/flagsmith-rust-client/commit/288364a294538630f81c560cc8a6b9bdb01521ab))

<a id="v2.0.0"></a>
## [v2.0.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v2.0.0) - 2024-10-22

## What's Changed
* feat!: Support transient identities and traits by [@khvn26](https://github.com/khvn26) in [#23](https://github.com/Flagsmith/flagsmith-rust-client/pull/23)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.5.0...v2.0.0

[Changes][v2.0.0]


<a id="v1.5.0"></a>
## [v1.5.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.5.0) - 2024-04-19

## What's Changed
* feat: Identity overrides in local evaluation mode by [@khvn26](https://github.com/khvn26) in [#20](https://github.com/Flagsmith/flagsmith-rust-client/pull/20)
* chore: remove examples by [@dabeeeenster](https://github.com/dabeeeenster) in [#19](https://github.com/Flagsmith/flagsmith-rust-client/pull/19)

## New Contributors
* [@dabeeeenster](https://github.com/dabeeeenster) made their first contribution in [#19](https://github.com/Flagsmith/flagsmith-rust-client/pull/19)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.4.0...v1.5.0

[Changes][v1.5.0]


<a id="v1.4.0"></a>
## [v1.4.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.4.0) - 2024-01-30

## What's Changed
* feat(offline-mode): Add support for offline handler by [@gagantrivedi](https://github.com/gagantrivedi) in [#16](https://github.com/Flagsmith/flagsmith-rust-client/pull/16)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.3.0...v1.4.0

[Changes][v1.4.0]


<a id="v1.3.0"></a>
## [v1.3.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.3.0) - 2023-07-20

## What's Changed
* feat: bump flagsmith-flag-engine to enable `IN` operator by [@khvn26](https://github.com/khvn26) in [#15](https://github.com/Flagsmith/flagsmith-rust-client/pull/15)

## New Contributors
* [@khvn26](https://github.com/khvn26) made their first contribution in [#15](https://github.com/Flagsmith/flagsmith-rust-client/pull/15)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.2.0...v1.3.0

[Changes][v1.3.0]


<a id="v1.2.0"></a>
## [v1.2.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.2.0) - 2022-10-20

## What's Changed
* chore: bump flag-engine to support new segment operators by [@gagantrivedi](https://github.com/gagantrivedi) in [#14](https://github.com/Flagsmith/flagsmith-rust-client/pull/14)
* Release v1.2.0 by [@gagantrivedi](https://github.com/gagantrivedi) in [#13](https://github.com/Flagsmith/flagsmith-rust-client/pull/13)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.1.0...v1.2.0

[Changes][v1.2.0]


<a id="v1.1.0"></a>
## [v1.1.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.1.0) - 2022-10-03

## What's Changed
* Update API url by [@matthewelwell](https://github.com/matthewelwell) in [#10](https://github.com/Flagsmith/flagsmith-rust-client/pull/10)
* fix(analytics): use feature name instead of feature id by [@gagantrivedi](https://github.com/gagantrivedi) in [#9](https://github.com/Flagsmith/flagsmith-rust-client/pull/9)
* feat(flagmith): make client <Send + Sync> by [@gagantrivedi](https://github.com/gagantrivedi) in [#11](https://github.com/Flagsmith/flagsmith-rust-client/pull/11)
* Release/v1.1.0 by [@gagantrivedi](https://github.com/gagantrivedi) in [#12](https://github.com/Flagsmith/flagsmith-rust-client/pull/12)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.0.1...v1.1.0

[Changes][v1.1.0]


<a id="v1.0.1"></a>
## [v1.0.1](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.0.1) - 2022-10-03

## What's Changed
* patch release v1.0.1 by [@gagantrivedi](https://github.com/gagantrivedi) in [#8](https://github.com/Flagsmith/flagsmith-rust-client/pull/8)


**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.0.0...v1.0.1

[Changes][v1.0.1]


<a id="v1.0.0"></a>
## [v1.0.0](https://github.com/Flagsmith/flagsmith-rust-client/releases/tag/v1.0.0) - 2022-06-07

## What's Changed
* Allow null feature type by [@matthewelwell](https://github.com/matthewelwell) in [#1](https://github.com/Flagsmith/flagsmith-rust-client/pull/1)
* Rebrand: bullettrain to flagsmith by [@gagantrivedi](https://github.com/gagantrivedi) in [#2](https://github.com/Flagsmith/flagsmith-rust-client/pull/2)
* ci(deploy-workflow): Add workflow to publish crate on crates.io by [@gagantrivedi](https://github.com/gagantrivedi) in [#5](https://github.com/Flagsmith/flagsmith-rust-client/pull/5)
* Release 1.0.0 by [@gagantrivedi](https://github.com/gagantrivedi) in [#4](https://github.com/Flagsmith/flagsmith-rust-client/pull/4)

## New Contributors
* [@matthewelwell](https://github.com/matthewelwell) made their first contribution in [#1](https://github.com/Flagsmith/flagsmith-rust-client/pull/1)

**Full Changelog**: https://github.com/Flagsmith/flagsmith-rust-client/commits/v1.0.0

[Changes][v1.0.0]


[v2.0.0]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.5.0...v2.0.0
[v1.5.0]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.4.0...v1.5.0
[v1.4.0]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.3.0...v1.4.0
[v1.3.0]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.2.0...v1.3.0
[v1.2.0]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.0.1...v1.1.0
[v1.0.1]: https://github.com/Flagsmith/flagsmith-rust-client/compare/v1.0.0...v1.0.1
[v1.0.0]: https://github.com/Flagsmith/flagsmith-rust-client/tree/v1.0.0

<!-- Generated by https://github.com/rhysd/changelog-from-release v3.9.0 -->
