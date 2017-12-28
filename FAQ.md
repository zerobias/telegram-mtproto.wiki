# FAQs

* [API requests](#api-requests)
  * [How to send objects](#how-to-send-objects)
* [Storage](#storage)
  * [How to login without entering SMS codes every time](#how-could-i-login-without-entering-sms-codes-every-time)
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

### How could I login without entering SMS codes every time?

Library uses storage adapters to save authorization. [storage-fs](https://github.com/zerobias/telegram-mtproto/tree/feature/mtproto3/packages/mtproto-storage-fs) for nodejs and [storage-browser](https://github.com/zerobias/telegram-mtproto/tree/feature/mtproto3/packages/mtproto-storage-browser) for browsers.
They work in the background and will save necessary info right after your authorization. Every library instance connected to the same adapter will be the same.

The library has separate [test](https://github.com/zerobias/telegram-mtproto/blob/feature/mtproto3/packages/telegram-mtproto/test/node.test.js#L152) to ensure that we can use previously saved authorization


```js
const { Storage } = require('mtproto-storage-fs')
const storagePath = './storage.json'

const firstInstance = MTProto({
  app: {
    storage: new Storage(storagePath),
  }
})

// ... auth, sms code, exit

const secondInstance = MTProto({
  app: {
    storage: new Storage(storagePath), // New instance but the same file
  }
})

await secondInstance('help.getNearestDc')
await secondInstance('messages.getDialogs', {
  limit: 100,
})
// Typical requests; checks that everything works as expected

```

## Authorization

### How to obtain your API key

You can get your API key [here](//my.telegram.org)

### How to handle Two Factor Authorization