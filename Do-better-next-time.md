* Update to new version of cmf, notably the Menu things and sonata admin
* Follow new Symfony Best Practices and build things in AppBundle
* Use `@Field` instead of `@String` etc annotations for PHP 7 compatibility

Notes of unnecessary things in the PRs to avoid later

* Have COMPLETE composer.json from the very end. And minimal AppKernel to show instantiating each time.
* https://github.com/dbu/conference-tutorial/pull/3/files#diff-13 (be careful with the bundle generate command)
* https://github.com/dbu/conference-tutorial/pull/4 (and later again) use @PHPCR not @PHPCRODM
* https://github.com/dbu/conference-tutorial/pull/13/files#diff-12 (space before William)
* https://github.com/dbu/conference-tutorial/pull/13/files#diff-15 (reference target document, init speakers, removeElement and not just remove)
* LoadOverviewData speakers page assigned to $schedule. do not use setPosition as we change in https://github.com/dbu/conference-tutorial/pull/7/files#diff-1
* Room document is missing createjs mapping
* Translate submit button (see #18)
* Namespace of fixtures
* LoadOverviewData: speakerpage $schedule