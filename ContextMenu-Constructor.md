##Usage
```JavaScript
new ContextMenu(arguments);
```
##Arguments
Only one argument should be passed to `ContextMenu` in the form of a JSON object with two keys: `items` (required) and `css` (optional).
```JavaScript
new ContextMenu({
    items: stuff,
    css: stuff
});
```
###items
`items` is what determines the options that will be displayed in the context menu. It is an array of JSON objects that will each represent a separate item in the context menu. Each JSON object in the array should have a few keys to determine the appearance and behavior of the corresponding item in the context menu. Valid keys are [`name`](#name), [`func`](#func), [`disabled`](#disabled), [`title`](#title), [`disabledtitle`](#disabledtitle), [`image`](#image), [`disabledimage`](#disabledimage), [`pad`](#pad), [`toggle`](#toggle), [`toggled`](#toggled), [`imageoff`](#imageoff), [`css`](#css), and [`separate`](#separate).
####name
`name` is what determines the text that should be displayed for that item in the context menu. HTML tags are supported to allow for custom text styling.
####func
`func` is the callback that should be called when the user clicks that item in the context menu (if the options isn't disabled of course). The callback function is passed two arguments: the original `click` event, and a callback function that removes the context menu item from the document. The second argument should be called when you want the context menu to close after the user selects something, otherwise, the context menu will not close, even though the user has already selected an option. The callback's `this` value is set to the `<li>` element representing the option in the context menu.
####disabled
`disabled` is a boolean indicating whether the item in the context menu should be selectable by the user. If set to `true`, the [`func`](#func) callback will not be called when the user selects the disabled option. Some different styles will also be applied to the item to make it obvious to the user that it is disabled. You can programmatically change whether an option is disabled simply by targeting the `<li>` element and changing its `disabled` value. 
```JavaScript
document.getElementById("li_element_id").disabled = true or false;
```
All the styles and changes will be applied immediately to switch between its enabled and disabled states.
####title
`title` should be a string indicating the text to be displayed while hovering over the context menu item. This string should be some sort of hint as to what the item will do if clicked on. Unfortunately, an HTML string cannot be parsed and the displayed string will be appear exactly as it appears in the string. This value will always be displayed unless the item is disabled and a [`disabledtitle`](#disabledtitle) key is defined.
####disabledtitle
`disabledtitle` is the exact same thing as [`title`](#title) except it will only be displayed when the context menu item is disabled. This string should be some sort of hint as to why the item is disabled. Again, HTML strings cannot be parsed.
####image
`image` should be a string formatted as a url to an image to be displayed on the context menu item. Relative and absolute paths are also supported.
####disabledimage
Exactly the same as [`image`](#image), except it will only appear when the item is disabled.
####pad
`pad` determines whether to add padding to the beginning of the context menu item to make room for an image. If set to `false`, an image will not be displayed, even if an [`image`](#image) value is defined (since there's no room to display it). Instead, the text will be pushed all the way to the left. By default, `pad` is set to `true`, even if no [`image`](#image) is defined.
####toggle
`toggle` determines whether the context menu item should be treated as a toggleable item (i.e. its value is changed each time the user clicks on it). When its `toggled` value is set to `true`, its [`image`](#image) is displayed. When set to `false`, its [`imageoff`](#imageoff) is displayed instead. You can programmatically change its toggled state by changing the `<li>` element's `toggled` attribute.
```JavaScript
document.getElementById("li_element_id").toggled = true or false;
```
By default, its toggled state is not changed when the user selects this item in the context menu. You have to do it manually in the [`func`](#func) callback (just include `this.toggled = !this.toggled` somewhere in the function to change between its `toggled` values). This is to allow you to determine in the [`func`](#func) callback whether you want to allow the user to toggle its state.  
e.g.
```JavaScript
if (some_condition) this.toggled = !this.toggled;
else return; // It's toggled attribute is never changed if some_condition is false and the item will not be toggled
```
####toggled
`toggled` should be a boolean indicating whether to start off the item as toggled on or off.
####imageoff
`imageoff` is only displayed when a toggleable item is set to off. Otherwise, the default [`image`](#image) is shown.
####css
`css` should be a JSON object with keys corresponding to style attributes and its values corresponding to the value for that key.
```JavaScript
{
    backgroundColor: "red",
    color: "blue"
}
```
The object above would make the item in the context menu appear with a red background and blue text. All other items in the context menu will remain unaffected.
####separate
`separate`, if set to `true`, will add a divider after the context menu. This allows you to separate the items into groups.
<br>
<br>
###css
Changing the `css` value for the argument is exactly the same as the [`css`](#css) value above, except it will be applied to <i>all</i> context menu items instead of just one specific one. Note that defining a [`css`](#css) value in the object pertaining to an item (the one described above) will take precedence over the value of this [`css`](#css-1) value (the one described here).
<br>
<br>
##Example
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
![](/ChristianFigueroa/HTML-Studio/blob/master/ContextMenu%20Preview.gif?raw=true)  
(Sorry for the low resolution; it's super zoomed in)  
<br>
The first item displays "First Item" since it's [`name`](#name) attribute is set to `"First Item"`. After clicking on it, its font-size is set to `150%`. Its image displays <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Google_%22G%22_Logo.svg/2000px-Google_%22G%22_Logo.svg.png" alt="Drawing" width="16pt"/> since that's where its link points to. The second item is disabled and its [`func`](#func) callback is never called, even though it is clicked on. All items inherit `box-shadow: 0 0 2px 2px black`, but the second item's box shadow is overridden by `0 0 2px 2px blue` because its [`css`](#css) value takes precedence over the global [`css`](#css-1) value.
<br>
<br>  
##Returned Object
When you call `new ContextMenu`, a `ContextMenu` object returns with three properties: [`node`](#node), [`id`](#id), and [`getItem`](#getItem).
###node
The object's `node` property is the `<ul>` element that represents the entire context menu. The HTML structure is as follows:
```HTML
<!-- The id is not actually "context-xxxxxx", its id is determined at the time the node is created to ensure each context menu has its own unique id -->
<ul id="context-xxxxxx" class="contextmenu" style=" ... ">
    <!-- Each <li> is a context menu item -->
    <li id="context-xxxxxx-item-0" class="contextmenuitem" style=" ... " title=" ... ">
        <div class="contextmenuitemimage" style=" ... "></div>
        <div class="contextmenuitemtextcontainer" style=" ... ">
            <!-- [Text] = whatever the name attribute is for this item -->
            <span class="contextmenuitemtext" style=" ... ">[Text]</span>
        </div>
    </li>

    <!-- The following context menu item is one where its pad attribute is set to false -->
    <!-- No image is displayed and its text is shifted over to the left -->
    <!-- Note the change in id. This one has item-1 at the end as opposed to item-0 to ensure each item gets its own unique id-->
    <li id="context-xxxxxx-item-1" class="contextmenuitem" style=" ... " title=" ... ">
        <!-- Notice that there is no image <div> -->
        <div class="contextmenuitemtextcontainer" style=" ... ">
            <span class="contextmenuitemtext" style=" ... ">[Text]</span>
        </div>
    </li>
</ul>
```
The above HTML demonstrates how you can change the style for certain elements in a CSS stylesheet. For example, if each context menu should have a padding of `0.2em`, you could include the following in a stylesheet.
```CSS
.contextmenu {
    padding: 0.2em;
}
```
That targets all context menu nodes (with a `"contextmenu"` class) and applies that CSS.
<br>
Use `document.body.appendChild(new ContextMenu( ... ).node);` to append the context menu to the document.
###id
The `ContextMenu` object also has an `id` attribute equal to the id of the `<ul>` element shown above. It has a format of `"context-xxxxxx"` where `"xxxxxx"` is a string of alphanumeric characters that make it a unique id. Each context menu's id is determined when the node is created using `new Date().getTime()`. Each `<li>`'s id also uses this format and inherits the id of the `<ul>` along with `"-item-x"`. (e.g. `"context-ix9lss2z-item-2"` would be the 3<sup>rd</sup> (0 = 1<sup>st</sup>, 1 = 2<sup>nd</sup>, 2 = 3<sup>rd</sup>) child of the context menu with the id `"context-ix9lss2z"`)
###getItem
`getItem` is a method of the `ContextMenu` object that retrieves the n<sup>th</sup> item of the context menu. Calling `new ContextMenu({ ... }).getItem(0)` would retrieve the first item of the context menu. This will also return a `<li>` element pertaining to the corresponding item, or `undefined` if there is no item with the specified number argument.