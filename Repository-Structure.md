## Structure of the `frontity` repository

The [official repository of Frontity](https://github.com/frontity/frontity) is a monorepo multipackage (managed with [`lerna`](https://github.com/lerna/lerna)). This means it contains several NPM packages that can be published individually but managed as a group.

```
├── packages
│   ├── amp
│   ├── analytics
│   ├── babel-plugin-frontity
│   ├── components
│   ├── comscore-analytics
│   ├── connect
│   ├── core
│   ├── create-frontity
│   ├── error
│   ├── file-settings
│   ├── frontity
│   ├── google-ad-manager
│   ├── google-analytics
│   ├── google-tag-manager-analytics
│   ├── head-tags
│   ├── hooks
│   ├── html2react
│   ├── mars-theme
│   ├── router
│   ├── smart-adserver
│   ├── source
│   ├── tiny-router
│   ├── twentytwenty-theme
│   ├── type-declarations
│   ├── types
│   ├── wp-comments
│   ├── wp-source
│   └── yoast
├── projects
│   ├── mars-theme
│   ├── mars-theme-ts
│   └── twentytwenty-theme
├── coverage
│   ├── ...
├── e2e
│   ├── e2e.js
│   ├── selenium
│   ├── ...
├── lerna.json
├── ...
├── package.json
└── tsconfig.json
```

The most relevant folder of this repository is **the `packages` folder that contains all Frontity packages**.

The `projects` folder contains a set of projects created for development purposes usually used to test the packages.

The `e2e` folder contains the End-To-End Tests (UI Tests) that start both a Frontity server and a WordPress server, along with a browser to test the behaviour of packages in real Frontity projects.


## The `packages` folder

Frontity projects are built around the idea of [packages](https://api.frontity.org/frontity-packages) that encapsulates logic that can be reused across projects. Frontity packages may be considered as the equivalent of WordPress plugins. They're the ingredients of the final Frontity project.

A Frontity project is basically the sum of the [Core package](https://api.frontity.org/frontity-packages/core-package) plus a [Theme package](https://api.frontity.org/frontity-themes) plus a selection of [Features packages](https://api.frontity.org/frontity-packages/features-packages). We can also use [Collections packages](https://api.frontity.org/frontity-packages/collections-packages) to help us speed up the development of our Frontity project

The [`packages`](https://github.com/frontity/frontity/tree/dev/packages) folder of [the `frontity` repository](https://github.com/frontity/frontity) contains the code of these packages and their dependencies. 

| Path   | Package   | Category | Description |
| ------ | -------------- | ----------- | ---- |
| [`/packages/amp`](https://github.com/frontity/frontity/tree/dev/packages/amp) | [`@frontity/amp`](https://www.npmjs.com/package/@frontity/amp) | AMP Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  The Frontity package for AMP <br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/t/amp-package/388) [![Version](https://img.shields.io/npm/v/@frontity/amp.svg)](https://www.npmjs.com/package/@frontity/amp) |
| [`/packages/analytics`](https://github.com/frontity/frontity/tree/dev/packages/analytics) | [`@frontity/analytics`](https://www.npmjs.com/package/@frontity/analytics) | Analytics Types  | Base types and actions to build analytics packages for Frontity <br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/analytics) [![Version](https://img.shields.io/npm/v/@frontity/analytics.svg)](https://www.npmjs.com/package/@frontity/analytics) |
| [`/packages/babel-plugin-frontity`](https://github.com/frontity/frontity/tree/dev/packages/babel-plugin-frontity) | [`babel-plugin-frontity`](https://www.npmjs.com/package/babel-plugin-frontity) | Frontity Core  |  Babel Plugin for Frontity<br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/babel-plugin-frontit)  [![Version](https://img.shields.io/npm/v/babel-plugin-frontity.svg)](https://www.npmjs.com/package/babel-plugin-frontity) |
| [`/packages/components`](https://github.com/frontity/frontity/tree/dev/packages/components) | [`@frontity/components`](https://www.npmjs.com/package/@frontity/components) | Collection <br/> ![](https://img.shields.io/badge/COLLECTION-F4E285.svg) |  Collection of React components for Frontity<br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/components)  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/collections-packages/components)  [![Version](https://img.shields.io/npm/v/@frontity/components.svg)](https://www.npmjs.com/package/@frontity/components) |
| [`/packages/comscore-analytics`](https://github.com/frontity/frontity/tree/dev/packages/comscore-analytics) | [`@frontity/comscore-analytics`](https://www.npmjs.com/package/@frontity/comscore-analytics) | Analytics Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  Comscore Analytics package for Frontity <br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/comscore-analytics)  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/analytics/comscore-analytics) [![Version](https://img.shields.io/npm/v/@frontity/comscore-analytics.svg)](https://www.npmjs.com/package/@frontity/comscore-analytics) |
| [`/packages/connect`](https://github.com/frontity/frontity/tree/dev/packages/connect) | [`@frontity/connect`](https://www.npmjs.com/package/@frontity/connect) |  Frontity Core  | The state manager of Frontity. Similar to MobX but much more lightweight because it's based on ES6 proxies. <br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/connect)  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/core-package/frontity#connect) [![Version](https://img.shields.io/npm/v/@frontity/connect.svg)](https://www.npmjs.com/package/@frontity/connect) |
| [`/packages/core`](https://github.com/frontity/frontity/tree/dev/packages/core) | [`@frontity/core`](https://www.npmjs.com/package/@frontity/connect) | Frontity Core |  The core package of the Frontity framework. <br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/connect)  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/core-package/frontity#connect) [![Version](https://img.shields.io/npm/v/@frontity/core.svg)](https://www.npmjs.com/package/@frontity/core) |
| [`/packages/create-frontity`](https://github.com/frontity/frontity/tree/dev/packages/create-frontity) | [`create-frontity`](https://www.npmjs.com/package/create-frontity) | Frontity Core  |  Frontity package to use npm init instead of npx. <br/>  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-cli/create-commands/create) [![Version](https://img.shields.io/npm/v/create-frontity.svg)](https://www.npmjs.com/package/create-frontity) |
| [`/packages/error`](https://github.com/frontity/frontity/tree/dev/packages/error) | [`@frontity/error`](https://www.npmjs.com/package/@frontity/error) | Frontity Core  |  Frontity errors and warnings". <br/> [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/error)  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/core-package/frontity#error-and-warn) [![Version](https://img.shields.io/npm/v/@frontity/error.svg)](https://www.npmjs.com/package/@frontity/error) |
| [`/packages/file-settings`](https://github.com/frontity/frontity/tree/dev/packages/file-settings) | [`@frontity/file-settings`](https://www.npmjs.com/package/@frontity/file-settings) | Frontity Core |  A settings package for Frontity that uses a `frontity.settings.js` file. <br/>  [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://docs.frontity.org/learning-frontity/settings) [![Version](https://img.shields.io/npm/v/@frontity/file-settings.svg)](https://www.npmjs.com/package/@frontity/file-settings)  |
| [`/packages/frontity`](https://github.com/frontity/frontity/tree/dev/packages/frontity) | [`frontity`](https://www.npmjs.com/package/frontity) | Frontity Core <br/> ![](https://img.shields.io/badge/CORE-black.svg) |  Frontity cli and entry point to other packages. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/frontity) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/core-package/frontity) [![Version](https://img.shields.io/npm/v/frontity.svg)](https://www.npmjs.com/package/frontity)  |
| [`/packages/google-ad-manager`](https://github.com/frontity/frontity/tree/dev/packages/google-ad-manager) | [`@frontity/google-ad-manager`](https://www.npmjs.com/package/@frontity/google-ad-manager) | Ads Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg)|  Integrate your Frontity site with Google Ad Manager. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/t/google-ad-manager/1587) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/google-ad-manager) [![Version](https://img.shields.io/npm/v/@frontity/google-ad-manager.svg)](https://www.npmjs.com/package/@frontity/google-ad-manager)  |
| [`/packages/google-analytics`](https://github.com/frontity/frontity/tree/dev/packages/google-analytics) | [`@frontity/google-analytics`](https://www.npmjs.com/package/@frontity/google-analytics) | Analytics Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  Analytics package to use Google Analytics with Frontity. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/google-analytics) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/analytics/google-analytics) [![Version](https://img.shields.io/npm/v/@frontity/google-analytics.svg)](https://www.npmjs.com/package/@frontity/google-analytics)  |
| [`/packages/google-tag-manager-analytics`](https://github.com/frontity/frontity/tree/dev/packages/google-tag-manager-analytics) | [`@frontity/google-tag-manager-analytics`](https://www.npmjs.com/package/@frontity/google-tag-manager-analytics) | Analytics Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  Analytics package to use Google Tag Manager with Frontity. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/google-tag-manager) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/analytics/google-tag-manager-analytics) [![Version](https://img.shields.io/npm/v/@frontity/google-tag-manager-analytics.svg)](https://www.npmjs.com/package/@frontity/google-tag-manager-analytics)  |
| [`/packages/head-tags`](https://github.com/frontity/frontity/tree/dev/packages/head-tags) | [`@frontity/head-tags`](https://www.npmjs.com/package/@frontity/head-tags) | SEO Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg)|  Integrate your Frontity site with REST API - Head Tags by Frontity. <br/> [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/head-tags) [![Version](https://img.shields.io/npm/v/@frontity/head-tags.svg)](https://www.npmjs.com/package/@frontity/head-tags)  |
| [`/packages/hooks`](https://github.com/frontity/frontity/tree/dev/packages/hooks) | [`@frontity/hooks`](https://www.npmjs.com/package/@frontity/hooks) | Collection <br/> ![](https://img.shields.io/badge/COLLECTION-F4E285.svg) |  Collection of React hooks for Frontity. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/hooks) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/collections-packages/hooks) [![Version](https://img.shields.io/npm/v/@frontity/hooks.svg)](https://www.npmjs.com/package/@frontity/hooks)  |
| [`/packages/html2react`](https://github.com/frontity/frontity/tree/dev/packages/html2react) | [`@frontity/html2react`](https://www.npmjs.com/package/@frontity/html2react) | Render Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) | HTML to React converter for Frontity. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/html2react) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/html2react) [![Version](https://img.shields.io/npm/v/@frontity/html2react.svg)](https://www.npmjs.com/package/@frontity/html2react)  |
| [`/packages/mars-theme`](https://github.com/frontity/frontity/tree/dev/packages/mars-theme) | [`@frontity/mars-theme`](https://www.npmjs.com/package/@frontity/mars-theme) | Theme Package <br/> ![](https://img.shields.io/badge/THEME-BC4B51.svg) | A starter theme for Frontity. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/mars-theme) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-themes/frontity-mars-theme) [![Version](https://img.shields.io/npm/v/@frontity/mars-theme.svg)](https://www.npmjs.com/package/@frontity/mars-theme)  |
| [`/packages/router`](https://github.com/frontity/frontity/tree/dev/packages/router) | [`@frontity/router`](https://www.npmjs.com/package/@frontity/router) | Router Types | Types for the Frontity router namespace. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/router) [![Version](https://img.shields.io/npm/v/@frontity/router.svg)](https://www.npmjs.com/package/@frontity/router)  |
| [`/packages/smart-adserver`](https://github.com/frontity/frontity/tree/dev/packages/smart-adserver) | [`@frontity/smart-adserver`](https://www.npmjs.com/package/@frontity/smart-adserver) | Ads Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) | Integrate your Frontity site with Smart Adserver. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/t/smart-adserver/1586) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/smart-ads) [![Version](https://img.shields.io/npm/v/@frontity/smart-adserver.svg)](https://www.npmjs.com/package/@frontity/smart-adserver)  |
| [`/packages/source`](https://github.com/frontity/frontity/tree/dev/packages/source) | [`@frontity/source`](https://www.npmjs.com/package/@frontity/source) | Source Types | Types for the Frontity source namespace. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/source) [![Version](https://img.shields.io/npm/v/@frontity/source.svg)](https://www.npmjs.com/package/@frontity/source)  |
| [`/packages/tiny-router`](https://github.com/frontity/frontity/tree/dev/packages/tiny-router) | [`@frontity/tiny-router`](https://www.npmjs.com/package/@frontity/tiny-router) | Router Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) | Tiny router for Frontity projects. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/tiny-router) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/tiny-router)  [![Version](https://img.shields.io/npm/v/@frontity/tiny-router.svg)](https://www.npmjs.com/package/@frontity/tiny-router)  |
| [`/packages/twentytwenty-theme`](https://github.com/frontity/frontity/tree/dev/packages/twentytwenty-theme) | [`@frontity/twentytwenty-theme`](https://www.npmjs.com/package/@frontity/twentytwenty-theme) | Theme Package <br/> ![](https://img.shields.io/badge/THEME-BC4B51.svg) |  The WordPress Twenty Twenty starter theme for Frontity. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/twentytwenty-theme) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-themes/frontity-twentytwenty-theme) [![Version](https://img.shields.io/npm/v/@frontity/twentytwenty-theme.svg)](https://www.npmjs.com/package/@frontity/twentytwenty-theme)  |
| [`/packages/type-declarations`](https://github.com/frontity/frontity/tree/dev/packages/type-declarations) | [`@frontity/type-declarations`](https://www.npmjs.com/package/@frontity/type-declarations) | Frontity Core |  Types declarations for the different Frontity APIs. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/twentytwenty-theme) [![Version](https://img.shields.io/npm/v/@frontity/type-declarations.svg)](https://www.npmjs.com/package/@frontity/type-declarations)  |
| [`/packages/types`](https://github.com/frontity/frontity/tree/dev/packages/types) | [`@frontity/types`](https://www.npmjs.com/package/@frontity/types) | Frontity Core |  Types for the different Frontity APIs. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/types) [![Version](https://img.shields.io/npm/v/@frontity/types.svg)](https://www.npmjs.com/package/@frontity/types)  |
| [`/packages/wp-comments`](https://github.com/frontity/frontity/tree/dev/packages/wp-comments) | [`@frontity/wp-comments`](https://www.npmjs.com/package/@frontity/wp-comments) | Comments Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  Add integration for WordPress native comments. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/t/wordpress-comments-package/1267) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/wp-comments) [![Version](https://img.shields.io/npm/v/@frontity/wp-comments.svg)](https://www.npmjs.com/package/@frontity/wp-comments)  |
| [`/packages/wp-source`](https://github.com/frontity/frontity/tree/dev/packages/wp-source) | [`@frontity/wp-source`](https://www.npmjs.com/package/@frontity/wp-source) | Source Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  A Frontity source package for the REST API of self-hosted and WordPress.com sites. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/wp-source) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/wp-source) [![Version](https://img.shields.io/npm/v/@frontity/wp-source.svg)](https://www.npmjs.com/package/@frontity/wp-source)  |
| [`/packages/yoast`](https://github.com/frontity/frontity/tree/dev/packages/yoast) | [`@frontity/yoast`](https://www.npmjs.com/package/@frontity/yoast) | SEO Package <br/> ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) |  Integrate your Frontity site with Yoast SEO plugin. <br/>  [![](https://img.shields.io/badge/-Feature_Discussion-yellow?logo=discourse)](https://community.frontity.org/tags/c/feature-discussions/33/yoast) [![](https://img.shields.io/badge/-Docs-eee?logo=gitbook)](https://api.frontity.org/frontity-packages/features-packages/yoast) [![Version](https://img.shields.io/npm/v/@frontity/yoast.svg)](https://www.npmjs.com/package/@frontity/yoast)  |

Some of these packages are only meant to be used internally by other packages. 
Those _packages with features that are most practical for Frontity projects_ are marked w/ the labels:
-  ![](https://img.shields.io/badge/FEATURE-5B8E7D.svg) for [Feature packages](https://api.frontity.org/frontity-packages/features-packages)
-  ![](https://img.shields.io/badge/THEME-BC4B51.svg) for [Theme packages](https://api.frontity.org/frontity-themes)
-  ![](https://img.shields.io/badge/COLLECTION-F4E285.svg) for [Collection packages](https://api.frontity.org/frontity-packages/collections-packages)
-  ![](https://img.shields.io/badge/CORE-black.svg) for [Core packages](https://api.frontity.org/frontity-packages/core-package)

## The `projects` folder

The [official repository of Frontity](https://github.com/frontity/frontity) is a monorepo multipackage managed by [lerna](https://github.com/lerna/lerna)

The bootstraping process of this monorepo multipackage allows you install the dependencies the packages and projects in the repo and symlink these packages that are dependencies of each other.

That's why the projects under this `projects` folder allows to test the packages of the repo (local changes in any of the packages used by these projects will be reflected in these projects). 

| Path   | Description |
| ------ | -------------- |
| [`/projects/mars-theme-ts`](https://github.com/frontity/frontity/tree/dev/projects/mars-theme-ts) | A simple Frontity project using mars-theme and a TypeScript frontity settings for testing purposes |
| [`/projects/mars-theme`](https://github.com/frontity/frontity/tree/dev/projects/mars-theme) | A simple Frontity project using mars-theme for testing purposes |
| [`/projects/twentytwenty-theme`](https://github.com/frontity/frontity/tree/dev/projects/twentytwenty-theme) | A simple Frontity project using twentytwenty-theme for testing purposes |


## Some relevant files

### `tsconfig.json`

Frontity is a Typescript project. This [`tsconfig.json`](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) file specifies the root files and the compiler options required to compile the project.

### `lerna.json`

Frontity is a Monorepo Multipackage managed with [`lerna`](https://github.com/lerna/lerna). This [`lerna.json`](https://github.com/lerna/lerna#lernajson) file specifies the packages that should be considered as part of the Monorepo Multipackage and some other settings 

