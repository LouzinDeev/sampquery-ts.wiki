## async getServerInformation()
```js
const sampquery = require("@louzindeev/sampquery");

const samp = new sampquery.SampQuery("172.17.78.33", 7777);

samp.getServerInformation().then((info) => {
    console.log(info);
})

// This function return's a serverInformationPacket Object / interface Promise. so `info` contains an Object with serverInformationPacket data.
```
## async getServerRules()
```js
const sampquery = require("@louzindeev/sampquery");

const samp = new sampquery.SampQuery("172.17.78.33", 7777);

samp.getServerRules().then((info) => {
    console.log(info);
})

// This function return's a Array of serverRulesPacket Object / interface Promise. so `info` contains an Object with an array serverRulesPacket data.
```
## async getServerDetailedInformation()
```js
const sampquery = require("@louzindeev/sampquery");

const samp = new sampquery.SampQuery("172.17.78.33", 7777);

samp.getServerDetailedInformation().then((info) => {
    console.log(info);
})
// This function return's a Array of serverDetailedInformationPacket Object / interface Promise. so `info` contains an Object with an array serverDetailedInformationPacket data.
```
## async getServerClientList()
```js
const sampquery = require("@louzindeev/sampquery");

const samp = new sampquery.SampQuery("172.17.78.33", 7777);

samp.getServerClientList().then((info) => {
    console.log(info);
})
// This function return's a Array of serverClientListPacketObject / interface Promise. so `info` contains an Object with an array serverClientListPacket data.
```