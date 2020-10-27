You can record audio or video message and send it to the user. If you try to call a person that is not online, you'll be offered to choose if you want to record and send the message. When a message (audio/video mp4 file) is uploaded to our server you will get either a link to the message or you can implement custom functionality for handling media messages links.

### Get the message link
All you need to do to enable this feature is to specify a parameter in the config.

```javascript
sylrtc.init({  
 audio_video_messages: true
});
```

### Send the link with custom email implementation
If you want to implement custom functionality for handling the message link you need to listen to "mediamessageuploaded" and define additional parameters when executing sylrtc.performCall function.

```javascript
sylrtc.init({  
 audio_video_messages: true
});

sylrtc.on('mediamessageuploaded', (data) => {
// data object
// {
//  message_id: 
// }
});
```





