# FAQs

* [API requests](#api-requests)
  * [How to send objects](#how-to-send-objects)
* [Storage](#storage)
* [Authorization](#authorization)
  * [How to obtain your API key](#how-to-obtain-your-api-key)
  * [How to handle Two Factor Authorization](#how-to-handle-two-factor-authorization)

## API requests

### How to send objects

When making API calls simple types like integers and strings can be passed as native javascript types, but to send objects you need to specify corresponding type name in `_` field.

For example let's take this method
```tl
channels.getFullChannel#8736a09 channel:InputChannel = messages.ChatFull;
```

You need to specify `InputChannel` object here, which looks like this
```tl
inputChannelEmpty#ee8c1e86 = InputChannel;
inputChannel#afeb712e channel_id:int access_hash:long = InputChannel;
```

This is how it will look in JavaScript:

```js
const myChannel = {
  _: 'inputChannel',
  channel_id: 123,
  access_hash: '...'
};

client('channels.getFullChannel', { channel: myChannel })
  .then(console.log)
```

Notice that if you want to send `inputChannelEmpty` you don't need to specify `channel` property at all

```js
client('channels.getFullChannel', {  })
  .then(console.log)
```


## Storage


## Authorization

### How to obtain your API key

You can get your API key [here](//my.telegram.org)

### How to handle Two Factor Authorization