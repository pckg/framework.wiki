Pckg/framework is modern PHP framework for bulding webpages, apps, apis. It works really well with [pckg/skeleton](https://github.com/pckg/skeleton) installed as main project.

# Installation
For standalone usage simply require pckg/database in composer.

    $ composer require pckg/framework

For advanced usage check [pckg/skeleton](https://github.com/pckg/skeleton).

    $ composer install pckg/skeleton .

# Dependencies
Package depends on several composer packages:
 - pckg/concept
 - pckg/collection
 - pckg/cache
 - pckg/locale

And some optional packages
 - maximebf/debugbar - for better debugging experience on frontend when developing web applications 
 - fzaninotto/faker - for automatic tests and dummy data retrieval

# Flow:
 - create environment (dev, prod, test)
 - create application (website, console)
 - init application
   - init config, localization, database, router
   - register providers
   - init session, response, request and assets
 - run application

# Tests
Test can be run with codeception

    $ cp ./codeception.sample.yml ./codeception.yml
    $ codecept run