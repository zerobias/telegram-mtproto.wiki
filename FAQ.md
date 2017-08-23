# FAQs

* [API requests](#api-requests)
  * [How to send objects](#how-to-send-objects)
* [Storage](#storage)
* [Authorization](#authorization)
  * [How to handle Two Factor Authorization](#how-to-handle-two-factor-authorization)

## API requests
### How to send objects
When making API calls simple types like integers and strings can be passed as native javascript types, but to send objects you need to specify corresponding type name in `_` field like this
```js
const myChannel = {
  _: 'inputChannel',
  channel_id: 123,
  access_hash: '...'
};

client('channels.getFullChannel', { channel: myChannel })
  .then(console.log)
```

## Storage

## Authorization
### How to handle Two Factor Authorization