```
Author(s): Jun Zheng (junthehacker)
Date: October 30th, 2017
When contributing, please add your name to authors list, and update the date.
```

## `chatRoomCtrl` Scope

### `$scope.sendMsg()`

Automatically detect current message, and send it to the chat room.

### `$scope.sendMsgManual()`

Manually send a message to server.

**Parameters**
```
msg      - The message body
hasMsg   - Is this a text message?
hasFile  - Is this a file message?
callback - Callback function
```

### `$scope.getAllMsg()`

Return an array of messages in the chat room, wrapped with `Message` class.