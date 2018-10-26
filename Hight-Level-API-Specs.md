# BladeIron Client API (Draft)

There are two different APIs in 11BE:
#### Low-level **BladeIron jsonrpc API**
 - For internal calls and debugging.
 - called through JSONRPC requests. 
#### High-level **BladeIronClient class API** 
 - For developing dApps.

#### Here we will first focus on the high-level one.
# 



#### 1. RPC server configure & connection
|   Method Call   |             Returns          |          Error          |
|--|--|--|
| **connectRPC(options)**     |         Bool             |        404              |
| **init**      |                                Object  |        404              |

##### Options 
In *connectRPC*, the input options are passed in as single object that can have the following contents:
 - **appName**: String used to reference the dapp
 - **artifactDir**: Full path to Truffle-generated contract artifact (folder)
 - **conditionDir**: Full path to 11BE function call conditions (folder)
 - **contracts**: List of objects, each must contains two keys: 
   - *ctrName*: String used to reference the contract.
   - *conditions*: List of available condition types (see below)
 - **networkID**: integer, indicating which ethereum network the app was deployed.
 - **version**: app version.

Example:
```
 {
 	"appName": "DLogs",
 	"artifactDir": "/home/jasonlin/Proj/Playground/dlogs/build/contracts",
  	"conditionDir": "/home/jasonlin/Proj/Playground/ethsf_dlogs/conditions",
  	"contracts": [{ "ctrName": "DLogs", "conditions": ["Sanity"] }],
  	"networkID": 4,
  	"version": "1.0"
 }
```
#### 2. Ethereum (geth) related methods
| Method Calls                  |         Returns          |          Error          |
|--|--|--|
| **call(ctrName)(callName)(args)**  |     smart contract (constant) call returns   |        404              |
| **sendTk(ctrName)(callName)(args)(amount)**  |       QID             |        404              |
| **allAccounts()**  |         [addr1, addr2, ...]             |        404              |
| **linkAccount(address)**  |         Bool             |                      |
| **getTkObj(ctrName)(callName)(args)(amount)**  |         jobObj             |                      |
| **processJobs(jobObjList)**  |         QID             |         404             |
| **getReceipts(QID)**  |         Receipt Object             |        404              |

The first two calls are both [curried functions](https://en.wikipedia.org/wiki/Currying). BladeIron learns about the dapp smart contract (ctrName) by parsing contract ABI. When performing smart contract transaction (sendTk). The amount of gas used will be calculated automatically. If function is payable, just pass the amount (in Wei) in call. It is also possible to collect multiple contract call job object via multiple getTkObj() calls and then passed the ordered-list into processJobs() for batched transactions.

Note that many features related Ethereum require main UI master password to be unlocked to be callable. Also notice that since these calls gets results via JSON-RPC server, the returned object is formatted following JSONRPC standard where you can find the *actual* results in its 'result' k-v pair. For example:

```
[-= ElevenBuckets@DevCon4 =-]$ dlogs.getReceipts('1667431e-d153-4da2-8c23-2b271ded9f56')
{ jsonrpc: '2.0',
  id: '20d62805-dc6b-4063-9988-d797286e18b1',
  result: 
   [ { blockHash: '0x93b85339b13b9a82a450782e92bbfca73f2e85e5bd634b41ffe34645be99be09',
       blockNumber: 3229646,
       contractAddress: null,
       cumulativeGasUsed: 811000,
       from: '0xb440ea2780614b3c6a00e512f432785e7dfafa3e',
       gasUsed: 36518,
       logs: [Array],
       logsBloom: '0x00000000000000000002800000000000000000000400000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000008020000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000050000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000002000000000000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000',
       status: '0x1',
       to: '0x24fb0c079f1132bf83f0c4dfde62347267add334',
       transactionHash: '0x37869d6eaa73f8def04ebf34f26404bc61e57c5e205b6c8724e81bd65fd07f9e',
       transactionIndex: 1 } ] }
[-= ElevenBuckets@DevCon4 =-]$
```
The code block above shows the returns from a 'getReceipts' call. In addition to the actual answer put under the 'result' key of the receipt, there were also some typical jsonrpc outputs.

#### 3. IPFS (go-ipfs) related methods
| Method Calls                  |         Returns          |          Error          |
|--|--|--|
| **ipfsId()** | Object: { id, publicKey, addresses, agentVersion, protocolVersion }  | 404 |
| **ipfsPut(filePath)** | Object: { filePath, ipfsHash } | 404 |
| **ipfsRead(ipfsHash)** | Buffer | 404 |
| **ipnsPublish(ipfsHash)**| Object: { nameHash, ipfsHash }| 404 |
| **pullIPNS(ipnsHash)** | Object | 404 |

For the most part, IPFS related functions are faithfully replicated from go-ipfs-js API. Currently we have certain case-specific design such as pulling IPNS always assuming JSON in return.

#### 4. Utility Functions

These functions are taken or expanded from existing web3.utils.

| Method Calls                  |         Returns          |          Error          |
|--|--|--|
| **toAddress(HexStr)** | Ethereum address | throw |
| **toAscii(Input)** | Ascii | throw |
| **toHex(Input)** | Hex | throw |
| **toDecimal(Input)** | decimals | throw |
| **toWei(Input, unit)** | wei number | throw |
| **fromWei(Input, unit)** | <unit> number | throw |
| **bytes32ToAddress(bytes32Str)** | Ethereum address | throw |
| **bytes32ToDecimals(bytes32Str)** | Decimals | throw |
| **bytes32ToBigNumber(bytes32Str)** | BigNumber | throw |
| **bytes32ToAscii(bytes32Str)** | ASCII | throw |

As mentioned, we expanded the web3 utility functions, mostly focus on unit / type conversions, for parsing outputs from smart contract calls.

## Notes:
 - We are still working on implementing app-specific ACL (access control).
 - 11BE handles ERC20 Token transfer in the same functions sending Ether, simply change Symbol from 'ETH' to specific token.
 - Currently all transfer / send related functions are not yet exposed within high-level functions, due to ongoing ACL development. 
 