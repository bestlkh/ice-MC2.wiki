```
Author(s): Jun Zheng (junthehacker)
Date: October 30th, 2017
When contributing, please add your name to authors list, and update the date.
```

## `MessageText`
Defined in `chatroom/MessageText.js`.

**Parameters**
```
text - Raw text.
```

### `getRaw()`
Get raw text.
```html
<span>{{ text.getRaw() }}</span>
```

### `isImage()`
Is this text a image? Basically, does this message start with `[mc2-image]`?
```javascript
if(text.isImage()){
    // ....
}
```

### `getImage()`
If this text is image, then get the image with base64 encoding.
```html
<img ng-src="{{ text.getImage() }}" />
```