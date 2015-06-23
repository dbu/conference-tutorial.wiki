## Prepare

* Composer install on very last branch
* Use parameters.yml.dist from very last branch 
* Have fixtures at step #17 (do not show speaker page before step 07)

## Ask

* Do you know Symfony2?
* Do you use Symfony2 in projects?
* Did you already try the CMF?

# Tutorial

When hands-on, do them ASAP rather than demo the whole tutorial first!

**1 slide goal of the application**

## 01-base-template

```
base.html.twig
```

http://conf.lo/app_dev.php/ => 404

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

## 12-frontend-editing

Login is standard Symfony2.

```
composer.json (downloadCreateAndCkeditor)
rdf-mappings folder => speaker
views/Speaker/overview.html.twig
base.html.twig
```

http://conf.lo/app_dev.php/speakers *edit. reload with unsaved changes.*

## 13-sonata-admin

**app/console cache:clear**

**Show the admin**

```
config_admin.yml
security.yml => ROLE_SONATA_ADMIN, ^/admin
PresentationAdmin.php
```

## 14-publish-workflow

Implement PublishableInterface or PublishTimePeriodInterface

*Demo in admin and frontend (unpublish Matthias Noback, Awesome REST publish tomorrow)*

```
presentation_preview.html.twig (cmf_is_published)
config_admin.yml (admin extensions)
SpeakerAdmin.php (label_confirmed)
```

**1 slide publish workflow**

http://conf.lo/app_dev.php/schedule *no speaker but a talk*

## 15-custom-publish-voter

```
PresentationVoter.php
```

## 16-seo

http://conf.lo/app_dev.php/admin/dbu/conference/presentation/cms/simple/rooms/copernicus/diving-deep-into-twig/edit

*reload* http://conf.lo/app_dev.php/rooms/copernicus/diving-deep-into-twig, inspect header.

```
config.yml (seo)
messages.en.yml (title)
Presentation.php
SubscribeController.php
base.html.twig (sonata_seo)
```

## 17-media

http://conf.lo/app_dev.php/schedule

Admin a speaker.

```
Speaker.php
config.yml liip_imagine, cmf_media
list_compact.html.twig
```

## 18-multilang

**Clear Cache** (new translation file)

```
AppKernel => LuneticsLocaleBundle
base.html.twig => locale_switcher
config.yml => doctrine_phpcr.odm.locales, cmf_core.multilang.locales, lunetics_locale
LoadOverviewData => setAddLocalePattern, bindTranslation
```

## 19-translated-urls

**Load fixtures**

**1 Slide**

Separate routes for translated URLs

```
LoadTranslatedUrlData.php
```

# Future

## 18-blocks

**Reload fixtures**

```
base.html.twig (render, fallback)
```

Create SimpleBlock in Admin. (Noback hat schon einen)

## 19-slideshow

**Reload fixtures**

http://conf.lo/app_dev.php/

```
home.html.twig
LoadOverviewDate.php _template
```

## 20-custom-block

Manually create the block on the schedule page.

```
RecentlyAddedBlock.php
RecentlyAddedBlockService.php
RecentlyAddedBlockAdmin.php
```

Show in admin.

## 21-translation

**Reload fixtures**

Page locale pattern in admin. Translate one presentation to demo.

```
config.yml (lunetics, %locales%, doctrine, cmf_core)
routing.yml home_redirect
base.html.twig (locale_chooser)
config_admin.yml (translatable extension)
```

**1 slide translation**

*But URL is not translated*

## 22-separate...

**Reload fixtures**

*1 slide routing+menu*

```
explain new fixtures.
```