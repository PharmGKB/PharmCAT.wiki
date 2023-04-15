Releasing PharmCAT requires Node.js and yarn installed.

* Install [Node.js](https://nodejs.org) 18+
* Install yarn:
  * Run `corepack enable`
  * Run `corepack prepare yarn@latest --activate`
* Install node packages:
  * Run `yarn install`

You'll also need to have GitHub authentication configured for semantic-release.
See https://github.com/semantic-release/github#github-authentication for details.


To cut a new PharmCAT release:

1. make sure you're on the tip of the development branch
2. run `make release`.
