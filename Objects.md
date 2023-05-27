# Objects
## serverInformationPacket
```js
// TypeScript Interface
const serverInfo: serverInformationPacket = {
    isPassworded : boolean, // 1 / 0
    maxPlayers : number, // 100
    playerCount : number, // 80
    hostname : string, // SA-MP Server
    gamemode : string, // My cool gamemode
    language : string // My language
}
// JavaScript Object
const serverInfo = {
      isPassworded : boolean, // 1 / 0
    maxPlayers : number, // 100
    playerCount : number, // 80
    hostname : string, // SA-MP Server
    gamemode : string, // My cool gamemode
    language : string // My language
}
```
## serverRulesPacket
```js
// TypeScript Interface
const serverRules: serverRulesPacket = {
      ruleName: string,
    ruleValue: string
}
// JavaScript Object
const serverRules = {
      ruleName: string,
    ruleValue: string
}
```
## serverDetailedInformationPacket
```js
// TypeScript Interface
const serverDetailedInfo: serverDetailedInformationPacket = {
      playerId: number,
    playerName: string,
    playerScore: number,
    playerPing: number
}
// JavaScript Object
const serverDetailedInfo = {
    playerId: number,
    playerName: string,
    playerScore: number,
    playerPing: number
}
```
## serverClientListPacket
```js
// TypeScript Interface
const serverClientList: serverClientListPacket = {
    name: string,
    score: number
};
// JavaScript Object
const serverClientList = {
    name: string,
    score: number
};
```
## E_SAMPQUERY_ERROR
```js
enum E_SAMPQUERY_ERROR {
    NONE = 0,
    SOCKET_ERROR = 1,
    INVALID_HOST = 2,
    INVALID_PACKET_LEN = 3
}
```
## sampqueryErrorInterface
```js
// TypeScript Interface
const errorInterface: sampqueryErrorInterface = {
    errorID: E_SAMPQUERY_ERROR,
    data: string
}
// JavaScript Object
const errorInterface = {
    errorID: E_SAMPQUERY_ERROR,
    data: string
}
```