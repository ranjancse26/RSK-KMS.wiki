Here's how you can deploy your smart contracts to the RSK Testnet.

1) You need to configure the truffle-config.js with the network and provider.

```javascript
testnet: 
{
      provider: () => new HDWalletProvider({
        mnemonic: {
          phrase: testnetSeedPhrase,
        },
        providerOrUrl: 'https://public-node.testnet.rsk.co/2.0.1/',
        // Higher polling interval to check for blocks less frequently
        pollingInterval: 10e3,
      }),
      // Ref: http://developers.rsk.co/rsk/architecture/account-based/#chainid
      network_id: 31,
      gasPrice: Math.floor(gasPriceTestnet * TESTNET_GAS_MULT),
      networkCheckTimeout: 1e6,
      timeoutBlocks: 100,
}
```

2) Get the min gas price. HTTP Post Request to https://public-node.testnet.rsk.co/2.0.1/
 with the json body as {"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["latest",false],"id":1}
3) Connect to the test network as below
4) Deploy contracts using migrate command.

truffle(rskTestnet)> migrate --reset

Compiling your contracts...
===========================
> Compiling .\contracts\Migrations.sol
> Compiling .\contracts\Ownable.sol
> Compiling .\contracts\RSKKeyManagement.sol
> Compiling .\contracts\RSKSimpleKeyManagement.sol
> Compiling .\contracts\RSKWhiteLabeledKeyManagement.sol
> Artifacts written to E:\Hackathon\RKS\checkin\RSK-KMS\build\contracts
> Compiled successfully using:
   - solc: 0.6.2+commit.bacdbe57.Emscripten.clang



Starting migrations...      
======================      
> Network name:    'testnet'
> Network id:      31       
> Block gas limit: 0x67c280 

1_initial_migration.js
======================

   Replacing 'Migrations'
   ----------------------
   > transaction hash:    0x7015bbc306077eaac59b066cdbec83d4866b31454df31cc12a692caf296a1d13
   > Blocks: 2            Seconds: 61
   > contract address:    0x99c827619f858Eb2Da12fd0503f5188828561301
   > block number:        1331171
   > block timestamp:     1604970986
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.097889314474126606
   > gas used:            264009
   > gas price:           0.071500002 gwei
   > value sent:          0 ETH
   > total cost:          0.000018876644028018 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000018876644028018 ETH


2_rsk_key_management.js
=======================

   Replacing 'RSKKMSFactory'
   -------------------------
   > transaction hash:    0xccc60188ca789a9286860c43ae46bd378db5ff56bcbe5af30bf37b1723494004
   > Blocks: 1            Seconds: 65
   > contract address:    0xdd384168bF2670FEC4589FAedd323013517fBa93
   > block number:        1331174
   > block timestamp:     1604971088
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.097780288768576936
   > gas used:            1482812
   > gas price:           0.071500002 gwei
   > value sent:          0 ETH
   > total cost:          0.000106021060965624 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000106021060965624 ETH


3_rsk_simple_key_management.js
==============================

   Replacing 'RSKSimpleKeyManagement'
   ----------------------------------
   > transaction hash:    0x1c9108bed5a78f2153fb6b3e6c6e5782cf7ccd7e0a38a6e7df86e3715123de3e
   > Blocks: 2            Seconds: 65
   > contract address:    0x7B9039415B0cC81D1BB55fC0A3AfC75E65289D7F
   > block number:        1331178
   > block timestamp:     1604971199
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.097696075637221324
   > gas used:            1150783
   > gas price:           0.071500002 gwei
   > value sent:          0 ETH
   > total cost:          0.000082280986801566 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000082280986801566 ETH


4_rsk_whitelabeled_key_management.js
====================================

   Replacing 'RSKWhiteLabeledKeyManagement'
   ----------------------------------------
   > transaction hash:    0xaf3f3516edf39ecab6c1534f9cecb0f1358176366da76afe958088e63eca6b34
   > Blocks: 1            Seconds: 81
   > contract address:    0x91c4E41C6F373F06d5E0D7D6eb80293C72907F93
   > block number:        1331181
   > block timestamp:     1604971328
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.097560502767429076
   > gas used:            1869101
   > gas price:           0.071500002 gwei
   > value sent:          0 ETH
   > total cost:          0.000133640725238202 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000133640725238202 ETH


Summary
=======
> Total deployments:   4
> Final cost:          0.00034081941703341 ETH


truffle(testnet)>