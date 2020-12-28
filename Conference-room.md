You can create a conference room and get an access link that you can share with others. There are two options.

### Create conference room using UI
Please note that you need to be connected to the server or to perform configure before you start to create conference room. 
```javascript
sylrtc.configure({
  credentials: {
    client_id: '',
    client_token: ''
  },
  user: {
    id: '123',
    full_name: 'Jon Doe'    
  }
});
```

And then if you want to open UI dialog

```javascript
sylrtc.confRoom.open();
```

Or if you want to do it without the UI using code only

```javascript
sylrtc.confRoom.create({
  client_id: '...',
  client_token: '...',
  user: {
    id: '123',
    full_name: 'Jon Doe'
  },
  room_title: 'Test Room',
  mode: 'Collaboration | Presentation | Grid',
  accessible_from: Date Object,
  accessible_to: Date Object
});
```