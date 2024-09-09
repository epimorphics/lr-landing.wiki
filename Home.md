# HMLR linked-data applications landing site

This repo provides the landing page experience for visitors to
[landregistry.data.gov.uk](http://landregistry.data.gov.uk). The landing page
provides links to the various open data services, and hosts the qonsole
app, which allows users to run SPARQL queries against the linked-data dataset.

Please see the other repositories in the [HM Land Registry Open
Data](https://github.com/epimorphics/hmlr-linked-data/) project for more
details.

## Operator Notes
### Runtime Configuration environment variables

We can use a number of environment variables to determine the runtime behaviour
of the application while developing the codebase locally:

| name                       | description                                                          |
| -------------------------- | -------------------------------------------------------------------- |
| `SENTRY_API_KEY`           | The Sentry DSN client key for the `lr-dgu-landing` Sentry app        |

## Developer Notes
- [Additional Information](https://github.com/epimorphics/lr-landing/wiki/Additional-Information)
  * [Dependent gems](https://github.com/epimorphics/lr-landing/wiki/Additional-Information#dependent-gems)
  * [Issues](https://github.com/epimorphics/lr-landing/wiki/Additional-Information#issues)
- [Coding standards](https://github.com/epimorphics/lr-landing/wiki/Coding-standards)
  * [Updating the code](https://github.com/epimorphics/lr-landing/wiki/Coding-standards#updating-the-code)
    + [Running code linting](https://github.com/epimorphics/lr-landing/wiki/Coding-standards#running-code-linting)
    + [Running integration tests](https://github.com/epimorphics/lr-landing/wiki/Coding-standards#running-integration-tests)
- [Deployment](https://github.com/epimorphics/lr-landing/wiki/Deployment)
  * [entrypoint.sh](https://github.com/epimorphics/lr-landing/wiki/Deployment#entrypointsh)
- [Running the app](https://github.com/epimorphics/lr-landing/wiki/Running-the-app)
  * [In development mode](https://github.com/epimorphics/lr-landing/wiki/Running-the-app#in-development-mode)
    + [Trouble shooting bundle install](https://github.com/epimorphics/lr-landing/wiki/Running-the-app#trouble-shooting-bundle-install)
  * [In production mode](https://github.com/epimorphics/lr-landing/wiki/Running-the-app#in-production-mode)