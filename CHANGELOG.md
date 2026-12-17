# Changelog

## [0.8.3](https://github.com/masterpointio/terraform-module-template/compare/v0.8.2...v0.8.3) (2026-12-17)


### Bug Fixes

* **ci:** run lint and tf-test on pull_request ([#81](https://github.com/masterpointio/terraform-module-template/issues/81)) ([dbc0fd2](https://github.com/masterpointio/terraform-module-template/commit/dbc0fd2d612476412c0c60f3170d7caeb7544be9))

## [0.8.2](https://github.com/masterpointio/terraform-module-template/compare/v0.8.1...v0.8.2) (2025-12-09)


### Bug Fixes

* remove TF registry URL + bump test GHA ([#57](https://github.com/masterpointio/terraform-module-template/issues/57)) ([fdb081c](https://github.com/masterpointio/terraform-module-template/commit/fdb081c56c25562c9079e0d1811dd96eda6eae02))

## [0.8.1](https://github.com/masterpointio/terraform-module-template/compare/v0.8.0...v0.8.1) (2025-07-01)


### Bug Fixes

* add cursor to ignored ai code gen ([#46](https://github.com/masterpointio/terraform-module-template/issues/46)) ([57f59b8](https://github.com/masterpointio/terraform-module-template/commit/57f59b8cb2bc2c323cd009eb4b6c3775b094c09c))
* **gha:** add auto-approve + update codeowners ([#49](https://github.com/masterpointio/terraform-module-template/issues/49)) ([da097cc](https://github.com/masterpointio/terraform-module-template/commit/da097cce1f572aa8d3723a35e9e946d596bb217f))

## [0.8.0](https://github.com/masterpointio/terraform-module-template/compare/v0.7.1...v0.8.0) (2025-06-17)


### Features

* **INT-83:** dial in configs for tflint ([#39](https://github.com/masterpointio/terraform-module-template/issues/39)) ([60c58f4](https://github.com/masterpointio/terraform-module-template/commit/60c58f4573a289e349b9234f3fa78ef5f48f0b1d))


### Bug Fixes

* **gha-trunk-upgrade:** wait for checks and merge with admin ([#42](https://github.com/masterpointio/terraform-module-template/issues/42)) ([0c399bc](https://github.com/masterpointio/terraform-module-template/commit/0c399bc2bb0d47006cb0c57b185a4e51b1a20ffb))
* **gha:** use app–generated token to create release-please PRs ([#45](https://github.com/masterpointio/terraform-module-template/issues/45)) ([a0c0d46](https://github.com/masterpointio/terraform-module-template/commit/a0c0d460517ba1b78525b0772693a0e8b675c7d5))
* linter configs to root folder ([#44](https://github.com/masterpointio/terraform-module-template/issues/44)) ([7aacf9f](https://github.com/masterpointio/terraform-module-template/commit/7aacf9f92899211de95f00e03879c1923f57ac0b))

## [0.7.1](https://github.com/masterpointio/terraform-module-template/compare/v0.7.0...v0.7.1) (2025-06-11)


### Bug Fixes

* **gha-lint:** allow lint workflow to be triggered by github-actions[bot] ([#41](https://github.com/masterpointio/terraform-module-template/issues/41)) ([d68ff09](https://github.com/masterpointio/terraform-module-template/commit/d68ff09e11c4bc2a2b4334e3528b342ca64859d5))
* use `pull_request_target` to allow permissions ([#37](https://github.com/masterpointio/terraform-module-template/issues/37)) ([5292ae3](https://github.com/masterpointio/terraform-module-template/commit/5292ae3aa1382b5faf22216223ffbf044d4f6480))

## [0.7.0](https://github.com/masterpointio/terraform-module-template/compare/v0.6.0...v0.7.0) (2025-05-07)


### Features

* GHA, trunk and renovate updates ([#34](https://github.com/masterpointio/terraform-module-template/issues/34)) ([b16fa86](https://github.com/masterpointio/terraform-module-template/commit/b16fa86ea444eb1464c443324908b284a7842861))

## [0.6.0](https://github.com/masterpointio/terraform-module-template/compare/v0.5.1...v0.6.0) (2025-04-30)


### Features

* **gha:** oidc aws credentials if AWS provider is used ([#29](https://github.com/masterpointio/terraform-module-template/issues/29)) ([4f8f1ad](https://github.com/masterpointio/terraform-module-template/commit/4f8f1adec3274960a11ee7277296e88d662c8036))

## [0.5.1](https://github.com/masterpointio/terraform-module-template/compare/v0.5.0...v0.5.1) (2025-04-30)


### Bug Fixes

* **renovate:** valid regex ([#30](https://github.com/masterpointio/terraform-module-template/issues/30)) ([224acea](https://github.com/masterpointio/terraform-module-template/commit/224aceac5b841ab78c22ba42b7c3d74edae90b26))

## [0.5.0](https://github.com/masterpointio/terraform-module-template/compare/v0.4.0...v0.5.0) (2025-04-24)


### Features

* upgrade terraform docs ([#23](https://github.com/masterpointio/terraform-module-template/issues/23)) ([475707f](https://github.com/masterpointio/terraform-module-template/commit/475707f7d6eef8bde27bca632cba25a535010fdc))

## [0.4.0](https://github.com/masterpointio/terraform-module-template/compare/v0.3.0...v0.4.0) (2025-04-16)


### Features

* setup connection to notion db ([#21](https://github.com/masterpointio/terraform-module-template/issues/21)) ([857df50](https://github.com/masterpointio/terraform-module-template/commit/857df5042fbde3d3e9ffbfc964eae9f7a7927cb0))

## [0.3.0](https://github.com/masterpointio/terraform-module-template/compare/v0.2.0...v0.3.0) (2025-04-10)


### Features

* actualize README template ([#15](https://github.com/masterpointio/terraform-module-template/issues/15)) ([5d8de5f](https://github.com/masterpointio/terraform-module-template/commit/5d8de5fcf98b255ed65201b1ab2036ebf92ca138))
* **renovate:** enables renovate terraform manager ([#18](https://github.com/masterpointio/terraform-module-template/issues/18)) ([e45f5ac](https://github.com/masterpointio/terraform-module-template/commit/e45f5acf08195f45ac9d4fe23447c600230ba4b4))


### Bug Fixes

* **renovate:** schedule update ([#20](https://github.com/masterpointio/terraform-module-template/issues/20)) ([62d7e24](https://github.com/masterpointio/terraform-module-template/commit/62d7e24aa39312565c894525ef5c0ebb1053eb74))

## [0.2.0](https://github.com/masterpointio/terraform-module-template/compare/v0.1.1...v0.2.0) (2024-11-14)


### Features

* adds GH + CRabbit configs ([d86d463](https://github.com/masterpointio/terraform-module-template/commit/d86d463385d501db5465b02de13d60c925b5815d))

## [0.1.1](https://github.com/masterpointio/terraform-module-template/compare/0.1.0...v0.1.1) (2024-08-15)


### Bug Fixes

* remove markdown trailing whitespace ([d609646](https://github.com/masterpointio/terraform-module-template/commit/d6096463b916eb536603d4ca3b2f3315e3fec9f2))
* removes redundant editorconfig settings ([bbe0050](https://github.com/masterpointio/terraform-module-template/commit/bbe0050450cece8074f3d9ff5c3bd72ff01d8a1b))
