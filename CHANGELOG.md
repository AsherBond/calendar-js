## [9.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.8...v9.0.0) (2026-12-21)

### ⚠ BREAKING CHANGES

* the CommonJS build was dropped, the package is now ESM-only.

### Features

* type script definitions ([b2e7779](https://github.com/nextcloud-libraries/calendar-js/commit/b2e777931fd56f56835404238fe703c98080f3bd))

### Bug Fixes

* adapt jest setup to ESM-only @nextcloud/timezones v2 ([fca048e](https://github.com/nextcloud-libraries/calendar-js/commit/fca048ef43b3cec4b40bd285bb4f974becdd4770))
* **deps:** bump @nextcloud/timezones from 1.1.0 to v2 ([adba341](https://github.com/nextcloud-libraries/calendar-js/commit/adba341dbf85f76e0cea3fe866e4adfd9132a1b5))
* **recurrence:** handle recurring VTODO without DUE ([801eb1a](https://github.com/nextcloud-libraries/calendar-js/commit/801eb1a56bb8da712230426a662198acb0b386b0))

### Reverts

* Revert "build: update to vite 8 and @nextcloud/vite-config 3 (drop CJS)" ([44b60ad](https://github.com/nextcloud-libraries/calendar-js/commit/44b60ad001477fdfd532159f1b2065671087104f))

### Dependencies

* **deps-dev:** bump cross-spawn from 7.0.6 to 7.1.2 ([3dc167b](https://github.com/nextcloud-libraries/calendar-js/commit/3dc167b5cb83e8e57bf28576d008bb99830faf62))
* **deps:** bump @babel/core from 7.29.13 to v8 ([e24e1ae](https://github.com/nextcloud-libraries/calendar-js/commit/e24e1ae08ee6d2ad6f50082bf32dc01e892752b7))
* **deps:** bump @babel/core from 7.29.7 to ^7.29.13 ([53bda84](https://github.com/nextcloud-libraries/calendar-js/commit/53bda84d5b037f0dc7fc91c7c3ec4c7a1e77f368))
* **deps:** bump @babel/core from 8.1.2 to ^8.1.3 ([#962](https://github.com/nextcloud-libraries/calendar-js/issues/962)) ([ef78424](https://github.com/nextcloud-libraries/calendar-js/commit/ef78424c84aa9c6e1b69ce7f674940bec81062bf))
* **deps:** bump @nextcloud/babel-config to v2 and add @babel/preset-env v8 ([0e56592](https://github.com/nextcloud-libraries/calendar-js/commit/0e565928244c31395d5a6c7e9a218ea2602c45f2))
* **deps:** bump @nextcloud/eslint-config from 9.0.1 to ^9.1.0 ([#970](https://github.com/nextcloud-libraries/calendar-js/issues/970)) ([3460890](https://github.com/nextcloud-libraries/calendar-js/commit/346089086a0aae5017b5bd4d0817495fd5854399))
* **deps:** bump @nextcloud/timezones from 1.0.2 to ^1.1.0 ([#955](https://github.com/nextcloud-libraries/calendar-js/issues/955)) ([8bc2976](https://github.com/nextcloud-libraries/calendar-js/commit/8bc297657cf756dbf7f1110f7d76adbd392d146c))
* **deps:** bump actions/setup-node action from v7.1.0 to v7.2.0 ([#971](https://github.com/nextcloud-libraries/calendar-js/issues/971)) ([42d0bf4](https://github.com/nextcloud-libraries/calendar-js/commit/42d0bf456230af9c466d28e6cfa4ee643c69f01c))
* **deps:** bump babel monorepo ([#968](https://github.com/nextcloud-libraries/calendar-js/issues/968)) ([04cc709](https://github.com/nextcloud-libraries/calendar-js/commit/04cc70994ba275987d03199cd643779a3bda3964))
* **deps:** bump eslint from 10.14.0 to ^10.15.0 ([2d37dd0](https://github.com/nextcloud-libraries/calendar-js/commit/2d37dd06e89fc4701d74e57f318f2610980362e3))
* **deps:** bump eslint from 10.15.0 to ^10.16.0 ([#964](https://github.com/nextcloud-libraries/calendar-js/issues/964)) ([0610334](https://github.com/nextcloud-libraries/calendar-js/commit/0610334bb92b449eec780fc4abaaaead72db2bb3))
* **deps:** bump eslint from 10.16.0 to ^10.17.0 ([#972](https://github.com/nextcloud-libraries/calendar-js/issues/972)) ([13f8134](https://github.com/nextcloud-libraries/calendar-js/commit/13f8134e89beff21210cccc8aa8e7c16e6e98d0a))
* **deps:** bump nextcloud-libraries/npm-audit-action action from v0.2.0 to v0.3.0 ([#965](https://github.com/nextcloud-libraries/calendar-js/issues/965)) ([5204e4e](https://github.com/nextcloud-libraries/calendar-js/commit/5204e4ea2b18e3fdb3ac9a745223cc60e751df72))
* **deps:** bump peter-evans/create-pull-request action from v8.1.1 to v8.1.3 ([df5cc6b](https://github.com/nextcloud-libraries/calendar-js/commit/df5cc6b08d2d2bbf5e82a962790e104369c95947))
* **deps:** bump peter-evans/create-pull-request action from v8.1.3 to v8.1.4 ([#969](https://github.com/nextcloud-libraries/calendar-js/issues/969)) ([e217638](https://github.com/nextcloud-libraries/calendar-js/commit/e217638d3b13a5e668b476cceb00510ecbf2afed))
* **deps:** bump vite from 7.3.7 to ^7.3.8 ([896d7ad](https://github.com/nextcloud-libraries/calendar-js/commit/896d7ad0e4b3c01d7c220cb363c9c3cced025d33))

### Miscellaneous Chores

* add change log generation command ([be566cd](https://github.com/nextcloud-libraries/calendar-js/commit/be566cdff0478412a47c926118b5c36fdb830a4a))
* **changelog:** list chore commits and detect breaking changes ([4dff10d](https://github.com/nextcloud-libraries/calendar-js/commit/4dff10d7f81d4433cff9d8218246edbe5ce415c6))
* **config:** migrate config renovate.json ([55718bf](https://github.com/nextcloud-libraries/calendar-js/commit/55718bfe15a5e6674f7d8eaa1bcd08d1135bb290))
* implement reuse workflow ([a0f0241](https://github.com/nextcloud-libraries/calendar-js/commit/a0f0241d94915388e9de28f56817086c8720b408))

### Build System

* update to vite 8 and @nextcloud/vite-config 3 (drop CJS) ([9eed7e1](https://github.com/nextcloud-libraries/calendar-js/commit/9eed7e1ad567ba14613a1d91c0ae6300f8274a33))

## [8.1.8](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.7...v8.1.8) (2026-11-05)

### Bug Fixes

* **deps:** Fix npm audit ([653b6a5](https://github.com/nextcloud-libraries/calendar-js/commit/653b6a50147f269de217c70a370c02eb028351f8))
* **deps:** Fix npm audit ([67e1e02](https://github.com/nextcloud-libraries/calendar-js/commit/67e1e02365c7caba17d8a0d63b1927160fc06233))
* **deps:** Fix npm audit ([99fdf95](https://github.com/nextcloud-libraries/calendar-js/commit/99fdf958860d4db7e7891baa947a67c28a787731))

### Dependencies

* **deps-dev:** bump brace-expansion from 2.1.4 to 2.1.7 ([24fe487](https://github.com/nextcloud-libraries/calendar-js/commit/24fe487fdff568c01786a92df487b703b81ecff0))
* **deps-dev:** bump fast-uri from 3.1.8 to 3.1.9 ([5964f86](https://github.com/nextcloud-libraries/calendar-js/commit/5964f86cf6273c63ef5f92eb4e43e41e125b0fed))
* **deps-dev:** bump moment from 2.30.1 to 2.31.0 ([9f9aa7a](https://github.com/nextcloud-libraries/calendar-js/commit/9f9aa7a6b9786c8bc7fee88138a176a0d87fa933))
* **deps-dev:** bump postcss-selector-parser from 7.1.5 to 7.1.6 ([2860c57](https://github.com/nextcloud-libraries/calendar-js/commit/2860c5777c795c68ab8fc401956d43a7ad7c4e11))
* **deps-dev:** bump qs from 6.16.0 to 6.17.1 ([e2eef0d](https://github.com/nextcloud-libraries/calendar-js/commit/e2eef0d6547ff43eea48c0bba02bec1113a5c9c6))
* **deps:** bump @vue/server-renderer and vue ([b24df1c](https://github.com/nextcloud-libraries/calendar-js/commit/b24df1c48a29dee124ac1799b524711acfc61151))
* **deps:** bump actions/setup-node action from v7.0.0 to v7.1.0 ([#936](https://github.com/nextcloud-libraries/calendar-js/issues/936)) ([dc2f565](https://github.com/nextcloud-libraries/calendar-js/commit/dc2f56535b15faea1dea911a97bf2e8a4d2b1942))
* **deps:** bump codecov/codecov-action action from v7.0.0 to v7.1.1 ([#929](https://github.com/nextcloud-libraries/calendar-js/issues/929)) ([51de91d](https://github.com/nextcloud-libraries/calendar-js/commit/51de91dc985b442c552e28c7293d83702958b97c))
* **deps:** bump eslint from 10.11.0 to ^10.12.0 ([#937](https://github.com/nextcloud-libraries/calendar-js/issues/937)) ([ba7bcf1](https://github.com/nextcloud-libraries/calendar-js/commit/ba7bcf175445ae93ab05bc2e83be381aa495776f))
* **deps:** bump eslint from 10.12.0 to ^10.14.0 ([#945](https://github.com/nextcloud-libraries/calendar-js/issues/945)) ([1147520](https://github.com/nextcloud-libraries/calendar-js/commit/11475207e895cce1334b44a884523e6447c0ee7d))
* **deps:** bump eslint from 10.9.1 to ^10.11.0 ([#932](https://github.com/nextcloud-libraries/calendar-js/issues/932)) ([ae8d16f](https://github.com/nextcloud-libraries/calendar-js/commit/ae8d16f43d143c77253fafebcc22dc71eedbfd99))
* **deps:** bump jest family from 30.5.0 to ^30.5.2 ([#928](https://github.com/nextcloud-libraries/calendar-js/issues/928)) ([97495db](https://github.com/nextcloud-libraries/calendar-js/commit/97495db52573df7efcb984b846d4e633b2c67df4))
* **deps:** bump js-yaml from 3.15.1 to 3.15.2 ([e2f27a2](https://github.com/nextcloud-libraries/calendar-js/commit/e2f27a256e348247f2ea5785895af8aa07bfdd24))
* **deps:** bump skjnldsv/read-package-engines-version-actions action from v3 to v4 ([6a73df7](https://github.com/nextcloud-libraries/calendar-js/commit/6a73df719d2f478db2e7bffc79b50dacf19d995c))
* **deps:** bump source-map-js from 1.2.1 to 1.2.2 ([087ffa8](https://github.com/nextcloud-libraries/calendar-js/commit/087ffa82b51df3302bfc81abccd31e867892f97b))
* **deps:** bump vite from 7.3.6 to ^7.3.7 ([#935](https://github.com/nextcloud-libraries/calendar-js/issues/935)) ([44c4a9b](https://github.com/nextcloud-libraries/calendar-js/commit/44c4a9bf84715dd02ba13c6e08706c3e7199e007))

### Miscellaneous Chores

* fix npm build workflow ([295476d](https://github.com/nextcloud-libraries/calendar-js/commit/295476d76eeb8851391b55efaec53d54d7be2e5b))
* publish test ([7566c85](https://github.com/nextcloud-libraries/calendar-js/commit/7566c854ecb030699e8008f08f9ed94bb770ca34))
* update repository information ([c59e918](https://github.com/nextcloud-libraries/calendar-js/commit/c59e9187bc5f6ecf6456fea005be5e6ee549e3a0))
* update workflows ([6425ad8](https://github.com/nextcloud-libraries/calendar-js/commit/6425ad824007482beb2074d4dbe2068f7a48fdcf))
* use new release workflow ([c6a114d](https://github.com/nextcloud-libraries/calendar-js/commit/c6a114d977f8a522de1b2c1fb7e73cb99e0e1039))

## [8.1.7](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.6...v8.1.7) (2026-09-02)

### Bug Fixes

* **deps:** bump vite from 6.3.6 to v6.4.1 ([#843](https://github.com/nextcloud-libraries/calendar-js/issues/843)) ([563fbff](https://github.com/nextcloud-libraries/calendar-js/commit/563fbff1f5d6dd58cbd2d4ab117734ab7839128d))
* **deps:** bump vite from 6.4.1 to v6.4.2 ([#866](https://github.com/nextcloud-libraries/calendar-js/issues/866)) ([6db2c0c](https://github.com/nextcloud-libraries/calendar-js/commit/6db2c0c0cccaafc15396839d2923700bf6e039bb))
* **deps:** Fix npm audit ([7d120a9](https://github.com/nextcloud-libraries/calendar-js/commit/7d120a9baffacff139dd927dac14089a756e3154))
* **deps:** Fix npm audit ([0916560](https://github.com/nextcloud-libraries/calendar-js/commit/09165609069b386d0363b38dc64444c48b14c07a))
* **deps:** Fix npm audit ([cecf511](https://github.com/nextcloud-libraries/calendar-js/commit/cecf51107046bae0330197247a05b2b0c0c1ed56))
* **deps:** Fix npm audit ([2cac893](https://github.com/nextcloud-libraries/calendar-js/commit/2cac893836cca676ce26c634099cc9ac65e3102e))
* **deps:** Fix npm audit ([e87ed50](https://github.com/nextcloud-libraries/calendar-js/commit/e87ed50fcc8cdf6c58b1faf0ad3b1945e5aced3c))
* **deps:** Fix npm audit ([e77548d](https://github.com/nextcloud-libraries/calendar-js/commit/e77548da5aa58b889ab942534bdc1207bed1bb7a))
* **deps:** Fix npm audit ([c4386b1](https://github.com/nextcloud-libraries/calendar-js/commit/c4386b13c89f7b0fc5c4c88ba3b8ce38940a154c))
* **deps:** Fix npm audit ([0009a5d](https://github.com/nextcloud-libraries/calendar-js/commit/0009a5d2c03a8fcaf63e8ab70c38fafe8ce12baf))
* **deps:** Fix npm audit ([78deb8b](https://github.com/nextcloud-libraries/calendar-js/commit/78deb8bba1af98009e6607beb8bfe58fc8c9558e))
* **deps:** Fix npm audit ([f097be6](https://github.com/nextcloud-libraries/calendar-js/commit/f097be661a8c0df26f9e3798e973c5619caa5a4f))
* **deps:** Fix npm audit ([d97393c](https://github.com/nextcloud-libraries/calendar-js/commit/d97393cbd9c283abe44838a354e3e72e1d13dba2))
* recurrance recalulation with excemption ([a796080](https://github.com/nextcloud-libraries/calendar-js/commit/a7960806722e1482b519ccebb221d219bcfedb9f))

### Dependencies

* **deps-dev:** bump fast-uri from 3.1.0 to 3.1.2 ([7e6dea1](https://github.com/nextcloud-libraries/calendar-js/commit/7e6dea1a0a455747fc35c967974ed401e324983b))
* **deps-dev:** bump fast-uri from 3.1.2 to 3.1.4 ([8a6269c](https://github.com/nextcloud-libraries/calendar-js/commit/8a6269c73fd68a39b587f84d5ee758df486243e1))
* **deps-dev:** bump flatted from 3.2.2 to 3.4.2 ([a8ad6e7](https://github.com/nextcloud-libraries/calendar-js/commit/a8ad6e7c8b817487b17f3a020fb1a97083473aec))
* **deps-dev:** bump postcss from 8.5.10 to 8.5.23 ([eb99ae3](https://github.com/nextcloud-libraries/calendar-js/commit/eb99ae3aa796ecf725b25d7b2ad87a06b578b53e))
* **deps-dev:** bump qs from 6.12.1 to 6.14.1 ([3b7a6ee](https://github.com/nextcloud-libraries/calendar-js/commit/3b7a6eeedae98a7efb01cd0431b83c4ccfddba7d))
* **deps-dev:** bump qs from 6.14.1 to 6.14.2 ([55bd882](https://github.com/nextcloud-libraries/calendar-js/commit/55bd8823f4d32b6e2632a654571d55cae3a2a7b5))
* **deps-dev:** bump qs from 6.15.1 to 6.15.2 ([c2fe4e5](https://github.com/nextcloud-libraries/calendar-js/commit/c2fe4e5bcadea34f20e6a7f88f606478889411b1))
* **deps-dev:** bump vite from 6.3.5 to 6.3.6 ([becc565](https://github.com/nextcloud-libraries/calendar-js/commit/becc56552583f642377e17581209ad3a4eea31d9))
* **deps:** bump @babel/core from 7.28.0 to ^7.28.4 ([#840](https://github.com/nextcloud-libraries/calendar-js/issues/840)) ([8d9c3d4](https://github.com/nextcloud-libraries/calendar-js/commit/8d9c3d43d5a224b7b53045b2cb1d48ecf1cf828e))
* **deps:** bump @babel/core from 7.28.4 to ^7.28.5 ([#844](https://github.com/nextcloud-libraries/calendar-js/issues/844)) ([0c4f7a5](https://github.com/nextcloud-libraries/calendar-js/commit/0c4f7a5899f8c975649f80f04742f7af92b92cf9))
* **deps:** bump @babel/core from 7.28.5 to ^7.29.0 ([#858](https://github.com/nextcloud-libraries/calendar-js/issues/858)) ([8e4ef41](https://github.com/nextcloud-libraries/calendar-js/commit/8e4ef41c8dd62c54863ed43505b7fe90302fa386))
* **deps:** bump @babel/core from 7.29.0 to ^7.29.7 ([#891](https://github.com/nextcloud-libraries/calendar-js/issues/891)) ([e8b12fd](https://github.com/nextcloud-libraries/calendar-js/commit/e8b12fdc51061eeeb6f8f0a8764a515b4f8c9ed7))
* **deps:** bump @nextcloud/babel-config from 1.2.0 to ^1.3.0 ([#859](https://github.com/nextcloud-libraries/calendar-js/issues/859)) ([aeb2b1b](https://github.com/nextcloud-libraries/calendar-js/commit/aeb2b1b6b1eeac2d63aa047556f499d96af4f624))
* **deps:** bump @nextcloud/browserslist-config from 3.0.1 to ^3.1.2 ([#865](https://github.com/nextcloud-libraries/calendar-js/issues/865)) ([4f13254](https://github.com/nextcloud-libraries/calendar-js/commit/4f13254b5fc15cce37d01fa0fe9235ce2a991bb3))
* **deps:** bump @nextcloud/eslint-config from 8.4.2 to v9 ([94b28dd](https://github.com/nextcloud-libraries/calendar-js/commit/94b28dd9ea5c5a2d1f2a7cf5c0c1db0011028015))
* **deps:** bump @nextcloud/timezones from 1.0.0 to ^1.0.2 ([#841](https://github.com/nextcloud-libraries/calendar-js/issues/841)) ([52731ff](https://github.com/nextcloud-libraries/calendar-js/commit/52731ff89edaf4ac4cb1105840cc1dc044deda57))
* **deps:** bump @nextcloud/vite-config from 2.4.0 to ^2.5.2 ([#874](https://github.com/nextcloud-libraries/calendar-js/issues/874)) ([81f0b2c](https://github.com/nextcloud-libraries/calendar-js/commit/81f0b2c64a9836769d28bedcff56589796deeb57))
* **deps:** bump @nextcloud/vite-config from 2.5.2 to ^2.5.3 ([#897](https://github.com/nextcloud-libraries/calendar-js/issues/897)) ([869d2f3](https://github.com/nextcloud-libraries/calendar-js/commit/869d2f38117c7f774760021c3a40a227b2b35477))
* **deps:** bump actions/checkout action ([088c28e](https://github.com/nextcloud-libraries/calendar-js/commit/088c28edccefad835fefc038f24c7349f2bb75fc))
* **deps:** bump actions/checkout action from v4.2.2 to v4.3.1 ([#869](https://github.com/nextcloud-libraries/calendar-js/issues/869)) ([6551afd](https://github.com/nextcloud-libraries/calendar-js/commit/6551afda35b8894819bf652669bef67dca518d43))
* **deps:** bump actions/checkout action from v7.0.0 to v7.0.1 ([#912](https://github.com/nextcloud-libraries/calendar-js/issues/912)) ([1aa398e](https://github.com/nextcloud-libraries/calendar-js/commit/1aa398ec5b55002a301839c398eb5ae8450bc6ed))
* **deps:** bump actions/checkout action to v7.0.0 ([6c5a9e2](https://github.com/nextcloud-libraries/calendar-js/commit/6c5a9e244dc8ed4b4cd4ad261d2d72a444218efc))
* **deps:** bump actions/checkout digest to 08eba0b ([bfadd9e](https://github.com/nextcloud-libraries/calendar-js/commit/bfadd9e2ffdff1ee4f71a1af8ef4ed7c2462ef07))
* **deps:** bump actions/checkout digest to 34e1148 ([a7c507d](https://github.com/nextcloud-libraries/calendar-js/commit/a7c507d163ca253c664c9643cd2dc9fb3faffb88))
* **deps:** bump actions/checkout digest to 3d3c42e ([36ea7e7](https://github.com/nextcloud-libraries/calendar-js/commit/36ea7e7bdb4655dd2ef70d39e72409884149041f))
* **deps:** bump actions/checkout digest to df4cb1c ([7faa2fa](https://github.com/nextcloud-libraries/calendar-js/commit/7faa2fa9a5bff7730713ce4a4ac3503a09dbda85))
* **deps:** bump actions/setup-node action from v6.3.0 to v6.4.0 ([#884](https://github.com/nextcloud-libraries/calendar-js/issues/884)) ([fd7e72b](https://github.com/nextcloud-libraries/calendar-js/commit/fd7e72b20cedd70a8e84285fde185f7dee986822))
* **deps:** bump actions/setup-node action from v6.4.0 to v6.5.0 ([#917](https://github.com/nextcloud-libraries/calendar-js/issues/917)) ([86f2046](https://github.com/nextcloud-libraries/calendar-js/commit/86f2046aa058c722380e62ee76779a5caa6f0dc6))
* **deps:** bump actions/setup-node action from v6.5.0 to v7 ([44a8edc](https://github.com/nextcloud-libraries/calendar-js/commit/44a8edc9081e73c4484d3fe41a4e1d102aa987f7))
* **deps:** bump actions/setup-node action to v6.3.0 ([b94b0ab](https://github.com/nextcloud-libraries/calendar-js/commit/b94b0aba5fb0d276e49580e80929ebf78d2e2529))
* **deps:** bump christophwurst/conventional-nextcloud-npm-release action from v1.0.0 to v1.1.0 ([#877](https://github.com/nextcloud-libraries/calendar-js/issues/877)) ([ca28382](https://github.com/nextcloud-libraries/calendar-js/commit/ca283826d1fb042732a8a1ef433f78dff3fff4cf))
* **deps:** bump codecov/codecov-action action from v5.4.3 to v6 ([91ddbb3](https://github.com/nextcloud-libraries/calendar-js/commit/91ddbb3f6d9819636bf154672c22207e083abd68))
* **deps:** bump codecov/codecov-action action from v6.0.0 to v6.0.1 ([#892](https://github.com/nextcloud-libraries/calendar-js/issues/892)) ([be53f9e](https://github.com/nextcloud-libraries/calendar-js/commit/be53f9e55776ed68563423b76c1eb72913d3fcb3))
* **deps:** bump codecov/codecov-action action from v6.0.1 to v7 ([45e5805](https://github.com/nextcloud-libraries/calendar-js/commit/45e58059e6e1e6f312a4f05c83d0abd773fd70fb))
* **deps:** bump dorny/paths-filter action from v3.0.2 to v3.0.3 ([#864](https://github.com/nextcloud-libraries/calendar-js/issues/864)) ([715b677](https://github.com/nextcloud-libraries/calendar-js/commit/715b677b8fd090b22dac4f3a1777302fde2218a1))
* **deps:** bump dorny/paths-filter action from v3.0.3 to v4 ([d7d67e8](https://github.com/nextcloud-libraries/calendar-js/commit/d7d67e816b2dc7841d1e94237ecb0cc17464c7f7))
* **deps:** bump dorny/paths-filter action from v4.0.1 to v4.0.2 ([#905](https://github.com/nextcloud-libraries/calendar-js/issues/905)) ([590fedd](https://github.com/nextcloud-libraries/calendar-js/commit/590fedd8afea89667a7bfdf243deabd77d609380))
* **deps:** bump dorny/paths-filter action from v4.0.2 to v4.0.3 ([#916](https://github.com/nextcloud-libraries/calendar-js/issues/916)) ([beaeb7c](https://github.com/nextcloud-libraries/calendar-js/commit/beaeb7c8b41a954eb68ad9ce60dd203079c61557))
* **deps:** bump eslint from 10.8.1 to ^10.9.1 ([#921](https://github.com/nextcloud-libraries/calendar-js/issues/921)) ([ccd3664](https://github.com/nextcloud-libraries/calendar-js/commit/ccd3664ad2969fbbaaba7928f3fbb6771d1f43f0))
* **deps:** bump eslint from 8.57.1 to 10.8.1 ([0cdecea](https://github.com/nextcloud-libraries/calendar-js/commit/0cdecea7f8363d98c0388e7e02a098b154db9b02))
* **deps:** bump fast-xml-parser from 4.4.1 to 4.5.4 ([b9699d8](https://github.com/nextcloud-libraries/calendar-js/commit/b9699d8344020e503a74efc47b19158627e9c705))
* **deps:** bump fast-xml-parser from 4.5.4 to 4.5.6 ([448bbd8](https://github.com/nextcloud-libraries/calendar-js/commit/448bbd857ebce784206f0feda89f181948391d46))
* **deps:** bump hmarr/auto-approve-action action from v2.0.0 to v4 ([4f57867](https://github.com/nextcloud-libraries/calendar-js/commit/4f57867e0ac14475588b743ad77608a3057a7345))
* **deps:** bump immutable from 4.3.6 to 4.3.8 ([ded60ee](https://github.com/nextcloud-libraries/calendar-js/commit/ded60ee45e4ecfe1ed9dad7709c928e5383b6a2b))
* **deps:** bump immutable from 5.1.5 to 5.1.9 ([072aae4](https://github.com/nextcloud-libraries/calendar-js/commit/072aae422cd5d37066a5e08a6b63741796cc61ca))
* **deps:** bump jest family ([#906](https://github.com/nextcloud-libraries/calendar-js/issues/906)) ([271adbb](https://github.com/nextcloud-libraries/calendar-js/commit/271adbbae56ca0786e7be91c18f0844ea98460a9))
* **deps:** bump jest family from 29.7.0 to v30 ([#879](https://github.com/nextcloud-libraries/calendar-js/issues/879)) ([3d5b60a](https://github.com/nextcloud-libraries/calendar-js/commit/3d5b60a6c907a9c1cfacd27d1920c68257d9ccc0))
* **deps:** bump jest family from 30.4.1 to ^30.5.0 ([#922](https://github.com/nextcloud-libraries/calendar-js/issues/922)) ([284ebc7](https://github.com/nextcloud-libraries/calendar-js/commit/284ebc7517f0de741aabeb550b0c95a8d8f2b32f))
* **deps:** bump js-yaml ([d251de7](https://github.com/nextcloud-libraries/calendar-js/commit/d251de72a7613ab5cb8c0067f2db6444e206599c))
* **deps:** bump lodash from 4.17.21 to 4.17.23 ([e152c0a](https://github.com/nextcloud-libraries/calendar-js/commit/e152c0a65f3754062ec447e16dc76374b2a72b6e))
* **deps:** bump lodash, rollup-plugin-license and @microsoft/api-extractor ([698b673](https://github.com/nextcloud-libraries/calendar-js/commit/698b673a90151b5b16e1f5416e7c91a48180ece8))
* **deps:** bump minimatch and @microsoft/api-extractor ([5f440a8](https://github.com/nextcloud-libraries/calendar-js/commit/5f440a8f09bea36992fff04317c3e20cbd1f2831))
* **deps:** bump peter-evans/create-pull-request action from v7.0.11 to v8 ([460fd75](https://github.com/nextcloud-libraries/calendar-js/commit/460fd758ce3d4294e94a1403ec96b5f7deee4d18))
* **deps:** bump peter-evans/create-pull-request action from v7.0.8 to v7.0.9 ([#850](https://github.com/nextcloud-libraries/calendar-js/issues/850)) ([bd34846](https://github.com/nextcloud-libraries/calendar-js/commit/bd34846b37bcf567033e31aadca2388abdbb3d63))
* **deps:** bump peter-evans/create-pull-request action from v7.0.9 to v7.0.11 ([#853](https://github.com/nextcloud-libraries/calendar-js/issues/853)) ([e46fd6c](https://github.com/nextcloud-libraries/calendar-js/commit/e46fd6cde817c8757c1e98453daf9d560ce210a9))
* **deps:** bump peter-evans/create-pull-request action from v8.1.0 to v8.1.1 ([#883](https://github.com/nextcloud-libraries/calendar-js/issues/883)) ([b0d0959](https://github.com/nextcloud-libraries/calendar-js/commit/b0d0959dbf428cca97ac1410c654ad01a4f27d55))
* **deps:** bump rollup from 4.40.0 to 4.59.0 ([16f258c](https://github.com/nextcloud-libraries/calendar-js/commit/16f258cdb63102895483c05013435b83c9d1c354))
* **deps:** bump vite from 6.4.1 to ^6.4.1 ([#845](https://github.com/nextcloud-libraries/calendar-js/issues/845)) ([8f4cd15](https://github.com/nextcloud-libraries/calendar-js/commit/8f4cd15075cde03e2fae66f7bf40187454a7cb5e))
* **deps:** bump vite from 6.4.2 to ^6.4.2 ([#876](https://github.com/nextcloud-libraries/calendar-js/issues/876)) ([816f7c5](https://github.com/nextcloud-libraries/calendar-js/commit/816f7c5cb86d65a253cda69817458fc22f314d5f))
* **deps:** bump vite from 7.3.2 to ^7.3.2 ([#880](https://github.com/nextcloud-libraries/calendar-js/issues/880)) ([172f1da](https://github.com/nextcloud-libraries/calendar-js/commit/172f1da0f8a2557d3777759d7030756d6185496a))
* **deps:** bump vite from 7.3.6 to ^7.3.6 ([#907](https://github.com/nextcloud-libraries/calendar-js/issues/907)) ([93c73c5](https://github.com/nextcloud-libraries/calendar-js/commit/93c73c5bc52c255f5f3107c5bd0cc4994637ce15))
* **deps:** bump webiny/action-conventional-commits action from v1.3.0 to v1.3.1 ([#854](https://github.com/nextcloud-libraries/calendar-js/issues/854)) ([161d1c2](https://github.com/nextcloud-libraries/calendar-js/commit/161d1c26654b10b692078e7ad1210c3f2d719005))
* **deps:** bump webiny/action-conventional-commits action from v1.3.1 to v1.4.2 ([#899](https://github.com/nextcloud-libraries/calendar-js/issues/899)) ([90c6de3](https://github.com/nextcloud-libraries/calendar-js/commit/90c6de30c04d9d9d5b019a9b6ef5aa0d6eebe8e5))

### Miscellaneous Chores

* apply eslint fix ([e0fdbaf](https://github.com/nextcloud-libraries/calendar-js/commit/e0fdbaf0ac5c9526da93ce406a1733b6f46eed2b))
* convert eslint configuration ([a62c898](https://github.com/nextcloud-libraries/calendar-js/commit/a62c8983d1d0866fdb8795e0ee5be63f0ebace29))
* fix eslint error no-unused-vars ([78e444d](https://github.com/nextcloud-libraries/calendar-js/commit/78e444d3b08727340709cc134657496ed1650985))
* fix eslint error no-useless-assignment ([3fbfe94](https://github.com/nextcloud-libraries/calendar-js/commit/3fbfe94377ba5cdc9f5c44b1ecdc00fbbdc9f50f))
* fix eslint jsdoc/check-tag-names errors ([3227328](https://github.com/nextcloud-libraries/calendar-js/commit/3227328034e9a6a8eb43c08d1b31fc803f94055f))
* fix eslint warning jsdoc/empty-tags ([b462235](https://github.com/nextcloud-libraries/calendar-js/commit/b4622350bafae04558611aa6710641c3a749cc68))
* fix eslint warning jsdoc/reject-any-type ([be4281e](https://github.com/nextcloud-libraries/calendar-js/commit/be4281ea144f2018eac129a36760b94e1b58938d))
* fix eslint warning jsdoc/reject-function-type ([7ffd319](https://github.com/nextcloud-libraries/calendar-js/commit/7ffd319bb86e1f1842baaf3e52a75da5c48f124f))
* fix eslint warning jsdoc/require-param-description and jsdoc/require-param-type ([7c7f53e](https://github.com/nextcloud-libraries/calendar-js/commit/7c7f53e96c76d24479f49c2edffbf633531812e2))
* fix eslint warning jsdoc/require-throws-type ([a4554c2](https://github.com/nextcloud-libraries/calendar-js/commit/a4554c2d7f3240f41e7a7ce11a96a53ee46d17ef))
* fix eslint warning jsdoc/require-yields ([815c8e8](https://github.com/nextcloud-libraries/calendar-js/commit/815c8e81d4b4b4a0b6ab46cbac28811410dc0681))
* fix eslint warning jsdoc/valid-types ([14d0838](https://github.com/nextcloud-libraries/calendar-js/commit/14d08389d13e372dc961bedd8b03a271fdf795a0))
* make Grigory and Sebastian the new maintainers ([6b91dc5](https://github.com/nextcloud-libraries/calendar-js/commit/6b91dc5fa0337dfcfa59826cb0dfd353d8f45401))

## [8.1.6](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.5...v8.1.6) (2025-08-27)

### Bug Fixes

* time frame check of vtodos ([8f900ce](https://github.com/nextcloud-libraries/calendar-js/commit/8f900cec45283604495e6d4f3513722f0ae0a1da))

### Dependencies

* **deps:** bump @nextcloud/timezones from 0.2.0 to v1 ([9d34f8c](https://github.com/nextcloud-libraries/calendar-js/commit/9d34f8ce1a492fd049c93bf5090bac3e5771ef49))

## [8.1.5](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.4...v8.1.5) (2025-08-24)

### Bug Fixes

* **deps:** Fix npm audit ([26e0b72](https://github.com/nextcloud-libraries/calendar-js/commit/26e0b7242e983db198bfae4dae84224635eba848))
* **deps:** Fix npm audit ([45c770d](https://github.com/nextcloud-libraries/calendar-js/commit/45c770d99a4e28cbe896a1131e2f5c51f7b9202b))

### Dependencies

* **deps:** bump @babel/core from 7.27.7 to ^7.28.0 ([#830](https://github.com/nextcloud-libraries/calendar-js/issues/830)) ([16be762](https://github.com/nextcloud-libraries/calendar-js/commit/16be76260ab54cbca3cb65593ecdfd6e55aebb74))
* **deps:** bump @nextcloud/vite-config from 2.3.5 to ^2.4.0 ([#831](https://github.com/nextcloud-libraries/calendar-js/issues/831)) ([903cdda](https://github.com/nextcloud-libraries/calendar-js/commit/903cddae4eb586fecffd47e248675b5250af8aa6))
* **deps:** bump ical.js from 2.1.0 to ^2.2.0 ([#823](https://github.com/nextcloud-libraries/calendar-js/issues/823)) ([495310a](https://github.com/nextcloud-libraries/calendar-js/commit/495310a8b3b37d9f1784246f5f9b974887fa1ca9))
* **deps:** bump ical.js from 2.2.0 to ^2.2.1 ([#832](https://github.com/nextcloud-libraries/calendar-js/issues/832)) ([39ee410](https://github.com/nextcloud-libraries/calendar-js/commit/39ee4108b61913d158711350a5332a4ef0a64096))

## [8.1.4](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.3...v8.1.4) (2025-07-17)

### Bug Fixes

* repair more broken date time values ([2bf55bf](https://github.com/nextcloud-libraries/calendar-js/commit/2bf55bfb8f5ef888cf09459a34ef78112be8902e))

## [8.1.3](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.2...v8.1.3) (2025-07-11)

### Bug Fixes

* add repair step to fix invalid created date time values ([9ff668b](https://github.com/nextcloud-libraries/calendar-js/commit/9ff668b3c0ca7f7ba96fee483ee56256b31a7e4f))
* **deps:** Fix npm audit ([a071573](https://github.com/nextcloud-libraries/calendar-js/commit/a0715737c11e7bd3d0297340cf5bba4565e902ad))
* Disable iCal.js strict mode ([f322c79](https://github.com/nextcloud-libraries/calendar-js/commit/f322c79bcad2d1e87b5a4326c3815309a0f88661))
* revert "Disable iCal.js strict mode" ([40127f1](https://github.com/nextcloud-libraries/calendar-js/commit/40127f1f0aa211d2288841ff272f5b9a79f01c27))

### Dependencies

* **deps-dev:** bump pbkdf2 from 3.1.2 to 3.1.3 ([bd30cdb](https://github.com/nextcloud-libraries/calendar-js/commit/bd30cdb9069ba853264b32f30461285c4a6dfb25))
* **deps-dev:** bump vite from 6.3.3 to 6.3.4 ([038a3f8](https://github.com/nextcloud-libraries/calendar-js/commit/038a3f8d07c0a20bea8a062676792c55dbe746a7))
* **deps:** bump @babel/core from 7.26.10 to ^7.27.7 ([#821](https://github.com/nextcloud-libraries/calendar-js/issues/821)) ([fc415e1](https://github.com/nextcloud-libraries/calendar-js/commit/fc415e1fc4d26bd2a757af877ead697a4ab183ca))
* **deps:** bump @nextcloud/vite-config from 2.3.2 to ^2.3.3 ([#813](https://github.com/nextcloud-libraries/calendar-js/issues/813)) ([67a1dbf](https://github.com/nextcloud-libraries/calendar-js/commit/67a1dbfeeb0217ac2c70130b2336cdd8585a1f65))
* **deps:** bump @nextcloud/vite-config from 2.3.3 to ^2.3.5 ([#815](https://github.com/nextcloud-libraries/calendar-js/issues/815)) ([7d58f3e](https://github.com/nextcloud-libraries/calendar-js/commit/7d58f3e4a958b2bde42ed48158ea44232df15eda))
* **deps:** bump codecov/codecov-action action from v5.4.0 to v5.4.2 ([#814](https://github.com/nextcloud-libraries/calendar-js/issues/814)) ([9ca836d](https://github.com/nextcloud-libraries/calendar-js/commit/9ca836db9ff4ad0b7280a4f9b0a76628260397ac))
* **deps:** bump codecov/codecov-action action from v5.4.2 to v5.4.3 ([#816](https://github.com/nextcloud-libraries/calendar-js/issues/816)) ([14e75ec](https://github.com/nextcloud-libraries/calendar-js/commit/14e75ec11d95b5933a47174a49986dc66633c0b8))
* **deps:** bump vite from 6.3.4 to ^6.3.5 ([#820](https://github.com/nextcloud-libraries/calendar-js/issues/820)) ([f4242a9](https://github.com/nextcloud-libraries/calendar-js/commit/f4242a9eeae6e2960021048f02987d3ecd9f0e9c))

## [8.1.2](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.1...v8.1.2) (2025-04-26)

### Bug Fixes

* **deps:** Fix npm audit ([efd2838](https://github.com/nextcloud-libraries/calendar-js/commit/efd283809db6569d7c069bb44e2c46d81797e7c0))

### Dependencies

* **deps-dev:** bump vite from 6.2.0 to 6.2.3 ([c2bf4d5](https://github.com/nextcloud-libraries/calendar-js/commit/c2bf4d5cc49db0c4ba6b1e13787f0af9cf498877))
* **deps-dev:** bump vite from 6.2.3 to 6.2.4 ([b3870b7](https://github.com/nextcloud-libraries/calendar-js/commit/b3870b7a5a15ab638eca820c0deb2e8e6fbbbf3d))
* **deps-dev:** bump vite from 6.2.4 to 6.2.5 ([ffc50c6](https://github.com/nextcloud-libraries/calendar-js/commit/ffc50c64ab6977a6cc1030a2ce579f24ec461e5d))
* **deps-dev:** bump vite from 6.2.5 to 6.2.6 ([7029cbf](https://github.com/nextcloud-libraries/calendar-js/commit/7029cbf939b60d29b8b0dd595892fdb70dff4217))
* **deps:** bump @babel/core from 7.26.9 to ^7.26.10 ([#805](https://github.com/nextcloud-libraries/calendar-js/issues/805)) ([8202934](https://github.com/nextcloud-libraries/calendar-js/commit/82029349536e9f1901114ca20522ffc397037dbf))
* **deps:** bump @nextcloud/timezones from 0.1.1 to ^0.2.0 ([ff256be](https://github.com/nextcloud-libraries/calendar-js/commit/ff256be8506150ceb42fb67b09f760bdd460e52b))
* **deps:** bump @nextcloud/vite-config from 2.3.2 to ^2.3.2 ([#801](https://github.com/nextcloud-libraries/calendar-js/issues/801)) ([81796aa](https://github.com/nextcloud-libraries/calendar-js/commit/81796aa8c4f3e15f02e557d205c39a2f19113d3d))
* **deps:** bump actions/setup-node action from v4.2.0 to v4.3.0 ([#802](https://github.com/nextcloud-libraries/calendar-js/issues/802)) ([308b793](https://github.com/nextcloud-libraries/calendar-js/commit/308b793a550982e1ef1598f4e7ad4d5a42ed981d))
* **deps:** bump vite from 6.2.4 to ^6.2.4 ([#806](https://github.com/nextcloud-libraries/calendar-js/issues/806)) ([3a0eaf1](https://github.com/nextcloud-libraries/calendar-js/commit/3a0eaf1a2d4515758623455bf284ffb7d121d2f2))
* **deps:** bump vite from 6.2.6 to ^6.3.3 ([#810](https://github.com/nextcloud-libraries/calendar-js/issues/810)) ([8e9999a](https://github.com/nextcloud-libraries/calendar-js/commit/8e9999aae93fa8a6e7def1546ad4c906c84c5874))

## [8.1.1](https://github.com/nextcloud-libraries/calendar-js/compare/v8.1.0...v8.1.1) (2025-03-05)

### Bug Fixes

* **deps:** Fix npm audit ([6f5cd6b](https://github.com/nextcloud-libraries/calendar-js/commit/6f5cd6be593905245388645f679d3bc54c3deca9))
* harden empty trigger repair step ([52de981](https://github.com/nextcloud-libraries/calendar-js/commit/52de98121ba34064e7d2badd2da922e28cb0a218))

### Dependencies

* **deps-dev:** bump elliptic from 6.6.0 to 6.6.1 ([cb8d339](https://github.com/nextcloud-libraries/calendar-js/commit/cb8d339cfbec607c025e5a4ff90dc64f6933e4d1))
* **deps:** bump @babel/core from 7.26.0 to ^7.26.7 ([#788](https://github.com/nextcloud-libraries/calendar-js/issues/788)) ([2893e98](https://github.com/nextcloud-libraries/calendar-js/commit/2893e98a73fb89a12f4f4b754d627c812c3e45cf))
* **deps:** bump @babel/core from 7.26.7 to ^7.26.9 ([#793](https://github.com/nextcloud-libraries/calendar-js/issues/793)) ([ba1a98a](https://github.com/nextcloud-libraries/calendar-js/commit/ba1a98acfebbfdfcc294c7619f417df63afa4539))
* **deps:** bump @nextcloud/eslint-config from 8.4.1 to ^8.4.2 ([#794](https://github.com/nextcloud-libraries/calendar-js/issues/794)) ([a80e364](https://github.com/nextcloud-libraries/calendar-js/commit/a80e364ef5fb9e0bb68d68896a125f0d51073365))
* **deps:** bump @nextcloud/vite-config from 2.3.0 to ^2.3.1 ([#789](https://github.com/nextcloud-libraries/calendar-js/issues/789)) ([7e6aa8c](https://github.com/nextcloud-libraries/calendar-js/commit/7e6aa8c741bf63b9703b7caaf674bb1ba0b20830))
* **deps:** bump actions/setup-node action from v4.1.0 to v4.2.0 ([#798](https://github.com/nextcloud-libraries/calendar-js/issues/798)) ([e9a982f](https://github.com/nextcloud-libraries/calendar-js/commit/e9a982f9884151e2bd0f491fca8127f0c64cbf32))
* **deps:** bump codecov/codecov-action action from v5.1.2 to v5.4.0 ([#799](https://github.com/nextcloud-libraries/calendar-js/issues/799)) ([8787302](https://github.com/nextcloud-libraries/calendar-js/commit/87873024e9d8b8f6135d8b753d3f497b674f93ae))
* **deps:** bump peter-evans/create-pull-request action from v7.0.6 to v7.0.8 ([#796](https://github.com/nextcloud-libraries/calendar-js/issues/796)) ([8e1c512](https://github.com/nextcloud-libraries/calendar-js/commit/8e1c512952c6ef684ec83df5a039973ee3a105e3))
* **deps:** bump vite from 6.2.0 to ^6.2.0 ([#797](https://github.com/nextcloud-libraries/calendar-js/issues/797)) ([e541367](https://github.com/nextcloud-libraries/calendar-js/commit/e5413674722f3398fcc2c7c6dc787508468c33a8))

## [8.1.0](https://github.com/nextcloud-libraries/calendar-js/compare/v8.0.3...v8.1.0) (2025-01-21)

### Features

* use browser native UUID function ([8cfcf7f](https://github.com/nextcloud-libraries/calendar-js/commit/8cfcf7f667bd77a44a28b35359b29784a331304e))

### Bug Fixes

* **deps:** Fix npm audit ([9b652bf](https://github.com/nextcloud-libraries/calendar-js/commit/9b652bfcb35d31b944d03a013e40d959c9f9c3b6))

### Dependencies

* **deps:** bump @nextcloud/vite-config from 2.3.0 to ^2.3.0 ([#786](https://github.com/nextcloud-libraries/calendar-js/issues/786)) ([4ffd582](https://github.com/nextcloud-libraries/calendar-js/commit/4ffd582832688f291585fdb1379c9bee7c31b134))
* **deps:** bump actions/checkout digest to 11bd719 ([84b64a9](https://github.com/nextcloud-libraries/calendar-js/commit/84b64a9adf696abc0d112afba117a40ef25589a6))
* **deps:** bump codecov/codecov-action action from v4.6.0 to v5 ([665dafc](https://github.com/nextcloud-libraries/calendar-js/commit/665dafc8a415063ace848a50fb85a757c3b6a8b1))
* **deps:** bump codecov/codecov-action action from v5.1.0 to v5.1.2 ([#782](https://github.com/nextcloud-libraries/calendar-js/issues/782)) ([0d2080b](https://github.com/nextcloud-libraries/calendar-js/commit/0d2080b4c81d692fa33ca9273d3aceb535a5b0b8))
* **deps:** bump peter-evans/create-pull-request action from v6.1.0 to v7 ([2f6ef66](https://github.com/nextcloud-libraries/calendar-js/commit/2f6ef66f9d84de3c0f7004466fef5acd423791b6))
* **deps:** bump uuid from 11.0.3 to ^11.0.5 ([#784](https://github.com/nextcloud-libraries/calendar-js/issues/784)) ([23f0114](https://github.com/nextcloud-libraries/calendar-js/commit/23f01147b72d66dfd55978e5812327a5c222e903))
* **deps:** bump vite from 5.4.10 to ^5.4.11 ([#780](https://github.com/nextcloud-libraries/calendar-js/issues/780)) ([e74f6c7](https://github.com/nextcloud-libraries/calendar-js/commit/e74f6c71a789a30ef7aebe3dbbccf4133c53ad4c))
* **deps:** bump vite from 5.4.11 to v6 ([4d03f9d](https://github.com/nextcloud-libraries/calendar-js/commit/4d03f9d86918bec2f478d33b6ffbc1f2935e16f5))

### Miscellaneous Chores

* **config:** migrate config renovate.json ([ae80ff4](https://github.com/nextcloud-libraries/calendar-js/commit/ae80ff4cfe0a4d168b2dd017ef90dba2cf23fb78))

## [8.0.3](https://github.com/nextcloud-libraries/calendar-js/compare/v8.0.2...v8.0.3) (2024-11-22)

### Bug Fixes

* **deps:** Fix npm audit ([ab7b9e7](https://github.com/nextcloud-libraries/calendar-js/commit/ab7b9e71754effb6e8d8e24707975e13178e5f79))
* **deps:** Fix npm audit ([dc77d9c](https://github.com/nextcloud-libraries/calendar-js/commit/dc77d9c6a7222149bd0503eabb0eeab17733a034))

### Dependencies

* **deps-dev:** bump elliptic from 6.5.7 to 6.6.0 ([7632c30](https://github.com/nextcloud-libraries/calendar-js/commit/7632c3022533bdb4c0acd26218cedf1d28f4079d))
* **deps-dev:** bump vite from 5.2.12 to 5.4.6 ([d9eff58](https://github.com/nextcloud-libraries/calendar-js/commit/d9eff5871cdaa722c83a96807b60e3e686c6633b))
* **deps:** bump @babel/core from 7.24.7 to ^7.25.2 ([ca52271](https://github.com/nextcloud-libraries/calendar-js/commit/ca52271a8ebbba9c5bac4db5a889f3ea41198605))
* **deps:** bump @babel/core from 7.25.2 to ^7.26.0 ([8bb0a7a](https://github.com/nextcloud-libraries/calendar-js/commit/8bb0a7a716f083a9792857d21292b0d3d0dbd1a1))
* **deps:** bump @nextcloud/babel-config from 1.1.1 to ^1.2.0 ([2a5c477](https://github.com/nextcloud-libraries/calendar-js/commit/2a5c4776561247b816eff3579e01ac1055dee46f))
* **deps:** bump @nextcloud/eslint-config from 8.3.0 to ^8.4.1 ([cbb3a70](https://github.com/nextcloud-libraries/calendar-js/commit/cbb3a7084ad5087f7331b6d38c4d097b5afba566))
* **deps:** bump @nextcloud/vite-config from 2.2.2 to ^2.2.2 ([52be29a](https://github.com/nextcloud-libraries/calendar-js/commit/52be29a3e8295ca2b5c24ae017391b517abc3779))
* **deps:** bump actions/checkout action from v4.1.7 to v4.2.2 ([569d1ef](https://github.com/nextcloud-libraries/calendar-js/commit/569d1efac2cffa08c2f20341020035dc705a43f6))
* **deps:** bump actions/setup-node action from v4.0.3 to v4.0.4 ([6d61733](https://github.com/nextcloud-libraries/calendar-js/commit/6d617334ea079c1b6fa5c08392125b82e2287450))
* **deps:** bump actions/setup-node action from v4.0.4 to v4.1.0 ([d3d20e0](https://github.com/nextcloud-libraries/calendar-js/commit/d3d20e06ff9a02e17a5e1ec73564bec0424db7ee))
* **deps:** bump codecov/codecov-action action from v4.5.0 to v4.6.0 ([770e7f7](https://github.com/nextcloud-libraries/calendar-js/commit/770e7f707fc6475df9bd6c487c645f8dbee02d2f))
* **deps:** bump ical.js from 2.0.1 to ^2.1.0 ([3a73e10](https://github.com/nextcloud-libraries/calendar-js/commit/3a73e102a7a193c0e76d30289758aa73bd2bee03))
* **deps:** bump jest family from 29.7.0 to ^29.7.0 ([c0c667e](https://github.com/nextcloud-libraries/calendar-js/commit/c0c667e9593d4f7bedafefcce29dd6f89d153ed9))
* **deps:** bump rollup from 4.21.3 to 4.22.4 ([76835aa](https://github.com/nextcloud-libraries/calendar-js/commit/76835aa05026f4a6e2abeb5df2960a519e644b96))
* **deps:** bump uuid from 10.0.0 to v11 ([f3d7c93](https://github.com/nextcloud-libraries/calendar-js/commit/f3d7c937556927998108cfcb811721c610905d17))
* **deps:** bump uuid from 11.0.2 to ^11.0.3 ([#778](https://github.com/nextcloud-libraries/calendar-js/issues/778)) ([fa8bf0b](https://github.com/nextcloud-libraries/calendar-js/commit/fa8bf0b2a7577b19f211ad6bbaeb00def5a83e1f))
* **deps:** bump vite from 5.4.6 to ^5.4.8 ([d651dd2](https://github.com/nextcloud-libraries/calendar-js/commit/d651dd275c45d9a9973f33975fd39d837840907e))
* **deps:** bump vite from 5.4.8 to ^5.4.10 ([1d05192](https://github.com/nextcloud-libraries/calendar-js/commit/1d051926b5e4211989ea847db5e437faf6a9e949))

### Miscellaneous Chores

* **CI:** Updating dependabot-approve-merge.yml workflow from template ([230e017](https://github.com/nextcloud-libraries/calendar-js/commit/230e0178a5b7c75dcef07545dfd3d4804f929d32))
* Define code owners ([862c2d4](https://github.com/nextcloud-libraries/calendar-js/commit/862c2d4acedb376afd62a476674e45f405b6d216))
* update workflows from templates ([3bd1c7d](https://github.com/nextcloud-libraries/calendar-js/commit/3bd1c7db2c308f1befeaa1cddbc8993f9796d2a8))

## [8.0.2](https://github.com/nextcloud-libraries/calendar-js/compare/v8.0.0...v8.0.2) (2024-08-22)

### Bug Fixes

* **deps:** fix npm audit ([91b62e5](https://github.com/nextcloud-libraries/calendar-js/commit/91b62e545bae64ab97b2d559bd07cb800befbd8c))
* **deps:** Fix npm audit ([152778c](https://github.com/nextcloud-libraries/calendar-js/commit/152778cc4d0b96ee866b8b281dae6637cd1f9a62))
* **deps:** Fix npm audit ([1a04209](https://github.com/nextcloud-libraries/calendar-js/commit/1a04209a76deba87129ccea6e2c67c65e314264c))

### Dependencies

* **deps-dev:** bump elliptic from 6.5.6 to 6.5.7 ([4e92525](https://github.com/nextcloud-libraries/calendar-js/commit/4e92525bf3013a722029bd6c49b85f6b412de1d5))
* **deps:** bump @babel/core from 7.24.5 to ^7.24.7 ([e4d98f0](https://github.com/nextcloud-libraries/calendar-js/commit/e4d98f01577ef04ffc014b66ee07588d8bcd5367))
* **deps:** bump @nextcloud/browserslist-config from 3.0.1 to ^3.0.1 ([a6b99fd](https://github.com/nextcloud-libraries/calendar-js/commit/a6b99fd0277dfc2710989642295127e2066b5331))
* **deps:** bump @nextcloud/eslint-plugin from 2.2.1 to ^2.2.1 ([87cbc54](https://github.com/nextcloud-libraries/calendar-js/commit/87cbc54b63e7589adcf5313b319670391168586f))
* **deps:** bump actions/setup-node digest to 1a4442c ([73ccdd3](https://github.com/nextcloud-libraries/calendar-js/commit/73ccdd330a427cafb476157504078dae72fb062f))

### Miscellaneous Chores

* update workflows from templates ([f9e801e](https://github.com/nextcloud-libraries/calendar-js/commit/f9e801e701bb28e03494d331512963860c478465))

## [8.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v7.0.0...v8.0.0) (2024-06-17)

### ⚠ BREAKING CHANGES

* bundle with vite and ship cjs instead of umd bundle
* move time zone logic and data to @nextcloud/timezones

### Features

* bundle with vite and ship cjs instead of umd bundle ([832de28](https://github.com/nextcloud-libraries/calendar-js/commit/832de28d4892755d2f34e205ebdeaec07b58fd4f))
* move time zone logic and data to @nextcloud/timezones ([36271e4](https://github.com/nextcloud-libraries/calendar-js/commit/36271e4b99c417e13abebc202399cf54d4d32a07))
* **repair:** added unicode non-character repair step ([dc5cc22](https://github.com/nextcloud-libraries/calendar-js/commit/dc5cc22299e7288f9cfe1a398043c515c18af14c))

### Bug Fixes

* **deps:** fix npm audit ([06a7c7f](https://github.com/nextcloud-libraries/calendar-js/commit/06a7c7f7e744bb083ba250fa1159161109037bb5))

### Dependencies

* **deps-dev:** bump @nextcloud/eslint-plugin from 2.1.0 to 2.2.1 ([e86cb5e](https://github.com/nextcloud-libraries/calendar-js/commit/e86cb5ea347946513f7a918d7031a5d61ea8431c))
* **deps-dev:** bump braces from 3.0.2 to 3.0.3 ([ae0a83b](https://github.com/nextcloud-libraries/calendar-js/commit/ae0a83b7ec204a79421db9efc12121ecf94b301a))
* **deps-dev:** bump locked eslint to 8.57.0 ([c692fd1](https://github.com/nextcloud-libraries/calendar-js/commit/c692fd197c7d65de6ffad89646e9627ee0275738))
* **deps:** bump @nextcloud/vite-config from 2.0.0 to ^2.0.1 ([928daab](https://github.com/nextcloud-libraries/calendar-js/commit/928daab418dbfef749bd0548337967948f413acf))
* **deps:** bump actions/checkout action from v4.1.6 to v4.1.7 ([66a2f07](https://github.com/nextcloud-libraries/calendar-js/commit/66a2f07003da47ac10e815c6df8bdffdfbf7ad13))
* **deps:** bump actions/checkout action to v4.1.6 ([d1ebd5c](https://github.com/nextcloud-libraries/calendar-js/commit/d1ebd5c9f1a438b0f445f2c47e44f32173280e5e))
* **deps:** bump actions/checkout digest to 692973e ([b164735](https://github.com/nextcloud-libraries/calendar-js/commit/b164735adcf754eb9420feadacbb83472235a3f6))
* **deps:** bump actions/setup-node action from v3 to v4 ([14f38ca](https://github.com/nextcloud-libraries/calendar-js/commit/14f38ca70676993c9e5e0a82584eb8778bbce578))
* **deps:** bump actions/setup-node digest to 1a4442c ([5ddb30b](https://github.com/nextcloud-libraries/calendar-js/commit/5ddb30b3e4105f1562dd568d4b33c859c0df2b3c))
* **deps:** bump codecov/codecov-action action from v4.3.1 to v4.5.0 ([1a82792](https://github.com/nextcloud-libraries/calendar-js/commit/1a827920668c3e1b5cb0e3964f30182eef0e067d))
* **deps:** bump uuid from 9.0.0 to ^9.0.1 ([c77bfdc](https://github.com/nextcloud-libraries/calendar-js/commit/c77bfdc2f1e7ff28e2b0f1976fc041014e24b4e6))
* **deps:** bump uuid from 9.0.1 to v10 ([5551fe3](https://github.com/nextcloud-libraries/calendar-js/commit/5551fe37cfdbe4928afb33b2cd7dc890f4bb6c6c))
* **deps:** pin dependencies ([862b625](https://github.com/nextcloud-libraries/calendar-js/commit/862b6253ef0d9f8ecb8875b059217d82fc74774d))

### Miscellaneous Chores

* migrate from dependabot to renovate ([d68ae98](https://github.com/nextcloud-libraries/calendar-js/commit/d68ae982c58295cfea813379b753fc7830378a49))
* remove build-doc script ([dbbd593](https://github.com/nextcloud-libraries/calendar-js/commit/dbbd593b929e885d9b2d30eb719b79f736b43634))

## [7.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v6.1.0...v7.0.0) (2024-05-08)

### ⚠ BREAKING CHANGES

* bump ical.js to 2.0.1

### Features

* bump ical.js to 2.0.1 ([ad6f3eb](https://github.com/nextcloud-libraries/calendar-js/commit/ad6f3eb0b52273887ec1ac93e126c253ebf18180))

### Bug Fixes

* update timezones data ([e1a68d4](https://github.com/nextcloud-libraries/calendar-js/commit/e1a68d4e608f92b7405e13ca0ffc23b54682636d))
* update timezones data ([41daddb](https://github.com/nextcloud-libraries/calendar-js/commit/41daddb3ab4ccad8c58a2ccb818aeaa46b363778))

### Dependencies

* **deps-dev:** Bump @babel/core from 7.23.2 to 7.23.3 ([9548d85](https://github.com/nextcloud-libraries/calendar-js/commit/9548d85211deb86ff423d774620a290b584422fc))
* **deps-dev:** bump @babel/core from 7.23.3 to 7.23.5 ([085bd05](https://github.com/nextcloud-libraries/calendar-js/commit/085bd050c158f32fccf7c35e7fb20ab50b135f98))
* **deps-dev:** bump @babel/core from 7.23.5 to 7.23.6 ([8f8cc48](https://github.com/nextcloud-libraries/calendar-js/commit/8f8cc48b988c607917dd67222bbb4d74ac6e1436))
* **deps-dev:** bump @babel/core from 7.23.6 to 7.23.7 ([9964678](https://github.com/nextcloud-libraries/calendar-js/commit/9964678a56896ad64a403eb20a7892c5d504d5f5))
* **deps-dev:** bump @babel/core from 7.23.7 to 7.23.9 ([cd82d23](https://github.com/nextcloud-libraries/calendar-js/commit/cd82d234f2eac652f05d1337cfa0301e06a012cd))
* **deps-dev:** bump @babel/core from 7.23.9 to 7.24.0 ([42a16f7](https://github.com/nextcloud-libraries/calendar-js/commit/42a16f7e24982b94a28229f544940f41ee7540da))
* **deps-dev:** bump @babel/core from 7.24.0 to 7.24.3 ([7422ae9](https://github.com/nextcloud-libraries/calendar-js/commit/7422ae9bb85a98b2f4f2b510ac858da247836303))
* **deps-dev:** bump @babel/core from 7.24.3 to 7.24.4 ([2171161](https://github.com/nextcloud-libraries/calendar-js/commit/21711610273645ba42d2a4ce446f656564a465e6))
* **deps-dev:** bump @babel/core from 7.24.4 to 7.24.5 ([310a7d8](https://github.com/nextcloud-libraries/calendar-js/commit/310a7d8f6b6233b2bdb0d1073b64d7c04796786e))
* **deps-dev:** bump @nextcloud/babel-config from 1.0.0 to 1.1.1 ([4ce71f5](https://github.com/nextcloud-libraries/calendar-js/commit/4ce71f51163d7961f47bfe12f82b9554ade78c98))
* **deps-dev:** bump @nextcloud/browserslist-config from 3.0.0 to 3.0.1 ([1424179](https://github.com/nextcloud-libraries/calendar-js/commit/1424179cbe2bc6573899bc168c15a5cada465511))
* **deps-dev:** bump @rollup/plugin-json from 6.0.1 to 6.1.0 ([7fbbd77](https://github.com/nextcloud-libraries/calendar-js/commit/7fbbd773c7982791f97100b9399cc24433c50b6f))
* **deps-dev:** Bump rollup from 4.1.5 to 4.3.0 ([eeafe19](https://github.com/nextcloud-libraries/calendar-js/commit/eeafe199e931897fd94afeebb0e79a0e4ab5af13))
* **deps-dev:** bump rollup from 4.10.0 to 4.12.0 ([8c7ea33](https://github.com/nextcloud-libraries/calendar-js/commit/8c7ea3307359c2ab587313747830d07a13ebfa03))
* **deps-dev:** bump rollup from 4.12.0 to 4.12.1 ([b8056ed](https://github.com/nextcloud-libraries/calendar-js/commit/b8056ed5459601e3c6536a0e9bd0ab54bb0b1e0b))
* **deps-dev:** bump rollup from 4.12.1 to 4.13.0 ([a503a75](https://github.com/nextcloud-libraries/calendar-js/commit/a503a756ff843b65ff388907478fb066b77389c0))
* **deps-dev:** bump rollup from 4.13.0 to 4.13.2 ([0236dd2](https://github.com/nextcloud-libraries/calendar-js/commit/0236dd2bca3158134e9b200cae91e8f64e79090d))
* **deps-dev:** bump rollup from 4.13.2 to 4.14.1 ([0c18ab5](https://github.com/nextcloud-libraries/calendar-js/commit/0c18ab5efd165d487e29245d0a7f9d4b9b5384ea))
* **deps-dev:** bump rollup from 4.14.1 to 4.14.3 ([02485b5](https://github.com/nextcloud-libraries/calendar-js/commit/02485b56220e0c9ccbf12bcd5d3dbb4361efc0fd))
* **deps-dev:** bump rollup from 4.14.3 to 4.16.2 ([dae3a6c](https://github.com/nextcloud-libraries/calendar-js/commit/dae3a6cf05ee23d9433794cdd1022f091e617a4c))
* **deps-dev:** bump rollup from 4.16.2 to 4.17.1 ([1ce574c](https://github.com/nextcloud-libraries/calendar-js/commit/1ce574cec58b6292e0e9aa49c864a6513e045738))
* **deps-dev:** bump rollup from 4.17.1 to 4.17.2 ([96431e3](https://github.com/nextcloud-libraries/calendar-js/commit/96431e37d7e43e4f9f81b8e6858da87798c22c0f))
* **deps-dev:** Bump rollup from 4.3.0 to 4.4.0 ([6ad7234](https://github.com/nextcloud-libraries/calendar-js/commit/6ad7234120984b670d224d50be45abcd75bf88d9))
* **deps-dev:** Bump rollup from 4.4.0 to 4.5.0 ([5dd6ccf](https://github.com/nextcloud-libraries/calendar-js/commit/5dd6ccf87fcec50c2a152e8ffe1276bfa88d7405))
* **deps-dev:** bump rollup from 4.5.0 to 4.6.0 ([07708da](https://github.com/nextcloud-libraries/calendar-js/commit/07708da69fe1c1627802075ed771f5519e0a663d))
* **deps-dev:** bump rollup from 4.6.0 to 4.6.1 ([e66f211](https://github.com/nextcloud-libraries/calendar-js/commit/e66f211ba82e7f47d4234eb024d7d19bf71f4ba8))
* **deps-dev:** bump rollup from 4.6.1 to 4.8.0 ([ddd375b](https://github.com/nextcloud-libraries/calendar-js/commit/ddd375bb24855f755403e9f8cc14039e2289c884))
* **deps-dev:** bump rollup from 4.8.0 to 4.9.1 ([a2cbe9d](https://github.com/nextcloud-libraries/calendar-js/commit/a2cbe9da80752e9a4cb4b6cb70cfeb07ed649653))
* **deps-dev:** bump rollup from 4.9.1 to 4.9.2 ([992e9f9](https://github.com/nextcloud-libraries/calendar-js/commit/992e9f9f4ab55fe90b73dccf9468e46c17c968a3))
* **deps-dev:** bump rollup from 4.9.2 to 4.9.4 ([7478cd3](https://github.com/nextcloud-libraries/calendar-js/commit/7478cd341121798c6d842e096d30f34cbbdb0d94))
* **deps-dev:** bump rollup from 4.9.4 to 4.9.5 ([8e5a1f5](https://github.com/nextcloud-libraries/calendar-js/commit/8e5a1f5985ed376d6ea4c2cab12c23b39dd17670))
* **deps-dev:** bump rollup from 4.9.5 to 4.9.6 ([a97ef14](https://github.com/nextcloud-libraries/calendar-js/commit/a97ef141bd302e024cc2ae8965a6987c0b8b070f))
* **deps-dev:** bump rollup from 4.9.6 to 4.10.0 ([af2bb58](https://github.com/nextcloud-libraries/calendar-js/commit/af2bb585d394d0fc5418b536cb1df8d11491e169))

### Miscellaneous Chores

* ignore .vscode/ ([029ed58](https://github.com/nextcloud-libraries/calendar-js/commit/029ed5837b39d4b0eb0b12017944614c7b7db08a))
* Update npm and node engines versions ([bc73327](https://github.com/nextcloud-libraries/calendar-js/commit/bc733272fcee1ae7eed15a1bdafe2a169e0382bb))
* update workflows from templates ([95783fc](https://github.com/nextcloud-libraries/calendar-js/commit/95783fcfaf99f4379dc02ada81d6018fd1912810))

## [6.1.0](https://github.com/nextcloud-libraries/calendar-js/compare/v6.0.1...v6.1.0) (2023-11-06)

### Features

* **attendee:** expose member parameter ([eb9c15b](https://github.com/nextcloud-libraries/calendar-js/commit/eb9c15bee5e22d6adf2b4c80ca78c784e33c9ef8))

### Bug Fixes

* Add package exports to allow node16 projects to import module ([90f7043](https://github.com/nextcloud-libraries/calendar-js/commit/90f7043e0dec3c1f0ba806e2f1fa77cdcd7f1dab))
* Adjust badges on README for workflows, fixes [#358](https://github.com/nextcloud-libraries/calendar-js/issues/358) ([b44656a](https://github.com/nextcloud-libraries/calendar-js/commit/b44656ab4287fc4d492b7939dc34b877461e8acd))
* **timezone-action:** change commit msg of timezone update action ([ea68297](https://github.com/nextcloud-libraries/calendar-js/commit/ea682979440341816f61d5a99e5d7967a47c96e0))

### Dependencies

* **deps-dev:** bump @babel/core from 7.21.8 to 7.22.1 ([1d3dce5](https://github.com/nextcloud-libraries/calendar-js/commit/1d3dce58f464c033489625d23432ac06332e0226))
* **deps-dev:** bump @babel/core from 7.22.1 to 7.22.5 ([7e48ef7](https://github.com/nextcloud-libraries/calendar-js/commit/7e48ef7520fca981780d99546cfe1e37c067b07c))
* **deps-dev:** bump @babel/core from 7.22.10 to 7.22.11 ([0260015](https://github.com/nextcloud-libraries/calendar-js/commit/02600151d4cf8a23c689d8650d28e8b65943f93f))
* **deps-dev:** bump @babel/core from 7.22.11 to 7.22.15 ([26ace89](https://github.com/nextcloud-libraries/calendar-js/commit/26ace8999a06703b2943ff4f2e9c52279abc489b))
* **deps-dev:** bump @babel/core from 7.22.15 to 7.22.17 ([63ddc0d](https://github.com/nextcloud-libraries/calendar-js/commit/63ddc0de90ff30171fc675335c6d431175d19cf3))
* **deps-dev:** bump @babel/core from 7.22.17 to 7.22.20 ([8679a97](https://github.com/nextcloud-libraries/calendar-js/commit/8679a9734c8822a684e4e1b7f015d32decc45aec))
* **deps-dev:** bump @babel/core from 7.22.20 to 7.23.0 ([0859a59](https://github.com/nextcloud-libraries/calendar-js/commit/0859a5943a1ab9129fc5b441bd4181ed0534cfae))
* **deps-dev:** bump @babel/core from 7.22.5 to 7.22.8 ([37efc87](https://github.com/nextcloud-libraries/calendar-js/commit/37efc87715366f60d0b2c3bf08f9dfdc4bcf0021))
* **deps-dev:** bump @babel/core from 7.22.8 to 7.22.9 ([79767f0](https://github.com/nextcloud-libraries/calendar-js/commit/79767f0464a771c346fd035c18eb5aea43c25e82))
* **deps-dev:** bump @babel/core from 7.22.9 to 7.22.10 ([ff4ff0c](https://github.com/nextcloud-libraries/calendar-js/commit/ff4ff0c3831a15becd39eb856478479e1606b1fa))
* **deps-dev:** bump @babel/core from 7.23.0 to 7.23.2 ([5c06762](https://github.com/nextcloud-libraries/calendar-js/commit/5c0676298e7a67d09a094c2aaf688112f81f0cf2))
* **deps-dev:** bump @nextcloud/browserslist-config from 2.3.0 to 3.0.0 ([1e7090a](https://github.com/nextcloud-libraries/calendar-js/commit/1e7090aa8bfc50b7dc37a4f9b8c8b1b55848ef8f))
* **deps-dev:** bump @nextcloud/eslint-config from 8.2.1 to 8.3.0 ([e02c4b8](https://github.com/nextcloud-libraries/calendar-js/commit/e02c4b88e67bb8a373c6ed8853cad3b1877a4840))
* **deps-dev:** bump @nextcloud/eslint-plugin from 2.0.0 to 2.1.0 ([2558c38](https://github.com/nextcloud-libraries/calendar-js/commit/2558c381ad68118877d2486148f838a82a1902f6))
* **deps-dev:** bump @rollup/plugin-babel from 6.0.3 to 6.0.4 ([8172d90](https://github.com/nextcloud-libraries/calendar-js/commit/8172d90f304e01b0ea91d2126aae14fe5edd144f))
* **deps-dev:** bump @rollup/plugin-commonjs from 24.1.0 to 25.0.0 ([2518124](https://github.com/nextcloud-libraries/calendar-js/commit/2518124cb3a859a0acd83468d653ee6ffd471146))
* **deps-dev:** bump @rollup/plugin-commonjs from 25.0.0 to 25.0.1 ([43d2244](https://github.com/nextcloud-libraries/calendar-js/commit/43d224422f49a832a05e4ccb72fb2a0b579e6b1f))
* **deps-dev:** bump @rollup/plugin-commonjs from 25.0.1 to 25.0.2 ([afb2d84](https://github.com/nextcloud-libraries/calendar-js/commit/afb2d841de1d297d53eb8a5025baf1dc6cf18c7f))
* **deps-dev:** bump @rollup/plugin-commonjs from 25.0.2 to 25.0.3 ([88e5771](https://github.com/nextcloud-libraries/calendar-js/commit/88e5771ffbadb545d51c1d67ddae25aa472c970b))
* **deps-dev:** bump @rollup/plugin-commonjs from 25.0.3 to 25.0.4 ([5cbb632](https://github.com/nextcloud-libraries/calendar-js/commit/5cbb6322fb14136ac6e4dee92b494de5dd092d69))
* **deps-dev:** bump @rollup/plugin-commonjs from 25.0.4 to 25.0.5 ([708fe5d](https://github.com/nextcloud-libraries/calendar-js/commit/708fe5d96ae0eb956c4d8bee9ffcf23f2dad70f3))
* **deps-dev:** bump @rollup/plugin-commonjs from 25.0.5 to 25.0.7 ([c2405b0](https://github.com/nextcloud-libraries/calendar-js/commit/c2405b08d1010122431c57fee9c438df9983ab2c))
* **deps-dev:** bump @rollup/plugin-json from 6.0.0 to 6.0.1 ([4178840](https://github.com/nextcloud-libraries/calendar-js/commit/41788403deccfd85d136c296d7d90ad873130220))
* **deps-dev:** bump @rollup/plugin-node-resolve from 15.0.2 to 15.1.0 ([4db52e9](https://github.com/nextcloud-libraries/calendar-js/commit/4db52e9b89e2926f41aa2622af4bec1afed90f41))
* **deps-dev:** bump @rollup/plugin-node-resolve from 15.1.0 to 15.2.0 ([22ab1d4](https://github.com/nextcloud-libraries/calendar-js/commit/22ab1d4d085bedf5a64cd667517b0ced259e3744))
* **deps-dev:** bump @rollup/plugin-node-resolve from 15.2.0 to 15.2.1 ([5190651](https://github.com/nextcloud-libraries/calendar-js/commit/5190651e0a0427e7134a54370b97bea0f8645929))
* **deps-dev:** bump @rollup/plugin-node-resolve from 15.2.1 to 15.2.3 ([54809b0](https://github.com/nextcloud-libraries/calendar-js/commit/54809b0db73347f186c815279e8fe25877435e83))
* **deps-dev:** bump babel-jest from 29.5.0 to 29.6.1 ([adec620](https://github.com/nextcloud-libraries/calendar-js/commit/adec62099dc4b54bd553d2f2c1945efeeb250ed3))
* **deps-dev:** bump babel-jest from 29.6.1 to 29.6.2 ([f24edc5](https://github.com/nextcloud-libraries/calendar-js/commit/f24edc576889852692022bd70b2d6fa743fe0c15))
* **deps-dev:** bump babel-jest from 29.6.3 to 29.6.4 ([1c32795](https://github.com/nextcloud-libraries/calendar-js/commit/1c32795f25a594104f901a903fd109a9b8bc2a37))
* **deps-dev:** bump babel-jest from 29.6.4 to 29.7.0 ([cbd9645](https://github.com/nextcloud-libraries/calendar-js/commit/cbd96451896dcd088381f257db74f7928849b581))
* **deps-dev:** bump jest from 29.5.0 to 29.6.1 ([5476a79](https://github.com/nextcloud-libraries/calendar-js/commit/5476a794e5f16643d57bf768843695598bfb78cc))
* **deps-dev:** bump jest from 29.6.1 to 29.6.2 ([7ace68a](https://github.com/nextcloud-libraries/calendar-js/commit/7ace68a6f5daadbfd6a68cbfd5f3b1e3ea410525))
* **deps-dev:** bump jest from 29.6.2 to 29.6.3 ([8254c81](https://github.com/nextcloud-libraries/calendar-js/commit/8254c8131c340aa2448daeef84570fc06027e543))
* **deps-dev:** bump jest from 29.6.3 to 29.6.4 ([acaccb4](https://github.com/nextcloud-libraries/calendar-js/commit/acaccb49961643387bcd0827e9ee9ab8a7635e81))
* **deps-dev:** bump jest from 29.6.4 to 29.7.0 ([6603500](https://github.com/nextcloud-libraries/calendar-js/commit/6603500dd6968c826b16898149e1a51b88aafde6))
* **deps-dev:** bump rollup from 3.21.5 to 3.21.7 ([5ef9621](https://github.com/nextcloud-libraries/calendar-js/commit/5ef9621c771901221fab7a532d5e2a7f7e544050))
* **deps-dev:** bump rollup from 3.21.7 to 3.23.0 ([3e29f05](https://github.com/nextcloud-libraries/calendar-js/commit/3e29f05a4f7337370d10099eb472536976f4cea1))
* **deps-dev:** bump rollup from 3.23.0 to 3.23.1 ([c6e2c1b](https://github.com/nextcloud-libraries/calendar-js/commit/c6e2c1b1ac9147e52d466ac37e0cea585e4eb6e4))
* **deps-dev:** bump rollup from 3.23.1 to 3.25.1 ([0122c6c](https://github.com/nextcloud-libraries/calendar-js/commit/0122c6c7be22ed2257bbbec377702c5f691a84ca))
* **deps-dev:** bump rollup from 3.25.1 to 3.26.0 ([8fcba42](https://github.com/nextcloud-libraries/calendar-js/commit/8fcba42a4f1879b7ee00e67a0ff0d7495d29f60c))
* **deps-dev:** bump rollup from 3.26.0 to 3.26.2 ([95ed4be](https://github.com/nextcloud-libraries/calendar-js/commit/95ed4be60dd95b4aba5adb4146a339ced2c923e3))
* **deps-dev:** bump rollup from 3.26.2 to 3.26.3 ([fe4641f](https://github.com/nextcloud-libraries/calendar-js/commit/fe4641f028ed98f3d66b5f78b20ee6a464e74f3c))
* **deps-dev:** bump rollup from 3.26.3 to 3.27.2 ([900b92c](https://github.com/nextcloud-libraries/calendar-js/commit/900b92c5f5683da46d315ad7ccc3091af9f5a21b))
* **deps-dev:** bump rollup from 3.27.2 to 3.28.0 ([d73d797](https://github.com/nextcloud-libraries/calendar-js/commit/d73d7976c2298429aad4b38808adcd5db1a22a86))
* **deps-dev:** bump rollup from 3.28.0 to 3.28.1 ([fe0974e](https://github.com/nextcloud-libraries/calendar-js/commit/fe0974e78260646fc1da9d53ee8d185b28c5130f))
* **deps-dev:** bump rollup from 3.28.1 to 3.29.1 ([18dba62](https://github.com/nextcloud-libraries/calendar-js/commit/18dba620077ba8983e4df9c83bc4c3ea42040c7a))
* **deps-dev:** bump rollup from 3.29.1 to 3.29.2 ([4638f3c](https://github.com/nextcloud-libraries/calendar-js/commit/4638f3c6a4a0e0e21f5d8d4865ded68a5f645743))
* **deps-dev:** bump rollup from 3.29.2 to 3.29.3 ([bef585e](https://github.com/nextcloud-libraries/calendar-js/commit/bef585ef2fd7ccb4ee7957601d0bc6f584b83f04))
* **deps-dev:** bump rollup from 3.29.3 to 3.29.4 ([c5ddbd6](https://github.com/nextcloud-libraries/calendar-js/commit/c5ddbd6f29606f6d0ff83f4ecac144d300e06ab0))
* **deps-dev:** Bump rollup from 3.29.4 to 4.1.5 ([ebd0f88](https://github.com/nextcloud-libraries/calendar-js/commit/ebd0f88d9a775d52c72d5625c6a33c71fd7ab07f))
* **deps-dev:** bump word-wrap from 1.2.3 to 1.2.4 ([a1a926e](https://github.com/nextcloud-libraries/calendar-js/commit/a1a926e55ded0b5ac1ce142a1b1702ecae221d9d))

### Miscellaneous Chores

* add missing package lock changes ([08653db](https://github.com/nextcloud-libraries/calendar-js/commit/08653dbd3cb4715957067b2453a8ac2fc97af4ea))
* update node engines to next LTS (node 20 / npm 9) ([3ed7196](https://github.com/nextcloud-libraries/calendar-js/commit/3ed71968a02c89871fad2b6d5fba328a92c0dfd5))
* Update workflows from organization templates ([8dc5695](https://github.com/nextcloud-libraries/calendar-js/commit/8dc56953bc1cb1a1768561afbf6fa4a6f7ec7992))
* update workflows from templates ([1557a5c](https://github.com/nextcloud-libraries/calendar-js/commit/1557a5c0f1f77d1fa97164240a09baf829491277))

## [6.0.1](https://github.com/nextcloud-libraries/calendar-js/compare/v5.0.5...v6.0.1) (2023-05-15)

### ⚠ BREAKING CHANGES

* **deps:** Bump uuid from 8.3.2 to 9.0.0

### Features

* **deps:** Bump uuid from 8.3.2 to 9.0.0 ([e4053a1](https://github.com/nextcloud-libraries/calendar-js/commit/e4053a1c026f25bbbdf00189733e9fff5d286153))

### Bug Fixes

* **repair:** include EXDATE in missing VALUE=DATE repair step ([813b07e](https://github.com/nextcloud-libraries/calendar-js/commit/813b07ea361d20d17c8ad3989da00d8576dcd55e))
* updated timezone-data ([10064c8](https://github.com/nextcloud-libraries/calendar-js/commit/10064c8919065ba6a927d798806197d96b65ec6f))

### Dependencies

* **deps-dev:** bump @babel/core from 7.21.3 to 7.21.4 ([1218e2c](https://github.com/nextcloud-libraries/calendar-js/commit/1218e2ccfee9da15ba2f5fa797b043aacb5fd30b))
* **deps-dev:** bump @babel/core from 7.21.4 to 7.21.5 ([00756b8](https://github.com/nextcloud-libraries/calendar-js/commit/00756b86ed36b40763c4106d0d45d63dec28b171))
* **deps-dev:** bump @babel/core from 7.21.5 to 7.21.8 ([7ed0479](https://github.com/nextcloud-libraries/calendar-js/commit/7ed0479fde7abc17ca334ce9111918142608f5c7))
* **deps-dev:** bump @rollup/plugin-commonjs from 24.0.1 to 24.1.0 ([4ca0a26](https://github.com/nextcloud-libraries/calendar-js/commit/4ca0a261af72fd6fd20bee63aa612a383152220e))
* **deps-dev:** bump @rollup/plugin-node-resolve from 15.0.1 to 15.0.2 ([5c166dc](https://github.com/nextcloud-libraries/calendar-js/commit/5c166dc648f986ac1f9f011b2589e9d9fae6a705))
* **deps-dev:** bump rollup from 3.20.0 to 3.20.2 ([7a8af2d](https://github.com/nextcloud-libraries/calendar-js/commit/7a8af2da519814e7e9ad929dad5f88d532d16e3d))
* **deps-dev:** bump rollup from 3.20.2 to 3.20.4 ([efca2d6](https://github.com/nextcloud-libraries/calendar-js/commit/efca2d633c5e871f222f6afe5bc7265813cdcc71))
* **deps-dev:** bump rollup from 3.20.4 to 3.21.0 ([0e536d1](https://github.com/nextcloud-libraries/calendar-js/commit/0e536d16a5a05af4c323254910fba95b77f2412a))
* **deps-dev:** bump rollup from 3.21.0 to 3.21.2 ([efc91ef](https://github.com/nextcloud-libraries/calendar-js/commit/efc91ef5bcc9df3cedb3f5b9a1e37703fea9d0d9))
* **deps-dev:** bump rollup from 3.21.2 to 3.21.5 ([c20102f](https://github.com/nextcloud-libraries/calendar-js/commit/c20102f34e45813379620217b8da7f895bb8ac4f))
* **deps:** Downgrade UUID ([b9b093b](https://github.com/nextcloud-libraries/calendar-js/commit/b9b093b9e9173fb0fcc29a719b623e9f249a9ccd))
* **deps:** Downgrade UUID ([d65805b](https://github.com/nextcloud-libraries/calendar-js/commit/d65805b6592ec23eb1b75bf85df156a42447bfd5))

## [5.0.5](https://github.com/nextcloud-libraries/calendar-js/compare/v5.0.4...v5.0.5) (2023-03-27)

### Reverts

* Revert "chore!(deps): Bump uuid from 8.3.2 to 9.0.0" ([2671cda](https://github.com/nextcloud-libraries/calendar-js/commit/2671cda40116632555430271f7147330bc64d84c))

### Dependencies

* **deps-dev:** bump @babel/core from 7.21.0 to 7.21.3 ([b0ef9af](https://github.com/nextcloud-libraries/calendar-js/commit/b0ef9af1ceb986164debd96f160b2a7149114644))
* **deps-dev:** bump rollup from 3.18.0 to 3.19.1 ([d067b48](https://github.com/nextcloud-libraries/calendar-js/commit/d067b48a3a692e2f51cc75bcbf8f1bdfcbef6ad8))
* **deps-dev:** bump rollup from 3.19.1 to 3.20.0 ([50f959e](https://github.com/nextcloud-libraries/calendar-js/commit/50f959ed10432dc335846107700ad983a603cafd))
* **deps:** bump webpack from 5.51.1 to 5.76.1 ([16f6c12](https://github.com/nextcloud-libraries/calendar-js/commit/16f6c12c67286d2783def86a9921132777027591))

## [5.0.4](https://github.com/nextcloud-libraries/calendar-js/compare/v5.0.3...v5.0.4) (2023-03-10)

### Bug Fixes

* adjust RRULE count when forking occurrences ([348c829](https://github.com/nextcloud-libraries/calendar-js/commit/348c829667c77712ab46a27a54ddf85ab05a0a02))
* tasks may return a nullish reference recurrence id ([5d20f29](https://github.com/nextcloud-libraries/calendar-js/commit/5d20f29daed317a74a4338c29d67c9724556563e))

### Dependencies

* **deps-dev:** bump @babel/core from 7.20.12 to 7.21.0 ([74d7a9c](https://github.com/nextcloud-libraries/calendar-js/commit/74d7a9c190f9b56ffb82a169a0d36d500afff474))
* **deps-dev:** bump @babel/core from 7.20.7 to 7.20.12 ([abb51ee](https://github.com/nextcloud-libraries/calendar-js/commit/abb51ee085e9912011ce79bf9835c3c832301ffb))
* **deps-dev:** bump @nextcloud/eslint-config from 7.0.2 to 8.1.5 ([7938e83](https://github.com/nextcloud-libraries/calendar-js/commit/7938e8365ad3a419aa378152b2b7456fe5f35ba7))
* **deps-dev:** bump @nextcloud/eslint-config from 8.1.5 to 8.2.0 ([78db9ad](https://github.com/nextcloud-libraries/calendar-js/commit/78db9ad6a4523ed6e1f18ef7d5ab9da8058b7a57))
* **deps-dev:** bump @nextcloud/eslint-config from 8.2.0 to 8.2.1 ([0492f24](https://github.com/nextcloud-libraries/calendar-js/commit/0492f24fe5f7228ac9f4f913fd13616a19ae5c5c))
* **deps-dev:** bump @rollup/plugin-commonjs from 24.0.0 to 24.0.1 ([5a652f4](https://github.com/nextcloud-libraries/calendar-js/commit/5a652f45c9632b477beddd15aa673d3253667ca2))
* **deps-dev:** bump babel-jest from 29.3.1 to 29.4.1 ([7824829](https://github.com/nextcloud-libraries/calendar-js/commit/78248293463cb35062661e3166cc33e76cbc67ad))
* **deps-dev:** bump babel-jest from 29.4.1 to 29.4.2 ([6f786e9](https://github.com/nextcloud-libraries/calendar-js/commit/6f786e948c72b42f7a0dbcab0de66d044e3dfc5c))
* **deps-dev:** bump babel-jest from 29.4.2 to 29.4.3 ([346d756](https://github.com/nextcloud-libraries/calendar-js/commit/346d75669c56281a50bc69fb0bc7d6d4ace06699))
* **deps-dev:** bump babel-jest from 29.4.3 to 29.5.0 ([dda0464](https://github.com/nextcloud-libraries/calendar-js/commit/dda046443dcef2d7aacc0b99163d69c536595cd3))
* **deps-dev:** bump jest from 29.3.1 to 29.4.1 ([f4b2491](https://github.com/nextcloud-libraries/calendar-js/commit/f4b2491e328fd3bdc3913192c95c5e30140feb18))
* **deps-dev:** bump jest from 29.4.1 to 29.4.2 ([ae7ca57](https://github.com/nextcloud-libraries/calendar-js/commit/ae7ca5719abcea0f5dc7789a23d20d8bd7725d03))
* **deps-dev:** bump jest from 29.4.2 to 29.4.3 ([dfb4a2e](https://github.com/nextcloud-libraries/calendar-js/commit/dfb4a2ea033cf7e85f83488392001735d5ac7e7e))
* **deps-dev:** bump jest from 29.4.3 to 29.5.0 ([0251817](https://github.com/nextcloud-libraries/calendar-js/commit/02518174a34342e1ea2035c3543547c0f2978659))
* **deps-dev:** bump rollup from 2.79.1 to 3.9.1 ([77a2f9e](https://github.com/nextcloud-libraries/calendar-js/commit/77a2f9e7971b8502d5646a317e674e7aed8a6e5e))
* **deps-dev:** bump rollup from 3.10.0 to 3.10.1 ([6b898c8](https://github.com/nextcloud-libraries/calendar-js/commit/6b898c8187c33e6ae1bb3343809f6f212dfa601a))
* **deps-dev:** bump rollup from 3.10.1 to 3.12.0 ([f7138f7](https://github.com/nextcloud-libraries/calendar-js/commit/f7138f74b59a49f7a2ca4883bd7916596dd6d7de))
* **deps-dev:** bump rollup from 3.12.0 to 3.14.0 ([bb9f692](https://github.com/nextcloud-libraries/calendar-js/commit/bb9f692edfb102779c0892bc51f32a2deff8bbbb))
* **deps-dev:** bump rollup from 3.14.0 to 3.15.0 ([207656c](https://github.com/nextcloud-libraries/calendar-js/commit/207656c022b86becd9311b2a0299e0053c75dfef))
* **deps-dev:** bump rollup from 3.15.0 to 3.17.2 ([2f4e26e](https://github.com/nextcloud-libraries/calendar-js/commit/2f4e26e19155cdc8a05575857a5d1a25584e3796))
* **deps-dev:** bump rollup from 3.17.2 to 3.17.3 ([ef1f176](https://github.com/nextcloud-libraries/calendar-js/commit/ef1f176bdd5499a9fc56547c9ea3c37d4a02598f))
* **deps-dev:** bump rollup from 3.17.3 to 3.18.0 ([ee73fe3](https://github.com/nextcloud-libraries/calendar-js/commit/ee73fe315d8dcc82b3fdef8b82f80639f626f873))
* **deps-dev:** bump rollup from 3.9.1 to 3.10.0 ([3d01c44](https://github.com/nextcloud-libraries/calendar-js/commit/3d01c44a32e2b1fe6603436de7d40f764c48aac8))
* **deps:** bump json5 from 2.2.1 to 2.2.3 ([7cbf0de](https://github.com/nextcloud-libraries/calendar-js/commit/7cbf0de1a103b5d0ef5626dd763609cf1bd18c42))

### Miscellaneous Chores

* add npm test:watch script ([dcd6be8](https://github.com/nextcloud-libraries/calendar-js/commit/dcd6be87f6df60f39306a11e6d7ccfcf1a538aec))
* fix imports with missing file extensions ([45b443b](https://github.com/nextcloud-libraries/calendar-js/commit/45b443b87e22fdcc75d3f5e75907054e5201dd29))
* fix infinite recursion in test assertions ([4eec22a](https://github.com/nextcloud-libraries/calendar-js/commit/4eec22a910da0ffd2e34a73f1d791c7fd8b1e2cf))
* npm run lint:fix ([3464184](https://github.com/nextcloud-libraries/calendar-js/commit/3464184ff13ae0e0966a18cd0d0adffc177394d7))

## [5.0.3](https://github.com/nextcloud-libraries/calendar-js/compare/v5.0.2...v5.0.3) (2022-12-28)

### Bug Fixes

* **eslint:** Lower case string type ([e3c8de1](https://github.com/nextcloud-libraries/calendar-js/commit/e3c8de1c20a679fc27d3e1d84f316216fad27aa0))

### Dependencies

* **deps:** Bump release action to v0.1 ([138ea99](https://github.com/nextcloud-libraries/calendar-js/commit/138ea99bbb4d4516b667c13f468469d28f182d7f))

## [5.0.2](https://github.com/nextcloud-libraries/calendar-js/compare/v5.0.1...v5.0.2) (2022-12-28)

### Bug Fixes

* **jsdoc:** Fix casing of boolean types ([ac1a9b6](https://github.com/nextcloud-libraries/calendar-js/commit/ac1a9b6e29785e0f1559a12080154e1dfd506a86))

## [5.0.1](https://github.com/nextcloud-libraries/calendar-js/compare/v5.0.0...v5.0.1) (2022-12-28)

### Bug Fixes

* **jsdoc:** Replace [@returns](https://github.com/returns) with [@return](https://github.com/return) ([16b7af7](https://github.com/nextcloud-libraries/calendar-js/commit/16b7af7497034d58d94505fb099c0cb973532bba))

## [5.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v4.0.0...v5.0.0) (2022-12-28)

### ⚠ BREAKING CHANGES

* Removes the Timezone.toTimezoneComponent() method, which is being used in the Calendar App

Instead of ``timezone.toTimezoneComponent()`` you should use
``TimezoneComponent.fromICALJs(timezone.toICALJs())``.

Signed-off-by: Thomas Citharel <tcit@tcit.fr>

### Bug Fixes

* Avoid circular dependencies between timezone and timezoneComponent ([8838a8d](https://github.com/nextcloud-libraries/calendar-js/commit/8838a8d1a3da8ecb47e7f9b689cc5ce21d3b17b8))

### Dependencies

* **deps:** bump minimist from 1.2.0 to 1.2.7 ([2dada0d](https://github.com/nextcloud-libraries/calendar-js/commit/2dada0dac34f8fd99174205aec66c2190463e61c))

### Miscellaneous Chores

* **licensing:** Replace [@license](https://github.com/license) field with SPDX value ([2d3e4dd](https://github.com/nextcloud-libraries/calendar-js/commit/2d3e4dd7c504561bea09b1880ab0a37d3feb9fb1))

## [4.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v3.1.0...v4.0.0) (2022-12-27)

### ⚠ BREAKING CHANGES

* **deps:** package requires Node 16+ now

Signed-off-by: Christoph Wurst <christoph@winzerhof-wurst.at>

### Features

* **release:** Add release automation ([b228312](https://github.com/nextcloud-libraries/calendar-js/commit/b22831207f128e7ddadbc4e523631886eb476127))

### Dependencies

* **deps-dev:** bump @babel/core from 7.20.5 to 7.20.7 ([e57a35b](https://github.com/nextcloud-libraries/calendar-js/commit/e57a35bae35904d8877bbf43164ed33322d0d943))
* **deps:** Drop support for Node 14 ([5d9084b](https://github.com/nextcloud-libraries/calendar-js/commit/5d9084b2086756b1618656670276479e74264e9f))
* **deps:** Update Dependabot config ([41c1f7c](https://github.com/nextcloud-libraries/calendar-js/commit/41c1f7c378339a4a5f0a326239417ae36703d94d))

### Miscellaneous Chores

* **dev-deps:** Bump jest to v29 ([31dcc81](https://github.com/nextcloud-libraries/calendar-js/commit/31dcc810c870dda66e98ff840a6c2c79cefdedcd))
* **dev-deps:** Drop esdoc ([227c8cd](https://github.com/nextcloud-libraries/calendar-js/commit/227c8cd727e47c077565879d8f15d8f7876b6218))
* Use conventional commits for Dependabot bumps ([c958b94](https://github.com/nextcloud-libraries/calendar-js/commit/c958b94f47d3845e8733c270c07aea1ebf9b2daf))

## [3.1.0](https://github.com/nextcloud-libraries/calendar-js/compare/v3.0.0...v3.1.0) (2022-08-16)

## [3.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v2.0.0...v3.0.0) (2022-01-25)

## [2.0.0](https://github.com/nextcloud-libraries/calendar-js/compare/v1.1.1...v2.0.0) (2021-09-02)

## [1.1.1](https://github.com/nextcloud-libraries/calendar-js/compare/v1.1.0...v1.1.1) (2021-08-10)

## [1.1.0](https://github.com/nextcloud-libraries/calendar-js/compare/v1.0.0...v1.1.0) (2021-07-28)

## 1.0.0 (2021-07-26)
