# Help & Support

Frequently asked questions
---

  - [Opening the Settings panel](#opening-the-settings-panel)
  - [Changing the media player](#changing-the-media-player)
  - [Changing colors further](#changing-colors-further)
  - [Changing fonts](#changing-fonts)
  - [Skin is not updating](#skin-is-not-updating)
  - [Extending the width of the text](#extending-the-width-of-the-text)
  - [Foobar2000 and Rainmeter](#foobar2000-and-rainmeter)
  - [Groove Music and Rainmeter](#groove-music-and-rainmeter)
  - [Hiding Cleartext when nothing is playing](#hiding-cleartext-when-nothing-is-playing)
  - [Making the scrolling mechanism faster](#making-the-scrolling-mechanism-faster)
  - [MusicBee and Rainmeter](#musicbee-and-rainmeter)
  - [Resizing/scaling Cleartext](#resizingscaling-cleartext)
  - [Spotify and Rainmeter](#spotify-and-rainmeter)
  - [Stopping the scrolling mechanism](#stopping-the-scrolling-mechanism)
  - [WebNowPlaying and Cleartext](#webnowplaying-and-cleartext)
  - [Using the built-in update checker with the Update Service](#using-the-built-in-update-checker-with-the-update-service)
  - [VLC and Rainmeter](#vlc-and-rainmeter)

---

## Opening the Settings panel
To open the Settings panel, press the settings button above the Now Playing text on Cleartext. You can also right-click on it and select <strong>Open Settings panel.</strong>

## Changing the media player
To set the media player, open the Settings panel. Select <strong>Player</strong> from the sidebar. Click on your media player and you're good to go.

## Changing colors further
If you're not satisfied with the black and white color themes in the Switch Color option of the Settings panel, you may modify the colors manually.

When you want to change colors for other elements, such as separate colors for the top and bottom text, you can specify a <strong>FontColor=</strong> property inside the <strong>[topText]</strong> and <strong>[bottomText]</strong> meters.<br><br>For information on how to input values for the <strong>FontColor=</strong> property and <strong>translucent</strong>, <strong>opaque</strong>, <strong>over</strong> variables, visit  <a href='https://docs.rainmeter.net/manual/skins/option-types/#Color'>this explanation from the Rainmeter documentation</a>.

## Changing fonts
Open the Settings panel. Select <strong>Text</strong> from the sidebar.  Input the name of the font on the fields labeled <strong>Top text</strong>, <strong>Bottom text</strong> and <strong>Controls text</strong>. Press the <strong>Enter/Return key</strong> when you're done typing.

Some fonts have a file name different from its font name. One example for a custom font installed in Windows is named \"Circular Std Medium Regular\". Upon viewing its name with Windows Font Viewer, the font name shows \"Circular Std Medium\". Other problematic  examples include Chaparral Pro -- it may have a file name of \"Chaparral Pro Bold Italic\", but a font name of just \"Chaparral Pro\"  with a weight of \"Bold\" and a style of \"Italic\".

When using custom fonts with different weights and styles, follow this convention when inputting them: <center><strong>font-name&emsp;font-weight&emsp;font-style</strong></center> 

Examples are as follows:

<center><strong>Century Schoolbook&emsp;Bold&emsp;Italic</strong></center>
<br><br>
<center><strong>Segoe UI&emsp;Light</strong></center>
<br><br>
<center><strong>Gotham&emsp;Heavy&emsp;Italic</strong></center>


Make sure the font you want to use is installed in Windows or is stored in the Fonts folder of Cleartext. To know its name as displayed by Windows, go to  <strong>C:\\Windows\\Fonts</strong> and find that font.

If ever you want to go back to the original font used, click on the <strong>Reset</strong> button.

## Skin is not updating
Right click on the skin and press <strong>Refresh skin</strong>.

## Extending the width of the text
Due to the complexity of the text rendering, it is not advisable to extend the text.

## Foobar2000 and Rainmeter
A special plugin is required for Foobar2000 and Rainmeter skins, such as Cleartext, to communicate. It is not included in the skin installer in order to reduce file size. The plugin is <a href='http://poiru.github.io/foo-cad/'>available here</a>. Installation procedures are found <a href='http://wiki.hydrogenaud.io/index.php?title=Foobar2000:How_to_install_a_component'>here in this page</a>.

## Groove Music and Rainmeter
Sadly, there are no plugins designed to allow communication between Groove Music and any other Rainmeter skins (including Cleartext).

## Hiding Cleartext when nothing is playing
Open the Settings panel. Select <strong>Features</strong> from the sidebar. Toggle Adaptive Hide using the on/off button.

## Making the scrolling mechanism faster
Edit Cleartext or Cleartext Pure by right-clicking on it and pressing <strong>Edit Skin</strong>. Under the  <strong>[Rainmeter]</strong> header, is an <strong>Update=</strong> property. Its value is set to default at <strong>50</strong> milliseconds. Increase the update rate by lowering its value. The update rate of the progress bar is also affected by this change. Note that by lowering its value, you are using more CPU resources which will decrease performance in other applications or result in Rainmeter crashing.

## MusicBee and Rainmeter
Activate the <strong>CD Art Display plugin</strong> in MusicBee to allow it and Rainmeter Skins, such as Cleartext, to communicate.

## Resizing/scaling Cleartext
Open the Settings panel. Select <strong>Sizes</strong> from the sidebar. Under the Scale Cleartext section, input the size you want on the field labeled <strong>now at (...)</strong>. Press the <strong>Enter/Return key</strong> when you're done typing.

The unit used to input should be in pixels.

It is labeled so, because it indicates the current width of Cleartext. When you're resizing Cleartext, you're actually setting its width. Everything else &mdash; element placement, Cleartext's height &mdash; is determined by this set width. The default width of Cleartext is determined by size of your monitor, multiplied by some percentage of it.<br><br>If ever you want to go back to the original size used, select <strong>Reset Scaling</strong> under the <strong>Reset</strong> menu.

## Spotify and Rainmeter
Basic Spotify support is done through the revamped NowPlaying measure in Rainmeter 4.2. For full Spotify support, choose WebNowPlaying as the media player in the Cleartext Settings panel, install [Spicetify-CLI](https://github.com/khanhas/spicetify-cli) and enable the WebNowPlaying Companion extension. [An instruction guide by marcopixel can be found here.](https://github.com/marcopixel/Monstercat-Visualizer/wiki/WebNowPlaying-Spotify)

## Stopping the scrolling mechanism
To enable or disable scrolling, open the Settings panel. Select <strong>Features</strong> from the sidebar. Under the Scrolling section, toggle the feature with the on/off button.

## WebNowPlaying and Cleartext
Cleartext uses the [WebNowPlaying plugin](https://github.com/tjhrulz/WebNowPlaying) which fetches song metadata from websites  and displays them. The latest version of this plugin is included in each and every release. In order to fetch these, the WebNowPlaying  Companion plugin for your browser must be installed. This is available for [Google Chrome](https://chrome.google.com/webstore/detail/webnowplaying-companion/jfakgfcdgpghbbefmdfjkbdlibjgnbli), and for [Mozilla Firefox and its derivative browsers](https://addons.mozilla.org/en-US/firefox/addon/webnowplaying-companion/). Make sure to install them.

After installing the Companion plugin for your browser, open the Settings panel from Cleartext. Under the <strong>Player</strong> menu, select <strong>WebNowPlaying</strong>.

If you're having problems with the Firefox version of the WebNowPlaying Companion and Rainmeter, [check out instructions to fix here](https://github.com/tjhrulz/WebNowPlaying-FirefoxExtension/issues/1).

## Using the built-in update checker with the Update Service
The built-in update checker contacts the Update Service every once in a while to check for latest versions of Cleartext. This is available inside the Settings panel. The Updates portion of the Settings panel, which shows for example <strong>New 3.2 update available</strong>, can be clicked and will lead you to the latest release here in Github. There are also update indicators built-in inside Cleartext and Cleartext Pure.

This badge checks the availability of the Update Service. If it is down, please notify redsaph.

<img alt="Update Service" src="https://img.shields.io/website?down_message=Offline&label=Update%20Service&style=for-the-badge&up_message=Online&url=http%3A%2F%2Fjanvelasco.com%2Fupdates%2Fcleartext%2Fversion.ini">

## VLC and Rainmeter
A special plugin is required for VLC and Rainmeter skins, such as Cleartext, to communicate. It is not included in the skin installer in order to reduce file size. The plugin is [available here](https://code.google.com/archive/p/vlc-libcad/). Installation procedures are found [here in this page](https://code.google.com/archive/p/vlc-libcad/wikis/Installation.wiki). The plugin does not support VLC with versions higher than 2.2.