Phosphorum uses [Codeception][:codc:] `functional`, `acceptance`, `console` and `unit` test suites.

First you need to re-generate base classes for all suites:

```sh
$ vendor/bin/codecept build
```

Then, you will able to run all tests with `run` command:

```sh
$ vendor/bin/codecept run
# OR
$ vendor/bin/codecept run -vvv # Detailed output
```

To run concrete suite, for example `unit`, execute the command as follows:

```sh
# functional, acceptance, console, unit
$ vendor/bin/codecept run unit
```

For more details about Console Commands see [here][:codccom:].

[:codc:]: http://codeception.com
[:codccom:]: http://codeception.com/docs/reference/Commands