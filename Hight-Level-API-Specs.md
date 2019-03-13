# BladeIron Client API (WIP)

There are two different APIs in 11BE:
#### Low-level **BladeIron jsonrpc API**
 - For internal calls and debugging.
 - called through JSONRPC requests. 
#### High-level **BladeIronClient class API** 
 - For developing dApps.

#### Here we will first focus on the high-level one.
# 



#### 1. RPC server configure & connection
|   Method Call   | Returns Promise|        Resolve Returns          |
|--|--|--|
| **connectRPC(options)**     |true|         Bool             |
| **init**      |true|      Config & State Object      |
| **connectABI(ctrName, ctrAddr, suffix, condType)**|true| {ctrName_suffix: ctrAddr}|

##### Options 
In *connectRPC*, the input options are passed in as single object that can have the following contents:
 - **appName**: String used to reference the dapp
 - **artifactDir**: Full path to Truffle-generated contract artifact (folder)
 - **conditionDir**: Full path to 11BE function call conditions (folder)
 - **contracts**: List of objects, each must contains two keys: 
   - *ctrName*: String used to reference the contract.
   - *conditions*: List of available condition types (see below)
- **account**: Wallet address to be used to interact with contracts of the app.
 - **networkID**: integer, indicating which ethereum network the app was deployed.
 - **version**: app version.

Example:
```
 {
 	"appName": "DLogs",
 	"artifactDir": "/home/jasonlin/Proj/Playground/dlogs/build/contracts",
  	"conditionDir": "/home/jasonlin/Proj/Playground/ethsf_dlogs/conditions",
  	"contracts": [{ "ctrName": "DLogs", "conditions": ["Sanity"] }],
        "account": "0xf053b7f56beffbf660bbf81a7fd98880f1f550e7",
  	"networkID": 4,
  	"version": "1.0"
 }
```
##### connectABI(): instances of same contract ABI
This function adding an ABI binding of pre-defined contracts that points to different instance address.
It is more common in contracts that are dynamically created by calling smart contract functions, such as
ENS bids.

If the contract binding is successful, returns an object with a key of the alias of instance (with contract name and 
a given suffix. connected with underscore), as well as the contract address provided in its value.

#### 2. Ethereum (geth) related methods
| Method Calls                  | Return Promise |         Resolve returns          |
|--|--|--|
| **call(ctrName)(callName)(args)**  | true |     smart contract (constant) call returns   |
| **sendTk(ctrName)(callName)(args)(amount)**  |true|       QID             |
| **sendTx(tokenSymbol)(toAddress, UnitAmount)**  |true|       QID             |
| **allAccounts()**  |true|         [addr1, addr2, ...]             |
| **linkAccount(address)**  |true|         Bool             |
| **getTkObj(ctrName)(callName)(args)(amount)**  |true|         jobObj             |
| **processJobs(jobObjList)**  |true|         QID             |
| **getReceipts(QID)**  |true|         Receipt Object             |
| **Tk(ctrName)(callName)(args)(amount)** |false|function list (for manualGasBatch())|
| **manualGasBatch(gasAmount)(...fns)**|true| QID |

As you can see, many of the API calls are [curried functions](https://en.wikipedia.org/wiki/Currying). BladeIron learns about the dapp smart contract (ctrName) by parsing contract ABI. When performing smart contract transaction (sendTk). The amount of gas used will be calculated automatically. If function is payable, just pass the amount (in Wei) in call. It is also possible to collect multiple contract call job object via multiple getTkObj() calls and then passed the ordered-list into processJobs() for batched transactions.

Note that many features related Ethereum require main UI master password to be unlocked to be callable. Also notice that **_all functions that interact with BladeIron rpc-websocket server will returns ES6 promises. The return values in the table merely shows what the resolved promises will return._**

Of course, the **real super power** of BladeIron is batched job queue, which can be accessed in BladeIron high-level API manualGasBatch, as demonstrated below:

```
this.manualGasBatch(2000000)(
        this.Tk('DAI')('approve')(ctrAddr, tokenAmount)(),
        this.Tk(this.ctrName)('ctr_fn_call')(args1, args2)()
).then((QID) =>
{
        return this.getReceipts(QID).then((QIDlist) => { return {[QID]: QIDlist} });
});
```

The gasAmount parameters are fallback default when BladeIron cannot properly estimate the cost. each tasks enqueued using Tk() function call with same parameters as sendTk. Once executed, the receipts of the batch jobs can be queried
using getReceipts with its QID.

#### 3. IPFS (go-ipfs) related methods
| Method Calls                  | Return Promise |         Resolve Returns          |
|--|--|--|
| **ipfsId()** |true| ipfs id object  |
| **ipfsPinList()** |true| ipfs pin list |
| **ipfsGetConfigs()** |true| ipfs config object |
| **ipfsSetConfigs(entry, value)** |true| ipfs config modified response |
| **pingIPFSPeer(nodehash)** |true| object |
| **findIPFSPeer(nodehash)** |true| ipfs dht peer query response |
| **ipfsSwarmConnect(multiAddr)** |true| ipfs swarm connect response |
| **ipfsSwarmDisonnect(multiAddr)** |true| ipfs swarm disconnect response |
| **ipfsPut(filePath)** |true| Object: { filePath, ipfsHash } |
| **ipfsRead(ipfsHash)** |true| Buffer |
| **ipnsPublish(ipfsHash)**|true| Object: { nameHash, ipfsHash }|
| **pullIPNS(ipnsHash)** |true| Object |
| **ipfs_pubsub_subscribe(topic)(handler)** |true| Bool |
| **ipfs_pubsub_publish(topic, msgBuffer)** |true| Bool |
| **ipfs_pubsub_unsubscribe(topic)** |true| Bool |
| **ipfs_pubsub_update_handler(topic)(handler)** |true| Bool |

For the most part, IPFS related functions are faithfully replicated from go-ipfs-js API. Currently we have certain case-specific design such as pulling IPNS always assuming JSON in return. Note that BladeIron handles all IPFS pubsub request via server and then emit unified rpc-webocket event to client, the topic can be found in the object content of the event. On the client side, a dispatcher will be used to handle all IPFS pubsub event, where topic-specific handler can be installed, just like regular PUBSUB. This allows simplifying server-client communication while supporting multiple pubsub from potentially many different backend node services that BladeIron server connects to. 

#### 4. Utility Functions

These functions are taken or expanded from existing web3.utils.

| Method Calls                  |         Returns          |
|--|--|
| **toAddress(HexStr)** | Ethereum address |
| **toAscii(Input)** | Ascii |
| **toHex(Input)** | Hex |
| **toBigNumber(Input)** | BigNumber |
| **toDecimal(Input)** | decimals |
| **toWei(Input, unit)** | wei number |
| **fromWei(Input, unit)** | <unit> number |
| **bytes32ToAddress(bytes32Str)** | Ethereum address |
| **bytes32ToDecimals(bytes32Str)** | Decimals |
| **bytes32ToBigNumber(bytes32Str)** | BigNumber |
| **bytes32ToAscii(bytes32Str)** | ASCII |
| **verifySignature(sigObj)** | bool | 

As mentioned, we expanded the web3 utility functions, mostly focus on unit / type conversions, for parsing outputs from smart contract calls.

`verifySignature` is used to verify non-transaction signature against payload. The `sigObj` of `verifySignature` is an object contain `payload`, `v`, `r`, `s`, `networkID`. The `payload`, `r`, and `s` must be `Buffer`, while `v` and `netWorkID` are `Number`.

#### 5. Merkle Tree Functions
| Method calls | Returns |
| -- | -- |
| **makeMerkleTree(HexArray leaves)** | merkleTree instance |
| **getMerkleProof(HexArray leaves, Hex targetLeaf)** | [HexArray proof, HexArray isLeft, Hex merkleRoot] |

The input argument `leaves` is an array of hex values which contains the leaves of a tree. The `makeMerkleTree()` method returns `merkleTree` instance which include the leaves, sorted by their buffer. The `getMerkleProof()` can prepare the required data to validate the `targetLeaf`. To validate a leave, one can follow the code here (a smart contract) https://github.com/elevenbuckets/merkle_tree/blob/master/truffle/contracts/MerkleTreeValidator.sol#L31-L47 .

For more information about the `merkleTree` instance, see https://github.com/elevenbuckets/merkle_tree

## Notes:
 - We are still working on implementing app-specific ACL (access control).
 - 11BE handles ERC20 Token transfer in the same functions sending Ether, simply change Symbol from 'ETH' to specific token.
 - Currently all transfer / send related functions are not yet exposed within high-level functions, due to ongoing ACL development. 
 - BladeIron _**does**_ support signing messages with wallet keys in low-level API, but is limited for non-transaction signature.
 