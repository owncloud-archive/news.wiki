## PHP Unit tests
Unit testing on the PHP code is done via the framework [PHPUnit](https://github.com/sebastianbergmann/phpunit). To run the tests, execute:

    phpunit tests/

from the root folder of the app.

## Integration tests
To run them execute:

    make integration-tests

## Acceptance tests
**Important**: For acceptance tests, a user with the name **test** and password **test** must exist!

To change the url under which ownCloud is installed, set the environment variable $OWNCLOUD_HOST:

    export OWNCLOUD_HOST="localhost/core"

Otherwise it defaults to **localhost/owncloud**,

To run them execute:

    make acceptance-tests

## JavaScript unit tests
To run them execute:

    make javascript-tests