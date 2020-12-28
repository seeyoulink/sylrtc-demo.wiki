You can send an SMS message to any phone number. Be sure to connect to the rtc server before you try to call or perform the configure method passing the credentials and the user object.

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

And then

```javascript
sylrtc.sms.open();
```