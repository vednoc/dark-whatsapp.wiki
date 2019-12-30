Contents
======

* **[Userstyle Settings](#userstyle-settings)**
* **[Global Settings](#global-settings)**
  * [UI Font](#ui-font)
  * [Border-radius (Rounded Corners) for Menus](#border-radius-rounded-corners-for-menus)
  * [Border-radius (Rounded Corners) for Input Area](#border-radius-rounded-corners-for-input-area)
  * [Chat App Width](#chat-app-width)
    * Fullscreen Mode
  * [Compact Mode](#compact-mode)
    * Breakpoint
    * On-hover Delay
  * [App Background Image](#app-background-image)
    * Link
    * Opacity
    * Blur Size
    * Hue
    * Inverted Colors
  * [Thin Scrollbars in Firefox](#thin-scrollbars-in-firefox)
* **[Chats](#chats)**
  * [Blurred Contacts](#blurred-contacts)
* **[A Chat](#a-chat)**
  * [Blurred Images/Videos](#blurred-imagesvideos)
  * [Message's Tail](#messages-tail)
  * [Left Message Bubble](#left-message-bubble)
    * Position
    * Background Color
  * [Right Message Bubble](#right-message-bubble)
    * Position
    * Background Color
  * [Show Chat Background Image](#show-chat-background-image)
    * Link
    * Opacity
    * Inverted Colors
* **[Emojis](#emojis)**
  * [Transparent Emojis](#transparent-emojis)
  * [Default Opacity](#default-opacity)
* **[Colors](#colors)**
  * [Color Scheme](#color-scheme)
  * [Primary](#primary)
    * Foreground
    * Background
  * [Secondary](#secondary)
    * Foreground
    * Background
  * [Highlights](#highlights)
  * [Light Shadows](#light-shadows)
  * [Heavy Shadows](#heavy-shadows)
  * [Accent](#accent)
  * [Yellow](#yellow)
  * [Orange](#orange)
  * [Red](#red)
  * [Magenta](#magenta)
  * [Violet](#violet)
  * [Blue](#blue)
  * [Cyan](#cyan)
  * [Green](#green)
  * [White](#white)

Userstyle Settings
======

1. Click on the Stylus extension icon to open the popup on the current page.<br>
**NOTE:** You can also go to the [Manager](https://github.com/openstyles/stylus/wiki/Manager) page.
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

For further reading on the subject, please visit [Popup Interface](https://github.com/openstyles/stylus/wiki/Popup#interface) and [How do I customize UserCSS?](https://github.com/openstyles/stylus/wiki/UserCSS#how-do-i-customize-usercss).<br>
For further reading on the subject of the `Color Swatch` type, please visit [Colorpicker popup](https://github.com/openstyles/stylus/wiki/Colorpicker#colorpicker-popup).



Global Settings
======
This section refers to settings that have a general impact on the appearance of the application.
### UI Font
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the default application font.
| Default | `'font-name'`
| Example | `Arial` `Monospace` `Roboto` `Times New Roman`
| Preview | [image-placeholder]

### Border-radius (Rounded Corners) for Menus
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Default | `4px`
| Function | Define the `border-radius` of the application screen (does not apply to [Fullscreen Mode](#fullscreen-mode)) and the different menus.
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

### Border-radius (Rounded Corners) for Input Area
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the `border-radius` of the input areas.
| Default | `4px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

### Chat App Width
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the width of the application. Cannot be greater than the screen resolution.<br>Does not apply to [Fullscreen Mode](#fullscreen-mode).
| Default | `1396px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]

#### Fullscreen Mode
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | View the application in full screen, without padding or [App Background Image](#app-background-image).
| Default | `Off`
| Options | `On` `Off`
| Preview | [image-placeholder]

### Compact Mode
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | Compact view of the [Chats](#chats), showing the contact image only. A mouse hover on it will expand this side and shrink the other.
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]
#### Breakpoint
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the maximum window size in which [Compact Mode](#compact-mode) will function.
| Default | `720px`
| Example | `12pt` `16px` `1em` `1rem` `1%`
| Preview | [image-placeholder]
#### On-hover Delay
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the minimum mouse `on-hover` time for [Chats](#chats) until this side is expanded.
| Default | `1s`
| Example | `1s` `2s` `3s`
| Preview | [image-placeholder]

**NOTE:** 's' = seconds.

### App Background Image
| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Function | Allows you to choose between a 'Custom' background image, a hard-coded 'Default' 2-colors ([Primary](#primary) and [Secondary](#secondary)) background or 'None' 1 color ([Primary](#primary)) background.<br>Does not apply to [Fullscreen Mode](#fullscreen-mode).
| Default | `Custom`
| Options | `Custom` `Default` `None`
| Preview | [image-placeholder]
#### Link
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the background image URL of the application in the format of `url('[URL]')`.<br>Designed for `Custom` option.
| Default | `url('https://images.unsplash.com/photo-1434569117012-ce134ee1a088?fit=crop&w=1280&h=720&q=80')`
| Example | `url('http://www.website.com/image.jpg?fit=crop&w=1280&h=720&q=100')`
| Preview | [image-placeholder]

**NOTE:** For your convenience, you can use [imgix Documentation](https://docs.imgix.com/apis/url/size).
#### Opacity
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the opacity percentages of the application background image.<br>Designed for `Custom` option.<br>The color beneath the image is [Primary](#primary).
| Default | `0.4`
| Range | Between `0` to `1`
| Preview | [image-placeholder]
#### Blur Size
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the blur size of the application background image.<br>Designed for `Custom` option.<br>The color beneath the image is [Primary](#primary).
| Default | `12px`
| Range | Between `0px` to `50px`
| Preview | [image-placeholder]
#### Hue
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the hue degrees of the application background image.<br>Designed for `Custom` option.
| Default | `320deg`
| Range | Between `0deg` to `360deg`
| Preview | [image-placeholder]

**NOTE:** 'deg' = degrees.
#### Inverted Colors
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the amount of color inversion of the application background image.<br>Designed for `Custom` option.
| Default | `0`
| Range | Between `0` to `1`
| Preview | [image-placeholder]

### Thin Scrollbars in Firefox
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | Change the application sidebars to be thinner, similar to the ones in the Google Chrome browser.<br>Affects Firefox browser only.
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]



Chats
======
This section refers to settings that affect conversations with contacts and groups (left part of the application).
### Blurred Contacts
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | View the contacts in [Chats](#chats) as blurred. A mouse hover on a contact name will undo the blur for the selected contact.
| Default | `Off`
| Options | `On` `Off`
| Preview | [image-placeholder]



A Chat
======
This section refers to settings that affect a selected conversation. (right part of the application).
### Blurred Images/Videos
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | View the images and videos in [a chat](#a-chat) as blurred. A mouse hover on a image/video will undo the blur for the selected image/video.
| Default | Off
| Options | `On` `Off`
| Preview | [image-placeholder]

### Message's Tail
| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Function |  Allows you to choose between the 'Default' message's tail (little triangle at the top of a message), 'Minimal' sharp corner tail or 'Rounded' messages without a tail.
| Default | `Default`
| Options | `Default` `Minimal` `Rounded`
| Preview | [image-placeholder]

### Left Message Bubble
This section refers to settings that affect the messages received from others.
#### Position
| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Function | Defines the side where other people's messages appear.
| Default | `Left Side`
| Options | `Left Side` `Right Side`
| Preview | [image-placeholder]
#### Background Color
| Setting | Description |
|---------|-------------|
| Type | Color Swatch |
| Function | Defines the color of the messages received from others.
| Default (HEX) | `#222730`
| Example | `rgb(0,0,0,1.0)` `hsla(0,0%,0%,1.0)` `#000000`
| Preview | [image-placeholder]

### Right Message Bubble
This section refers to settings that affect the messages sent by you.
#### Position
| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Function | Defines the side where your messages appear.
| Default | `Right Side`
| Options | `Left Side` `Right Side`
| Preview | [image-placeholder]
#### Background Color
| Setting | Description |
|---------|-------------|
| Type | Color Swatch |
| Function | Defines the color of the messages sent by you.
| Default (HEX) | `#1F232A`
| Example | `rgb(0,0,0,1.0)` `hsla(0,0%,0%,1.0)` `#000000`
| Preview | [image-placeholder]

### Show Chat Background Image
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | Show/hide chat background image.<br>The color beneath the image is [Primary](#primary).
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]
#### Link
| Setting | Description |
|---------|-------------|
| Type | Text Input |
| Function | Define the background image URL of the chat in the format of `url('[URL]')`.
| Default | `url('/img/bg-chat-tile_8a055527b27b887521a9f084497d8879.png')`
| Example | `url('http://www.website.com/image.png')`
| Preview | [image-placeholder]
#### Opacity
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the opacity percentages of the chat background image.<br>The color beneath the image is [Primary](#primary).
| Default | `0.1`
| Range | Between `0` to `1`
| Preview | [image-placeholder]
#### Inverted Colors
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the amount of color inversion of the application background image.
| Default | `0.6`
| Range | Between `0` to `1`
| Preview | [image-placeholder]



Emojis
======
This section refers to settings that affect the emojis in the text field of a selected conversation.
### Transparent Emojis
| Setting | Description |
|---------|-------------|
| Type | Checkbox (Toggle Switch) |
| Function | Defines the background color of the emojis.
| Default | `On`
| Options | `On` `Off`
| Preview | [image-placeholder]

### Default Opacity
| Setting | Description |
|---------|-------------|
| Type | Range Input (Slider) |
| Function | Define the opacity percentages of the emojis as default (without effects).<br>The color beneath the emojis is [Primary](#primary).
| Default | `0.8`
| Range | Between `0` to `1`
| Preview | [image-placeholder]



Colors
======
This section refers to settings that affect the appearance and colors of the application.<br>
**REMINDER:** For further reading on the subject of the `Color Swatch` type, please visit [Colorpicker popup](https://github.com/openstyles/stylus/wiki/Colorpicker#colorpicker-popup).
### Color Scheme
| Setting | Description |
|---------|-------------|
| Type | Option Select (Dropdown) |
| Function | Allows you to choose between the hard-coded old 'Dark-Blue' color scheme, the new hard-coded 'Dark-Gray' color scheme or select custom colors.
| Default | `Dark Blue (v1)`
| Options | `Dark Blue (v1)` `Dark Gray (v2)` `Custom Colors`
| Preview | [image-placeholder]

### Primary
#### Foreground
Lorem ipsum
#### Background
Lorem ipsum

### Secondary
#### Foreground
Lorem ipsum
#### Background
Lorem ipsum

### Highlights
Lorem ipsum

### Light Shadows
Lorem ipsum

### Heavy Shadows
Lorem ipsum

### Accent
Lorem ipsum

### Yellow
Lorem ipsum

### Orange
Lorem ipsum

### Red
Lorem ipsum

### Magenta
Lorem ipsum

### Violet
Lorem ipsum

### Blue
Lorem ipsum

### Cyan
Lorem ipsum

### Green
Lorem ipsum

### White
Lorem ipsum