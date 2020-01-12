Table of Contents
======

* **[Userstyle settings](#userstyle-settings)**
* **[Global settings](#global-settings)**
  * [UI Font](#ui-font)
  * [Border-radius (rounded corners) for menus](#border-radius-rounded-corners-for-menus)
  * [Border-radius (rounded corners) for input fields](#border-radius-rounded-corners-for-input-fields)
  * [Chat window width](#chat-window-width)
  * [Full-screen mode](#full-screen-mode)
  * [Compact mode](#compact-mode)
    * Compact mode breakpoint
    * Compact mode on-hover delay
  * [App background image](#app-background-image)
    * App background image link
    * App background image opacity
    * App background image blur size
    * App background image hue
    * App background image inverted colors
  * [Thin scrollbars in Firefox](#thin-scrollbars-in-firefox)
* **[Chat settings](#chat-settings)**
  * [Blurred contacts](#blurred-contacts)
  * [Blurred images/videos/gifs](#blurred-imagesvideosgifs)
  * [Message tails](#message-tails)
  * [Left message bubble](#left-message-bubble)
    * Left message bubble position
    * Left message bubble background color
  * [Right message bubble](#right-message-bubble)
    * Right message bubble position
    * Right message bubble background color
  * [Chat background image](#chat-background-image)
    * Show chat background image
    * Chat background image link
    * Chat background image opacity
    * Chat background image inverted colors
  * [Emojis](#emojis)
    * [Transparent emojis](#transparent-emojis)
    * [Default opacity](#default-opacity)
* **[Color settings](#color-settings)**
  * [Color Scheme](#color-scheme)
  * [Custom colors](#custom-colors)

Userstyle Settings
======

1. Click on the Stylus extension icon to open the popup on the current page.<br>
    * **NOTE:** You can also go to the [Manager](https://github.com/openstyles/stylus/wiki/Manager) page.
2. click on the "Configure" icon (![config-icon](https://user-images.githubusercontent.com/136959/44560622-3f6c9580-a716-11e8-9bb0-bed76fcbed8f.png)) next to the style name to open the dialog.
3. The dialog will show all the available customizable options.

**NOTE:** Customizing is available through the UserCSS version of [`wa.user.styl`](https://github.com/vednoc/dark-whatsapp/blob/master/wa.user.styl), installed from GitHub.

![image](https://user-images.githubusercontent.com/20738487/71327152-ab7b2b80-250d-11ea-87e0-d20ce27f5551.png)

| Element | Function |
|-|-|
| 1. Stylus Toolbar button | Opens popup and shows number of active styles on the current page
| 2. Activate style | Click to toggle the style on or off.
| 3. Style title | Click to toggle the style on or off.<br>Right-click or Wheel-click to open in editor.
| 4. Config Usercss | Opens a usercss configuration modal within the popup.

For further reading on the subject, please visit the following Stylus wiki pages:
* [Popup Interface](https://github.com/openstyles/stylus/wiki/Popup#interface)
* [How do I customize UserCSS?](https://github.com/openstyles/stylus/wiki/UserCSS#how-do-i-customize-usercss)
* [Colorpicker popup](https://github.com/openstyles/stylus/wiki/Colorpicker#colorpicker-popup)



Global Settings
======
This section refers to settings that have a general impact on the appearance.
### UI Font
Defines the default font that the application uses.
* **NOTE:** Include single ~’~ or double ~”~ quotes when using a custom font.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `'font-name'`
| Example | `Arial` `Monospace` `Roboto` `Times New Roman`
| Preview | [image-placeholder]

### Border-radius (rounded corners) for menus
Defines the `border-radius` of the application window and context menus.
* Does not apply to [Full-screen mode](#fullscreen-mode) and the input fields.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `4px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

### Border-radius (rounded corners) for input fields
Defines the `border-radius` of the input areas.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `4px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

### Chat window width
Defines the width of chat window.
* Cannot be greater than the screen resolution.
* Does not apply to [Full-screen mode](#fullscreen-mode).

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `1396px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

### Full-screen mode
Maximize chat window by removing all the padding.
* Hides the background image.

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | `Off`
| Options | `On` `Off`
| Preview | [image-placeholder]

### Compact mode
Implements a hacky solution for responsive a.k.a compact mode.
* Hover over the left pane for it to expand.

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]

#### Compact mode breakpoint
Defines the maximum window width in which compact mode will be active.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `720px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

#### Compact mode on-hover delay
Defines the minimum mouse `on-hover` time for left pane to expand.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the minimum mouse `on-hover` time for [Chats](#chats) until this side is expanded.
| Default | `1s`
| Example | `1s` `600ms` `0s`
| Preview | [image-placeholder]

**NOTE:** `s` = seconds; `ms` = milliseconds; `0s` = no delay

### App background image
Allows you to choose between a `Custom` background image, a hard-coded `Default` 2-colors primaray and secondary background color or `None` background.
* Does not apply to [Full-screen mode](#fullscreen-mode).

| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Default | `Custom`
| Options | `Custom` `Default` `None`
| Preview | [image-placeholder]

#### App background image link
Defines the background image URL of the application in the format of url('[URL]').
* Designed for use with the `Custom` option.
* **Note:** Do not use high-resolution, otherwise you might experience performance issues.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `url('https://images.unsplash.com/photo-1434569117012-ce134ee1a088?fit=crop&w=1280&h=720&q=80')`
| Example | `url('http://www.website.com/image.jpg?fit=crop&w=1280&h=720&q=100')`
| Preview | [image-placeholder]

**NOTE:** For your convenience, you can use [imgix Documentation](https://docs.imgix.com/apis/url/size).

#### App background image opacity
Defines the opacity percentage of the application background image.
* Designed for use with the `Custom` option.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `0.4`
| Range | Between `0` to `1`
| Preview | [image-placeholder]

#### App background image blur size
Defines the blur size of the application background image.
* Designed for use with the `Custom` option.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `12px`
| Range | Between `0px` to `50px`
| Preview | [image-placeholder]

#### App background image hue
Defines the hue degree of the application background image.
* Designed for use with the `Custom` option.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `320deg`
| Range | Between `0deg` to `360deg`
| Preview | [image-placeholder]

**NOTE:** `deg` = degrees.

#### App background image inverted colors
Defines the amount of color inversion of the application background image.
* Designed for use with the `Custom` option.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `0`
| Range | Between `0` to `1`
| Preview | [image-placeholder]

### Thin scrollbars in Firefox
Use thin scrollbars, similar to the ones in the Chromium-based browsers.
* Only applies to Firefox-based browsers.
* Works on [Firefox 64 and up](https://caniuse.com/#feat=mdn-css_properties_scrollbar-width).

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]



Chat settings
======
This section refers to settings that affect conversations with contacts and groups (left and right panes of the application window).

### Blurred contacts
Blur the contacts in the left pane by default.
* A mouse hover over a contact will undo its blurred state.
* Active chat contact/group will remain unblurred all the time.

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | `Off`
| Options | `On` `Off`
| Preview | [image-placeholder]

### Blurred images/videos/gifs
View the images/videos/gifs in the chat as blurred.
* A mouse hover will undo its blurred state from the hovered element.

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | Off
| Options | `On` `Off`
| Preview | [image-placeholder]

### Message tails
Allows you to choose message tail style:
* `Default` message’s tail
* `Minimal` sharp corner tail
* `Rounded` messages without a tail

| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Default | `Default`
| Options | `Default` `Minimal` `Rounded`
| Preview | [image-placeholder]

### Left message bubble
This section refers to settings that affect the messages received from others.

#### Left message bubble position
Defines the side on which other people’s messages appear.

| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Default | `Left Side`
| Options | `Left Side` `Right Side`
| Preview | [image-placeholder]

#### Left message bubble background color
Defines the color of the messages received from others.

| Setting | Description |
|---------|-------------|
| Type | Color Swatch |
| Default (HEX) | `#222730`
| Example | `rgb(0,0,0,1.0)` `hsla(0,0%,0%,1.0)` `#000000`
| Preview | [image-placeholder]

### Right message bubble
This section refers to settings that affect the messages sent by you.

#### Right message bubble position
Defines the side where your messages appear.

| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Default | `Right Side`
| Options | `Left Side` `Right Side`
| Preview | [image-placeholder]

#### Right message bubble background color
Defines the color of the messages sent by you.

| Setting | Description |
|---------|-------------|
| Type | Color Swatch |
| Default (HEX) | `#1F232A`
| Example | `rgb(0,0,0,1.0)` `hsla(0,0%,0%,1.0)` `#000000`
| Preview | [image-placeholder]

### Chat background image

#### Show chat background image
Show/hide chat background image.
* The color beneath the image is the `Primary` color.

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]

#### Chat background image link
Defines the background image URL of the chat in the format of `url('[URL]')`.

| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `url('/img/bg-chat-tile_8a055527b27b887521a9f084497d8879.png')`
| Example | `url('http://www.website.com/image.png')`
| Preview | [image-placeholder]

#### Chat background image opacity
Defines the opacity percentage of the chat background image.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `0.1`
| Range | Between `0` to `1`
| Preview | [image-placeholder]

#### Chat background image inverted colors
Defines the amount of color inversion of the chat background image.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `0.6`
| Range | Between `0` to `1`
| Preview | [image-placeholder]

### Emojis
This section refers to settings that affect the emojis in various menus.

#### Transparent emojis
Defines whether to use transparent emoji background images from [vednoc/wae](https://github.com/vednoc/wae) repository or stick to the default opaque images with white backgrounds.

| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]

### Default opacity
Defines the default opacity percentage of the emoji images.

| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Default | `0.8`
| Range | Between `0` to `1`
| Preview | [image-placeholder]



Color settings
======
This section refers to settings that affect colors of the application.<br>
**REMINDER:** For further reading on the subject of the `Color Swatch` type, please visit [Colorpicker popup](https://github.com/openstyles/stylus/wiki/Colorpicker#colorpicker-popup).

### Color-scheme
Allows you to choose between various pre-defined colors:
`Dark blue` (hard-coded old color-scheme)
`Dark gray` (hard-coded new color-scheme)
`Custom colors` (allows you to choose your own colors)

| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Default | `Dark Blue (v1)`
| Options | `Dark Blue (v1)` `Dark Gray (v2)` `Custom Colors`
| Preview | [image-placeholder]

### Custom colors

* **Primary background**: used as a base background color.
* **Highlight background**: used to highlight menus, panes, etc.
* **Secondary background**: used to highlight active items, borders, etc.
* **Primary foreground**: used as a base for text color.
* **Secondary foreground**: used for muted text elements.
* **Accent**: used to show things of importance.
* **Light shadows**: used in places where slight shadows make a difference.
* **Heavy shadows**: used in places where clear distinction is needed.
* **Rainbow colors**: (used for various small elements.