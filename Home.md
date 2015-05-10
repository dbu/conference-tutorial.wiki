This is a step by step tutorial how to build an application with the
[Symfony2 CMF](http://cmf.symfony.com). Each step is explained as a pull
request against the previous step.

The master branch is empty. The interesting code is in branches that build on
each other. The first branch `00-symfony-2.3-lts` is the Symfony2 Standard
Edition 2.3.13 LTS with the DemoBundle removed. It has no routes configured
and will give you a 404 for the homepage.

The steps are outlined as [pull requests](https://github.com/dbu/conference-tutorial/pulls),
each building on the previous branch.

## Setup

The setup for the `00-symfony-2.3-lts` branch follows the standard symfony setup.
You do not need to create a database yet, however.

    git clone https://github.com/dbu/conference-tutorial.git
    composer install

Then [configure filesystem permissions](http://symfony.com/doc/2.3/book/installation.html#configuration-and-setup).

[Set up a web server](http://symfony.com/doc/2.3/cookbook/configuration/web_server_configuration.html) to point to the `web` folder.

Now have a look at the [pull requests](https://github.com/dbu/conference-tutorial/pulls?direction=asc) to see the steps to build a conference website with the Symfony2 CMF.