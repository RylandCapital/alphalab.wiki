## Introduction

Mirror protocol offers 2 ways to interact with the protocol 
- Query the blockchain 
- Query the GraphQL API 

We can get the list of mAssets and their addresses from the [Interchain Access] section of documentation though this is woefully incomplete. For complete variant, use the GraphQL API.

Some of the useful queries includes:

[Interchain Access]:https://docs.mirror.finance/networks

## Querying the Blockchain 

Can query the Mint contract to get a list of open positions.
```
{
  "positions": {
    "limit": 8,
    "owner_addr": "terra1...",
    "start_after": "10000000"
  }
}
```
* Limit if is max of 30
* `owner_addr` is optional 
* Can be used to get a list of all the positions

## Querying GraphQL API 
* CDPs
    * Tokens refer to the addresses of the `mAssets` 
    * Addresses refer to terra wallet owners 
```
{
  cdps(
    address: ["terra1r2csq5na8p5d65n72eqa24x9ze2tedwfpze3jx"]
    tokens: ["terra149755r3y0rve30e209awkhn5cxgkn5c8ju9pm5"]
    maxRatio: 10
  ) {
    id
    address
    token
    mintAmount
    mintValue
    collateralToken
    collateralAmount
    collateralValue
    collateralRatio
    minCollateralRatio
  }
}
```json
* Liquidations 
    * Unclear if this is passed or present liquidations. Leanings towards past liquidations
```
{
  liquidations {
    id
    address
    token
    mintAmount
    mintValue
    collateralToken
    collateralAmount
    collateralValue
    collateralRatio
    minCollateralRatio
  }
}
```  
* Richlist 
    * Pass the address of the `mAsset`
```
{
  richlist(token:"terra149755r3y0rve30e209awkhn5cxgkn5c8ju9pm5"){
    address
    balance
  }
}
```
* Trading volume 
    * `address` is that of the user not the token 
    * `to` and `from` are `datetime` numbers. Can generate this with js using 
```js
const d1 = new Date("01/01/22")
d1.getTime()
```
```
{
  tradingVolume(
    to: 1643644800000000
    from: 1
    address:"terra1n0k24k3l6z5w2j38gzst3wuwarj0wegakkd24x"
  )
}
```