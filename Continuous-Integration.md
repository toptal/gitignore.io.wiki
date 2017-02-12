# Continuous Integration

## Diagram
![System Architecture](https://raw.githubusercontent.com/joeblau/gitignore.io/master/wiki/img/system-architecture.png)

## Components

1. GitHub - Source code repository
  - Source - https://github.com/joeblau/gitignore.io
  - Issues - https://github.com/joeblau/gitignore.io/issues
2. Travis CI - Continuous integration and unit testing
  - Status -  https://travis-ci.org/joeblau/gitignore.io
3. Heroku Staging Server - Public facing staging app for online testing of latest build
  - Internal URL - https://gitignore-io-staging.herokuapp.com/
  - External URL - https://staging.gitignore.io/
4. Heorku Production - Public facing production app
  - Internal URL - https://gitignore-io-production.herokuapp.com
  - External URL - https://www.gitignore.io/
5. CloudFlare - Content Distribution Network
  - HTTP/2 - https://www.cloudflare.com/http2/
  - SSL - https://www.cloudflare.com/ssl/
6. IWantMyName - Domain name provider
  - Domain - gitignore.io
7. User Web Request
  - Web Client visting https://www.gitignore.com/
  - `gi` curl alias visting https://www.gitignore.com/api/