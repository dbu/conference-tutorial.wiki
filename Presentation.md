# Ask

* Do you know Symfony2?
* Do you use Symfony2 in projects?
* Did you already try the CMF?

## Prepare

* Composer install on very last branch
* Use parameters.yml.dist from very last branch
* Have fixtures at step #13?

# Tutorial

## 01-base-template

```
base.html.twig
```

## 02-setup-cmf

```
composer.json
AppKernel.php
config.yml
```

## 03-dbu-conference-bundle

```
LoadOverviewData.php
Page.php
http://conf.lo/app_dev.php/schedule
config.yml => cmf_routing
index.html.twig
```

## 04-document-classes

**3 slides PHPCR-ODM**

```
Room.php, LoadRoomData.php
Presentation.php, LoadPresentationData.php
```

http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig => *missing the date?*

## 05-specific-template

```
presentation.html.twig
config.yml => cmf_routing
```

*reload* http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig

http://conf.lo/app_dev.php/schedule => *missing talks*

## 06-specific-controller

**3 slides Routing**

```
ScheduleController.php
config.yml => cmf_routing type , LoadOverviewData.php
overview.html.twig, presentation_preview.html.twig => path
```

*reload* http://conf.lo/app_dev.php/schedule

## 07-linking-content

```
Speaker.php (new), Presentation.php
LoadSpeakerData.php
LoadOverviewData.php => _template
presentation_preview.html.twig
```

*reload* http://conf.lo/app_dev.php/schedule

http://conf.lo/app_dev.php/speakers

No page per speaker, just anchor.

## 08-custom-linking

```
ConferenceExtension.php
list_compact.html.twig
```

http://conf.lo/app_dev.php/schedule

## 09-menu

```
base.html.twig
```

*reload page*

http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig => *highlighting not working*

## 10-custom-menu-voter

```
services.yml (hardcoded_url_voter)
HardcodedUrlVoter.php
```

*reload* http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig

## 11-application

```
routing.yml, SubscribeController.php
base.html.twig (footer)
LoadOverviewData.php (MenuNode)
```