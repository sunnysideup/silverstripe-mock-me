# Silverstripe Mock Data Module

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-mock-me.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-mock-me)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-mock-me/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-mock-me/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-mock-me/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-mock-me?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/mock-me/version)](https://packagist.org/packages/sunnysideup/mock-me)
[![License](https://poser.pugx.org/sunnysideup/mock-me/license)](https://packagist.org/packages/sunnysideup/mock-me)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/mock-me/d/monthly)](https://packagist.org/packages/sunnysideup/mock-me)

## TL;DR

Install the module, then run the task.

NB. Only do this on a throw-away database!

### Run

```shell
vendor/bin/sake dev/tasks/createmockdatarunner 
# OR!
vendor/bin/sake dev/tasks/createmockdatarunner --truncate
```

### Config Options

see `_config/mock-me.yml.example`

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/mock-me
```

### Configuration

In the `_config` folder you will find the `mock-me.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `mock-me.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
