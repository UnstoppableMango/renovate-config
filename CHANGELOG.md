# Changelog

## [1.1.2](https://github.com/UnstoppableMango/renovate-config/compare/v1.1.1...v1.1.2) (2026-12-19)


### Bug Fixes

* **gomod2nix:** rewrite import paths on Go majors ([#81](https://github.com/UnstoppableMango/renovate-config/issues/81)) ([0bc1a27](https://github.com/UnstoppableMango/renovate-config/commit/0bc1a273eb975439e2c4fb6065048df761ca0f2c)), closes [#80](https://github.com/UnstoppableMango/renovate-config/issues/80)


### Continuous Integration

* bump unmango/ci to 755d205 ([#77](https://github.com/UnstoppableMango/renovate-config/issues/77)) ([5fda0ef](https://github.com/UnstoppableMango/renovate-config/commit/5fda0ef5890f4b7cdc404b487b93b8247f42d5be))
* drop Lint, which repeats checks.treefmt ([#75](https://github.com/UnstoppableMango/renovate-config/issues/75)) ([3eb5f4e](https://github.com/UnstoppableMango/renovate-config/commit/3eb5f4ef6e91f6fe45fc5e7f2e0681a2a673609f)), closes [#68](https://github.com/UnstoppableMango/renovate-config/issues/68)

## [1.1.1](https://github.com/UnstoppableMango/renovate-config/compare/v1.1.0...v1.1.1) (2026-11-28)


### Continuous Integration

* join Nix CI through flakeModules.ci and unmango/ci ([#73](https://github.com/UnstoppableMango/renovate-config/issues/73)) ([811c67d](https://github.com/UnstoppableMango/renovate-config/commit/811c67dac301aa7dd286615d5bc5a7782a955d33))

## [1.1.0](https://github.com/UnstoppableMango/renovate-config/compare/v1.0.0...v1.1.0) (2026-11-23)


### Features

* add a gomod2nix preset that regenerates gomod2nix.toml ([#59](https://github.com/UnstoppableMango/renovate-config/issues/59)) ([a3a5a95](https://github.com/UnstoppableMango/renovate-config/commit/a3a5a9598d584b7d9aa5c8f2fc05365ed1449d02))
* add an opt-in automerge preset gated on status checks ([#62](https://github.com/UnstoppableMango/renovate-config/issues/62)) ([16becee](https://github.com/UnstoppableMango/renovate-config/commit/16becee4e74c0eb838499e3479e5ca8067ed503e))
* add the nix and nix-deploys presets ([#69](https://github.com/UnstoppableMango/renovate-config/issues/69)) ([ccdc80a](https://github.com/UnstoppableMango/renovate-config/commit/ccdc80abe98b98ac263ce97068ca34f22fadf90e))
* add the nuget2nix preset ([#65](https://github.com/UnstoppableMango/renovate-config/issues/65)) ([c853207](https://github.com/UnstoppableMango/renovate-config/commit/c8532071161cd1efbd55fc68180d0417b38da153))
* enable lock file maintenance for every manager ([#55](https://github.com/UnstoppableMango/renovate-config/issues/55)) ([81b28dd](https://github.com/UnstoppableMango/renovate-config/commit/81b28ddbb250b4b3c98b1833fb578652c2183108))
* run lock file maintenance daily ([#53](https://github.com/UnstoppableMango/renovate-config/issues/53)) ([11b7c62](https://github.com/UnstoppableMango/renovate-config/commit/11b7c62279f99e7d3206267741c79fc29d1ed1f5))


### Bug Fixes

* move opt-in presets to root-level files ([#50](https://github.com/UnstoppableMango/renovate-config/issues/50)) ([b5ba84a](https://github.com/UnstoppableMango/renovate-config/commit/b5ba84a2baef454346f03e6b39967bb9373bcd0e))
* stop pinning every release to 1.0.0 ([#71](https://github.com/UnstoppableMango/renovate-config/issues/71)) ([5f3d4fd](https://github.com/UnstoppableMango/renovate-config/commit/5f3d4fd5262ec1784808746afadcb8da21189da9))


### Documentation

* add Hercules CI badge ([#49](https://github.com/UnstoppableMango/renovate-config/issues/49)) ([0222546](https://github.com/UnstoppableMango/renovate-config/commit/022254695c2eb8d1b468358b868ab862d087eb84))


### Continuous Integration

* use unmango/actions setup-nix ([#46](https://github.com/UnstoppableMango/renovate-config/issues/46)) ([1615447](https://github.com/UnstoppableMango/renovate-config/commit/16154472bcf1d0271c4e3a1962d69fe77d4c339a))

## [1.0.0](https://github.com/UnstoppableMango/renovate-config/compare/v1.0.0...v1.0.0) (2026-10-29)


### Features

* add a gomod2nix preset that regenerates gomod2nix.toml ([#59](https://github.com/UnstoppableMango/renovate-config/issues/59)) ([a3a5a95](https://github.com/UnstoppableMango/renovate-config/commit/a3a5a9598d584b7d9aa5c8f2fc05365ed1449d02))
* add an opt-in automerge preset gated on status checks ([#62](https://github.com/UnstoppableMango/renovate-config/issues/62)) ([16becee](https://github.com/UnstoppableMango/renovate-config/commit/16becee4e74c0eb838499e3479e5ca8067ed503e))
* add the nuget2nix preset ([#65](https://github.com/UnstoppableMango/renovate-config/issues/65)) ([c853207](https://github.com/UnstoppableMango/renovate-config/commit/c8532071161cd1efbd55fc68180d0417b38da153))
* enable lock file maintenance for every manager ([#55](https://github.com/UnstoppableMango/renovate-config/issues/55)) ([81b28dd](https://github.com/UnstoppableMango/renovate-config/commit/81b28ddbb250b4b3c98b1833fb578652c2183108))
* run lock file maintenance daily ([#53](https://github.com/UnstoppableMango/renovate-config/issues/53)) ([11b7c62](https://github.com/UnstoppableMango/renovate-config/commit/11b7c62279f99e7d3206267741c79fc29d1ed1f5))


### Bug Fixes

* move opt-in presets to root-level files ([#50](https://github.com/UnstoppableMango/renovate-config/issues/50)) ([b5ba84a](https://github.com/UnstoppableMango/renovate-config/commit/b5ba84a2baef454346f03e6b39967bb9373bcd0e))


### Documentation

* add Hercules CI badge ([#49](https://github.com/UnstoppableMango/renovate-config/issues/49)) ([0222546](https://github.com/UnstoppableMango/renovate-config/commit/022254695c2eb8d1b468358b868ab862d087eb84))


### Continuous Integration

* use unmango/actions setup-nix ([#46](https://github.com/UnstoppableMango/renovate-config/issues/46)) ([1615447](https://github.com/UnstoppableMango/renovate-config/commit/16154472bcf1d0271c4e3a1962d69fe77d4c339a))

## [1.0.0](https://github.com/UnstoppableMango/renovate-config/compare/v1.0.0...v1.0.0) (2026-10-06)


### Features

* add a gomod2nix preset that regenerates gomod2nix.toml ([#59](https://github.com/UnstoppableMango/renovate-config/issues/59)) ([a3a5a95](https://github.com/UnstoppableMango/renovate-config/commit/a3a5a9598d584b7d9aa5c8f2fc05365ed1449d02))
* enable lock file maintenance for every manager ([#55](https://github.com/UnstoppableMango/renovate-config/issues/55)) ([81b28dd](https://github.com/UnstoppableMango/renovate-config/commit/81b28ddbb250b4b3c98b1833fb578652c2183108))
* run lock file maintenance daily ([#53](https://github.com/UnstoppableMango/renovate-config/issues/53)) ([11b7c62](https://github.com/UnstoppableMango/renovate-config/commit/11b7c62279f99e7d3206267741c79fc29d1ed1f5))


### Bug Fixes

* move opt-in presets to root-level files ([#50](https://github.com/UnstoppableMango/renovate-config/issues/50)) ([b5ba84a](https://github.com/UnstoppableMango/renovate-config/commit/b5ba84a2baef454346f03e6b39967bb9373bcd0e))


### Documentation

* add Hercules CI badge ([#49](https://github.com/UnstoppableMango/renovate-config/issues/49)) ([0222546](https://github.com/UnstoppableMango/renovate-config/commit/022254695c2eb8d1b468358b868ab862d087eb84))


### Continuous Integration

* use unmango/actions setup-nix ([#46](https://github.com/UnstoppableMango/renovate-config/issues/46)) ([1615447](https://github.com/UnstoppableMango/renovate-config/commit/16154472bcf1d0271c4e3a1962d69fe77d4c339a))

## [1.0.0](https://github.com/UnstoppableMango/renovate-config/compare/v1.0.0...v1.0.0) (2026-09-28)


### Features

* enable lock file maintenance for every manager ([#55](https://github.com/UnstoppableMango/renovate-config/issues/55)) ([81b28dd](https://github.com/UnstoppableMango/renovate-config/commit/81b28ddbb250b4b3c98b1833fb578652c2183108))
* run lock file maintenance daily ([#53](https://github.com/UnstoppableMango/renovate-config/issues/53)) ([11b7c62](https://github.com/UnstoppableMango/renovate-config/commit/11b7c62279f99e7d3206267741c79fc29d1ed1f5))


### Bug Fixes

* move opt-in presets to root-level files ([#50](https://github.com/UnstoppableMango/renovate-config/issues/50)) ([b5ba84a](https://github.com/UnstoppableMango/renovate-config/commit/b5ba84a2baef454346f03e6b39967bb9373bcd0e))


### Documentation

* add Hercules CI badge ([#49](https://github.com/UnstoppableMango/renovate-config/issues/49)) ([0222546](https://github.com/UnstoppableMango/renovate-config/commit/022254695c2eb8d1b468358b868ab862d087eb84))


### Continuous Integration

* use unmango/actions setup-nix ([#46](https://github.com/UnstoppableMango/renovate-config/issues/46)) ([1615447](https://github.com/UnstoppableMango/renovate-config/commit/16154472bcf1d0271c4e3a1962d69fe77d4c339a))

## [1.0.0](https://github.com/UnstoppableMango/renovate-config/compare/v1.0.0...v1.0.0) (2026-09-26)


### Bug Fixes

* move opt-in presets to root-level files ([#50](https://github.com/UnstoppableMango/renovate-config/issues/50)) ([b5ba84a](https://github.com/UnstoppableMango/renovate-config/commit/b5ba84a2baef454346f03e6b39967bb9373bcd0e))


### Documentation

* add Hercules CI badge ([#49](https://github.com/UnstoppableMango/renovate-config/issues/49)) ([0222546](https://github.com/UnstoppableMango/renovate-config/commit/022254695c2eb8d1b468358b868ab862d087eb84))


### Continuous Integration

* use unmango/actions setup-nix ([#46](https://github.com/UnstoppableMango/renovate-config/issues/46)) ([1615447](https://github.com/UnstoppableMango/renovate-config/commit/16154472bcf1d0271c4e3a1962d69fe77d4c339a))

## [1.0.0](https://github.com/UnstoppableMango/renovate-config/compare/v1.0.0...v1.0.0) (2026-09-21)


### Continuous Integration

* use unmango/actions setup-nix ([#46](https://github.com/UnstoppableMango/renovate-config/issues/46)) ([1615447](https://github.com/UnstoppableMango/renovate-config/commit/16154472bcf1d0271c4e3a1962d69fe77d4c339a))

## 1.0.0 (2026-09-21)


### ⚠ BREAKING CHANGES

* repos without a schedule override move from monthly to weekly updates. Extend schedule:monthly to keep the previous cadence.

### Features

* add nix renovate-comment preset ([#38](https://github.com/UnstoppableMango/renovate-config/issues/38)) ([1215168](https://github.com/UnstoppableMango/renovate-config/commit/12151684f612e15296f19d37d8a739d7fe1b389d))
* add release-please preset ([#37](https://github.com/UnstoppableMango/renovate-config/issues/37)) ([5d9ec98](https://github.com/UnstoppableMango/renovate-config/commit/5d9ec98ed5cbc7d800298fa044dfad24e7360242))
* default to a weekly schedule ([#34](https://github.com/UnstoppableMango/renovate-config/issues/34)) ([58113bb](https://github.com/UnstoppableMango/renovate-config/commit/58113bbffb2e9bf210f6e583a300c4554e106daf))
* enable the nix manager and flake.lock maintenance by default ([#33](https://github.com/UnstoppableMango/renovate-config/issues/33)) ([1dd746c](https://github.com/UnstoppableMango/renovate-config/commit/1dd746c9dcc3d82f45182fca62f47526e8ead2bf))
* track devctl pins and dprint workflow inputs ([#36](https://github.com/UnstoppableMango/renovate-config/issues/36)) ([c84d807](https://github.com/UnstoppableMango/renovate-config/commit/c84d807187d776ecf724295903061ecf66ddd53e))


### Bug Fixes

* reference this repo's own preset by name ([#27](https://github.com/UnstoppableMango/renovate-config/issues/27)) ([ca2bff9](https://github.com/UnstoppableMango/renovate-config/commit/ca2bff9331b751b0e4520a7520cd1c14d589057e)), closes [#24](https://github.com/UnstoppableMango/renovate-config/issues/24)
* reference this repo's preset by name again ([#40](https://github.com/UnstoppableMango/renovate-config/issues/40)) ([38aee5a](https://github.com/UnstoppableMango/renovate-config/commit/38aee5a5df126babfef4afee61428b0c51e6c48d))


### Documentation

* document the default and opt-in presets ([#39](https://github.com/UnstoppableMango/renovate-config/issues/39)) ([96fe393](https://github.com/UnstoppableMango/renovate-config/commit/96fe393ca9b7abeb3b4625c5c871e90d2bb5304a))


### Continuous Integration

* configure release-please ([#42](https://github.com/UnstoppableMango/renovate-config/issues/42)) ([7988d83](https://github.com/UnstoppableMango/renovate-config/commit/7988d83cd86988ab17d97a118d0146139c106f43))
* validate every preset ([#32](https://github.com/UnstoppableMango/renovate-config/issues/32)) ([8e4bfde](https://github.com/UnstoppableMango/renovate-config/commit/8e4bfdeb71cdbc3695f4c9679641bb403c27948b))
