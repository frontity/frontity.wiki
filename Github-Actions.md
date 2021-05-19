[Github Actions](https://docs.github.com/en/actions) are a useful tool to maintain the sanity and healthy of a project code. In their own words, they allow you to 

> Automate, customize, and execute your software development workflows right in your repository with GitHub Actions. You can discover, create, and share actions to perform any job you'd like, including CI/CD, and combine actions in a completely customized workflow.


They can be trigered at different points (whenever a PR is opened, every hour, ...) and they can run different workflows to do things like: run tests, check coverage, check the performance of a site, etc...

In Frontity, the following Github Actions are defined in the folder `.github/workflows`:


Name | File | What it does | When is trigerred 
---------|----------|---------|---------
cli e2e | [`cli-e2e.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/cli-e2e.yml) | Run e2e tests for the CLI | Whenever a PR is opened or updated
Comment run | [`comment-run.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/comment-run.yml) | [Executes any script](https://github.com/marketplace/actions/comment-run-actions) in a GitHub issue comment | Whenever an issue is created or edited
deploy production | [`deploy-production.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/deploy-production.yml) | Allows to [execute any script in a GitHub issue](https://github.com/marketplace/actions/comment-run-actions) comment | Whenever an issue is created or edited
e2e browserstack (dev) | [`e2e-bs-dev.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/e2e-bs-dev.yml) | Executes E2E tests in the [BrowserStack](https://browserstack.com/) device cloud. | Whenever a commit is pushed to `dev` branch
e2e browserstack | [`e2e-bs-pr.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/e2e-bs-pr.yml) | Executes E2E tests in the [BrowserStack](https://browserstack.com/) device cloud. | Whenever a PR is opened or updated
e2e gh actions | [`e2e-gh-actions.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/e2e-gh-actions.yml) | Executes E2E tests for Continuous Integration. | Whenever a PR is opened or updated
ESLint | [`eslint.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/eslint.yml) | Runs ESLint against the changed files in a PR. ESLint issues are annotated inline on the PR diff. | Whenever a PR is opened or updated, synchronize or closed and every 15min
Lighthouse | [`lighthouse.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/lighthouse.yml) | Deploy version of repo at latest commit on PR and audit URLs using Lighthouse. | Whenever a PR is opened or updated
Check PR tasks | [`pull-requests.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/pull-requests.yml) | [Check PR tasks](https://github.com/kentaro-m/task-completed-checker-action). | Whenever a PR is opened, synchronize, reopened, or edited
Release | [`release.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/release.yml) | Create Pull Request for release adding changelogs with the correct commits. | Whenever a push is done on `master`
BrowserStack Selenium Module | [`selenium-module.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/selenium-module.yml) | Builds a web application and test it on a runner environment. | Whenever _e2e browserstack (dev)_ finishes
BrowserStack Selenium Proxy | [`selenium-proxy.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/selenium-proxy.yml) | Builds a web application and test it on a runner environment. | Whenever _BrowserStack Selenium Module_ finishes
BrowserStack Selenium SSR | [`selenium-ssr.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/selenium-ssr.yml) | Builds a web application and test it on a runner environment. | Whenever _BrowserStack Selenium Proxy_ finishes
unit tests | [`unit-tests.yml`](https://github.com/frontity/frontity/blob/dev/.github/workflows/unit-tests.yml) | Executes all the Unit Tests. | Whenever a PR is opened or updated