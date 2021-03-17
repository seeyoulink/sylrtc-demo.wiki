During the call, the chat window can be open, and text messages and files can be exchanged.

### Open chat via code

```javascript
sylrtc.chat.open(['demo-1234-John Doe', 'demo-5678-Jane Doe']);
```

```open``` method accepts an array of conversation participant's usernames as strings.

### Chat options

```preserve_chat_conversations_in_local_storage``` (default is true)

### Clear chat conversations in local storage
That is recommended to be performed when a user is logged off from your application or website.

```javascript
sylrtc.chat.clearLocalStorage();
```