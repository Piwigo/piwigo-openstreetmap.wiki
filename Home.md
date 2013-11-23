# piwigo-openstreetmap

This place is mean to store the documentation of the plugin [piwigo-openstreetmap](http://piwigo.org/ext/extension_view.php?eid=701).

Feel free to edit it and contribute.

This [plugin](http://piwigo.org/ext/extension_view.php?eid=701) display location information on your web gallery [Piwigo](http://piwigo.org) with the only open source worldwide map [OpenStreetMap](http://www.openstreetmap.org), created by people like you.

## Right panel configuration

### Add location before
Make sure that the position you choose for the map is set in 'Display' options to be visible and does exist.
Configuration -> Options -> Display

For example the 'Who can see this photo' option is only available to Admin, so choosing this will make the map invisible to everyone but Admin, and choosing something like 'Date Taken' will hide the map for any photos where there is no 'Date taken' in the Metadata (eg photos stripped of Metadata by software) and one is not set in Batch Manager.

Then adapt to your need the layout of the map.

![Sample Location](https://github.com/xbgmsharp/piwigo-openstreetmap/wiki/location.png)

## Left menu configuration

### Select the popup description
You can select what you wish to display in the Popup.

It also works with representative file like for video.

![Sample world map](https://github.com/xbgmsharp/piwigo-openstreetmap/wiki/worlmap.png)

## Map configuration
OpenStreetMap is all about data and not render, everybody can use those data and render them how they want it, [Planet OSM](http://planet.openstreetmap.org/) is a good starting point.

This explain why there is multiple Map style available, not all of them are free and OpenSource, they are call [OpenStreetMap tiles](http://wiki.openstreetmap.org/wiki/Tiles).
You can also use your own server or private title plan, to do so use the 'Custom map style' parameter.

### Attribution
[OpenStreetMap copyright](http://www.openstreetmap.org/copyright) is mandatory.

However I offer you the choice to show other attribution (eg: Library note, Tile note, Author note) if you want to.

## Plugin options

### Auto Sync EXIF
If you don't have 'RV Maps & Earth' installed, you might want to be able to sync the EXIF GPS information from the picture. This options allow you to do so.

The code is mostly from the 'RV Maps & Earth' plugin.

### Batch Manager integration
If you don't have 'RV Maps & Earth' installed, you might want to be able to manage the GPS information from a single or multiple pictures. This options allow you to do so.

The code is mostly from the 'RV Maps & Earth' plugin.

## Photo Edit
You can 'Point and click' a new location for a photo in the photo properties menu by selecting the OpenStreetMap.

![Sample OpenStreetMap photo edit](https://github.com/xbgmsharp/piwigo-openstreetmap/wiki/Piwigo_OpenStreetMap_photo_edit.png)

## Translation
You help by translating the plugin in your language.
It is available via the [translate tool](http://piwigo.org/translate/project.php?project=piwigo_openstreetmap)
 from piwigo.

## Support
To get support, please create new [issue](https://github.com/xbgmsharp/piwigo-openstreetmap/issues)

Help me improve the plugin, rate my [plugin](http://piwigo.org/ext/extension_view.php?eid=701), and if possible please send a greeting message to me ;)
