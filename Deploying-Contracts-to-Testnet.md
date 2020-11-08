Here's how you can deploy your smart contracts to the RSK Testnet.

1) You need to configure the truffle-config.js with the network and provider.

`rskTestnet: {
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
      gasPrice: Math.floor(minimumGasPriceTestnet * TESTNET_GAS_MULT),
      networkCheckTimeout: 1e6,
      timeoutBlocks: 100,
    }`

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
> Network name:    'rskTestnet'
> Network id:      31
> Block gas limit: 0x67c280


1_initial_migration.js
======================

   Replacing 'Migrations'
   ----------------------
   > transaction hash:    0xc89fde1281b02bda015f1abd26ef9b446e3eb5d539f79ae86fe524d139608fd9
   > Blocks: 2            Seconds: 73
   > contract address:    0x6B4Eb944Da278399e60898014f95ED359f141569
   > block number:        1327354
   > block timestamp:     1604842490
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.098836118462362688
   > gas used:            264009
   > gas price:           0.065164 gwei
   > value sent:          0 ETH
   > total cost:          0.000017203882476 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000017203882476 ETH


2_rsk_key_management.js
=======================

   Replacing 'RSKKMSFactory'
   -------------------------
   > transaction hash:    0x028cafd2363a225f8a3fa9b4a978ca6831eff7c038d150453db0c1f5437027b1
   > Blocks: 1            Seconds: 49
   > contract address:    0x5d32335f94A5A48eA84Ae7B2cbc13668989d8dae
   > block number:        1327357
   > block timestamp:     1604842573
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.098736754114422688
   > gas used:            1482812
   > gas price:           0.065164 gwei
   > value sent:          0 ETH
   > total cost:          0.000096625961168 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000096625961168 ETH


3_rsk_simple_key_management.js
==============================

   Deploying 'RSKSimpleKeyManagement'
   ----------------------------------
   > transaction hash:    0x99f9dba7971c8127ca2b17221af7a8b01024867da177992f4e0ef9a8c8e4c83c
   > Blocks: 1            Seconds: 25
   > contract address:    0xb5Ba08a948233EAA9d469A92d8883fE93e00A32d
   > block number:        1327361
   > block timestamp:     1604842679
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.098660003564238688
   > gas used:            1150783
   > gas price:           0.065164 gwei
   > value sent:          0 ETH
   > total cost:          0.000074989623412 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000074989623412 ETH


4_rsk_whitelabeled_key_management.js
====================================

   Deploying 'RSKWhiteLabeledKeyManagement'
   ----------------------------------------
   > transaction hash:    0xd70c6e94a60c66e47d2f4b46014cde9f9a64b667e6390ce8fb9a4ec40d78b072
   > Blocks: 2            Seconds: 65
   > contract address:    0xd2781E6174b0BD46e6F6768d8a20ec74E646AA9e
   > block number:        1327364
   > block timestamp:     1604842826
   > account:             0x409a039C93028C00A851054767123EBb389625A9
   > balance:             0.098536444539902688
   > gas used:            1869101
   > gas price:           0.065164 gwei
   > value sent:          0 ETH
   > total cost:          0.000121798097564 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000121798097564 ETH


Summary
=======
> Total deployments:   4
> Final cost:          0.00031061756462 ETH


truffle(rskTestnet)>