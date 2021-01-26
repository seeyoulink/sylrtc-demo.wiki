Quick call links can be used by your user to get on the call with people outside of their organizations without requiring those people to register the accounts or enter passwords. Once generated, quick call links are valid for 24 hours. After 24 hours the link (and associated quick call token) expires and cannot be used.

To generate a quick call link, call “quick_calling” on our API and pass client_id, client_token, username,  user_full_name, invited_person_name, and optional avatar and room. username and  user_full_name are of the person that invites- current user.

Here is an example:

```javascript
$.get('/api/quick_calling/', {
  client_id: client_id,
  client_token: client_token,
  username: username,
  user_full_name: user_full_name,
  avatar: avatar,
  invited_person_name: invited_person_name,
  room: room
}, (data, status, xhr) => {
  console.log(data);
  if (data.error) {
    console.log('Error: ' + data.error);
  } else {
    const localtime = new Date(data.data.expiration_time).toString().split(' GMT')[0];
    console.log('Here is quick call link on SeeYouLink rtc3 server: ' + data.data.quick_call_link);
    console.log('Here is quick call token that you can use to create quick call link pointing to the page on your server: ' + data.data.quick_call_token);
    console.log('It will expire at ' + localtime + '.');
  }
});
```

You can create a landing page for quick call links on your server in order to fully customize the user experience to match your brand. You can get started by copying the “calling.html” page from our demo to your server.

### Get quick links using built-in UI

```javascript
  sylrtc.quickLinks.open();
```

### Get quick links using code only
```javascript
  sylrtc.quickLinks.get().then(data => {
    // example of the data object
    // accessible_from: "2021-01-26T10:03:10.000Z"
    // accessible_to: "2021-01-27T10:03:10.000Z"
    // created_at: "2021-01-26T10:03:10.000Z"
    // mode: "collaboration"
    // room_id_token: "c590d2bfbe26ba5a4c549b87146a22da79e22bc79b9c42e17229d3340dd3bc69"
    // title: "Test conference"
  }).catch(error => console.log(error));
```