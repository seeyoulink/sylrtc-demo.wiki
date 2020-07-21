In the SeeYouLink RTC implementation, being in the room is necessary to be able to initiate and receive calls, as well as to know the presence status (online/offline) of peers. By default, if the room is not specified using room_name config param, users joining the default room - named after client_id param value. If room_name is specified, the user will join room named like <client_id>-<room_name>. Here are examples:

```javascript
sylrtc.configure({
user: {
  id: '0001',
  full_name: 'Jon Doe'
},
credentials: {
  client_id: 'acme',
  client_token: '3464374557457457854'
}});
```

After connecting, the user will join room 'acme'.

```javascript
sylrtc.configure({
  user: {
    id: '0001',
    full_name: 'Jon Doe'
  },
  credentials: {
    client_id: 'acme',
    client_token: '3464374557457457854'
  },
  room_name: 'myroom1'
});
```
After connecting, the user will join room 'acme-myroom1'.
