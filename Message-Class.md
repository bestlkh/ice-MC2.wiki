```
Author(s): Jun Zheng (junthehacker)
Date: October 30th, 2017
When contributing, please add your name to authors list, and update the date.
```

## `Message`
Defined in `chatroom/Message.js`.

**Parameters**
```
raw_data - Raw data received from server.
```

### `isChat()`
Is this a chat message?
```javascript
if(msg.isChat()){
    // ....
}
```

### `isSystem()`
Is this a system message?
```javascript
if(msg.isSystem()){
    // ....
}
```

### `isHidden()`
Is this a hidden message?
```javascript
if(msg.isHidden()){
    // ....
}
```

### `isOwn()`
Is this message our own message?
```javascript
if(msg.isOwn()){
    // ....
}
```

### `isInstructor()`
Is this message sent by an instructor?
```javascript
if(msg.isInstructor()){
    // ....
}
```

### `isTA()`
Is this message sent by a TA?
```javascript
if(msg.isTA()){
    // ....
}
```

### `getTime()`
Get message sent time.
```html
<span>{{ msg.getTime() }}</span>
```

### `getAvatar()`
Get user avatar file.
```html
<img ng-src="app/css/dist/img/{{ msg.getAvatar() }}" />
```

### `getInitials()`
Get initials.
```html
<span>{{ msg.getInitials() }}</span>
```

### `getUsername()`
Get username.
```html
<span>{{ msg.getUsername() }}</span>
```

### `getText()`
Get `MessageText` object associated with this message.

**[MessageText Documentation](https://github.com/bestlkh/ice-MC2/wiki/MessageText-Class)**
```html
<span>{{ msg.getText().getRaw() }}</span>
```