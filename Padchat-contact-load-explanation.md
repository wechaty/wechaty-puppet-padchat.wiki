### Background

`Padchat` implementation is based on iPad protocol, so the behaviors are mostly same as iPad. Imagine you logged into your Wechat on iPad, you will see the app loading your contact information for you. That's what we need to do every time for a new login user. We will load the contact locally for the user and save it for future usage. 

### Design
`Padchat` implementation has cache to save the contact and room data loaded from wechat. This cache is both in memory and on dist, which is using [flash-store](https://github.com/zixia/flash-store). That means the contact and room information is saved locally when you using `Padchat` protocol to connect `wechaty`.

So when you try to get all the contacts or rooms, you are getting them from the cache, not directly from wechat. which means the data might not be complete. This design is for performance and safety consideration, get all contact is resource consuming, if we do this directly to wechat, the account will have more risk of being banned. 

### Detail implementation explained

This scenario is for a new login user logged in with `Padchat`:
After the login event get triggered, `Padchat` will load all contacts and rooms for you, during this time, if you call `Contact.findAll()` or `Room.findAll()`, you will get part of your contacts/rooms back, not the full list. When the `Padchat` protocol loaded all the data, you can get the full list of the data you want. You can listen to event `ready` to know when the data is ready to use, check [here](https://github.com/Chatie/wechaty-puppet/issues/7) to see how to use it.

Not the end, if you loaded part of the contacts or rooms the first time you started `wechaty` with `Padchat`, then you stopped the program, then you started again, the data you already loaded won't lose, it will be kept on your disk, and can be picked up, so you can continue the load in half way. That is to say, if you finished the loading with one account, and login again, the loading time will be just several seconds, cause they are all loaded from your local disk, which is super fast. 