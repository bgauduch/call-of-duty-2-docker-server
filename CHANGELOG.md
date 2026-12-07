# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [8.2.2](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v8.2.1...v8.2.2) (2026-12-07)


### Miscellaneous

* **deps:** Update Alpine runtime image to v3.25 ([#204](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/204)) ([b7a648d](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/b7a648d348f47fcb13c8326006a98c01e237549b))

## [8.2.1](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v8.2.0...v8.2.1) (2026-11-26)


### Bug Fixes

* drop pgrep -x from HEALTHCHECK so it matches on BusyBox ([#202](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/202)) ([c553bfa](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/c553bfa34c459ba5e83c0e8ed95fb0b781a79c81))

## [8.2.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v8.1.1...v8.2.0) (2026-11-25)


### Features

* add named volume compose override for hosts with bind mount issues ([#199](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/199)) ([3b5ab92](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3b5ab92cd03304fbc0a55fa89ac42eab2cf3ccda))


### Miscellaneous

* **deps:** update actions/download-artifact action to v8.0.2 ([#190](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/190)) ([afc7cd6](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/afc7cd6beb10c295918be9baa425f662613b968f))
* **deps:** update actions/upload-artifact action to v7.0.2 ([#191](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/191)) ([e28b9f1](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e28b9f1444fc831d5b39734adca173d35ce24e7a))
* **deps:** update dependency aquasecurity/trivy to v0.75.0 ([#189](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/189)) ([4b8a293](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/4b8a293f5b24eecc15326bee13f98473ff850b44))
* **deps:** update dependency aquasecurity/trivy to v0.76.0 ([#192](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/192)) ([1ab83e7](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/1ab83e7fb3d0a421e351fb01b7cdec540013a903))
* **deps:** update docker/build-push-action action to v7.4.0 ([#187](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/187)) ([7337a3d](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/7337a3db57520588fb2588ff3c84ea821c17f85d))
* **deps:** update docker/login-action action to v4.7.0 ([#196](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/196)) ([823427b](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/823427bf0822eae87653b64c6127f2b07587415a))
* **deps:** update docker/setup-buildx-action action to v4.4.1 ([#188](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/188)) ([defb289](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/defb289573183708fe93c5a073c213817f43e6b8))
* **deps:** update github/codeql-action action to v4.38.0 ([#184](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/184)) ([500ef0c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/500ef0c0bab9633774cc7668ad31c071463cc408))
* **deps:** update github/codeql-action action to v4.38.2 ([#186](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/186)) ([bd77b88](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/bd77b88f8eea11cba78b49ae8f0201a9a1ed06da))
* **deps:** update github/codeql-action action to v4.39.0 ([#193](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/193)) ([36ee114](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/36ee1147169dd289da3ecf82b0b3ec9214e85b67))

## [8.1.1](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v8.1.0...v8.1.1) (2026-08-31)


### Miscellaneous

* **deps:** update docker/setup-buildx-action action to v4.3.0 ([#180](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/180)) ([e2b165c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e2b165c423b52cf35b2d79a0242fc990f57809a5))
* **deps:** update github/codeql-action action to v4.37.8 ([#179](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/179)) ([16402c5](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/16402c554c9650b577a88f371e8b76cce88053e5))
* **deps:** update github/codeql-action action to v4.37.9 ([#182](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/182)) ([2cc54d1](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/2cc54d1f00f752957d02f15fc6750eb10a3789b4))
* **deps:** update hadolint/hadolint-action action to v3.5.0 ([#183](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/183)) ([74a3331](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/74a3331c8699f5db0aeb95e62448b87268890232))

## [8.1.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v8.0.0...v8.1.0) (2026-08-18)


### Features

* **deps:** Update ibuddieat/zk_libcod to v15 ([#176](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/176)) ([c7ae22f](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/c7ae22f17ed445d12001ee1041da1f03526fe0fc))


### Bug Fixes

* use JSON notation for HEALTHCHECK CMD and bump hadolint-action ([#178](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/178)) ([771dd03](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/771dd034797adb0de8ec1bc8daab355fb14bec75))


### Miscellaneous

* **deps:** update dependency aquasecurity/trivy to v0.73.0 ([#173](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/173)) ([590cb6c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/590cb6c8caa22d9defa9581a82a000c9a81c6b29))
* **deps:** update dependency aquasecurity/trivy to v0.74.0 ([#177](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/177)) ([7540a40](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/7540a40a90ca5424a518530fd2e25232db82198f))
* **deps:** update docker/build-push-action action to v7 ([#168](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/168)) ([c653c73](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/c653c73c7f41b78c2317370e0d4a0e5167357538))
* **deps:** update docker/login-action action to v4 ([#170](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/170)) ([e0b81b8](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e0b81b80ef2c1e42dac1d442fc5573c107bf2a33))
* **deps:** update docker/metadata-action action to v6 ([#171](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/171)) ([7bb9512](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/7bb95125171e5b4763d7271c6fa12f27b220df97))
* **deps:** update docker/setup-buildx-action action to v4 ([#174](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/174)) ([15b6a89](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/15b6a89b9976b0cc3a890bede426702ceebe1a3a))
* **deps:** update github/codeql-action action to v4.37.7 ([#172](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/172)) ([8aca998](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/8aca99885e02afa2d9ac24f9883d7b299d99c794))
* **deps:** update googleapis/release-please-action action to v5 ([#175](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/175)) ([ed6ca16](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/ed6ca16e0bd01b3bd938af310079e4bdd7a8a1d2))

## [8.0.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v7.0.0...v8.0.0) (2026-08-01)


### ⚠ BREAKING CHANGES

* Default LIBCOD_TYPE changed from "voron" to "ibuddieat". Users relying on implicit defaults will now get ibuddieat variant. To continue using voron, explicitly set build arg: `docker build --build-arg LIBCOD_TYPE=voron ...`

### Features

* **deps:** migrate to Renovate-only dependency management with auto-merge ([47b51a9](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/47b51a9f9ecb5db9994b8cdaade30e0ed92a7e07))
* improve Docker best practices and ibuddieat as default ([095a741](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/095a741ad5e8338043a8bd57cd03ef9f401cccc1))


### Bug Fixes

* **ci:** pin Trivy scanner to a published release version ([c6b894a](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/c6b894af171cd396d301c4948d4f50891573d55d))


### Documentation

* scope CI badges to main branch only ([6be38a1](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/6be38a135464ee62ab851f0021f1d3fa3b278c5b))
* use modern workflow-file badge URLs scoped to main ([ed7b3d1](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/ed7b3d1e1997d1a38b76ab5ecc49be3ee42a197e))


### Miscellaneous

* **deps:** update actions/checkout action to v5 ([4c0ab5e](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/4c0ab5ede67654a2704562914c508a9a356725df))
* **deps:** update actions/checkout action to v7 ([#164](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/164)) ([f9f8a82](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/f9f8a82a8e41e72cc43b207d9137e07574b88d38))
* **deps:** update actions/upload-artifact action to v4.6.2 ([840e853](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/840e85384eccfdbdbfe1c3ba10427c2f0fe0650e))
* **deps:** Update Alpine runtime image to v3.24 ([#153](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/153)) ([3b7cb4c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3b7cb4c45de4891c0d49e55b352431968f278d1a))
* **deps:** update aquasecurity/trivy-action action to v0.36.0 ([#157](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/157)) ([e0cdc34](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e0cdc34ffd6ba7ab79f9be473d95825909395f0e))
* **deps:** update docker/build-push-action action to v6.19.2 ([#158](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/158)) ([a1d8f63](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/a1d8f635aaacefda67ccf1b7a3d8c9151faca63a))
* **deps:** update docker/login-action action to v3.7.0 ([#156](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/156)) ([1290453](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/129045387e471b0823e4d837c776bfbae18daff1))
* **deps:** update docker/metadata-action action to v5.10.0 ([#152](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/152)) ([3b7fe85](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3b7fe85d5b2e11afaf5d84330c9dcf791d2dcc37))
* **deps:** update docker/metadata-action action to v5.8.0 ([8d15511](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/8d155112e3d92ff4a641e9f246ce837633277090))
* **deps:** update docker/metadata-action action to v5.9.0 ([5f9993f](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/5f9993f8e0667ae7267221e6c37636683e4c61ef))
* **deps:** update docker/setup-buildx-action action to v3.12.0 ([#155](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/155)) ([0c07d05](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/0c07d05c4e40b2242b5d8c64d1933f7c7acdc18f))
* **deps:** update github artifact actions ([7bfcaee](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/7bfcaeef82fa521caacd12c5e4916fcc5e4b0980))
* **deps:** update github artifact actions (major) ([#154](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/154)) ([4690b0c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/4690b0cc58dad9caeb1d9f785afdb44cabf8b158))
* **deps:** update github/codeql-action action to v3.31.2 ([c3972ea](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/c3972ea19f663305999b82deb478f0c5fffebaec))
* **deps:** update github/codeql-action action to v4 ([743d4af](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/743d4afd937e22b2557d3e8123ccba89d8b25587))
* **deps:** update github/codeql-action action to v4.37.4 ([#149](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/149)) ([c789f0b](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/c789f0bab0c1e917902f183b8c03e4ba5e056f84))
* **deps:** update googleapis/release-please-action action to v4.4.0 ([f7ef2d0](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/f7ef2d03b3deb3fcda87f64b131ea456f0edf3a4))
* **deps:** update googleapis/release-please-action action to v4.4.1 ([fd948db](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/fd948dbfc54a22b111a0a737990e9cc5a639aac1))
* **deps:** update peter-evans/dockerhub-description action to v4.0.2 ([e7a4c57](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e7a4c57a2584a8ea59e7ee238f0ef866684df54a))
* **deps:** update peter-evans/dockerhub-description action to v5 ([066bc37](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/066bc37e9033306d95ea243bbe9902125d7aaa95))

## [7.0.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v6.0.0...v7.0.0) (2025-10-22)


### ⚠ BREAKING CHANGES

* Docker image tagging strategy now includes libcod library type to distinguish between voron and ibuddieat variants. Users must update their image references.
* The variant configuration schema now requires a libcod_type field for each variant. CI/CD workflows must pass LIBCOD_TYPE as a build argument. Existing Docker builds without LIBCOD_TYPE will use the default 'voron' library, maintaining backward compatibility for end users, but CI/CD pipelines and custom build scripts must be updated.

### Features

* add support for multiple libcod libraries ([dc647fa](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/dc647fad2762156ea471bdc3d30df4e0fd720df1))
* include libcod_type in Docker image tags and CI/CD pipeline ([3b660fc](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3b660fca7a0ef9d54cf6814859e0bbdcff947267))
* pin libcod library versions for reproducible builds ([979206c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/979206c56fb1269d2f99ec95e6536e1c5b937628))


### Documentation

* document default build arguments and fix COD2_VERSION format ([1180b05](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/1180b05696908778a1d0d21e8112c07cce911d2b))


### Miscellaneous

* remove useless netcat dependencies, leftover from previous HEALTHCHECK ([13c9dc2](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/13c9dc2d126406bb0227a2022d3e39019c9bb8ce))

## [6.0.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v5.1.0...v6.0.0) (2025-10-22)


### ⚠ BREAKING CHANGES

* Default branch changed from master to main. Update any external references or automations that reference the master branch.
* The monolithic lint-build-push workflow has been replaced with modular workflows (lint.yml, build-test.yml, push-release.yml). Users relying on the old workflow file or specific job names in their automation must update to reference the new workflow structure.

### Features

* Add automated release management with Release Please ([#109](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/109)) ([6fd79ee](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/6fd79ee72e9e14282d67076aaa9bef8130be88b6))
* add automatic Docker Hub README sync ([#125](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/125)) ([db72cc2](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/db72cc2fd817ee45b184f5db612df1472a396b3a))
* Enhance CI/CD security and add automated dependency updates ([#101](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/101)) ([d7fce75](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/d7fce75d18ee1c130f47f2a3a5e12830c6d04b9c))
* Improve repository infrastructure and security ([#97](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/97)) ([929ca62](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/929ca62bbe17b020c0c9f28e5d1022be8ae1fc65))
* Refactor GitHub Actions into modular workflows with comprehensive testing ([#111](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/111)) ([2f0428c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/2f0428c5ecc3462dcd99cde1178799736c84fc1a))


### Bug Fixes

* Add release trigger to build-test workflow ([#113](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/113)) ([dd5d814](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/dd5d814d6eb7eb7dc7e3b6bd02efcc203488a679))
* Address critical security vulnerabilities in container setup ([#98](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/98)) ([7b704e8](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/7b704e89b0f404dfcebfc291332ec2a2cfa93380))
* enable release-please to trigger build-test-push workflow ([#124](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/124)) ([28ffc84](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/28ffc84692a0c0a60f572d8b6fc1a88865556cfa))
* prevent Docker semver tag overwrite across variants on release ([e126100](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e12610035169cf4f495c1b748e8f28a753473020))


### Documentation

* Add CHANGELOG, CODE_OF_CONDUCT, and enhance documentation governance ([#107](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/107)) ([31b5779](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/31b5779e00d03451f117c02370da7d81d7721ee7))


### Miscellaneous

* **deps:** bump docker/build-push-action from 6.9.0 to 6.18.0 ([#119](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/119)) ([e287448](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e28744837bf5ad2a7782578f73acaa574b2e8843))
* **deps:** bump googleapis/release-please-action from 4.1.3 to 4.3.0 ([#120](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/120)) ([d60f609](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/d60f609af42ff64410a4a5954952505ab94f9282))
* **deps:** update actions/checkout digest to 11bd719 ([#115](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/115)) ([2ab4f18](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/2ab4f188c0a3a48c7f8fcbd2e282a08731085646))
* **deps:** update actions/download-artifact action to v5 ([#91](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/91)) ([6e5e821](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/6e5e8216ed7b137480746ca430bcb33543c13c8e))
* **deps:** update actions/upload-artifact digest to 6f51ac0 ([#116](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/116)) ([3d818de](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3d818de86c9ab9ab7b9100fc7581e2ac4e8282f6))
* **deps:** update github/codeql-action digest to 48ab28a ([#117](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/117)) ([b504f3a](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/b504f3a16c2294c385fb5134445f2716a0b629df))
* **deps:** update plexsystems/container-structure-test-action digest to c0a028a ([#118](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/118)) ([b9f8a77](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/b9f8a77acdb2f9a1069b79dad2ab9e1b7e8d3f3b))
* Improve repository hygiene with .gitattributes and fix .gitignore ([#108](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/108)) ([f180872](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/f1808723635ce53f5b66f51c33d631efaf9b9ebf))
* **master:** release 4.3.0 ([#110](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/110)) ([2991d53](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/2991d532874991c60bd53c3f8639f33bb29a2d80))
* **master:** release 5.0.0 ([#112](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/112)) ([55c89cd](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/55c89cde38201642d11fc6b43bb1526acdb411e1))
* **master:** release 5.0.1 ([#114](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/114)) ([0c6dbff](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/0c6dbfff4078ec673fe0c7cc9a52e5a29d72825e))
* **master:** release 5.0.2 ([#122](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/122)) ([9962fb4](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/9962fb49cd39a79be4c02e8a33382a241153e638))
* **master:** release 5.0.3 ([#123](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/123)) ([4734ea6](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/4734ea644a6aa9bceb0bc385943022f8f8d66acf))
* **master:** release 5.1.0 ([#126](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/126)) ([3d3c310](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3d3c31017235f09d7e4bff000cb1f485bf43e8ff))
* migrate default branch from master to main ([8bee2cb](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/8bee2cb365293710b6d428016bd8eed93578a80d))
* Update CHANGELOG for v4.2.0 release ([55b734a](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/55b734a90761802167457a044029bbf96b3f48ad))


### Code Refactoring

* Improve Docker configuration following best practices ([#100](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/100)) ([ae60d17](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/ae60d17b6f39ef5ad5668bafc68c3cd6f2143d65))
* Simplify workflows and minimize code duplication ([#121](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/121)) ([5a9ed90](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/5a9ed90a85f52a23e479db8f6524f9db95f707ba))

## [5.1.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v5.0.3...v5.1.0) (2025-10-21)


### Features

* add automatic Docker Hub README sync ([#125](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/125)) ([7211989](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/7211989871119cf20e16700a0ad65eb15ffc6b13))

## [5.0.3](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v5.0.2...v5.0.3) (2025-10-21)


### Bug Fixes

* enable release-please to trigger build-test-push workflow ([#124](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/124)) ([28ffc84](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/28ffc84692a0c0a60f572d8b6fc1a88865556cfa))


### Miscellaneous

* **deps:** bump docker/build-push-action from 6.9.0 to 6.18.0 ([#119](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/119)) ([e287448](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/e28744837bf5ad2a7782578f73acaa574b2e8843))
* **deps:** bump googleapis/release-please-action from 4.1.3 to 4.3.0 ([#120](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/120)) ([d60f609](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/d60f609af42ff64410a4a5954952505ab94f9282))
* **deps:** update actions/checkout digest to 11bd719 ([#115](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/115)) ([2ab4f18](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/2ab4f188c0a3a48c7f8fcbd2e282a08731085646))
* **deps:** update actions/upload-artifact digest to 6f51ac0 ([#116](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/116)) ([3d818de](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/3d818de86c9ab9ab7b9100fc7581e2ac4e8282f6))
* **deps:** update github/codeql-action digest to 48ab28a ([#117](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/117)) ([b504f3a](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/b504f3a16c2294c385fb5134445f2716a0b629df))
* **deps:** update plexsystems/container-structure-test-action digest to c0a028a ([#118](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/118)) ([b9f8a77](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/b9f8a77acdb2f9a1069b79dad2ab9e1b7e8d3f3b))

## [5.0.2](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v5.0.1...v5.0.2) (2025-10-21)


### Code Refactoring

* Simplify workflows and minimize code duplication ([#121](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/121)) ([5a9ed90](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/5a9ed90a85f52a23e479db8f6524f9db95f707ba))

## [5.0.1](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v5.0.0...v5.0.1) (2025-10-19)


### Bug Fixes

* Add release trigger to build-test workflow ([#113](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/113)) ([dd5d814](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/dd5d814d6eb7eb7dc7e3b6bd02efcc203488a679))

## [5.0.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v4.3.0...v5.0.0) (2025-10-19)


### ⚠ BREAKING CHANGES

* The monolithic lint-build-push workflow has been replaced with modular workflows (lint.yml, build-test.yml, push-release.yml). Users relying on the old workflow file or specific job names in their automation must update to reference the new workflow structure.

### Features

* Refactor GitHub Actions into modular workflows with comprehensive testing ([#111](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/111)) ([2f0428c](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/2f0428c5ecc3462dcd99cde1178799736c84fc1a))

## [4.3.0](https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v4.2.0...v4.3.0) (2025-10-18)


### Features

* Add automated release management with Release Please ([#109](https://github.com/bgauduch/call-of-duty-2-docker-server/issues/109)) ([6fd79ee](https://github.com/bgauduch/call-of-duty-2-docker-server/commit/6fd79ee72e9e14282d67076aaa9bef8130be88b6))

## [Unreleased]

## [4.2.0] - 2025-10-18

### Added
- CHANGELOG.md to track version history following Keep a Changelog format
- CODE_OF_CONDUCT.md based on Contributor Covenant v2.0
- CLAUDE.md configuration file for AI assistant guidance
- .gitattributes for consistent line endings across platforms
- Comprehensive versioning and tagging strategy documentation in CONTRIBUTING.md
- OCI standard image labels in Dockerfile
- Dependabot configuration for automated dependency updates
- ShellCheck linting for shell scripts in CI pipeline

### Changed
- Removed deprecated `version` field from docker-compose files (V2 specification)
- Updated LICENSE copyright year to 2015-2025 with full name
- Pinned all GitHub Actions to SHA commits with version comments for supply chain security
- Switched to official hadolint/hadolint-action for Dockerfile linting
- Replaced manual docker login with official docker/login-action in CI workflow
- Enhanced CONTRIBUTING.md with detailed versioning strategy and tag lifecycle documentation

### Fixed
- Replaced hardcoded container names with docker-compose commands in dev scripts
- Fixed .gitignore typo: .DS_store → .DS_Store (case-sensitive)
- Fixed .gitignore comment typo: exlude → exclude

## [4.1.0] - 2025-01-17

### Added
- SECURITY.md with comprehensive security policy and vulnerability reporting guidelines
- Non-root user execution in container (UID/GID 1000)
- Detailed development script documentation in CONTRIBUTING.md
- CI/CD security improvements with SHA-pinned GitHub Actions
- ShellCheck linting for shell scripts in CI pipeline
- Dependabot configuration for automated dependency updates
- OCI standard image labels in Dockerfile

### Changed
- Removed deprecated `version` field from docker-compose files (V2 specification)
- Enhanced README.md with links to SECURITY.md and CONTRIBUTING.md
- Switched to official hadolint/hadolint-action for Dockerfile linting
- Replaced manual docker login with official docker/login-action

### Fixed
- Undefined TMPDIR variable in Dockerfile build stage
- Security vulnerabilities related to root user execution

### Note
- Adopted `v` prefix for version tags (v4.1.0) as industry standard

## [4.0] - 2024-03-15

### Added
- Repository infrastructure improvements
- Enhanced security measures

## [3.1] - 2022-08-01

### Changed
- Updated Alpine base image to 3.16.0

## [3.0] - 2021-12-01

### Changed
- Major version update with infrastructure improvements

## [2.1] - 2021-08-01

### Changed
- Updated dependencies and base images

## [2.0] - 2021-06-01

### Changed
- Major version update with significant improvements

## [1.0] - 2015-01-01

### Added
- Initial release of Call of Duty 2 Docker Server
- Multi-stage Docker build with Debian and Alpine
- Support for multiple CoD2 server versions (1.0, 1.2, 1.3)
- Support for various server binary types (cracked, nodelay, va, loc)
- LibCOD integration with MySQL support
- Docker Compose configuration
- Development helper scripts
- Basic documentation

[Unreleased]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v4.2.0...HEAD
[4.2.0]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v4.1...v4.2.0
[4.1.0]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/4.0...v4.1
[4.0]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/3.1...4.0
[3.1]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/3.0...3.1
[3.0]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/2.1...3.0
[2.1]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/2.0...2.1
[2.0]: https://github.com/bgauduch/call-of-duty-2-docker-server/compare/v1.0...2.0
[1.0]: https://github.com/bgauduch/call-of-duty-2-docker-server/releases/tag/v1.0
