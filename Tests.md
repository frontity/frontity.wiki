# Tests

Tests are an important part of the Frontity project. There are two types of tests for Frontity Code:

- **Unit Tests**: They test the methods, functions and classes in the Frontity API do what they're supossed to do 
- **UI Tests (Ent-To-End Tests)**: They test Frontity packages have the behaviour they're supossed to have in the browser

## Unit Tests

Unit Tests are included in every package under the `__tests__` folder. Because of being a Monorepo Multipackage you can launch ALL the tests of ALL the packages just by executing `npm test` from the root of the project

```
> pwd
.../frontity

> npm test
...
lerna notice cli v3.22.1
lerna info versioning independent
lerna info Executing command in 24 packages: "npm run test:ci"
...
lerna success run Ran npm script 'test:ci' in 24 packages in 545.2s:
lerna success - @frontity/amp
lerna success - @frontity/analytics
lerna success - babel-plugin-frontity
lerna success - @frontity/components
lerna success - @frontity/comscore-analytics
lerna success - @frontity/connect
lerna success - @frontity/core
lerna success - @frontity/error
lerna success - @frontity/file-settings
lerna success - frontity
lerna success - @frontity/google-ad-manager
lerna success - @frontity/google-analytics
lerna success - @frontity/google-tag-manager-analytics
lerna success - @frontity/head-tags
lerna success - @frontity/hooks
lerna success - @frontity/html2react
lerna success - @frontity/router
lerna success - @frontity/smart-adserver
lerna success - @frontity/source
lerna success - @frontity/tiny-router
lerna success - @frontity/types
lerna success - @frontity/wp-comments
lerna success - @frontity/wp-source
lerna success - @frontity/yoast
...

```


You can also launch tests individually by executing `npm test` from the inside of every package folder

```
> pwd
.../frontity/packages/amp

> npm test
...
Test Suites: 3 passed, 3 total
Tests:       25 passed, 25 total
Snapshots:   25 passed, 25 total
Time:        20.897 s
...
```

