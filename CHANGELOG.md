## [1.7.28](https://github.com/roadiz/rozier/compare/1.7.27...1.7.28) (2026-12-22)


### Bug Fixes

* Messages and tooltips show plain text, as well as form errors, field group tabs, drawer labels and map marker names
* Labels and settings of the JavaScript configuration are escaped for JavaScript, `maps_style` and `maps_default_location` must be valid JSON
* `main_color`, node-type and tag colors are only printed when they are CSS colors
* `dashboard_iframe` setting only displays iframes, scripts are dropped

## [1.7.26](https://github.com/roadiz/rozier/compare/1.7.25...1.7.26) (2024-07-29)


### Bug Fixes

* Removed deadcode and lint php files ([45cacd9](https://github.com/roadiz/rozier/commit/45cacd967b29c10b8ce9653fe309bdc9f40729b0))
* **Style:** Fixed explorer drawer item style to allow long titles and breadcrumbs ([d0e57c4](https://github.com/roadiz/rozier/commit/d0e57c422e4ee6bd6215578ce46ae20a93e5fa56))

## [1.7.25](https://github.com/roadiz/rozier/compare/1.7.24...1.7.25) (2024-07-09)


### Bug Fixes

* Enforce iterable value in Twig drawer template (single-valued relationships) ([743938b](https://github.com/roadiz/rozier/commit/743938be496d6d5f3918f7585a69d959047fd76c))

## [1.7.24 (2023-07-31)](https://github.com/roadiz/rozier/compare/1.7.23...1.7.24)


### Bug Fixes

* **AjaxNodeTreeController:** Handles not number translationId ([224ee5b](https://github.com/roadiz/rozier/commit/224ee5b8f149a804ecf07d031efa5a9549c900dd))

## [1.7.23 (2023-07-31)](https://github.com/roadiz/rozier/compare/1.7.22...1.7.23)


### Bug Fixes

* **data-translation-id:** Do not parseInt on non-existant data-attr ([b9fb6cd](https://github.com/roadiz/rozier/commit/b9fb6cd51bab85feb2b972b9d1e2a4698688d85a))

## [1.7.22 (2023-07-31)](https://github.com/roadiz/rozier/compare/1.7.21...1.7.22)


### Bug Fixes

* nodesTreeAjax wrong config ([0e9bdfa](https://github.com/roadiz/rozier/commit/0e9bdfa68b78f3cf8b3062c9158c2c640be62150))

## [1.7.21 (2023-07-31)](https://github.com/roadiz/rozier/compare/1.7.20...1.7.21)


### Bug Fixes

* **AjaxNodeTree:** Removed translationId from path ([5e4000a](https://github.com/roadiz/rozier/commit/5e4000a5d53059150b9e257da66bc8a87ca69afa))

## [1.7.20 (2023-07-19)](https://github.com/roadiz/rozier/compare/1.7.19...1.7.20)


### Bug Fixes

* **Search:** Fixed node advanced search using `__node__` prefix ([4728156](https://github.com/roadiz/rozier/commit/472815639dd9933990fc1af3a914e46ced53cdf3))

## [1.7.19 (2023-07-18)](https://github.com/roadiz/rozier/compare/1.7.18...1.7.19)


### Bug Fixes

* (Back-ported) Wrap Drawers to fix multi-tab node-source edit page issue when field descriptions. ([f5803fe](https://github.com/roadiz/rozier/commit/f5803fe8f128e5e5a0fb4ac57be63f80f08b00c8))

## [1.7.18 (2023-06-21)](https://github.com/roadiz/rozier/compare/1.7.17...1.7.18)


### Bug Fixes

* Improved `AjaxNodesExplorerController` sorting array ([01abe3e](https://github.com/roadiz/rozier/commit/01abe3eb9564a9b34a06de022ba644911d8067c0))

## 1.7.17 (2022-09-30)

### Features

* **Translations:** Let user chose source and destination translations for nodes-sources ([e831f3b](https://github.com/roadiz/rozier/commit/e831f3b8cd1e6ebf46015d8cae81842c518c22bb))

## 1.7.16 (2022-06-22)

### Bug Fixes

* Display always all translations for backend users, not only available ones ([fd4f44d](https://github.com/roadiz/rozier/commit/fd4f44d6c830887d31233aee5bbacb532cf2ceec))

## 1.7.14 (2022-06-02)

### Features

* Allow multiple email comma-separated in CustomFormType ([a98fa8e](https://github.com/roadiz/rozier/commit/a98fa8ee6b7d314175aa04b673371ccf79734bcb))

## 1.7.13 (2022-06-02)

### Bug Fixes

* Fixed input[type=datetime-local] style ([b04d426](https://github.com/roadiz/rozier/commit/b04d4269cf4f939da4440e0142ce7cadc054ac59))

## 1.7.12 (2022-05-25)

### Bug Fixes

* Non required CustomForm closeDate form ([5a58ee8](https://github.com/roadiz/rozier/commit/5a58ee869c1ad870cbe1befa3c35df86e3b81a8f))

## 1.7.11 (2022-04-12)

### Bug Fixes

* Use :not(:placeholder-shown):invalid instead of :invalid ([7f8bace](https://github.com/roadiz/rozier/commit/7f8bacec4064a5c7f2cd5b66c1f9b79a7841d389))

## 1.7.10 (2022-04-07)

### Bug Fixes

* Fixed nodetree style when nodes has tags ([badddb1](https://github.com/roadiz/rozier/commit/badddb1476a47253c8bd6c5e79260ae63ab9e4c4))

## 1.7.9 (2022-03-29)

### Features

* Styled invalid state for inputs ([956d12a](https://github.com/roadiz/rozier/commit/956d12a32f95aef4afd3125d79473f5ee57b9cdb))

## 1.7.8 (2022-03-29)

### Bug Fixes

* Remove user group form was not handled ([efc55aa](https://github.com/roadiz/rozier/commit/efc55aa4725def7a1c7ae377bfbd8936f6c9a1bb))

## 1.7.7 (2022-03-24)

### Features

* Dispatch UserJoinedGroupEvent and UserLeavedGroupEvent ([e895e3c](https://github.com/roadiz/rozier/commit/e895e3cc827f46704b5e0c420d9c8d1706484510))

