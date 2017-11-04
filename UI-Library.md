```
Author(s): Jun Zheng (junthehacker)
Date: November 3rd, 2017
When contributing, please add your name to authors list, and update the date.
```

To streamline front-end development, I have created a library of UI elements.

The library file is `public/app/js/lib/ui/ui.bundle.js`. Development files can be found in `public/app/js/src/ui`. Babel config file is provided, npm development libraries can also be installed. Please use browserify to convert `require`.

## Toolbar

### Example

Let's say we want to create a toolbar that looks like this:
```html
<div class="toolbar" id="toolbar">
    <button class="toolbar-button" id="select-tool">Select</button>
    <button class="toolbar-button" id="copy-tool">Copy</button>
    <button class="toolbar-button" id="cut-tool">Cut</button>
</div>
```

This is what you need to do:

First of all, create a container markup.

```html
<div class="toolbar" id="toolbar"></div>
```

Create the `Toolbar` instance.

```js
var toolbar = new ui.Toolbar($("#toolbar"));
```

Override default markup method.

```js
toolbar._getToolButtonMarkup = function(config){
    return "<button class='toolbar-button' id='" + config.id + "'>" + config.text + "</button>";
}
```

Add some buttons to your toolbar.

```js
toolbar.addButton({
    id: 'select-tool',
    text: 'Select'
});

toolbar.addButton({
    id: 'copy-tool',
    text: 'Copy'
});

toolbar.addButton({
    id: 'cut-tool',
    text: 'Cut'
});
```

Bind your custom methods to `ToolbarButton`.

```js
toolbar.getButtonById('cut-tool').onClick = function(e){
    // Your on click handler here.
}
```


### Methods

#### `construct(dom)`
Create a new `Toolbar` element, the html markup looks something like this:

```html
<dom>
   <ToolbarButton>1</ToolbarButton>
   <ToolbarButton>2</ToolbarButton>
   <ToolbarButton>3</ToolbarButton>
   ...
</dom>
```

#### `get buttons`
Get a list of `ToolbarButton` associated with this toolbar.

#### `addButton(config)`
Create a new button, you can pass many custom arguments to `config`.

#### `getButtonById(id)`
Get a `ToolbarButton` by DOM id.

#### `_getToolButtonMarkup(config)`
This method is used when adding new button. You can override this method to fit your custom need.
```html
<!--Default markup-->
<div toolbar-button> config.innerContent </div>
```

## ToolbarButton [extends BasicControl]

### Example
This class is not exposed to public.

### Methods

This element has no custom methods.

## BasicControl

### Example
This class is not exposed to public.

### Methods

#### `constructor(dom)`
Construct a new object.

#### `get visible`
Returns a boolean indicates if this element is visible.

#### `set visible(val)`
Set element visible state.

#### `set preventDefaultClick(val)`
If true, upon click event, the default behavior will be prevented.

#### `set onClick(func)`
Set click event handler.