During the call, the chat window can be open, and text messages and files can be exchanged.

### Open chat via code

```javascript
sylrtc.chat.open(['demo-1234-John Doe', 'demo-5678-Jane Doe']);
```
```open``` method accepts an array of conversation participant's usernames as strings as the first argument, and onClose promise as the second argument.

### Chat options

```preserve_chat_conversations_in_local_storage``` - Used to preserve conversations in browser's local storage. (default is ```true```)

```chat_message_getter``` - A promise that will return messages for the given array of participants. Used when storing conversations on the client's server. (default is ```null```)

```javascript
function getChatMessages(participants){  
  return new Promise(function(resolve){
    var data = {
      client_id: 'string',
      client_token: $('#client_token').val(),
      participants: participants.join()
    };
  
    $.get( "/api/get_chat_messages/", data, function(messages) {      
      resolve(messages);
    });
  });
}

{
chat_message_getter: getChatMessages
}
```

If you set the second parameter, the first one will be ignored.

### Clear chat conversations in local storage
That is recommended to be performed when a user is logged off from your application or website.

```javascript
sylrtc.chat.clearLocalStorage();
```

### Close chat conversation
``` javascript
sylrtc.chat.close();
```

### Events

See the Events section in the documentation