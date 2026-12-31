# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0](https://github.com/hadronomy/bootleg/compare/v0.2.0...v0.3.0)

### 🚀 Features

- Add pager support and improve error handling - ([b63bb77](https://github.com/hadronomy/bootleg/commit/b63bb7798b4bae179befd2fd21fa9a48fa4bf9ee))
- Upgrade rust toolchain and edition - ([6ff95f4](https://github.com/hadronomy/bootleg/commit/6ff95f47ac929e658b6762656eeaf3ad10431cd1))

### 🐛 Bug Fixes

- Keep syntax detection on a char boundary - ([7e5db8d](https://github.com/hadronomy/bootleg/commit/7e5db8deea0063c135d98253542e176c314c17a6))
- Exit cleanly when help or version output meets a closed pipe - ([bb5d381](https://github.com/hadronomy/bootleg/commit/bb5d3815e75d3df947fd1c5b536e58fb0fc2b101))
- Collapse the html detection guard into its match arm ([#244](https://github.com/hadronomy/bootleg/pull/244)) - ([8d31ffc](https://github.com/hadronomy/bootleg/commit/8d31ffcd195d8a8d64e217db51941d0cb2027681))
- Wrong github action version in release-plz.yml - ([cb55300](https://github.com/hadronomy/bootleg/commit/cb553007ca7f248e74d44db002119367833db568))
- Version not being displayed in cli help message - ([f287b20](https://github.com/hadronomy/bootleg/commit/f287b20522e78cf5c44fc188724993e1845c531d))
- Mismatched types - ([00f6cdb](https://github.com/hadronomy/bootleg/commit/00f6cdbbca6bc4fe111d45ffd550d77447ee899d))

### 🚜 Refactor

- Remove inert clippy allows - ([0fae22a](https://github.com/hadronomy/bootleg/commit/0fae22a4999f57b007ff48e0aeee5e9d265b6273))

### 👷 CI/CD

- *(deps)* Bump thiserror from 2.0.24 to 2.0.27 ([#287](https://github.com/hadronomy/bootleg/pull/287)) - ([c99d691](https://github.com/hadronomy/bootleg/commit/c99d6915787699a7e37b8982cc68c4d0ee9b705f))
- *(deps)* Bump clap-help from 1.7.0 to 1.8.0 ([#286](https://github.com/hadronomy/bootleg/pull/286)) - ([9191671](https://github.com/hadronomy/bootleg/commit/91916712b35439be7cbfba8b40affdfaec12e3ba))
- *(deps)* Bump thiserror from 2.0.21 to 2.0.24 ([#285](https://github.com/hadronomy/bootleg/pull/285)) - ([e854332](https://github.com/hadronomy/bootleg/commit/e8543324495176fdd4d3c2e9947d5c344ebb5e4f))
- *(deps)* Bump jdx/mr-boxington-action from 1.10.0 to 1.10.1 ([#282](https://github.com/hadronomy/bootleg/pull/282)) - ([bc5641f](https://github.com/hadronomy/bootleg/commit/bc5641f17aa09c07da3a31583beec8c0b0433863))
- *(deps)* Bump human-panic from 2.0.8 to 2.0.9 ([#283](https://github.com/hadronomy/bootleg/pull/283)) - ([180245a](https://github.com/hadronomy/bootleg/commit/180245a4f3ae7150ee69a18c1550884188c1c1f6))
- *(deps)* Bump serde from 1.0.229 to 1.0.230 ([#281](https://github.com/hadronomy/bootleg/pull/281)) - ([abb341a](https://github.com/hadronomy/bootleg/commit/abb341aa549fbe425160c9693a07422ed97e03c5))
- *(deps)* Bump jdx/mr-boxington-action from 1.8.0 to 1.10.0 ([#280](https://github.com/hadronomy/bootleg/pull/280)) - ([ef922a2](https://github.com/hadronomy/bootleg/commit/ef922a22bac19000a0523c89d4eee2f3175ad663))
- *(deps)* Bump which from 8.0.6 to 8.0.7 ([#278](https://github.com/hadronomy/bootleg/pull/278)) - ([1ed9049](https://github.com/hadronomy/bootleg/commit/1ed9049613aeabc9c27ae0492f86a7fb14e8924b))
- *(deps)* Bump jdx/mr-boxington-action from 1.7.4 to 1.8.0 ([#277](https://github.com/hadronomy/bootleg/pull/277)) - ([ef81022](https://github.com/hadronomy/bootleg/commit/ef81022b35f7b83862e564d6a840951c53fbbc39))
- *(deps)* Bump owo-colors from 4.4.1 to 4.4.2 ([#276](https://github.com/hadronomy/bootleg/pull/276)) - ([c3c184f](https://github.com/hadronomy/bootleg/commit/c3c184fcbbe2f62f8b1b526a50b6b2f917e5cbf1))
- *(deps)* Bump owo-colors from 4.4.0 to 4.4.1 ([#275](https://github.com/hadronomy/bootleg/pull/275)) - ([87602a5](https://github.com/hadronomy/bootleg/commit/87602a5e44780714be29249c0f55b9aef99857f7))
- *(deps)* Bump bat from 0.26.1 to 0.27.0 ([#274](https://github.com/hadronomy/bootleg/pull/274)) - ([4600857](https://github.com/hadronomy/bootleg/commit/4600857bc6f378e58a77858fb547fb07987198d3))
- *(deps)* Upgrade dependencies to their latest versions - ([c45b6e6](https://github.com/hadronomy/bootleg/commit/c45b6e6269bf488372fe4a37a67df0476c2bc54b))
- *(deps)* Bump toml from 1.2.1+spec-1.1.0 to 1.2.2+spec-1.1.0 ([#273](https://github.com/hadronomy/bootleg/pull/273)) - ([a739929](https://github.com/hadronomy/bootleg/commit/a7399290add52ed824ea06b60637cb3e72c00347))
- *(deps)* Bump clap from 4.6.8 to 4.6.9 ([#272](https://github.com/hadronomy/bootleg/pull/272)) - ([d8dd3c1](https://github.com/hadronomy/bootleg/commit/d8dd3c16e9010a2de18d6d6ff2b4cd1497e24f3c))
- *(deps)* Bump clap from 4.6.7 to 4.6.8 ([#270](https://github.com/hadronomy/bootleg/pull/270)) - ([8f051d9](https://github.com/hadronomy/bootleg/commit/8f051d96f9aa98e8d88da98f156d3d6d41a5b04e))
- *(deps)* Bump toml from 1.1.8+spec-1.1.0 to 1.2.1+spec-1.1.0 ([#269](https://github.com/hadronomy/bootleg/pull/269)) - ([7f2df28](https://github.com/hadronomy/bootleg/commit/7f2df285264b9c71d33baa1f7d182eab433d719e))
- *(deps)* Bump const_format from 0.2.36 to 0.2.37 ([#267](https://github.com/hadronomy/bootleg/pull/267)) - ([4a65567](https://github.com/hadronomy/bootleg/commit/4a6556765c37aaed92761eb28de0209bc99cb726))
- *(deps)* Bump arboard from 3.6.1 to 3.7.0 ([#266](https://github.com/hadronomy/bootleg/pull/266)) - ([470d53a](https://github.com/hadronomy/bootleg/commit/470d53ac355cc0f55b950472aa570a2daca66051))
- *(deps)* Bump toml from 1.1.6+spec-1.1.0 to 1.1.8+spec-1.1.0 ([#265](https://github.com/hadronomy/bootleg/pull/265)) - ([1329789](https://github.com/hadronomy/bootleg/commit/1329789a42fe3d151047ada3e1121dfd3c52e0ea))
- *(deps)* Bump clap-help from 1.6.0 to 1.7.0 ([#263](https://github.com/hadronomy/bootleg/pull/263)) - ([9121704](https://github.com/hadronomy/bootleg/commit/91217048a74009c5f0a49149592fc68c6189c93d))
- *(deps)* Bump thiserror from 2.0.20 to 2.0.21 ([#260](https://github.com/hadronomy/bootleg/pull/260)) - ([23bc59d](https://github.com/hadronomy/bootleg/commit/23bc59d883fd3cae42d7cdceeeb3c52b09e40950))
- *(deps)* Bump termimad from 0.35.4 to 0.35.5 ([#259](https://github.com/hadronomy/bootleg/pull/259)) - ([be396b1](https://github.com/hadronomy/bootleg/commit/be396b1de5ce27344259bafe3d389e5942485412))
- *(deps)* Bump clap from 4.6.6 to 4.6.7 ([#256](https://github.com/hadronomy/bootleg/pull/256)) - ([9f366a4](https://github.com/hadronomy/bootleg/commit/9f366a41b506938b7b4ede20e33839b4aab63301))
- *(deps)* Bump toml from 1.1.5+spec-1.1.0 to 1.1.6+spec-1.1.0 ([#255](https://github.com/hadronomy/bootleg/pull/255)) - ([e2cecb1](https://github.com/hadronomy/bootleg/commit/e2cecb1ce10c36e818425336222fa4b53386a6ed))
- *(deps)* Bump termimad from 0.35.3 to 0.35.4 ([#253](https://github.com/hadronomy/bootleg/pull/253)) - ([852d39b](https://github.com/hadronomy/bootleg/commit/852d39b9e21374b3a7b2cfe873440b31ebc7baec))
- *(deps)* Bump termimad from 0.35.2 to 0.35.3 ([#251](https://github.com/hadronomy/bootleg/pull/251)) - ([d91f25a](https://github.com/hadronomy/bootleg/commit/d91f25a1b44dacb6981d1607a8eb20ce1acc3b5e))
- *(deps)* Bump toml from 1.1.4+spec-1.1.0 to 1.1.5+spec-1.1.0 ([#250](https://github.com/hadronomy/bootleg/pull/250)) - ([00d2cc9](https://github.com/hadronomy/bootleg/commit/00d2cc9f3a90215fe6c4eb4fe73941690190732d))
- *(deps)* Bump owo-colors from 4.3.0 to 4.4.0 ([#247](https://github.com/hadronomy/bootleg/pull/247)) - ([d92658d](https://github.com/hadronomy/bootleg/commit/d92658d9b661d2c16186e6bb3a81dbbfcb0c7745))
- *(deps)* Bump which from 8.0.5 to 8.0.6 ([#246](https://github.com/hadronomy/bootleg/pull/246)) - ([92bd868](https://github.com/hadronomy/bootleg/commit/92bd868e9ef833e29a0a2c0630a37be2524956de))
- *(deps)* Bump termimad from 0.35.1 to 0.35.2 ([#242](https://github.com/hadronomy/bootleg/pull/242)) - ([fb1f893](https://github.com/hadronomy/bootleg/commit/fb1f8931f22a33d6b6d51e2bc256e382cd5c92a7))
- *(deps)* Bump thiserror from 2.0.19 to 2.0.20 ([#241](https://github.com/hadronomy/bootleg/pull/241)) - ([1691426](https://github.com/hadronomy/bootleg/commit/1691426f119b319f90c38383339f3a6b13a8c416))
- *(deps)* Bump clap from 4.6.5 to 4.6.6 ([#240](https://github.com/hadronomy/bootleg/pull/240)) - ([58b636c](https://github.com/hadronomy/bootleg/commit/58b636ca97974b3fbf81b7916f497df439cf82d0))
- *(deps)* Bump clap from 4.6.4 to 4.6.5 ([#239](https://github.com/hadronomy/bootleg/pull/239)) - ([d8429ce](https://github.com/hadronomy/bootleg/commit/d8429ce6fef00baa3b3f04716f89a699570ac280))
- *(deps)* Bump toml from 1.1.3+spec-1.1.0 to 1.1.4+spec-1.1.0 ([#238](https://github.com/hadronomy/bootleg/pull/238)) - ([dfe7989](https://github.com/hadronomy/bootleg/commit/dfe7989238c07c1f5ca1232c2f5e7193b7522e00))
- *(deps)* Bump clap from 4.6.3 to 4.6.4 ([#237](https://github.com/hadronomy/bootleg/pull/237)) - ([9a4b7a9](https://github.com/hadronomy/bootleg/commit/9a4b7a97674fc087fcb8899b64de432aefca4ef9))
- *(deps)* Bump serde from 1.0.228 to 1.0.229 ([#236](https://github.com/hadronomy/bootleg/pull/236)) - ([5f6bd55](https://github.com/hadronomy/bootleg/commit/5f6bd554ddf3811e02c60eb5aca38eb88526263a))
- *(deps)* Bump thiserror from 2.0.18 to 2.0.19 ([#235](https://github.com/hadronomy/bootleg/pull/235)) - ([455b99b](https://github.com/hadronomy/bootleg/commit/455b99b14e05a007f1cfaa20ec0cd96e4707468c))
- *(deps)* Bump clap from 4.6.2 to 4.6.3 ([#234](https://github.com/hadronomy/bootleg/pull/234)) - ([f97d3ea](https://github.com/hadronomy/bootleg/commit/f97d3ea3287ce49a4dcd93508749fe90ef3f408b))
- *(deps)* Bump clap from 4.6.1 to 4.6.2 ([#233](https://github.com/hadronomy/bootleg/pull/233)) - ([1490f03](https://github.com/hadronomy/bootleg/commit/1490f03fd84f3e17af3aff169ee5aefbae2d8ca4))
- *(deps)* Bump which from 8.0.4 to 8.0.5 ([#232](https://github.com/hadronomy/bootleg/pull/232)) - ([c647c81](https://github.com/hadronomy/bootleg/commit/c647c81fd9eec0fe6217779863e00838c9c44423))
- *(deps)* Bump toml from 1.1.2+spec-1.1.0 to 1.1.3+spec-1.1.0 ([#231](https://github.com/hadronomy/bootleg/pull/231)) - ([40cd70c](https://github.com/hadronomy/bootleg/commit/40cd70c1c72f73f50b4071ff50ab2cdb729c05c1))
- *(deps)* Bump termimad from 0.35.0 to 0.35.1 ([#230](https://github.com/hadronomy/bootleg/pull/230)) - ([7e9d976](https://github.com/hadronomy/bootleg/commit/7e9d976c4615abe223bfc6eb475a1285e5d6afbf))
- *(deps)* Bump clap-help from 1.5.1 to 1.6.0 ([#229](https://github.com/hadronomy/bootleg/pull/229)) - ([7c2d349](https://github.com/hadronomy/bootleg/commit/7c2d3492d02b38ce1b8fcb957654439e404a6b74))
- *(deps)* Bump termimad from 0.34.1 to 0.35.0 ([#228](https://github.com/hadronomy/bootleg/pull/228)) - ([fea7d29](https://github.com/hadronomy/bootleg/commit/fea7d2973c8f0ac0860c3d54238b20c11a60f0bc))
- *(deps)* Bump clap-help from 1.5.0 to 1.5.1 ([#227](https://github.com/hadronomy/bootleg/pull/227)) - ([c4acb84](https://github.com/hadronomy/bootleg/commit/c4acb84312c98e0fa300967e6bba0f8015c1601c))
- *(deps)* Bump actions/checkout from 6 to 7 ([#226](https://github.com/hadronomy/bootleg/pull/226)) - ([00a7ed8](https://github.com/hadronomy/bootleg/commit/00a7ed813a7b70b7adaee7477a54899c63849853))
- *(deps)* Bump which from 8.0.3 to 8.0.4 ([#225](https://github.com/hadronomy/bootleg/pull/225)) - ([af850fb](https://github.com/hadronomy/bootleg/commit/af850fba6556bba302898425991844cef15e32a9))
- *(deps)* Bump which from 8.0.2 to 8.0.3 ([#224](https://github.com/hadronomy/bootleg/pull/224)) - ([fad8110](https://github.com/hadronomy/bootleg/commit/fad81103106253c31fc6617b126c339a2b79dd3b))
- *(deps)* Bump assert_cmd from 2.2.1 to 2.2.2 ([#223](https://github.com/hadronomy/bootleg/pull/223)) - ([de12347](https://github.com/hadronomy/bootleg/commit/de12347dbc860f82549c9d7c369884f7954fbd5f))
- *(deps)* Bump shadow-rs from 1.7.1 to 2.0.0 ([#222](https://github.com/hadronomy/bootleg/pull/222)) - ([ba7be78](https://github.com/hadronomy/bootleg/commit/ba7be78c489037225b74db3396d3d2de0acfedc1))
- *(deps)* Bump assert_cmd from 2.2.0 to 2.2.1 ([#221](https://github.com/hadronomy/bootleg/pull/221)) - ([68139c5](https://github.com/hadronomy/bootleg/commit/68139c5a019a7e765999515cf4b7d39b87550ebc))
- *(deps)* Bump tracing-appender from 0.2.4 to 0.2.5 ([#220](https://github.com/hadronomy/bootleg/pull/220)) - ([7ada0e2](https://github.com/hadronomy/bootleg/commit/7ada0e23b6898a637b287690f56ad19b4deefcdb))
- *(deps)* Bump const_format from 0.2.35 to 0.2.36 ([#219](https://github.com/hadronomy/bootleg/pull/219)) - ([61510d0](https://github.com/hadronomy/bootleg/commit/61510d045cdd174df2bd24855d5b4425da606280))
- *(deps)* Bump clap from 4.6.0 to 4.6.1 ([#218](https://github.com/hadronomy/bootleg/pull/218)) - ([061f785](https://github.com/hadronomy/bootleg/commit/061f7856d357e84900c13c4addec003d1e939cb7))
- *(deps)* Bump human-panic from 2.0.7 to 2.0.8 ([#217](https://github.com/hadronomy/bootleg/pull/217)) - ([4af92f2](https://github.com/hadronomy/bootleg/commit/4af92f2d6c953b38ce0ac165f179e12f5ed84b95))
- *(deps)* Bump toml from 1.1.1+spec-1.1.0 to 1.1.2+spec-1.1.0 ([#216](https://github.com/hadronomy/bootleg/pull/216)) - ([fea029e](https://github.com/hadronomy/bootleg/commit/fea029eadac68864111085a171a047f2caaeca23))
- *(deps)* Bump toml from 1.1.0+spec-1.1.0 to 1.1.1+spec-1.1.0 ([#215](https://github.com/hadronomy/bootleg/pull/215)) - ([1f7d015](https://github.com/hadronomy/bootleg/commit/1f7d015bec0a58550caf8afb5cda19da76bc4aa9))
- *(deps)* Bump human-panic from 2.0.6 to 2.0.7 ([#214](https://github.com/hadronomy/bootleg/pull/214)) - ([ea33051](https://github.com/hadronomy/bootleg/commit/ea330510c119738084d418bea75eb8cdee4e79aa))
- *(deps)* Bump toml from 1.0.7+spec-1.1.0 to 1.1.0+spec-1.1.0 ([#213](https://github.com/hadronomy/bootleg/pull/213)) - ([f4d13bd](https://github.com/hadronomy/bootleg/commit/f4d13bd7d95653e790d3fbb3bdb02418726b19a1))
- *(deps)* Bump toml from 1.0.6+spec-1.1.0 to 1.0.7+spec-1.1.0 ([#212](https://github.com/hadronomy/bootleg/pull/212)) - ([129d999](https://github.com/hadronomy/bootleg/commit/129d99929aaf6908b58267512468edab940e75d5))
- *(deps)* Bump actions/create-github-app-token from 2 to 3 ([#211](https://github.com/hadronomy/bootleg/pull/211)) - ([45adb26](https://github.com/hadronomy/bootleg/commit/45adb267c60587cdadf4faead97cb80b5bdb4ee8))
- *(deps)* Bump tracing-subscriber from 0.3.22 to 0.3.23 ([#210](https://github.com/hadronomy/bootleg/pull/210)) - ([f65b3aa](https://github.com/hadronomy/bootleg/commit/f65b3aa8b0db6bf1d5dc0bd5c4c75031576a8e09))
- *(deps)* Bump clap from 4.5.60 to 4.6.0 ([#209](https://github.com/hadronomy/bootleg/pull/209)) - ([d17587a](https://github.com/hadronomy/bootleg/commit/d17587ae456e9901e835d0064273c1945fc5c098))
- *(deps)* Bump assert_cmd from 2.1.2 to 2.2.0 ([#208](https://github.com/hadronomy/bootleg/pull/208)) - ([97f5700](https://github.com/hadronomy/bootleg/commit/97f570052dbc34660183636cc7ad88ed443acc70))
- *(deps)* Bump which from 8.0.1 to 8.0.2 ([#207](https://github.com/hadronomy/bootleg/pull/207)) - ([b32a0bc](https://github.com/hadronomy/bootleg/commit/b32a0bccd1a597364df2ef4500a74dc940d56fdf))
- *(deps)* Bump toml from 1.0.4+spec-1.1.0 to 1.0.6+spec-1.1.0 ([#206](https://github.com/hadronomy/bootleg/pull/206)) - ([91d627d](https://github.com/hadronomy/bootleg/commit/91d627d85ac4bb93adf4e6afec0e78590b69c4e0))
- *(deps)* Bump shadow-rs from 1.7.0 to 1.7.1 ([#205](https://github.com/hadronomy/bootleg/pull/205)) - ([0f8b0c8](https://github.com/hadronomy/bootleg/commit/0f8b0c8f2c60b20b1063a675e05d1b8920332fb1))
- *(deps)* Bump which from 8.0.0 to 8.0.1 ([#204](https://github.com/hadronomy/bootleg/pull/204)) - ([fd41b3f](https://github.com/hadronomy/bootleg/commit/fd41b3fea205d01b213b594a9e0180aef18938f9))
- *(deps)* Bump toml from 1.0.3+spec-1.1.0 to 1.0.4+spec-1.1.0 ([#203](https://github.com/hadronomy/bootleg/pull/203)) - ([7ec59a2](https://github.com/hadronomy/bootleg/commit/7ec59a28a14b09d87167be09326ef73d22654b66))
- *(deps)* Bump actions/attest-build-provenance from 3 to 4 ([#201](https://github.com/hadronomy/bootleg/pull/201)) - ([e2b3158](https://github.com/hadronomy/bootleg/commit/e2b3158d47e01c695f2451f168ed6a77cd26e2de))
- *(deps)* Bump actions/download-artifact from 7 to 8 ([#200](https://github.com/hadronomy/bootleg/pull/200)) - ([7e7c873](https://github.com/hadronomy/bootleg/commit/7e7c873d94f70b943a6a8d00d4ea88e5077ea41e))
- *(deps)* Bump actions/upload-artifact from 6 to 7 ([#199](https://github.com/hadronomy/bootleg/pull/199)) - ([55efab0](https://github.com/hadronomy/bootleg/commit/55efab097507ef3f8270aef988e4ec1e96755e5c))
- *(deps)* Bump owo-colors from 4.2.3 to 4.3.0 ([#198](https://github.com/hadronomy/bootleg/pull/198)) - ([738d305](https://github.com/hadronomy/bootleg/commit/738d305a859076566a69da4619282e74d7742af8))
- *(deps)* Bump toml from 1.0.2+spec-1.1.0 to 1.0.3+spec-1.1.0 ([#197](https://github.com/hadronomy/bootleg/pull/197)) - ([15a31a7](https://github.com/hadronomy/bootleg/commit/15a31a7fb569b6b326b887ecf9d9ca1247533698))
- *(deps)* Bump clap from 4.5.59 to 4.5.60 ([#196](https://github.com/hadronomy/bootleg/pull/196)) - ([3d61673](https://github.com/hadronomy/bootleg/commit/3d61673406e0054bbd3065b5373e71bbf7dda9a9))
- *(deps)* Bump clap from 4.5.58 to 4.5.59 ([#195](https://github.com/hadronomy/bootleg/pull/195)) - ([1d67342](https://github.com/hadronomy/bootleg/commit/1d6734246ea14c49803551189b31e29cdfadf070))
- *(deps)* Bump toml from 1.0.1+spec-1.1.0 to 1.0.2+spec-1.1.0 ([#194](https://github.com/hadronomy/bootleg/pull/194)) - ([0e4c21d](https://github.com/hadronomy/bootleg/commit/0e4c21d281e7a5282b815013c46b3c1fd141f336))
- *(deps)* Bump toml from 1.0.0+spec-1.1.0 to 1.0.1+spec-1.1.0 ([#193](https://github.com/hadronomy/bootleg/pull/193)) - ([af10887](https://github.com/hadronomy/bootleg/commit/af108875876710e3c1d5c302c26e79e29ea0fac6))
- *(deps)* Bump predicates from 3.1.3 to 3.1.4 ([#192](https://github.com/hadronomy/bootleg/pull/192)) - ([939b02e](https://github.com/hadronomy/bootleg/commit/939b02e04ef746fe1d6477fd9e1ae6000a630476))
- *(deps)* Bump clap from 4.5.57 to 4.5.58 ([#191](https://github.com/hadronomy/bootleg/pull/191)) - ([416e54c](https://github.com/hadronomy/bootleg/commit/416e54c896a402893f747689aa6f7bfc56064ba9))
- *(deps)* Bump toml from 0.9.12+spec-1.1.0 to 1.0.0+spec-1.1.0 ([#190](https://github.com/hadronomy/bootleg/pull/190)) - ([721fc09](https://github.com/hadronomy/bootleg/commit/721fc095c42f736a17f409f565ba1a06bfb0d713))
- *(deps)* Bump toml from 0.9.11+spec-1.1.0 to 0.9.12+spec-1.1.0 ([#189](https://github.com/hadronomy/bootleg/pull/189)) - ([94091d4](https://github.com/hadronomy/bootleg/commit/94091d42b32035f69765806699c805331699145f))
- *(deps)* Bump clap from 4.5.56 to 4.5.57 ([#188](https://github.com/hadronomy/bootleg/pull/188)) - ([7298274](https://github.com/hadronomy/bootleg/commit/7298274a0e1fcc43c0ee45a4b9d6bdd2361997f2))
- *(deps)* Bump clap from 4.5.55 to 4.5.56 ([#187](https://github.com/hadronomy/bootleg/pull/187)) - ([2f6378b](https://github.com/hadronomy/bootleg/commit/2f6378b21c75168c4d6351055ff0bcfde1071f8a))
- *(deps)* Bump clap from 4.5.54 to 4.5.55 ([#186](https://github.com/hadronomy/bootleg/pull/186)) - ([f59ee60](https://github.com/hadronomy/bootleg/commit/f59ee60cb174e14eb7109b1e4f000129b6d2477b))
- *(deps)* Bump shadow-rs from 1.6.0 to 1.7.0 ([#185](https://github.com/hadronomy/bootleg/pull/185)) - ([a4d9945](https://github.com/hadronomy/bootleg/commit/a4d9945cd8dd6f8ed0888e7a9eda9ad2da2bc0e6))
- *(deps)* Bump shadow-rs from 1.5.0 to 1.6.0 ([#184](https://github.com/hadronomy/bootleg/pull/184)) - ([233551b](https://github.com/hadronomy/bootleg/commit/233551bd925c12e4075bce0aa06b8aafc7845ad9))
- *(deps)* Bump thiserror from 2.0.17 to 2.0.18 ([#183](https://github.com/hadronomy/bootleg/pull/183)) - ([40da669](https://github.com/hadronomy/bootleg/commit/40da6694f223f49e4b692f1c0cf6a9d31b6700ac))
- *(deps)* Bump assert_cmd from 2.1.1 to 2.1.2 ([#182](https://github.com/hadronomy/bootleg/pull/182)) - ([c1b30cc](https://github.com/hadronomy/bootleg/commit/c1b30ccf8cafefacd80206d99af8bf09502de6e5))
- *(deps)* Bump toml from 0.9.10+spec-1.1.0 to 0.9.11+spec-1.1.0 ([#181](https://github.com/hadronomy/bootleg/pull/181)) - ([52fd462](https://github.com/hadronomy/bootleg/commit/52fd462f7d3d58cd7ed4688378bd5ea54113f6ef))
- *(deps)* Bump clap from 4.5.53 to 4.5.54 ([#180](https://github.com/hadronomy/bootleg/pull/180)) - ([6dc3605](https://github.com/hadronomy/bootleg/commit/6dc3605c1430f050d4a5324cb32b10e57dcc1ab6))
- *(deps)* Bump human-panic from 2.0.5 to 2.0.6 ([#179](https://github.com/hadronomy/bootleg/pull/179)) - ([d749818](https://github.com/hadronomy/bootleg/commit/d7498187aeaaea24cf7a1fafb431c47c96c80af9))
- *(deps)* Bump human-panic from 2.0.4 to 2.0.5 ([#178](https://github.com/hadronomy/bootleg/pull/178)) - ([aaee5a4](https://github.com/hadronomy/bootleg/commit/aaee5a4ed8ca3d8fd092e3c0747cccdabb83708a))
- *(deps)* Bump shadow-rs from 1.4.0 to 1.5.0 ([#177](https://github.com/hadronomy/bootleg/pull/177)) - ([6a4db33](https://github.com/hadronomy/bootleg/commit/6a4db335a7cf67b71d5c34899cfbef1cd395c04e))
- *(deps)* Bump toml from 0.9.9+spec-1.0.0 to 0.9.10+spec-1.1.0 ([#176](https://github.com/hadronomy/bootleg/pull/176)) - ([0da3324](https://github.com/hadronomy/bootleg/commit/0da33246bc00e9776b5a264097e2adad1909269b))
- *(deps)* Bump tracing from 0.1.43 to 0.1.44 ([#175](https://github.com/hadronomy/bootleg/pull/175)) - ([b06edee](https://github.com/hadronomy/bootleg/commit/b06edee652573762e73062ac8e4244eca29d0db7))
- *(deps)* Bump toml from 0.9.8 to 0.9.9+spec-1.0.0 ([#174](https://github.com/hadronomy/bootleg/pull/174)) - ([a3d9b63](https://github.com/hadronomy/bootleg/commit/a3d9b63764b51a6d9ea88f4f0f7d057beea38d0f))
- *(deps)* Bump actions/download-artifact from 6 to 7 ([#173](https://github.com/hadronomy/bootleg/pull/173)) - ([31aa4a6](https://github.com/hadronomy/bootleg/commit/31aa4a6368808a7a87b63d5f0c3444d91ca97435))
- *(deps)* Bump actions/upload-artifact from 5 to 6 ([#172](https://github.com/hadronomy/bootleg/pull/172)) - ([68cc4c3](https://github.com/hadronomy/bootleg/commit/68cc4c39460b7440e362061c8ec2dcede6f0d6e3))
- *(deps)* Bump tracing-subscriber from 0.3.20 to 0.3.22 ([#171](https://github.com/hadronomy/bootleg/pull/171)) - ([b21bd9c](https://github.com/hadronomy/bootleg/commit/b21bd9c28ab4e5a0fdeaaebc9ff89ef8e3e4fc9d))
- *(deps)* Bump tracing from 0.1.41 to 0.1.43 ([#170](https://github.com/hadronomy/bootleg/pull/170)) - ([8a30c2e](https://github.com/hadronomy/bootleg/commit/8a30c2e99ac6ec6b2ace0fff606d63184450b43c))
- *(deps)* Bump tracing-appender from 0.2.3 to 0.2.4 ([#169](https://github.com/hadronomy/bootleg/pull/169)) - ([d55a9a3](https://github.com/hadronomy/bootleg/commit/d55a9a3e79abb9291dd9cfc4a56ea5ebf6dc5f9a))
- *(deps)* Bump termimad from 0.34.0 to 0.34.1 ([#168](https://github.com/hadronomy/bootleg/pull/168)) - ([e6d9ce5](https://github.com/hadronomy/bootleg/commit/e6d9ce527c17bdd93901c04f9fe0f1fac63ed9cf))
- *(deps)* Bump clap from 4.5.52 to 4.5.53 ([#167](https://github.com/hadronomy/bootleg/pull/167)) - ([4731011](https://github.com/hadronomy/bootleg/commit/473101183f8291ba807ecebdd52107791acb018a))
- *(deps)* Bump actions/checkout from 5 to 6 ([#166](https://github.com/hadronomy/bootleg/pull/166)) - ([8559dc7](https://github.com/hadronomy/bootleg/commit/8559dc7f4609e0ce05fc1e1e7498eb17da06b543))
- *(deps)* Bump clap from 4.5.51 to 4.5.52 ([#165](https://github.com/hadronomy/bootleg/pull/165)) - ([19bf813](https://github.com/hadronomy/bootleg/commit/19bf8138891b346aa54af96d364b0ac8397abd47))
- *(deps)* Bump clap from 4.5.50 to 4.5.51 ([#164](https://github.com/hadronomy/bootleg/pull/164)) - ([edb03e1](https://github.com/hadronomy/bootleg/commit/edb03e19dba6f42cced5afb1722bb37fbf757e2e))
- *(deps)* Bump assert_cmd from 2.0.17 to 2.1.1 ([#163](https://github.com/hadronomy/bootleg/pull/163)) - ([24de4a2](https://github.com/hadronomy/bootleg/commit/24de4a2635ea697bfd726ee4294cea809fb4a31c))
- *(deps)* Bump human-panic from 2.0.3 to 2.0.4 ([#162](https://github.com/hadronomy/bootleg/pull/162)) - ([5a4ddd5](https://github.com/hadronomy/bootleg/commit/5a4ddd54d18f3f8a434675fb5f819abe737e362e))
- *(deps)* Bump actions/upload-artifact from 4 to 5 ([#161](https://github.com/hadronomy/bootleg/pull/161)) - ([95dd3e1](https://github.com/hadronomy/bootleg/commit/95dd3e16f6c6846028dda60616b1852f9a01c93a))
- *(deps)* Bump actions/download-artifact from 5 to 6 ([#160](https://github.com/hadronomy/bootleg/pull/160)) - ([c42ca99](https://github.com/hadronomy/bootleg/commit/c42ca99cdb5f60a7863d4ad5bfca09cb75ac1650))
- *(deps)* Bump clap from 4.5.49 to 4.5.50 ([#159](https://github.com/hadronomy/bootleg/pull/159)) - ([61b15d4](https://github.com/hadronomy/bootleg/commit/61b15d4b74521f54ded49bccfc4426c8fcf78ea2))
- *(deps)* Bump clap from 4.5.48 to 4.5.49 ([#158](https://github.com/hadronomy/bootleg/pull/158)) - ([fd9728d](https://github.com/hadronomy/bootleg/commit/fd9728d7ce0addd45a9be53ef2dd435ea26158be))
- *(deps)* Bump toml from 0.9.7 to 0.9.8 ([#157](https://github.com/hadronomy/bootleg/pull/157)) - ([97f67d2](https://github.com/hadronomy/bootleg/commit/97f67d2b395be9e0aeab424fa9daa8ba126b47d7))
- *(deps)* Bump const_format from 0.2.34 to 0.2.35 ([#156](https://github.com/hadronomy/bootleg/pull/156)) - ([7c2c53a](https://github.com/hadronomy/bootleg/commit/7c2c53a3ef3ccfc0bdfbb2040054fb49c83971cb))
- *(deps)* Bump owo-colors from 4.2.2 to 4.2.3 ([#154](https://github.com/hadronomy/bootleg/pull/154)) - ([7f82562](https://github.com/hadronomy/bootleg/commit/7f825621031b615dd428a13f1b171db7b8316d19))
- *(deps)* Bump shadow-rs from 1.3.0 to 1.4.0 ([#155](https://github.com/hadronomy/bootleg/pull/155)) - ([f328c8d](https://github.com/hadronomy/bootleg/commit/f328c8d36919389153518f6bcf189abc1a44c9c1))
- *(deps)* Bump thiserror from 2.0.16 to 2.0.17 ([#153](https://github.com/hadronomy/bootleg/pull/153)) - ([bdd431e](https://github.com/hadronomy/bootleg/commit/bdd431e994196a1a77d79efc6848318650b08e78))
- *(deps)* Bump serde from 1.0.227 to 1.0.228 ([#152](https://github.com/hadronomy/bootleg/pull/152)) - ([86061db](https://github.com/hadronomy/bootleg/commit/86061db9d7fb7f982c0b1a921394095d118be921))
- *(deps)* Bump serde from 1.0.226 to 1.0.227 ([#151](https://github.com/hadronomy/bootleg/pull/151)) - ([2604f5b](https://github.com/hadronomy/bootleg/commit/2604f5b910900ccacd32a1f98c1ff47fbc17c85a))
- *(deps)* Bump serde from 1.0.225 to 1.0.226 ([#150](https://github.com/hadronomy/bootleg/pull/150)) - ([145569b](https://github.com/hadronomy/bootleg/commit/145569b72f0dce4a8b17aecd4483518d061389d2))
- *(deps)* Bump clap from 4.5.47 to 4.5.48 ([#149](https://github.com/hadronomy/bootleg/pull/149)) - ([4bbefed](https://github.com/hadronomy/bootleg/commit/4bbefedcbd6d42cb499fda4e9381e8c338031c08))
- *(deps)* Bump toml from 0.9.6 to 0.9.7 ([#148](https://github.com/hadronomy/bootleg/pull/148)) - ([c6a9062](https://github.com/hadronomy/bootleg/commit/c6a9062e1dbbe20e12b1d58188af7f8c5086989f))
- *(deps)* Bump serde from 1.0.224 to 1.0.225 ([#147](https://github.com/hadronomy/bootleg/pull/147)) - ([97d8c4c](https://github.com/hadronomy/bootleg/commit/97d8c4c881f41f8621e30f32619da265a88789f5))
- *(deps)* Bump toml from 0.9.5 to 0.9.6 ([#146](https://github.com/hadronomy/bootleg/pull/146)) - ([2db1e98](https://github.com/hadronomy/bootleg/commit/2db1e9829f30e75fcff13e30c51981a74fa48dbf))
- *(deps)* Bump serde from 1.0.219 to 1.0.224 ([#145](https://github.com/hadronomy/bootleg/pull/145)) - ([3f7744c](https://github.com/hadronomy/bootleg/commit/3f7744c38beb878e83188b94069fa2115eb46dbd))
- *(deps)* Bump tracing-subscriber from 0.3.19 to 0.3.20 ([#144](https://github.com/hadronomy/bootleg/pull/144)) - ([8e28b80](https://github.com/hadronomy/bootleg/commit/8e28b802b8570dae05d11cfeba0539a5f0b01dc6))
- *(deps)* Bump clap from 4.5.46 to 4.5.47 ([#143](https://github.com/hadronomy/bootleg/pull/143)) - ([f727b4b](https://github.com/hadronomy/bootleg/commit/f727b4b6656f40b344d31dd53a82e48d4e15702b))
- *(deps)* Bump clap-help from 1.4.0 to 1.5.0 ([#142](https://github.com/hadronomy/bootleg/pull/142)) - ([d9b94ca](https://github.com/hadronomy/bootleg/commit/d9b94ca20298c92fab1b0b152cfb60ecc63d5e69))
- *(deps)* Bump actions/attest-build-provenance from 2 to 3 ([#141](https://github.com/hadronomy/bootleg/pull/141)) - ([1f9ead9](https://github.com/hadronomy/bootleg/commit/1f9ead92e639b428aa8b32d4cef40ff74782e9c9))
- *(deps)* Bump shadow-rs from 1.2.1 to 1.3.0 ([#140](https://github.com/hadronomy/bootleg/pull/140)) - ([75be861](https://github.com/hadronomy/bootleg/commit/75be8610b1e12290a9701084afc031500f36bb08))
- *(deps)* Bump termimad from 0.33.0 to 0.34.0 ([#139](https://github.com/hadronomy/bootleg/pull/139)) - ([dcb2a24](https://github.com/hadronomy/bootleg/commit/dcb2a24470f8e98635a9a6bce29e0f4811571859))
- *(deps)* Bump clap from 4.5.45 to 4.5.46 ([#138](https://github.com/hadronomy/bootleg/pull/138)) - ([533d09c](https://github.com/hadronomy/bootleg/commit/533d09c994f262fd67b04e5f98f7378319900dc7))
- *(deps)* Bump arboard from 3.6.0 to 3.6.1 ([#137](https://github.com/hadronomy/bootleg/pull/137)) - ([d4ec3ad](https://github.com/hadronomy/bootleg/commit/d4ec3adb07bdc97cf1c65f1e09d09bd9b80fca17))
- *(deps)* Bump thiserror from 2.0.15 to 2.0.16 ([#136](https://github.com/hadronomy/bootleg/pull/136)) - ([187e26b](https://github.com/hadronomy/bootleg/commit/187e26b1e810a2a05b14321b9f75763b30a71961))
- *(deps)* Bump thiserror from 2.0.14 to 2.0.15 ([#135](https://github.com/hadronomy/bootleg/pull/135)) - ([0fdacc1](https://github.com/hadronomy/bootleg/commit/0fdacc1f855b8fd73fb8cc061577ff00c239518f))
- *(deps)* Bump actions/create-github-app-token from 2 to 3 ([#134](https://github.com/hadronomy/bootleg/pull/134)) - ([4b7f594](https://github.com/hadronomy/bootleg/commit/4b7f59440e7c577d63122abbd2bb97b37c99ada2))
- *(deps)* Bump thiserror from 2.0.12 to 2.0.14 ([#133](https://github.com/hadronomy/bootleg/pull/133)) - ([c74ddbf](https://github.com/hadronomy/bootleg/commit/c74ddbfeacd59af0a4b949133e35b31b1c149860))
- *(deps)* Bump clap from 4.5.44 to 4.5.45 ([#132](https://github.com/hadronomy/bootleg/pull/132)) - ([bc40f54](https://github.com/hadronomy/bootleg/commit/bc40f546f9a5f9629e9fa585c46b737a77c082f8))
- *(deps)* Bump clap from 4.5.43 to 4.5.44 ([#131](https://github.com/hadronomy/bootleg/pull/131)) - ([451294c](https://github.com/hadronomy/bootleg/commit/451294c26d3f477e91609eb2ea154a8f398fc714))
- *(deps)* Bump actions/checkout from 4 to 5 ([#130](https://github.com/hadronomy/bootleg/pull/130)) - ([49ca830](https://github.com/hadronomy/bootleg/commit/49ca830ec009e0421af8850fd0306865a8f38b77))
- *(deps)* Bump actions/download-artifact from 4 to 5 ([#129](https://github.com/hadronomy/bootleg/pull/129)) - ([3dce105](https://github.com/hadronomy/bootleg/commit/3dce10531ed6e106646170d336a9244a5691595a))
- *(deps)* Bump clap from 4.5.42 to 4.5.43 ([#128](https://github.com/hadronomy/bootleg/pull/128)) - ([85d0c84](https://github.com/hadronomy/bootleg/commit/85d0c848fc3899eee4043020cddb84ca33f13c8d))
- *(deps)* Bump toml from 0.9.4 to 0.9.5 ([#127](https://github.com/hadronomy/bootleg/pull/127)) - ([339c6fe](https://github.com/hadronomy/bootleg/commit/339c6fe5c29aea5b5d664850424764d9c12fbaf2))
- *(deps)* Bump shadow-rs from 1.2.0 to 1.2.1 ([#126](https://github.com/hadronomy/bootleg/pull/126)) - ([0c811fc](https://github.com/hadronomy/bootleg/commit/0c811fcb73d6676d2c4a972d38e6838ae645af1c))
- *(deps)* Bump toml from 0.9.3 to 0.9.4 ([#124](https://github.com/hadronomy/bootleg/pull/124)) - ([37f9f02](https://github.com/hadronomy/bootleg/commit/37f9f027ffc151a62549486407902277798a7d97))
- *(deps)* Bump clap from 4.5.41 to 4.5.42 ([#123](https://github.com/hadronomy/bootleg/pull/123)) - ([f3107da](https://github.com/hadronomy/bootleg/commit/f3107dae5b0e1661404d45f7578da2b065e6c4c4))
- *(deps)* Bump toml from 0.9.2 to 0.9.3 ([#122](https://github.com/hadronomy/bootleg/pull/122)) - ([e32b84f](https://github.com/hadronomy/bootleg/commit/e32b84f4bd0da76bdc8881e40b199103f8cce7dd))
- *(deps)* Bump toml from 0.9.1 to 0.9.2 ([#121](https://github.com/hadronomy/bootleg/pull/121)) - ([1497d94](https://github.com/hadronomy/bootleg/commit/1497d944b882e49e7ba9b449560f7d021c75deb4))
- *(deps)* Bump clap from 4.5.40 to 4.5.41 ([#119](https://github.com/hadronomy/bootleg/pull/119)) - ([dd51c8a](https://github.com/hadronomy/bootleg/commit/dd51c8aa1965a378dacfd016348db760e2d10910))
- *(deps)* Bump toml from 0.9.0 to 0.9.1 ([#118](https://github.com/hadronomy/bootleg/pull/118)) - ([5ba9949](https://github.com/hadronomy/bootleg/commit/5ba9949bf8d1672de370598dc3348f540b4daa03))
- *(deps)* Bump human-panic from 2.0.2 to 2.0.3 ([#117](https://github.com/hadronomy/bootleg/pull/117)) - ([0011cf8](https://github.com/hadronomy/bootleg/commit/0011cf8ec7468242185b757c25ee65c0a2171a27))
- *(deps)* Bump toml from 0.8.23 to 0.9.0 ([#116](https://github.com/hadronomy/bootleg/pull/116)) - ([fa9366e](https://github.com/hadronomy/bootleg/commit/fa9366e63ae64414b8f124f529276faae94cc923))
- *(deps)* Bump arboard from 3.5.0 to 3.6.0 ([#115](https://github.com/hadronomy/bootleg/pull/115)) - ([04097f7](https://github.com/hadronomy/bootleg/commit/04097f7b6de182d0bb780aab68f4630164b99335))
- *(deps)* Bump owo-colors from 4.2.1 to 4.2.2 ([#114](https://github.com/hadronomy/bootleg/pull/114)) - ([3bf8a35](https://github.com/hadronomy/bootleg/commit/3bf8a351767ef2aff9bf745af0e7160477a2bb9d))
- *(deps)* Bump shadow-rs from 1.1.1 to 1.2.0 ([#113](https://github.com/hadronomy/bootleg/pull/113)) - ([1ec43aa](https://github.com/hadronomy/bootleg/commit/1ec43aa0873fbe9d89efe2032b5e9c5629d5e2e6))
- *(deps)* Bump clap from 4.5.39 to 4.5.40 ([#112](https://github.com/hadronomy/bootleg/pull/112)) - ([8bfd276](https://github.com/hadronomy/bootleg/commit/8bfd276a534f16d4e9127854d2be10acaf41aad3))
- *(deps)* Bump toml from 0.8.22 to 0.8.23 ([#111](https://github.com/hadronomy/bootleg/pull/111)) - ([722dfe0](https://github.com/hadronomy/bootleg/commit/722dfe0cc3b7fa071b5ec916c1b0b2a99e7b9c47))
- *(deps)* Bump termimad from 0.32.0 to 0.33.0 ([#110](https://github.com/hadronomy/bootleg/pull/110)) - ([f6000e6](https://github.com/hadronomy/bootleg/commit/f6000e6a3c0d048f98d4bfe47ef95d5de60fa952))
- *(deps)* Bump clap from 4.5.38 to 4.5.39 ([#109](https://github.com/hadronomy/bootleg/pull/109)) - ([ce8bd7e](https://github.com/hadronomy/bootleg/commit/ce8bd7ef0f9104e798d5ac6a62809456f8e5ec54))
- *(deps)* Bump taplo from 0.13.2 to 0.14.0 ([#108](https://github.com/hadronomy/bootleg/pull/108)) - ([e241abc](https://github.com/hadronomy/bootleg/commit/e241abc89f108e5272612157f38af9cd08d1c571))
- *(deps)* Bump owo-colors from 4.2.0 to 4.2.1 ([#107](https://github.com/hadronomy/bootleg/pull/107)) - ([c543ed1](https://github.com/hadronomy/bootleg/commit/c543ed15e4ea327b9c5ef85be4cd0cbc7a6d9a65))
- *(deps)* Bump clap from 4.5.37 to 4.5.38 ([#106](https://github.com/hadronomy/bootleg/pull/106)) - ([85f2848](https://github.com/hadronomy/bootleg/commit/85f2848bac2bc4b0bccae7c4cb79a437c05302f9))
- *(deps)* Bump termimad from 0.31.3 to 0.32.0 ([#105](https://github.com/hadronomy/bootleg/pull/105)) - ([f9815bf](https://github.com/hadronomy/bootleg/commit/f9815bf0d7ae0eff840c3f48fb72c28fb990707d))
- *(deps)* Bump clap-help from 1.3.2 to 1.4.0 ([#104](https://github.com/hadronomy/bootleg/pull/104)) - ([55edc7c](https://github.com/hadronomy/bootleg/commit/55edc7cf814482c095a0ca699290795771305c2e))
- *(deps)* Bump toml from 0.8.21 to 0.8.22 ([#103](https://github.com/hadronomy/bootleg/pull/103)) - ([9ee6693](https://github.com/hadronomy/bootleg/commit/9ee66939bd30baf136ee1ca803adb096cae7f981))
- *(deps)* Bump miette from 7.5.0 to 7.6.0 ([#101](https://github.com/hadronomy/bootleg/pull/101)) - ([073995a](https://github.com/hadronomy/bootleg/commit/073995a583f99031da1e3ac2dc105102d33f4aaf))
- *(deps)* Bump toml from 0.8.20 to 0.8.21 ([#100](https://github.com/hadronomy/bootleg/pull/100)) - ([44cfe85](https://github.com/hadronomy/bootleg/commit/44cfe85ae96cf7accc0144998dc7770998d7cc04))
- *(deps)* Bump clap from 4.5.36 to 4.5.37 ([#99](https://github.com/hadronomy/bootleg/pull/99)) - ([393831f](https://github.com/hadronomy/bootleg/commit/393831f7fc9112ca3fc15c9033fdd9ff05220802))
- *(deps)* Bump assert_cmd from 2.0.16 to 2.0.17 ([#97](https://github.com/hadronomy/bootleg/pull/97)) - ([0628c91](https://github.com/hadronomy/bootleg/commit/0628c910f4d8b85de9ca74cf007a63f129bf7ad2))
- *(deps)* Bump termimad from 0.31.2 to 0.31.3 ([#96](https://github.com/hadronomy/bootleg/pull/96)) - ([8bedcec](https://github.com/hadronomy/bootleg/commit/8bedceca1a882aaadd0956780da793b2dc6483a8))
- *(deps)* Bump clap from 4.5.35 to 4.5.36 ([#95](https://github.com/hadronomy/bootleg/pull/95)) - ([27b311d](https://github.com/hadronomy/bootleg/commit/27b311ddc681b1a703d5dde105fddd0ac8b6a25e))
- *(deps)* Bump crossterm from 0.28.1 to 0.29.0 ([#94](https://github.com/hadronomy/bootleg/pull/94)) - ([687df02](https://github.com/hadronomy/bootleg/commit/687df02ad257a8cc392817dadc20087ca29e4ff0))
- *(deps)* Bump arboard from 3.4.1 to 3.5.0 ([#93](https://github.com/hadronomy/bootleg/pull/93)) - ([6b46f8b](https://github.com/hadronomy/bootleg/commit/6b46f8b225b0a79ea921bd93239b1486feadd2aa))
- *(deps)* Bump actions/create-github-app-token from 1 to 2 ([#92](https://github.com/hadronomy/bootleg/pull/92)) - ([678a544](https://github.com/hadronomy/bootleg/commit/678a54488fcca964493ea8cb3bff87d5fe198abc))
- *(deps)* Bump clap from 4.5.34 to 4.5.35 ([#91](https://github.com/hadronomy/bootleg/pull/91)) - ([eb52365](https://github.com/hadronomy/bootleg/commit/eb52365646407cae9bbccbfe34ef98a4a7d0ec0e))
- *(deps)* Bump clap from 4.5.33 to 4.5.34 ([#90](https://github.com/hadronomy/bootleg/pull/90)) - ([e5347e1](https://github.com/hadronomy/bootleg/commit/e5347e12f4668dc60a81cf2955e30c042e0e57e7))
- *(deps)* Bump clap from 4.5.32 to 4.5.33 ([#89](https://github.com/hadronomy/bootleg/pull/89)) - ([dabb1ce](https://github.com/hadronomy/bootleg/commit/dabb1ce5f56f5ddb6cba67f74dbec41f8cf556bb))
- *(deps)* Bump shadow-rs from 1.1.0 to 1.1.1 ([#88](https://github.com/hadronomy/bootleg/pull/88)) - ([59da39c](https://github.com/hadronomy/bootleg/commit/59da39c117dc5b7ab9a9d1e1c6909cc7cae6049a))
- *(deps)* Bump shadow-rs from 1.0.1 to 1.1.0 ([#87](https://github.com/hadronomy/bootleg/pull/87)) - ([7257b90](https://github.com/hadronomy/bootleg/commit/7257b90a21d186e919be2a7f40bcb53861980cc1))
- *(deps)* Bump clap from 4.5.31 to 4.5.32 ([#86](https://github.com/hadronomy/bootleg/pull/86)) - ([54b4d33](https://github.com/hadronomy/bootleg/commit/54b4d337fc211e2ad7ed621c69e5683b4b2f7842))
- *(deps)* Bump serde from 1.0.218 to 1.0.219 ([#85](https://github.com/hadronomy/bootleg/pull/85)) - ([9603a1a](https://github.com/hadronomy/bootleg/commit/9603a1a3f9897d81bcdd3a903200b043f443e680))
- *(deps)* Bump actions/attest-build-provenance from 1 to 2 ([#83](https://github.com/hadronomy/bootleg/pull/83)) - ([d3bad34](https://github.com/hadronomy/bootleg/commit/d3bad349812fd3c57ead42a6ed1bb3c3a3537436))
- Pin cargo-dist to the release version in mise - ([10690b1](https://github.com/hadronomy/bootleg/commit/10690b1a622e9fec46c183890f6d75b5885e5ac3))
- Update mbx to 1.31.0 - ([c5ba95b](https://github.com/hadronomy/bootleg/commit/c5ba95b7ae38a7b816dcd0ea2914c6813c76185b))
- Hold back crate versions younger than three days - ([075a6d8](https://github.com/hadronomy/bootleg/commit/075a6d8f03f61d70035d98abfa5de539bb28f0c0))
- Remove unused dependencies - ([35bd5a2](https://github.com/hadronomy/bootleg/commit/35bd5a2492a964acfa71ac618cd6a3ac160e130a))
- Keep shadow-rs build features out of the runtime graph - ([4f8e314](https://github.com/hadronomy/bootleg/commit/4f8e3140f4a4b6830b3deb21f9dede9b0f22152f))
- Pin the Rust 1.100.1 toolchain - ([53ca3b5](https://github.com/hadronomy/bootleg/commit/53ca3b526c99b203514c5a7bde0e731cce57a718))
- Add a build and test workflow cached with mbx ([#243](https://github.com/hadronomy/bootleg/pull/243)) - ([047f6e6](https://github.com/hadronomy/bootleg/commit/047f6e6deba2b0e9a53cb87616fc13e11ad67371))

### 🎨 Styling

- Format the build script - ([6ed8567](https://github.com/hadronomy/bootleg/commit/6ed8567aeadc9050ce3350eb3fae3bf51195514a))


## [0.2.0](https://github.com/hadronomy/bootleg/compare/v0.1.14...v0.2.0)

### 👷 CI/CD

- *(deps)* Bump actions/attest-build-provenance from 1 to 2 ([#82](https://github.com/hadronomy/bootleg/pull/82)) - ([27f314f](https://github.com/hadronomy/bootleg/commit/27f314f3740cfb582d8c7b5df5ca677663f9d8ca))
- *(deps)* Bump thiserror from 2.0.11 to 2.0.12 ([#81](https://github.com/hadronomy/bootleg/pull/81)) - ([860f149](https://github.com/hadronomy/bootleg/commit/860f149dd20a4d631b9d5fc68aff227abd234238))
- *(deps)* Bump shadow-rs from 1.0.0 to 1.0.1 ([#80](https://github.com/hadronomy/bootleg/pull/80)) - ([ebdae74](https://github.com/hadronomy/bootleg/commit/ebdae7403966628ffa631d51e94087cc7ed6939c))
- *(deps)* Bump clap-help from 1.3.1 to 1.3.2 ([#77](https://github.com/hadronomy/bootleg/pull/77)) - ([18b2e83](https://github.com/hadronomy/bootleg/commit/18b2e8349455fd3b935b95d3387574b03a867abb))
- *(deps)* Bump owo-colors from 4.1.0 to 4.2.0 ([#76](https://github.com/hadronomy/bootleg/pull/76)) - ([2ce215c](https://github.com/hadronomy/bootleg/commit/2ce215cb52c20a878ee0b0d2a580989cfe61bff0))
- *(deps)* Bump shadow-rs from 0.38.1 to 1.0.0 ([#75](https://github.com/hadronomy/bootleg/pull/75)) - ([bd46ee3](https://github.com/hadronomy/bootleg/commit/bd46ee382f4f0c0921a77f9fd2d3eb88fd26f2b1))
- *(deps)* Bump clap from 4.5.30 to 4.5.31 ([#74](https://github.com/hadronomy/bootleg/pull/74)) - ([1c7a106](https://github.com/hadronomy/bootleg/commit/1c7a106a3eeb8da1ab7997bf7de9a78b10f6b055))
- *(deps)* Bump serde from 1.0.217 to 1.0.218 ([#73](https://github.com/hadronomy/bootleg/pull/73)) - ([ba33cd0](https://github.com/hadronomy/bootleg/commit/ba33cd03730153dd2571b9971f799b1729330478))
- *(deps)* Bump clap from 4.5.29 to 4.5.30 ([#72](https://github.com/hadronomy/bootleg/pull/72)) - ([a02c11b](https://github.com/hadronomy/bootleg/commit/a02c11bff50964da5ce20d0baeaa6ad06498dd3a))
- *(deps)* Bump clap from 4.5.28 to 4.5.29 ([#71](https://github.com/hadronomy/bootleg/pull/71)) - ([5f57006](https://github.com/hadronomy/bootleg/commit/5f57006d116b0fb8166a69c90ffc900ee2947ab3))
- *(deps)* Bump shadow-rs from 0.38.0 to 0.38.1 ([#70](https://github.com/hadronomy/bootleg/pull/70)) - ([cc81e79](https://github.com/hadronomy/bootleg/commit/cc81e791d43fb756ec7c222350c78a401e4bf690))
- *(deps)* Bump toml from 0.8.19 to 0.8.20 ([#69](https://github.com/hadronomy/bootleg/pull/69)) - ([04276d9](https://github.com/hadronomy/bootleg/commit/04276d917d1639702c18932a9be85a971daf238f))
- *(deps)* Bump clap from 4.5.27 to 4.5.28 ([#68](https://github.com/hadronomy/bootleg/pull/68)) - ([b9304c2](https://github.com/hadronomy/bootleg/commit/b9304c244dfe37d5110994251edfed6b0213140d))
- *(deps)* Bump miette from 7.4.0 to 7.5.0 ([#67](https://github.com/hadronomy/bootleg/pull/67)) - ([9d04251](https://github.com/hadronomy/bootleg/commit/9d0425156e6eae0233a4c74eba580dcca4ac3d59))
- *(deps)* Bump termimad from 0.31.1 to 0.31.2 ([#66](https://github.com/hadronomy/bootleg/pull/66)) - ([949ce63](https://github.com/hadronomy/bootleg/commit/949ce63aedbc5d20c5207c409e5373ae3f27c4d9))
- *(deps)* Bump shadow-rs from 0.37.0 to 0.38.0 ([#65](https://github.com/hadronomy/bootleg/pull/65)) - ([75c2419](https://github.com/hadronomy/bootleg/commit/75c24192189dd31d9c175a7476070111d7002736))
- *(deps)* Bump clap from 4.5.26 to 4.5.27 ([#64](https://github.com/hadronomy/bootleg/pull/64)) - ([5aea2c9](https://github.com/hadronomy/bootleg/commit/5aea2c9949c4392aa67a8ba94cf9f71350c045c9))
- *(deps)* Bump actions/attest-build-provenance from 1 to 2 ([#62](https://github.com/hadronomy/bootleg/pull/62)) - ([43f3e47](https://github.com/hadronomy/bootleg/commit/43f3e47be1388e756e3ac7085bafecc13984c18f))
- Run `dist init` - ([aece2a4](https://github.com/hadronomy/bootleg/commit/aece2a42cf9fa8a91f817ca7d45b65e3cd1b35a0))

### ⚙️ Miscellaneous Tasks

- Update `cargo-dist` to `v0.28.0` - ([06adf1d](https://github.com/hadronomy/bootleg/commit/06adf1dd2616256a87a3c38d47a3bfd4dead32e4))

## [0.1.14](https://github.com/hadronomy/bootleg/compare/v0.1.13...v0.1.14)

### 🚀 Features

- Display version information in `TOML` format - ([978acf6](https://github.com/hadronomy/bootleg/commit/978acf617576915f5262cb21c7352e0ced04d15f))

### 👷 CI/CD

- *(deps)* Bump thiserror from 2.0.10 to 2.0.11 (#61) - ([4805ae9](https://github.com/hadronomy/bootleg/commit/4805ae96691490a83e5a6404e6fbf740acd7d522))
- *(deps)* Bump clap from 4.5.24 to 4.5.26 (#59) - ([9a2f763](https://github.com/hadronomy/bootleg/commit/9a2f763a5479264152e86d9eaf273252b35e8295))
- *(deps)* Bump thiserror from 2.0.9 to 2.0.10 (#58) - ([ada4294](https://github.com/hadronomy/bootleg/commit/ada4294c0afb91224ef99f973648f5a8b206915c))
- *(deps)* Bump clap from 4.5.23 to 4.5.24 (#57) - ([ebb32c3](https://github.com/hadronomy/bootleg/commit/ebb32c37de704feae64ee8d118cbd3690b16c491))
- *(deps)* Bump actions/attest-build-provenance from 1 to 2 (#55) - ([74b195d](https://github.com/hadronomy/bootleg/commit/74b195d3255fedfe04906923ff6bbc2391c269ac))
- Fix out of date contents for `release.yml` - ([4b098e0](https://github.com/hadronomy/bootleg/commit/4b098e0741e620f918b908f282194ba472dce415))

## [0.1.13](https://github.com/hadronomy/bootleg/compare/v0.1.12...v0.1.13)

### 🚀 Features

- Add indicator to version commit if it was built with a dirty repo - ([422bc8d](https://github.com/hadronomy/bootleg/commit/422bc8d9db9f9bc547f42def2df905818a259d0d))
- Add panic messages for humans - ([d38bbb2](https://github.com/hadronomy/bootleg/commit/d38bbb22ac6c9834e00ddf89f9995e5b763c0489))
- Add wayy more information to `--version` flag - ([77a0cf6](https://github.com/hadronomy/bootleg/commit/77a0cf6218bccb165bc4d77abb8dd6342812058f))

### 🐛 Bug Fixes

- Deprecated `shadow_rs::new` - ([b13b044](https://github.com/hadronomy/bootleg/commit/b13b04470fbbd87474633d860c2bd042ee36988a))
- Fixup! chore: add `mutants.out` to `.gitignore` - ([14af37f](https://github.com/hadronomy/bootleg/commit/14af37fbb1a0fb9d04bebb6f621ab6572564fa36))

### 📦 Bumps

- Update toolchain from `1.81` to `1.83` - ([0133fae](https://github.com/hadronomy/bootleg/commit/0133fae5317e6f605ab7357af7ce0992e297b0e7))

### 🚜 Refactor

- Move print version logic to its own function - ([532f6f7](https://github.com/hadronomy/bootleg/commit/532f6f7e3c7e9cacf8d6c80b06a81d20ad0ff2d5))
- Move `main.rs` to `src/bin/bootleg.rs` - ([1f5fe3a](https://github.com/hadronomy/bootleg/commit/1f5fe3a0006daf4856836c6b63f95ee56ab51430))
- Split `main` function into multiple - ([0888f44](https://github.com/hadronomy/bootleg/commit/0888f44fc549f1a690617765842e7d8f606e1c91))

### 👷 CI/CD

- *(deps)* Bump thiserror from 2.0.8 to 2.0.9 (#53) - ([7d43a10](https://github.com/hadronomy/bootleg/commit/7d43a1024eb8e0b8921692f9a1a1dc9f5d92c3cd))
- *(deps)* Bump predicates from 3.1.2 to 3.1.3 (#52) - ([811566b](https://github.com/hadronomy/bootleg/commit/811566bae2773b0c007ffd43da013c920280645e))
- *(deps)* Bump thiserror from 2.0.7 to 2.0.8 (#51) - ([60aedde](https://github.com/hadronomy/bootleg/commit/60aedde40ff96a4d7e58ddf1e329caf532d68d68))
- *(deps)* Bump shadow-rs from 0.36.1 to 0.37.0 (#49) - ([849fb1e](https://github.com/hadronomy/bootleg/commit/849fb1e3cf804a0b0cafd4e455bc32ee0337aa67))
- *(deps)* Bump thiserror from 2.0.6 to 2.0.7 (#48) - ([0faf8d7](https://github.com/hadronomy/bootleg/commit/0faf8d73a0e8e9e469a6d14abd48ddd0f4747eff))
- *(deps)* Bump shadow-rs from 0.36.0 to 0.36.1 (#47) - ([7b22fd0](https://github.com/hadronomy/bootleg/commit/7b22fd0e92cd6fd4a205c7a9bb6b82cc820fa198))
- *(deps)* Bump thiserror from 2.0.4 to 2.0.6 (#45) - ([d72cecc](https://github.com/hadronomy/bootleg/commit/d72cecc627af6bb3c4a31b78667ff0d7aaec203b))
- *(deps)* Bump const_format from 0.2.33 to 0.2.34 (#44) - ([6bedfab](https://github.com/hadronomy/bootleg/commit/6bedfab0a565ed93f07c9028415e5d435c5408fd))
- *(deps)* Bump clap from 4.5.22 to 4.5.23 (#43) - ([039371d](https://github.com/hadronomy/bootleg/commit/039371db6b0a48e00e02abe58911159ad1e768c8))
- *(deps)* Bump clap from 4.5.21 to 4.5.22 (#42) - ([6d60936](https://github.com/hadronomy/bootleg/commit/6d60936615fc1f4a56f0bc8cb847370e8cc76298))
- *(deps)* Bump thiserror from 2.0.3 to 2.0.4 (#41) - ([a62cc79](https://github.com/hadronomy/bootleg/commit/a62cc790d624b1351977266d2256075db4f2c122))
- *(deps)* Bump tracing-subscriber from 0.3.18 to 0.3.19 (#40) - ([36f94f6](https://github.com/hadronomy/bootleg/commit/36f94f6e35331932f9422b08fb0923a37278a1fc))
- *(deps)* Bump miette from 7.3.0 to 7.4.0 (#38) - ([e9fe3d0](https://github.com/hadronomy/bootleg/commit/e9fe3d0d243d5055a7f5ca46cf62f824abc95a3b))
- *(deps)* Bump tracing from 0.1.40 to 0.1.41 (#37) - ([8f648d3](https://github.com/hadronomy/bootleg/commit/8f648d393cddbaa3aead7b90fc9b43fc6910e7ad))
- *(deps)* Bump miette from 7.2.0 to 7.3.0 (#36) - ([f07f1cf](https://github.com/hadronomy/bootleg/commit/f07f1cfc1c51759688fe0f6f2d02763ac5c946a2))
- *(deps)* Bump termimad from 0.31.0 to 0.31.1 (#35) - ([739d3cb](https://github.com/hadronomy/bootleg/commit/739d3cb517be7cde73f85306330848a081035e25))
- *(deps)* Bump shadow-rs from 0.35.2 to 0.36.0 (#34) - ([31da449](https://github.com/hadronomy/bootleg/commit/31da449c03f3f466681029beeb819f9e11ba069f))
- *(deps)* Bump clap from 4.5.20 to 4.5.21 (#33) - ([3f51d48](https://github.com/hadronomy/bootleg/commit/3f51d48dcf15a861a8ad552300abe645eb726bfc))
- *(deps)* Bump thiserror from 2.0.1 to 2.0.3 (#32) - ([c638b0c](https://github.com/hadronomy/bootleg/commit/c638b0cc90dcf46ef72ef680a2fb3187959a1e73))
- *(deps)* Bump thiserror from 2.0.0 to 2.0.1 (#31) - ([2c50e8a](https://github.com/hadronomy/bootleg/commit/2c50e8a7a70e7b382eb4b3268263717447587b41))
- *(deps)* Bump thiserror from 1.0.68 to 2.0.0 (#30) - ([331d894](https://github.com/hadronomy/bootleg/commit/331d8948aed20415555ef4745fa144bbe2de1ccb))
- *(deps)* Bump thiserror from 1.0.66 to 1.0.68 (#28) - ([fe83526](https://github.com/hadronomy/bootleg/commit/fe83526df632c0a9560efb8d39a01668c0cf29ff))
- Enable github attestations for releases - ([20b3ae8](https://github.com/hadronomy/bootleg/commit/20b3ae82c905b2bb3019f459ba106fea55f6d5e0))
- Revert to `tar.gz` artifacts - ([e513a2a](https://github.com/hadronomy/bootleg/commit/e513a2a99685cb083c5dae3b7cefcc2fa2cc84fb))
- Add wayyy more commit parsers to changelog config - ([790511b](https://github.com/hadronomy/bootleg/commit/790511b389664192da87519e0fd3c90db20c194c))

### 📚 Documentation

- Fix bad link in `README` - ([194fa41](https://github.com/hadronomy/bootleg/commit/194fa410e3d1edaa86f6908087492b19a3fe89de))
- Add alternative installation methods to `README` - ([2de5891](https://github.com/hadronomy/bootleg/commit/2de5891da2aa66a4ef5d366888f559b68edfe048))

### 🎨 Styling

- Sort imports - ([ac985ad](https://github.com/hadronomy/bootleg/commit/ac985adef260703da0754c5676285e648f22ac22))
- Elide lifetimes - ([0b5a15b](https://github.com/hadronomy/bootleg/commit/0b5a15b7992f5db96f62f1635b60652f7f672aff))
- Fix formatting issues - ([c61dacc](https://github.com/hadronomy/bootleg/commit/c61dacce79e2b2da053ff92fab91272e143a2d2f))

### 🧪 Testing

- Add `print_help` test - ([f96a0fd](https://github.com/hadronomy/bootleg/commit/f96a0fd838ce405db343e62d41f73a8aed404bb3))

### ⚙️ Miscellaneous Tasks

- Set `clippy-all` as default bacon job - ([5248d6a](https://github.com/hadronomy/bootleg/commit/5248d6ab49c48de79ddfa36ea4185289ac6deb2e))
- Rename `.mise.toml` to `mise.toml` - ([e9f0518](https://github.com/hadronomy/bootleg/commit/e9f051866e09f51e57f52a2196650454b783ced6))
- Add `cargo-machete` to tools - ([e714034](https://github.com/hadronomy/bootleg/commit/e71403458c0b6281b2b682dcaed054fd188fb62a))
- Add `bacon` as default mise task - ([ec033d4](https://github.com/hadronomy/bootleg/commit/ec033d4a79644cbe0ab330a1a1adcc1d43366ebe))
- Add `.mise.toml` to manage tools and tasks - ([c7b81e3](https://github.com/hadronomy/bootleg/commit/c7b81e302b1ebfb4cbed58b01dcc5d4d4befc4a8))
- Fix `bacon` configuration - ([7a80ac3](https://github.com/hadronomy/bootleg/commit/7a80ac307c1fa1d04a7d5afafa5f33140cf2e2fa))
- Add `.vscode` to `.gitignore` - ([8a53212](https://github.com/hadronomy/bootleg/commit/8a5321273883fd7781db6313dcae5ef3ac46f2e4))
- Add `mutants.out` to `.gitignore` - ([19ef2e7](https://github.com/hadronomy/bootleg/commit/19ef2e79ee2f8150b6d9334582555d2d5db9ebf0))

## [0.1.12](https://github.com/hadronomy/bootleg/compare/v0.1.11...v0.1.12)

### 📚 Documentation

- Add execution example to `README` - ([b26b7fc](https://github.com/hadronomy/bootleg/commit/b26b7fc56dfc8f2956ced91adc26cd2242d556fc))

## [0.1.11](https://github.com/hadronomy/bootleg/compare/v0.1.10...v0.1.11)

### ⚙️ Miscellaneous Tasks

- Update `cargo-dist` version and builder images - ([654c292](https://github.com/hadronomy/bootleg/commit/654c2927200ba858f2c4c178cb39b1612eb253bd))

## [0.1.10](https://github.com/hadronomy/bootleg/compare/v0.1.9...v0.1.10)

### ⚙️ Miscellaneous Tasks

- Update mergify to ignore `hadronomy-bot` - ([48b299d](https://github.com/hadronomy/bootleg/commit/48b299d9096e79705eacfd22e8437909d98a92f7))
- Add mergify config - ([30ec826](https://github.com/hadronomy/bootleg/commit/30ec826cb866d79de5fe13cdd72d88875750ee26))
- Add dependabot config - ([81b2fc4](https://github.com/hadronomy/bootleg/commit/81b2fc4181a373b2c65f739860b0a91800befe92))
- Fix link in `README` - ([7dad7d4](https://github.com/hadronomy/bootleg/commit/7dad7d41dc9eb7e29d3e0dde5114e12f95780341))
- Add header to `README` - ([154c700](https://github.com/hadronomy/bootleg/commit/154c70055f2985978f17684ebfdc5a52a141580e))

## [0.1.9](https://github.com/hadronomy/bootleg/compare/v0.1.8...v0.1.9)

### ⚙️ Miscellaneous Tasks

- Update `shadow-rs` to `0.35.0` - ([84366a1](https://github.com/hadronomy/bootleg/commit/84366a127eed84106db8f095346e0637355d623c))
- Update dependencies - ([a889ea0](https://github.com/hadronomy/bootleg/commit/a889ea0f6c33fe5de5d2e5cfd16bd54f14da8f7b))

## [0.1.8](https://github.com/hadronomy/bootleg/compare/v0.1.7...v0.1.8)

### ⚙️ Miscellaneous Tasks

- Fix changelog header - ([d8f7484](https://github.com/hadronomy/bootleg/commit/d8f74840f41f34e01112fedb8e97da2d0788b27a))
- Improve changelog format - ([b8adcd8](https://github.com/hadronomy/bootleg/commit/b8adcd8dadd0832d743559d6b974d48b22a47cb0))

## [0.1.7](https://github.com/hadronomy/bootleg/compare/v0.1.6...v0.1.7) - 2024-09-04

### Fixed
- program not exiting when help message shown

### Other
- add `rust-analyzer` to toolchain

## [0.1.6](https://github.com/hadronomy/bootleg/compare/v0.1.5...v0.1.6) - 2024-09-03

### Added

- print the text on the clipboard when running without arguments

### Other

- remove `x86_64-apple-darwin` target
- fix formatting
- replace `bootleg` str literals with `build::PROJECT_NAME`

## [0.1.4](https://github.com/Hadronomy/bootleg/compare/v0.1.3...v0.1.4) - 2024-04-24

### Other

- disable github releases for `release-plz`

## [0.1.3](https://github.com/Hadronomy/bootleg/compare/v0.1.2...v0.1.3) - 2024-04-24

### Other

- disable releases for `release_plz`

## [0.1.2](https://github.com/Hadronomy/bootleg/compare/v0.1.1...v0.1.2) - 2024-04-24

### Fixed

- update examples binary name to be `bootleg`

### Other

- remove `ci` workflow
- add `cargo-dist` workflow
- update help image to match
- fix placeholders not updated

## [0.1.1](https://github.com/Hadronomy/bootleg/compare/v0.1.0...v0.1.1) - 2024-04-24

### Other

- disable incremental compilation for release
- add workflow to publish binaries
- add incremental compilation
- add missing `README.md`

## [0.1.0](https://github.com/Hadronomy/bootleg/releases/tag/v0.1.0) - 2024-04-24

### Fixed

- adjust error span len to match new name

### Other

- add step to generate github token
- run `release-plz init`
- fix `Args::init_cli`
- fix `Cargo.toml` to not use workspace versions
- add `.gitignore`
- add `LICENSE` and `rust-toolchain.toml`
- rename `clip` to `bootleg`
