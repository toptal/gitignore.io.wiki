![System Architecture](https://raw.githubusercontent.com/joeblau/gitignore.io/master/Public/img/ci-architecture.png)

| Step | Service | Description | URLs |
|---|---|---|---|
| 1 | GitHub | source code | https://github.com/joeblau/gitignore.io<br> https://github.com/joeblau/gitignore.io/issues |
| 2 |  Travis CI | `pull request` unit tests | https://travis-ci.org/joeblau/gitignore.io/pull_requests |
| 3 |  Codecov | code coverage and quality stistics | https://codecov.io/gh/joeblau/gitignore.io |
| 4 | Heroku Review | `pull request` review dyno | *this url is dynamically created* |
| 5 | User `pr-` Review | review `pull request` | *this url is dynamically created* |
| 6 | Travis CI | `master` unit tets | https://travis-ci.org/joeblau/gitignore.io/builds/ |
| 7 | Heroku Staging | `master` staging dyno | https://gitignoreio-stage-swift.herokuapp.com/ |
| 8 | User `master` Stage | master review | https://staging.gitignore.io/ |
| 9 | Heroku Production | `master` production dyno | https://gitignore-io-production.herokuapp.com |
| 10 | CloudFlare | content distribution network | https://www.gitignore.io/ |
| 11 | IWantMyName | domain name provider | http://www.gitignore.io/ |
| 12 | User `master` Production | public website | https://www.gitignore.io/ |
