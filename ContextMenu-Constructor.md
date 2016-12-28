#ContextMenu Constructor#
##Usage##
```JavaScript
new ContextMenu(arguments);
```
##Arguments##
Only one argument should be passed to `ContextMenu` in the form of a JSON object with two keys: `items` (required) and `css` (optional).
```JavaScript
new ContextMenu({
    items: stuff,
    css: stuff
});
```
###items###
`items` is what determines the options that will be displayed in the context menu. It is an array of JSON objects that will each represent a separate item in the context menu.
Each JSON object in the array should have a few keys to determine the appearance and behavior of the corresponding item in the context menu. Valid keys are `name`, `func`, `disabled`, `title`, `disabledtitle`, `image`, `disabledimage`, `pad`, `toggle`, `toggled`, `image_off`, and `css`.
####name####
`name` is what determines the text that should be displayed for that item in the context menu. HTML tags are supported to allow for custom text styling.
####func####
`func` is the callback that should be called when the user clicks that item in the context menu (if the options isn't disabled of course). The callback function is passed two arguments: the original `click` event, and a callback function that removes the context menu item from the document. The second argument should be called when you want the context menu to close after the user selects something, otherwise, the context menu will not close, even though the user has already selected an option. The callback's `this` value is set to the `<li>` element representing the option in the context menu.
####disabled####
`disabled` is a boolean indicating whether the item in the context menu should be selectable by the user. If set to `true`, the `func` callback will not be called when the user selects the disabled option. Some different styles will also be applied to the item to make it obvious to the user that it is disabled. You can programmatically change whether an option is disabled simply by targeting the `<li>` element and changing its `disabled` value. 
```JavaScript
document.getElementById("li_element_id").disabled = true or false;
```
All the styles and changes will be applied immediately to switch between its enabled and disabled states.
####title####
`title` should be a string indicating the text to be displayed while hovering over the context menu item. This string should be some sort of hint as to what the item will do if clicked on. Unfortunately, an HTML string cannot be parsed and the displayed string will be appear exactly as it appears in the string. This value will always be displayed unless the item is disabled and a `disabledtitle` key is defined.
####disabledtitle####
`disabledtitle` is the exact same thing as `title` except it will only be displayed when the context menu item is disabled. This string should be some sort of hint as to why the item is disabled. Again, HTML strings cannot be parsed.
####image####
`image` should be a string formatted as a url to an image to be displayed on the context menu item. Relative and absolute paths are also supported.
####disabledimage####
Exactly the same as `image`, except it will only appear when the item is disabled.
####pad####
`pad` determines whether to add padding to the beginning of the context menu item to make room for an image. If set to `false`, an image will not be displayed, even if an `image` value is defined (since there's no room to display it). Instead, the text will be pushed all the way to the left. By default, `pad` is set to `true`, even if no `image` is defined.
####toggle####
`toggle` determines whether the context menu item should be treated as a toggleable item (i.e. its value is changed each time the user clicks on it). When its `toggled` value is set to `true`, its `image` is displayed. When set to `false`, its `image_off` is displayed instead. You can programmatically change its toggled state by changing the `<li>` element's `toggled` attribute.
```JavaScript
document.getElementById("li_element_id").toggled = true or false;
```
By default, its toggled state is not changed when the user selects this item in the context menu. You have to do it manually in the `func` callback (just include `this.toggled = !this.toggled` somewhere in the function to change between its `toggled` values). This is to allow you to determine in the `func` callback whether you want to allow the user to toggle its state.  
e.g.
```JavaScript
if (some_condition) this.toggled = !this.toggled;
else return; // It's toggled attribute is never changed if some_condition is false and the item will not be toggled
```
####toggled####
`toggled` should be a boolean indicating whether to start off the item as toggled on or off.
####image_off####
`image_off` is only displayed when a toggleable item is set to off. OTherwise, the default `image` is shown.
####css####
`css` should be a JSON object with keys corresponding to style attributes and its values corresponding to the value for that key.
```JavaScript
{
    backgroundColor: "red",
    color: "blue"
}
```
The object above would make the item in the context menu appear with a red background and blue text. All other items in the context menu will remain unaffected.
<br>
<br>
###css###
Changing the `css` value for the argument is exactly the same as the `css` value above, except it will be applied to <i>all</i> context menu items instead of just one specific one. Note that defining a `css` value in the object pertaining to an item (the one described above) will take precedence over the value of this `css` value (the one described here).
<br>
<br>
##Example##
```JavaScript
new ContextMenu({
    items: [{
        name: "First Item",
        func: function(clickEvent, closeMenu) {
            this.style.fontSize = "150%";
            closeMenu();
        },
        title: "Makes this item's text bigger",
        image: "https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Google_%22G%22_Logo.svg/2000px-Google_%22G%22_Logo.svg.png"
    },{
        name: "Second Item",
        disabled: true,
        func: function(clickEvent, closeMenu) {
            "This will never be called because I'm disabled"
        },
        title: "I won't appear",
        disabledtitle: "But I will!",
        image: "http://image.flaticon.com/icons/svg/25/25231.svg", // Will display because no disabledimage is defined
        css: {
            boxShadow: "0 0 2px 2px blue"
        }
    }],
    css: {
        boxShadow: "0 0 2px 2px black"
    }
});
```
The above would produce a context menu looking like the following:  
[Work in Progress]  
<br>
More to Added Later