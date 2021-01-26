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

And then to open UI dialog

```javascript
sylrtc.confRoom.open();
```

### Create a conference room using code only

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

### Get conference rooms list using built-in UI
```javascript
sylrtc.confRoom.openList();
```

### Get conference rooms list using code only

```javascript
sylrtc.confRoom.getList().then((data) => {
  // expiration_time: "2021-01-22T22:38:40.000Z"
  // invited_person_name: "Test User"
  // last_used_at: "2021-01-21T23:34:35.000Z"
  // room: "Test Room"
  // token: "aaf499a69391b2c9763c7956f1472da069f5802febd453ae401209cdfdd56908"
}).catch(error => console.log(error));
```