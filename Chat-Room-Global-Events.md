```
Author(s): Jun Zheng (junthehacker)
Date: October 23rd, 2017
```
There are some events you can use for the chat room interface.

All dispatchers are registered in `events.js`, make sure you bind all handlers after that file.

## onMainLoop

This event is invoked every 10 milliseconds.

```javascript
onMainLoop(function(){
    // Emitted every 10 milliseconds.
});
```

## onTouchMove

This event will be invoked for all `touchmove` events in document.

```javascript
onTouchMove(function(e){
    // Your code here.
});
```

## onChatRoomInterfaceLoaded

This event will be invoked once the chat room DOM elements are loaded.

```javascript
onChatRoomInterfaceLoaded(function(){
    // Your code here.
});
```

## onChatTextBoxFocus

This event will be invoked once the chat textbox is focused. **This event will only fire after `onChatRoomInterfaceLoaded` event is invoked.**

```javascript
onChatTextBoxFocus(function(e){
    // Your code here.
});
```

## onChatTextBoxBlur

This event will be invoked once the chat textbox has lost focus. **This event will only fire after `onChatRoomInterfaceLoaded` event is invoked.**

```javascript
onChatTextBoxBlur(function(e){
    // Your code here.
});
```