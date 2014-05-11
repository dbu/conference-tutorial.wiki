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
http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig => missing the date?
```

## 05-specific-template

```
presentation.html.twig
config.yml => cmf_routing
reload http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig
http://conf.lo/app_dev.php/schedule => missing talks
```

## 06-specific-controller

**3 slides Routing**

```
ScheduleController.php
config.yml => cmf_routing type , LoadOverviewData.php
overview.html.twig, presentation_preview.html.twig => path
reload http://conf.lo/app_dev.php/schedule
```
