## Opening the Settings panel
To open the Settings panel, press the settings button above the Now Playing text on Cleartext. When you're on Cleartext Pure, right-click on it and go to
<strong>Cleartext &rsaquo; Settings &rsaquo; Settings.ini.</strong>

## Changing the media player
To set the media player, open the Settings panel. Press the <strong>Change Media Player</strong> button. Choose the media player, and click <strong>Done</strong> when you're finished.

## Changing colors further
If you're not satisfied with the black and white color themes in the Switch Color option of the Settings panel, you can modify the colors manually.<br><br>There is a <strong>color.inc</strong> file inside the <strong>%USERPROFILE%\\Documents\\Rainmeter\\Skins\\Cleartext\\@Resources</strong> folder which contains the main colors used throughout Cleartext. Inside it are 3 variables: translucent, opaque, and over. <strong>Translucent</strong> deals with the translucent elements in Cleartext, which are the media controls and the settings button. The <strong>opaque</strong> variable deals with the opaque elements in Cleartext, which are the media information text, \"Now Playing\", and the duration/progress values. The <strong>over</strong> variable only affects one object &mdash; the meter that fills up the progress bar hairline.<br><br>When you want to change colors for other elements, such as separate colors for the top and bottom text, you can specify a <strong>FontColor=</strong> property inside the <strong>[topText]</strong> and <strong>[bottomText]</strong> meters.<br><br>For information on how to input values for the <strong>FontColor=</strong> property and <strong>translucent</strong>, <strong>opaque</strong>, <strong>over</strong> variables, visit  <a href='https://docs.rainmeter.net/manual/skins/option-types/#Color'>this explanation from the Rainmeter documentation</a>.

## Changing fonts
Open the Settings panel. Press the <strong>Change Fonts</strong> button. Input the name of the font on the fields labeled <strong>Thin fonts here</strong> and <strong>Thick fonts here</strong>. Press the <strong>Enter/Return key</strong> when you're done typing, and click <strong>Done</strong> when you're finished.<br><br>They are labeled so, because the thin fonts field is for the thin font used in the top text of Cleartext and thick fonts are used in the lower text of Cleartext and  Some fonts have a file name different from its font name. One example for a custom font installed in Windows is named \"Circular Std Medium Regular\". Upon viewing its name with Windows Font Viewer, the font name shows \"Circular Std Medium\". Other problematic  examples include Chaparral Pro -- it may have a file name of \"Chaparral Pro Bold Italic\", but a font name of just \"Chaparral Pro\"  with a weight of \"Bold\" and a style of \"Italic\".

When using custom fonts with different weights and  <center><strong>font-name&emsp;font-weight&emsp;font-style</strong></center> 

Examples are as follows:

<center><strong>Century Schoolbook&emsp;Bold&emsp;Italic</strong></center>


<center><strong>Segoe UI&emsp;Light</strong></center>


<center><strong>Gotham&emsp;Heavy&emsp;Italic</strong></center>


Make sure the font you want to use is installed in Windows. To know its name as displayed by Windows, go to  <strong>C:\\Windows\\Fonts</strong> and find that font.

If ever you want to go back to the original font used, click on the <strong>Reset</strong> button.

## Skin is not updating
Right click on the skin and press <strong>Refresh skin</strong>.

## Extending the width of the text
Edit Cleartext or Cleartext Pure by right-clicking on it and pressing <strong>Edit Skin</strong>.

### For Cleartext
First, change the number of characters displayed per line in the scrolling text. Inside the <strong>[LuaTopText]</strong> and <strong>[LuaBottomText]</strong> measures, there exists a property named <strong>Width=</strong>. Change the value assigned to it to increase or decrease the number of characters displayed per line.

Secondly, go inside the <strong>[Rainmeter]</strong> section; there exists a property named <strong>SkinWidth=</strong>. Change the value assigned to it to increase or decrease the number of characters displayed per line. Valid values are expressed in pixels. A default of the <strong>(#Size#+(#Size#*0.1))</strong> variable is set.

### For Cleartext Pure
Inside the <strong>[Rainmeter]</strong> section, there exists a property named <strong>SkinWidth=</strong>. Change the value assigned to it to increase or decrease the number of characters displayed per line. Valid values are expressed in pixels. A default of the <strong>#Size#</strong> variable is set.

## Foobar2000 and Rainmeter
A special plugin is required for Foobar2000 and Rainmeter skins, such as Cleartext, to communicate. It is not included in the skin installer in order to reduce file size. The plugin is <a href='http://poiru.github.io/foo-cad/'>available here</a>. Installation procedures are found <a href='http://wiki.hydrogenaud.io/index.php?title=Foobar2000:How_to_install_a_component'>here in this page</a>.

## Groove Music and Rainmeter
Sadly, there are no plugins designed to allow communication between Groove Music and any other Rainmeter skins (including Cleartext).

## Hiding Cleartext when nothing is playing
Open the Settings panel. Press the <strong>Toggle Adaptive Hide</strong> button. Click <strong>Enable</strong>, and click <strong>Done</strong> when you're finished.

To disable Adaptive Hide, click the <strong>Disable</strong> button, and click <strong>Done</strong> when you're finished.

## Making the scrolling mechanism faster
Edit Cleartext or Cleartext Pure by right-clicking on it and pressing <strong>Edit Skin</strong>. Under the  <strong>[Rainmeter]</strong> header, is an <strong>Update=</strong> property. Its value is set to default at <strong>250</strong> milliseconds. Increase the update rate by lowering its value. The update rate of the progress bar is also affected by this change. Note that by lowering its value, you are using more CPU resources which will decrease performance in other applications or result in Rainmeter crashing.

## MusicBee and Rainmeter
Activate the <strong>CD Art Display plugin</strong> in MusicBee to allow it and Rainmeter Skins, such as Cleartext, to communicate.

## Resizing/scaling Cleartext
Open the Settings panel. Press the <strong>Resize/Scale Cleartext</strong> button. Input the size you want on the field labeled <strong>now at (...)</strong>. Press the <strong>Enter/Return key</strong> when you're done typing, and click <strong>Done</strong> when you're finished.

The unit used to input should be in pixels.

It is labeled so, because it indicates the current width of Cleartext. When you're resizing Cleartext, you're actually setting its width. Everything else &mdash; element placement, Cleartext's height &mdash; is determined by this set width. The default width of Cleartext is determined by size of your monitor, multiplied by some percentage of it.<br><br>If ever you want to go back to the original size used, click on the <strong>Reset</strong> button."

## Spotify and Rainmeter
Cleartext supports displaying information with Spotify in two ways: using the NowPlaying plugin and with WebNowPlaying.
The NowPlaying plugin offers basic title and artist information, perfect for Cleartext Pure. For more detailed information about the track, it is recommended to use WebNowPlaying and Spicetify together. [An instruction guide by marcopixel can be found here.](https://github.com/marcopixel/Monstercat-Visualizer/wiki/WebNowPlaying-Spotify)

## Stopping the scrolling mechanism
To enable or disable scrolling, open the Settings panel. Press the <strong>Toggle Scroll</strong>  button. Choose <strong>Disable</strong> to stop it, and click <strong>Done</strong> when you're finished.

## WebNowPlaying and Cleartext or 360 Music
Cleartext and 360 Music both use the [WebNowPlaying plugin](https://github.com/tjhrulz/WebNowPlaying) which fetches song metadata from websites  and displays them. The latest version of this plugin is included in each and every release. In order to fetch these, the WebNowPlaying  Companion plugin for your browser must be installed. This is available for [Google Chrome](https://chrome.google.com/webstore/detail/webnowplaying-companion/jfakgfcdgpghbbefmdfjkbdlibjgnbli), and for [Mozilla Firefox and its derivative browsers](https://addons.mozilla.org/en-US/firefox/addon/webnowplaying-companion/). Make sure to install them.

After installing the Companion plugin for your browser, open the Settings panel from Cleartext or 360 Music. Press the <strong>Change media player</strong>. Select <strong>WebNowPlaying</strong>, and click <strong>Done</strong> to finish.<br><br>If you're having problems with the Firefox version of the WebNowPlaying Companion and Rainmeter, [check out instructions to fix here](https://github.com/tjhrulz/WebNowPlaying-FirefoxExtension/issues/1).

## Using the built-in update checker
The built-in update checker tells you the current version installed on your computer. This is available inside the Settings panel. The description next to the Updates text, for example <strong>New 3.2 update available</strong>, can be clicked and will lead you to the skin's DeviantART page. There are also update indicators located beside the Now Playing text for Cleartext and at the top center for 360 Music.

## VLC and Rainmeter
A special plugin is required for VLC and Rainmeter skins, such as Cleartext, to communicate. It is not included in the skin installer in order to reduce file size. The plugin is [available here](https://code.google.com/archive/p/vlc-libcad/). Installation procedures are found [here in this page](https://code.google.com/archive/p/vlc-libcad/wikis/Installation.wiki). The plugin does not support VLC with versions higher than 2.2.