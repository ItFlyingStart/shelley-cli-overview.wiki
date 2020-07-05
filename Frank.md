# Frank

He wants to become a stake pool operator for Cardano Shelley.
Here are the steps that he needs to carry out:
![Frank's action list](./images/frank_action_list.png)

## 1. Build cardano-node executable files

![Build cardano-node](./images/Build_cardano_node_executable_files.png)

**Step 1**: Debian/Ubuntu

Prepare a machine with the operating system Debian or Ubuntu.

**Step 2**: Install packages

Install the next packages:
```
$ sudo apt-get update -y
$ sudo apt-get -y install build-essential pkg-config libffi-dev libgmp-dev libssl-dev libtinfo-dev libsystemd-dev zlib1g-dev make g++ tmux git jq wget libncursesw5
```

**Step 3**: Download, unpack, install and update Cabal

***Install Cabal***
```
$ wget https://downloads.haskell.org/~cabal/cabal-install-3.2.0.0/cabal-install-3.2.0.0-x86_64-unknown-linux.tar.xz
$ tar -xf cabal-install-3.2.0.0-x86_64-unknown-linux.tar.xz
$ rm cabal-install-3.2.0.0-x86_64-unknown-linux.tar.xz cabal.sig
$ mkdir -p ~/.local/bin
$ mv cabal ~/.local/bin/
```

Add `PATH` to `.bashrc`-file

```
export PATH="~/.cabal/bin:$PATH"
export PATH="~/.local/bin:$PATH"
```

Update cabal
```
$ source .bashrc
$ cabal update
```

***Install GHC***
```
$ wget https://downloads.haskell.org/~ghc/8.6.5/ghc-8.6.5-x86_64-deb9-linux.tar.xz
$ tar -xf ghc-8.6.5-x86_64-deb9-linux.tar.xz
$ rm ghc-8.6.5-x86_64-deb9-linux.tar.xz
$ cd ghc-8.6.5
$ ./configure
$ sudo make install
$ cd ..
```

***Install Libsodium***
```sh
$ git clone https://github.com/input-output-hk/libsodium
$ cd libsodium
$ git checkout 66f017f1
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
$ cd ..
```

```sh
$ export LD_LIBRARY_PATH="/usr/local/lib:$LD_LIBRARY_PATH"
```

**Step 4**: Download the source code for `cardano-node`

```
$ git clone https://github.com/input-output-hk/cardano-node.git
$ cd cardano-node
$ git fetch --all --tags
```

**Step 5**: Build and install the node

***First build***

Replace `<the-tag-you-want>` with the tag that you want to retrieve and build the codes.
```
$ git checkout tags/<the-tag-you-want>
```

Add `overwrite-policy: always`in `.cabal/config`-file
```
$ cabal install cardano-node cardano-cli
```

***Next fetch and build***

Retrieve the latest codes
```
$ cd cardano-node
$ git fetch --all --tags
$ git tag
$ git checkout tags/<the-tag-you-want>
```

```
$ cabal install cardano-node cardano-cli
```

**Step 6**: Copy executable files

Copy the executable files to the host servers.

## 2. Setup nodes

![Setup cardano nodes](./images/Setup_cardano_nodes.png)

Frank has planned to have the next configuration for his nodes:

![Frank's nodes configuration](./images/Frank_nodes_configuration.png)

**Step 1**: Prepare node configuration files

Create the next directories in the working directory:
```sh
mkdir configuration
mkdir relay
mkdir block-one
mkdir block-two
```

Download `genesis`, `configuration` and `topology` files from https://hydra.iohk.io/job/Cardano/cardano-node/cardano-deployment/latest-finished/download/1/index.html

```sh
wget -O configuration/topology.json https://hydra.iohk.io/job/Cardano/cardano-node/cardano-deployment/latest-finished/download/1/shelley_testnet-topology.json
wget -O configuration/genesis.json https://hydra.iohk.io/job/Cardano/cardano-node/cardano-deployment/latest-finished/download/1/shelley_testnet-genesis.json
wget -O configuration/config.json https://hydra.iohk.io/job/Cardano/cardano-node/cardano-deployment/latest-finished/download/1/shelley_testnet-config.json
```

Run the next command to update the `config.json` file, because we have renamed `shelley_testnet-genesis.json` to `genesis.json`.

```sh
sed -i 's/shelley_testnet-genesis.json/genesis.json/g' configuration/config.json
```

Copy the configuration files to `relay`, `block-one` and `block-two`:
```sh
cp -avr configuration/ relay/
cp -avr configuration/ block-one/
cp -avr configuration/ block-two/
```

He makes the next modification in `relay/configuration/topology.json`:
```
{
  "Producers": [
    {
      "addr": "relays-new.shelley-testnet.dev.cardano.org",
      "port": 3001,
      "valency": 2
    },
    {
      "addr": "127.0.0.1",
      "port": 4510,
      "valency": 1
    },
    {
      "addr": "127.0.0.1",
      "port": 4520,
      "valency": 1
    }
  ]
}
```
And in `block-one/configuration/topology.json`:
```
{
  "Producers": [
    {
      "addr": "127.0.0.1",
      "port": 4500,
      "valency": 1
    }
  ]
}
```
And also in `block-two/configuration/topology.json`:
```
{
  "Producers": [
    {
      "addr": "127.0.0.1",
      "port": 4500,
      "valency": 1
    }
  ]
}
```

**Step 2**: Run `relay` node

The `relay` node is now ready and can be started:

```sh
cardano-node run \
    --topology relay/configuration/topology.json \
    --database-path relay/db \
    --socket-path relay/db/node.socket \
    --host-addr 127.0.0.1 \
    --port 4500 \
    --config relay/configuration/config.json
```

**Step 3**: Create cold keys

Create a new subdirectory `keys` under `block-one` and `block-two`:
```sh
mkdir block-one/keys
mkdir block-two/keys
```

Run the next command to create the cold keys for `block-one` and `block-two`:
```sh
cardano-cli shelley node key-gen \
    --cold-verification-key-file block-one/keys/cold.vkey \
    --cold-signing-key-file block-one/keys/cold.skey \
    --operational-certificate-issue-counter block-one/keys/coldcounter

cardano-cli shelley node key-gen \
    --cold-verification-key-file block-two/keys/cold.vkey \
    --cold-signing-key-file block-two/keys/cold.skey \
    --operational-certificate-issue-counter block-two/keys/coldcounter
```

**Step 4**: Create hot keys

Run the next command to create the hot keys for `block-one` and `block-two`:
```sh
cardano-cli shelley node key-gen-KES \
    --verification-key-file block-one/keys/kes.vkey \
    --signing-key-file block-one/keys/kes.skey

cardano-cli shelley node key-gen-VRF \
    --verification-key-file block-one/keys/vrf.vkey \
    --signing-key-file block-one/keys/vrf.skey

cardano-cli shelley node key-gen-KES \
    --verification-key-file block-two/keys/kes.vkey \
    --signing-key-file block-two/keys/kes.skey

cardano-cli shelley node key-gen-VRF \
    --verification-key-file block-two/keys/vrf.vkey \
    --signing-key-file block-two/keys/vrf.skey
```

His folder structure looks like this now:
![Frank's folder structure](./images/Frank_folder_structure.png)

**Step 5**: Create operational certificates

Determine the number slots per KES period:
```sh
cat relay/configuration/genesis.json | grep KESPeriod
```
Result:
```sh
  "slotsPerKESPeriod": 3600,
```

Next check the current slot number:
```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```
```sh
cardano-cli shelley query tip \
    --testnet-magic 42
```
Result:
```sh
Tip (SlotNo {unSlotNo = 483680}) (ShelleyHash {unShelleyHash = HashHeader {unHashHeader = 4397c421aec9e3efe23a94e03b1a92c49f3d697dd987d4eb5a5c27832fbde8ea}}) (BlockNo {unBlockNo = 22551})
```
Calculate the KES period:
```sh
expr 483680 / 3600
```
Result is `134`.

Create the operational certificate:
```sh
cardano-cli shelley node issue-op-cert \
    --kes-verification-key-file block-one/keys/kes.vkey \
    --cold-signing-key-file block-one/keys/cold.skey \
    --operational-certificate-issue-counter block-one/keys/coldcounter \
    --kes-period 134 \
    --out-file block-one/keys/operational.cert
```
```sh
cardano-cli shelley node issue-op-cert \
    --kes-verification-key-file block-two/keys/kes.vkey \
    --cold-signing-key-file block-two/keys/cold.skey \
    --operational-certificate-issue-counter block-two/keys/coldcounter \
    --kes-period 134 \
    --out-file block-two/keys/operational.cert
```
`operational.cert`-files contain the operational certificates.

**Step 6**: Run `block producing` nodes with the operational keys and certificates

```sh
cardano-node run \
    --topology block-one/configuration/topology.json \
    --database-path block-one/db \
    --socket-path block-one/db/node.socket \
    --host-addr 127.0.0.1 \
    --port 4510 \
    --config block-one/configuration/config.json \
    --shelley-kes-key block-one/keys/kes.skey \
    --shelley-vrf-key block-one/keys/vrf.skey \
    --shelley-operational-certificate block-one/keys/operational.cert
```
```sh
cardano-node run \
    --topology block-two/configuration/topology.json \
    --database-path block-two/db \
    --socket-path block-two/db/node.socket \
    --host-addr 127.0.0.1 \
    --port 4520 \
    --config block-two/configuration/config.json \
    --shelley-kes-key block-two/keys/kes.skey \
    --shelley-vrf-key block-two/keys/vrf.skey \
    --shelley-operational-certificate block-two/keys/operational.cert
```

## 3. Create stake & payment account

Create the `addresses` directory in the next directories:
```sh
mkdir block-one/addresses
mkdir block-two/addresses
```

And follow the next steps to create a new `stake & payment` account:

![New stake payment account](./images/New_stake_payment_account.png)

**Step 1**: create new `payment key`

```sh
cardano-cli shelley address key-gen \
    --verification-key-file block-one/addresses/payment1.vkey \
    --signing-key-file block-one/addresses/payment1.skey

cardano-cli shelley address key-gen \
    --verification-key-file block-two/addresses/payment1.vkey \
    --signing-key-file block-two/addresses/payment1.skey
```

**Step 2**: create new `stake key`

```sh
cardano-cli shelley stake-address key-gen \
    --verification-key-file block-one/addresses/stake1.vkey \
    --signing-key-file block-one/addresses/stake1.skey

cardano-cli shelley stake-address key-gen \
    --verification-key-file block-two/addresses/stake1.vkey \
    --signing-key-file block-two/addresses/stake1.skey
```

**Step 3**: create `payment address` with `payment key` and `stake key`

The `payment address` can be used to transfer funds.
```sh
cardano-cli shelley address build \
    --payment-verification-key-file block-one/addresses/payment1.vkey \
    --stake-verification-key-file block-one/addresses/stake1.vkey \
    --out-file block-one/addresses/payment1.addr \
    --testnet-magic 42

cardano-cli shelley address build \
    --payment-verification-key-file block-two/addresses/payment1.vkey \
    --stake-verification-key-file block-two/addresses/stake1.vkey \
    --out-file block-two/addresses/payment1.addr \
    --testnet-magic 42
```

**Step 4**: create `stake address` with `stake key`

The `stake address` will be used to collect the delegation rewards.
```sh
cardano-cli shelley stake-address build \
    --staking-verification-key-file block-one/addresses/stake1.vkey \
    --out-file block-one/addresses/stake1.addr \
    --testnet-magic 42

cardano-cli shelley stake-address build \
    --staking-verification-key-file block-two/addresses/stake1.vkey \
    --out-file block-two/addresses/stake1.addr \
    --testnet-magic 42
```

**Step 5**: check `funds` in the `payment address`
Set environment variable CARDANO_NODE_SOCKET_PATH to the socket-path specified in the node configuration. For example:
```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```

Check funds with the next command
```sh
cardano-cli shelley query utxo \
    --address $(cat block-one/addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
aecd101dd4d122e78925f34bfb4000be6be1df0a2bacfcef8e3abe654fac5988     0      100000000000
```

## 4. Register stake certificate

![Register stake certificate](./images/Register_stake_certificate.png)

**Step 1**: get the protocol parameters

Get the protocol parameters if not done yet.
```sh
cardano-cli shelley query protocol-parameters \
    --testnet-magic 42 \
    --out-file configuration/protocol.json
```

**Step 2**: create a stake certificate

```sh
cardano-cli shelley stake-address registration-certificate \
    --staking-verification-key-file block-one/addresses/stake1.vkey \
    --out-file block-one/addresses/stake1.cert

cardano-cli shelley stake-address registration-certificate \
    --staking-verification-key-file block-two/addresses/stake1.vkey \
    --out-file block-two/addresses/stake1.cert
```

**Step 3**: retrieve the `UTXO` details from the `payment address`

```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```

Retrieve the `UTXO` details from the `payment1.addr` address of `block-one`.
```sh
cardano-cli shelley query utxo \
    --address $(cat block-one/addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064     1       49999832035
```

And the `UTXO` details from the `payment1.addr` address of `block-two`.
```sh
cardano-cli shelley query utxo \
    --address $(cat block-two/addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064     0       50000000000
```

**Step 4**: determine the appropiate `TTL` (Time to live)

```sh
cardano-cli shelley query tip \
    --testnet-magic 42
```
Example result:
```sh
Tip (SlotNo {unSlotNo = 490680}) (ShelleyHash {unShelleyHash = HashHeader {unHashHeader = 5fb2e536cc531ebdcb18d33b18951b5d4559cf87cfe35db62d6e9e089c6539e1}}) (BlockNo {unBlockNo = 22920})
```
Extract the current slot number `unSlotNo`, which is `490680` in this example. And increase it with 2000.
`--ttl` is:
```
490680 + 2000 = 492680
```

**Step 5**: calculate the `fee`

```sh
cardano-cli shelley transaction calculate-min-fee \
    --tx-in-count 1 \
    --tx-out-count 1 \
    --ttl 492680 \
    --testnet-magic 42 \
    --signing-key-file block-one/addresses/payment1.skey \
    --signing-key-file block-one/addresses/stake1.skey \
    --certificate block-one/addresses/stake1.cert \
    --protocol-params-file configuration/protocol.json
```
Example result:
```sh
runTxCalculateMinFee: 171133
```
Which means that we need to pay a transaction fee `--fee` of `171133` Lovelace.

Retrieve the registration fee for our stake certificate:
```sh
cat configuration/genesis.json | grep keyDeposit
```
```
"keyDeposit": 400000,
```

**Step 6**: select `UTXO` and calculate the remainder funds

***Block-one***

For `block-one` we will use the UTXO `9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064` to pay the transaction fee:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064     1       49999832035
...
```
`--tx-in` is:
```sh
--tx-in 9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064#1
```

`--tx-out` is the remainder funds, which need to be sent back to the sender payment address. Therefore we need to calculate the change first: `current total funds` - `registration fee` - `transfer fee`.

```sh
49999832035 - 400000 - 171133 = 49999260902
```
Thus `--tx-out` can be constructed like this:
```sh
--tx-out $(cat block-one/addresses/payment1.addr)+49999260902
```

***Block-two***
And for `block-two` we will use the UTXO `ce71086b5357f56a54fd37fcbd13c430f7170d345969a827ae04c78eccc7911e` to pay the transaction fee:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064     0       50000000000
...
```
`--tx-in` is:
```sh
--tx-in 9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064#0
```

`--tx-out` is:
```sh
50000000000 - 400000 - 171133 = 49999428867
```
Thus `--tx-out` can be constructed like this:
```sh
--tx-out $(cat block-two/addresses/payment1.addr)+49999428867
```

**Step 7**: build the transaction
Now we have all required input parameters to build the transaction.
```sh
cardano-cli shelley transaction build-raw \
    --tx-in 9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064#1 \
    --tx-out $(cat block-one/addresses/payment1.addr)+49999260902 \
    --ttl 492680 \
    --fee 171133 \
    --out-file block-one/transactions/tx1.txbody \
    --certificate block-one/addresses/stake1.cert

cardano-cli shelley transaction build-raw \
    --tx-in 9c94e4ed4b1204b398c5b7cfe3f44c9f3c99ccb6d0ca0db877b612a10eac6064#0 \
    --tx-out $(cat block-two/addresses/payment1.addr)+49999428867 \
    --ttl 492680 \
    --fee 171133 \
    --out-file block-two/transactions/tx1.txbody \
    --certificate block-two/addresses/stake1.cert
```

`tx1.txbody` contains the output raw file.

**Step 8**: sign the transaction
We use the sender key `pay.skey` and `stake.skey` to sign the transaction file `tx1.txbody`.
```sh
cardano-cli shelley transaction sign \
    --tx-body-file block-one/transactions/tx1.txbody \
    --signing-key-file block-one/addresses/payment1.skey \
    --signing-key-file block-one/addresses/stake1.skey \
    --testnet-magic 42 \
    --tx-file block-one/transactions/tx1.signed

cardano-cli shelley transaction sign \
    --tx-body-file block-two/transactions/tx1.txbody \
    --signing-key-file block-two/addresses/payment1.skey \
    --signing-key-file block-two/addresses/stake1.skey \
    --testnet-magic 42 \
    --tx-file block-two/transactions/tx1.signed
```

`tx1.signed` contains the signed transaction file.

**Step 9**: submit the transaction
We submit the signed transaction file `tx1.signed`.
```sh
cardano-cli shelley transaction submit \
    --tx-file block-one/transactions/tx1.signed \
    --testnet-magic 42

cardano-cli shelley transaction submit \
    --tx-file block-two/transactions/tx1.signed \
    --testnet-magic 42
```

## 4. Register stake pool

![Register stake pool](./images/Register_stake_pool.png)

**Step 1**: get the protocol parameters

This is an optional step. Get the protocol parameters if not done yet.
```sh
cardano-cli shelley query protocol-parameters \
    --testnet-magic 42 \
    --out-file configuration/protocol.json
```

**Step 2**: create a registration certificate for our stake pool

Create two JSON files which store the pool's metadata and upload to a web folder. Once done, then download them to the host servers.
```sh
mkdir block-one/pool
mkdir block-two/pool

wget https://raw.githubusercontent.com/ItFlyingStart/shelley-cli-overview/master/pools/Frank_pool_1.json -P ./block-one/pool/
wget https://raw.githubusercontent.com/ItFlyingStart/shelley-cli-overview/master/pools/Frank_pool_2.json -P ./block-two/pool/
```

Create the hash for these pool's metadata files:
```sh
cardano-cli shelley stake-pool metadata-hash \
    --pool-metadata-file block-one/pool/Frank_pool_1.json \
    > block-one/pool/Frank_pool_1_hash

cardano-cli shelley stake-pool metadata-hash \
    --pool-metadata-file block-two/pool/Frank_pool_2.json \
    > block-two/pool/Frank_pool_2_hash
```

Create a shortened version of URL, for example: with https://cutt.ly/. Use the shortened URL for the follow-up CLI command.
| Full URL to JSON metadata file       | Shortened URL                                       |
|--------------------------------------|---------------------------------------------------|
|https://raw.githubusercontent.com/ItFlyingStart/shelley-cli-overview/master/pools/Frank_pool_1.json | https://cutt.ly/zoUvx1z |
|https://raw.githubusercontent.com/ItFlyingStart/shelley-cli-overview/master/pools/Frank_pool_2.json | https://cutt.ly/UoUnp7U |

Create the certificate for both stake pools. The input parameters are:

| Parameter                            | Explanation                                       |
|--------------------------------------|---------------------------------------------------|
| stake-pool-verification-key-file     | verification _cold_ key                           |
| vrf-verification-key-file            | verification _VRS_ key                            |
| pool-pledge                          | pledge (lovelace)                                 |
| pool-cost                            | operational costs per epoch (lovelace)            |
| pool-margin                          | operator margin                                   |
| pool-reward-account-verification-key-file | verification staking key for the rewards          |
| pool-owner-staking-verification-key-file  | verification staking key(s) for the pool owner(s) |
| out-file                             | output file to write the certificate to           |
| pool-relay-port                      | port                                              |
| pool-relay-ipv4                      | relay node ip address                             |
| metadata-url                         | url of your json file                             |
| metadata-hash                        | the hash of pools json metadata file              |


Example registration certificate:
```sh
cardano-cli shelley stake-pool registration-certificate \
    --cold-verification-key-file block-one/keys/cold.vkey \
    --vrf-verification-key-file block-one/keys/vrf.vkey \
    --pool-pledge 40000000000 \
    --pool-cost 50000000 \
    --pool-margin 0.02 \
    --pool-reward-account-verification-key-file block-one/addresses/stake1.vkey \
    --pool-owner-staking-verification-key block-one/addresses/stake1.vkey \
    --testnet-magic 42 \
    --metadata-url https://cutt.ly/zoUvx1z \
    --metadata-hash $(cat block-one/pool/Frank_pool_1_hash) \
    --out-file block-one/addresses/pool.cert

cardano-cli shelley stake-pool registration-certificate \
    --cold-verification-key-file block-two/keys/cold.vkey \
    --vrf-verification-key-file block-two/keys/vrf.vkey \
    --pool-pledge 20000000000 \
    --pool-cost 0 \
    --pool-margin 0.10 \
    --pool-reward-account-verification-key-file block-two/addresses/stake1.vkey \
    --pool-owner-staking-verification-key block-two/addresses/stake1.vkey \
    --testnet-magic 42 \
    --metadata-url https://cutt.ly/UoUnp7U \
    --metadata-hash $(cat block-two/pool/Frank_pool_2_hash) \
    --out-file block-two/addresses/pool.cert
```

So in the example above, we use the cold- and VRF-keys that we have created when configuring the nodes, promise to pledge 40.000 ADA to our pool `block-one` and 20.000 ADA for `block-two`, declare operational costs of 50 ADA per epoch for `block-one` and 0 ADA for `block-two`, set the operational margin (i.e. the ratio of rewards we take after taking our costs and before the rest is distributed amongst owners and delegators according to their delegated stake) to 2% for `block-one` and 10% for `block-two`, use the staking key we created the previous chapter to receive our rewards and use the same key as pool owner key for the pledge.

**Step 3**: pledge stake to our stake pool

```sh
cardano-cli shelley stake-address delegation-certificate \
    --staking-verification-key-file block-one/addresses/stake1.vkey \
    --stake-pool-verification-key-file block-one/keys/cold.vkey \
    --out-file block-one/addresses/delegation.cert

cardano-cli shelley stake-address delegation-certificate \
    --staking-verification-key-file block-two/addresses/stake1.vkey \
    --stake-pool-verification-key-file block-two/keys/cold.vkey \
    --out-file block-two/addresses/delegation.cert
```

**Step 4**: retrieve the `UTXO` details from the `payment address`

```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```

Retrieve the `UTXO` details from the `payment1.addr` address of `block-one`.
```sh
cardano-cli shelley query utxo \
    --address $(cat block-one/addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
8c3fbbfdfa4ae06e2ade4a10071638b5b55974474b4f31f1199ca3761046a0eb     0       49999260902
```

And the `UTXO` details from the `payment1.addr` address of `block-two`.
```sh
cardano-cli shelley query utxo \
    --address $(cat block-two/addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
c8563453b88fe8e195b65911639526586cd1e1906c0266dcabff2a06b0f3ea99     0       49999428867
```

**Step 5**: determine the appropiate `TTL` (Time to live)

```sh
cardano-cli shelley query tip \
    --testnet-magic 42
```
Example result:
```sh
Tip (SlotNo {unSlotNo = 502527}) (ShelleyHash {unShelleyHash = HashHeader {unHashHeader = 8bd2f40a0ce1cef152a4f14a23b507f2eab8a6692a0575415e485ea8c2d987f8}}) (BlockNo {unBlockNo = 23016})
```
Extract the current slot number `unSlotNo`, which is `502527` in this example. And increase it with 2000.
`--ttl` is:
```
502527 + 2000 = 504527
```

**Step 6**: calculate the `fee`

```sh
cardano-cli shelley transaction calculate-min-fee \
    --tx-in-count 1 \
    --tx-out-count 1 \
    --ttl 504527 \
    --testnet-magic 42 \
    --signing-key-file block-one/addresses/payment1.skey \
    --signing-key-file block-one/keys/cold.skey \
    --signing-key-file block-one/addresses/stake1.skey \
    --certificate block-one/addresses/pool.cert \
    --certificate block-one/addresses/delegation.cert \
    --protocol-params-file configuration/protocol.json
```
Example result:
```sh
runTxCalculateMinFee: 184157
```
Which means that we need to pay a transaction fee `--fee` of `184157` Lovelace.

Retrieve the registration fee for our stake pool:
```sh
cat configuration/genesis.json | grep poolDeposit
```
```
"poolDeposit": 500000000,
```

**Step 7**: select `UTXO` and calculate the remainder funds

***Block-one***
We will use the UTXO `8c3fbbfdfa4ae06e2ade4a10071638b5b55974474b4f31f1199ca3761046a0eb` to pay the transaction fee and the registration fee:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
8c3fbbfdfa4ae06e2ade4a10071638b5b55974474b4f31f1199ca3761046a0eb     0       49999260902
```
`--tx-in` is:
```sh
--tx-in 8c3fbbfdfa4ae06e2ade4a10071638b5b55974474b4f31f1199ca3761046a0eb#0
```

`--tx-out` is the remainder funds, which need to be sent back to the sender payment address. Therefore we need to calculate the change first: `current total funds` - `registration fee` - `transfer fee`.
```sh
49999260902 - 500000000 - 184157 = 49499076745
```
Thus `--tx-out` can be constructed like this:
```sh
--tx-out $(cat block-one/addresses/payment1.addr)+49499076745
```

***Block-two***
And for `block-two` we will use the UTXO `c8563453b88fe8e195b65911639526586cd1e1906c0266dcabff2a06b0f3ea99` to pay the transaction fee:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
c8563453b88fe8e195b65911639526586cd1e1906c0266dcabff2a06b0f3ea99     0       49999428867
```
`--tx-in` is:
```sh
--tx-in c8563453b88fe8e195b65911639526586cd1e1906c0266dcabff2a06b0f3ea99#0
```

`--tx-out` is:
```sh
49999428867 - 500000000 - 184157 = 49999428867
```
Thus `--tx-out` can be constructed like this:
```sh
--tx-out $(cat block-two/addresses/payment1.addr)+49499244710
```

**Step 8**: build the transaction
Now we have all required input parameters to build the transaction.
```sh
cardano-cli shelley transaction build-raw \
    --tx-in 8c3fbbfdfa4ae06e2ade4a10071638b5b55974474b4f31f1199ca3761046a0eb#0 \
    --tx-out $(cat block-one/addresses/payment1.addr)+49499076745 \
    --ttl 504527 \
    --fee 184157 \
    --tx-body-file block-one/transactions/tx1.txbody \
    --certificate block-one/addresses/pool.cert \
    --certificate block-one/addresses/delegation.cert

cardano-cli shelley transaction build-raw \
    --tx-in c8563453b88fe8e195b65911639526586cd1e1906c0266dcabff2a06b0f3ea99#0 \
    --tx-out $(cat block-two/addresses/payment1.addr)+49499244710 \
    --ttl 504527 \
    --fee 184157 \
    --tx-body-file block-two/transactions/tx1.txbody \
    --certificate block-two/addresses/pool.cert \
    --certificate block-two/addresses/delegation.cert
```

`tx1.txbody` contains the output raw file.

**Step 9**: sign the transaction
We use the sender key `payment1.skey`, `cold.skey` and `stake1.skey` to sign the transaction file `tx1.txbody`.
```sh
cardano-cli shelley transaction sign \
    --tx-body-file block-one/transactions/tx1.txbody \
    --signing-key-file block-one/addresses/payment1.skey \
    --signing-key-file block-one/keys/cold.skey \
    --signing-key-file block-one/addresses/stake1.skey \
    --testnet-magic 42 \
    --tx-file block-one/transactions/tx1.signed

cardano-cli shelley transaction sign \
    --tx-body-file block-two/transactions/tx1.txbody \
    --signing-key-file block-two/addresses/payment1.skey \
    --signing-key-file block-two/keys/cold.skey \
    --signing-key-file block-two/addresses/stake1.skey \
    --testnet-magic 42 \
    --tx-file block-two/transactions/tx1.signed
```

`tx1.signed` contains the signed transaction file.

**Step 10**: submit the transaction
We submit the signed transaction file `tx1.signed`.
```sh
cardano-cli shelley transaction submit \
    --tx-file block-one/transactions/tx1.signed \
    --testnet-magic 42

cardano-cli shelley transaction submit \
    --tx-file block-two/transactions/tx1.signed \
    --testnet-magic 42
```

## 5. Verify the stake pool registration

![Verify stake pool registration](./images/Verify_stake_pool_registration.png)

***Block-one***
Determine the pool ID:
```sh
cardano-cli shelley stake-pool id \
    --verification-key-file block-one/keys/cold.vkey \
    > block-one/keys/stake-pool.id
```

Check for the presence of our pool ID of `block-one` in the network ledger state (or using https://pooltool.io/):
```sh
cardano-cli shelley query ledger-state --testnet-magic 42 | grep poolPubKey | grep $(cat block-one/keys/stake-pool.id)
```
```sh
                    "_poolPubKey": "82093603b88f18cc7c14c157a674c9da7f80946bb7faab1140d9e615339938d3",
```

***Block-two***
Determine the pool ID:
```sh
cardano-cli shelley stake-pool id \
    --verification-key-file block-two/keys/cold.vkey \
    > block-two/keys/stake-pool.id
```

Check for the presence of our pool ID `block-two` in the network ledger state (or using https://ff.pooltool.io/):
```sh
cardano-cli shelley query ledger-state --testnet-magic 42 | grep poolPubKey | grep $(cat block-two/keys/stake-pool.id)
```
```sh
                    "_poolPubKey": "82093603b88f18cc7c14c157a674c9da7f80946bb7faab1140d9e615339938d3",
```

## 6. Renew the operational keys and certificate

![Renew the operational keys and certificate](./images/Renew_operational_keys_certificate.png)

**Step 1** Stop the block producing node(s)
Stop the producing nodes `block-one` and `block-two`.

**Step 2** Create new hot keys
Run the next command to create new hot keys for `block-one` and `block-two`:
```sh
cardano-cli shelley node key-gen-KES \
    --verification-key-file block-one/keys/kes.vkey \
    --signing-key-file block-one/keys/kes.skey

cardano-cli shelley node key-gen-VRF \
    --verification-key-file block-one/keys/vrf.vkey \
    --signing-key-file block-one/keys/vrf.skey

cardano-cli shelley node key-gen-KES \
    --verification-key-file block-two/keys/kes.vkey \
    --signing-key-file block-two/keys/kes.skey

cardano-cli shelley node key-gen-VRF \
    --verification-key-file block-two/keys/vrf.vkey \
    --signing-key-file block-two/keys/vrf.skey
```

**Step 3** Calculate KES period
Determine the number slots per KES period:
```sh
cat relay/configuration/genesis.json | grep KESPeriod
```
Result:
```sh
  "slotsPerKESPeriod": 3600,
```

Next check the current slot number:
```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```
```sh
cardano-cli shelley query tip \
    --testnet-magic 42
```
Result:
```sh
Tip (SlotNo {unSlotNo = 496240}) (ShelleyHash {unShelleyHash = HashHeader {unHashHeader = 8f3e0229a6ebb6f82de7563985e672bd863a68bcdc175163721a2025e84793c0}}) (BlockNo {unBlockNo = 23209})
```
Calculate the KES period:
```sh
expr 496240 / 3600
```
Result is `137`.

**Step 4** Create operational certificates

Create the operational certificate:
```sh
cardano-cli shelley node issue-op-cert \
    --kes-verification-key-file block-one/keys/kes.vkey \
    --cold-signing-key-file block-one/keys/cold.skey \
    --operational-certificate-issue-counter block-one/keys/coldcounter \
    --kes-period 137 \
    --out-file block-one/keys/operational.cert
```
```sh
cardano-cli shelley node issue-op-cert \
    --kes-verification-key-file block-two/keys/kes.vkey \
    --cold-signing-key-file block-two/keys/cold.skey \
    --operational-certificate-issue-counter block-two/keys/coldcounter \
    --kes-period 137 \
    --out-file block-two/keys/operational.cert
```
`operational.cert`-files contain the operational certificates.

**Step 5** Run `block producing` nodes with the operational keys and certificates

```sh
cardano-node run \
    --topology block-one/configuration/topology.json \
    --database-path block-one/db \
    --socket-path block-one/db/node.socket \
    --host-addr 127.0.0.1 \
    --port 4510 \
    --config block-one/configuration/config.json \
    --shelley-kes-key block-one/keys/kes.skey \
    --shelley-vrf-key block-one/keys/vrf.skey \
    --shelley-operational-certificate block-one/keys/operational.cert
```
```sh
cardano-node run \
    --topology block-two/configuration/topology.json \
    --database-path block-two/db \
    --socket-path block-two/db/node.socket \
    --host-addr 127.0.0.1 \
    --port 4520 \
    --config block-two/configuration/config.json \
    --shelley-kes-key block-two/keys/kes.skey \
    --shelley-vrf-key block-two/keys/vrf.skey \
    --shelley-operational-certificate block-two/keys/operational.cert
```

