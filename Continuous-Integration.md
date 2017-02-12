## Diagram
![System Architecture](https://raw.githubusercontent.com/joeblau/gitignore.io/master/Public/img/ci-architecture.png)

## Components

1. GitHub - Source code repository
  - Source - https://github.com/joeblau/gitignore.io
  - Issues - https://github.com/joeblau/gitignore.io/issues
2. Travis CI - Continuous integration and unit testing for `pull requests`
  - Status -  https://travis-ci.org/joeblau/gitignore.io
3. Codecov - Code Coverage Statistics
  - Status - https://codecov.io/gh/joeblau/gitignore.io
4. Heroku Review Server - Review apps created on every pull request
5. **Pull Request** Review - Manual check to ensure that pull request behaves as expected
6. Travis CI - Continuous integration and unit testing for `master`
7. Heroku Staging Server - Public facing staging app for online testing of latest build
  - Internal URL - https://gitignoreio-stage-swift.herokuapp.com/
  - External URL - https://staging.gitignore.io/
8. **Staging** Review - Manual check to ensure that staging server behaves as expected
9. Heorku Production - Public facing production app
  - Internal URL - https://gitignore-io-production.herokuapp.com
  - External URL - https://www.gitignore.io/
10. CloudFlare - Content Distribution Network
  - HTTP/2 - https://www.cloudflare.com/http2/
  - SSL - https://www.cloudflare.com/ssl/
11. IWantMyName - Domain name provider
  - Domain - gitignore.io
12. **Production** - User Web Request
  - Web Client visting https://www.gitignore.com/
  - `gi` curl alias visting https://www.gitignore.com/api/