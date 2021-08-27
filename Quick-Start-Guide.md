### Vocab:
* Page: a "page" is a single notes-file.


# THE PAGES LIST:

The app, by default, will launch to the list of all previously created pages.
Pages are sorted by order of the date (and time) they were last modified.
In case of many pages, scrolling down on the list will load more of the older ones.


<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/pages_list.jpeg" alt="pages list" width="200"/>

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/pages_light.jpeg" alt="pages list" width="200"/>


### Search: 
using any number of whitespace separated keywords, for pages that contain them all.

### New Page:
creates a new blank page and launches the editor.

### Edit:
Displays the functions:

### Delete: 
delete selected pages (they will be transfered to the recyclebin).

### Compact: 
compacts the selected pages into a single, new page.

### Settings: 
takes you to settings.

### Load more pages: 
to manually load a batch of older pages.
(In case simply scrolling down isn't possible due to device-incompatibility) 

### Recycle bin: 
takes you to the recycle-bin.


### Selecting/unselecting a page:
long press on the page until its color changes.


# RECYCLE BIN:

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/recycle_bin.jpeg" alt="pages list" width="200"/>

Allows you to select multiple pages, to either delete them or restore them.

Additionaly, you can delete all of them in one go (empty recycle bin).

You can also inspect any given page in the Editor, but you must restore it first, in order to be able to edit it.


# EDITOR/READER ACTIVITY:

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/editor.jpeg" alt="editor" width="200"/>

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/editor_menu.jpeg" alt="editor" width="200"/>




### Search:
Allows you to search for tokens within a single page. Volume up/down to scroll.

### Shrink text: 
decreases text size.

### Enlarge text:
increases text size.

### Switch edit mode:
switches the edit mode between:

#### normal mode: 
edit the rendered text.

#### html edit mode: 
directly edit the source html.

### Style:
After placing your cursor anywhere on a paragraph of text, you can select one of the available styles, and the text in the whole paragraph will get styled accordingly.

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/editor_styles.jpeg" alt="editor" width="200"/>

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/editor_style_applied.jpeg" alt="editor" width="200"/>




### Import image:
imports an image from the local filesystem to the current page. (You can import any number of images to a page).

### Add doodle:
Lets the user draw something, and adds the drawing as an image to the current page. (You can add any number of doodles to a page).

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/doodle.jpeg" alt="doodle" width="200"/>

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/images.jpeg" alt="editor" width="200"/>

### Take Photo

You can also take a photo and have it added to the page you're editing, directly from the app.

### Record Audio

Lets you record an audio clip through the device's microphone. The clip can be played back later by tapping on a text link. (Important: do not edit the audio's text link, or else you'll lose the ability to play it back).


<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/audio_playing.jpeg" alt="editor" width="200"/>

### Import Audio Clip

You can also import an audio clip from another location on the device.


### Add Link

Allows you to add a clickable hyperlink to a website. 

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/adding_link.jpeg" alt="editor" width="200"/>

<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/added_link.jpeg" alt="editor" width="200"/>







### Saving your progress:
The editor will automatically save a non empty page when you exit.
The editor will also remember, for each page, the last position your cursor was on, and relaunch the page to that position.



# SETTINGS:

<div>
<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/settings_dark.jpeg" alt="settings" width="200"/>
<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/settings_changing_to_light.jpeg" alt="settings" width="200"/>
<img src="https://github.com/aiman-al-masoud/noadpad/blob/master/screenshots/settings_light.jpeg" alt="settings" width="200"/>
</div>

Contains a few app-wide options and actions.

### Auto launch the app to a blank page:

if toggled on, this will launch the app to the editor conveniently opened on a new blank page, instead of launching the app to the list of created pages.

### Select the app theme:
here you can choose between a few different app-themes, principally light and dark mode.

### Export pages:
this will create a zip file containing all of your page's data. You can export this zip file through any medium available to your device, as a means of backup or page-sharing.

You can also export any number of pages by selecting them from the list of pages.

### Import pages: 
lets you pick a zip file containing data from previously exported pages. The pages will be imported to your current list. In case of two pages that were created at the exact same millisec of time, the imported ones may overwrite the old ones.
If you don't see the pages you imported immediately, please restart the app.

You can also import a batch of pages by clicking on any pertinent zip file from outside the app.








































