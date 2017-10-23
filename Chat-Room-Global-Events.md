Author: Jun Zheng
Date: October 23rd, 2017

There are some events you can use for the chat room interface.

All emitters are registered in `events.js`, make sure you register all handlers after that file.

## onMainLoop

This event is emitted every 10 milliseconds.

```javascript
onMainLoop(function(){
    // Emitted every 10 milliseconds.
});
```

## onTouchMove

This event will be emitted for all `touchmove` events in document.

```javascript
onTouchMove(function(e){
    // Your code here.
});
```

## onChatRoomInterfaceLoaded

This event will be emitted once the chat room DOM elements are loaded.

```javascript
onChatRoomInterfaceLoaded(function(){
    // Your code here.
});
```

## onChatTextBoxFocus

This event will be emitted once the chat textbox is focused. **This event will only fire after `onChatRoomInterfaceLoaded` event is fired.**

```javascript
onChatTextBoxFocus(function(e){
    // Your code here.
});
```

## onChatTextBoxBlur

This event will be emitted once the chat textbox has lost focus. **This event will only fire after `onChatRoomInterfaceLoaded` event is fired.**

```javascript
onChatTextBoxBlur(function(e){
    // Your code here.
});
```