# Bob

Bob is a strong believer of Cardano and is an ADA hodler. He prefers to make use of the cryptocurrencies to pay for his purchases. 
![Bob's action list](./images/bob_action_list.png)

## 1. Create payment account

Follow the next steps to create a new `payment` account:

![New payment account](./images/New_payment_account.png)

**Step 1**: create new payment `key`

Create the next directories in the working directory:
```sh
mkdir addresses
mkdir transactions
```

```sh
cardano-cli shelley address key-gen \
    --verification-key-file addresses/payment1.vkey \
    --signing-key-file addresses/payment1.skey
```

**Step 2**: create payment `address` for this key

```sh
cardano-cli shelley address build \
    --payment-verification-key-file addresses/payment1.vkey \
    --out-file addresses/payment1.addr \
    --testnet-magic 42
```

**Step 3**: check `funds` in the payment address
Set environment variable CARDANO_NODE_SOCKET_PATH to the socket-path specified in the node configuration. For example:
```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```

Check funds with the next command
```sh
cardano-cli shelley query utxo \
    --address $(cat addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708     0        1000000000
```

## 2. Transfer funds to another `payment address`

![Transfer funds](./images/Transfer_funds.png)

##### **Step 1**: retrieve the protocol parameters

```sh
cardano-cli shelley query protocol-parameters \
    --testnet-magic 42 \
    --out-file configuration/protocol.json
```

Here is an example of the protocol parameters stored in `protocol.json`:
```
{
    "poolDecayRate": 0,
    "poolDeposit": 500000000,
    "protocolVersion": {
        "minor": 0,
        "major": 0
    },
    "minUTxOValue": 0,
    "decentralisationParam": 0.1,
    "maxTxSize": 16384,
    "minFeeA": 44,
    "maxBlockBodySize": 65536,
    "keyMinRefund": 0,
    "minFeeB": 155381,
    "eMax": 100,
    "extraEntropy": {
        "tag": "NeutralNonce"
    },
    "maxBlockHeaderSize": 1400,
    "keyDeposit": 400000,
    "keyDecayRate": 0,
    "nOpt": 100,
    "rho": 1.78650067e-3,
    "poolMinRefund": 0,
    "tau": 0.1,
    "a0": 0.5
}
```

##### **Step 2**: retrieve the `UTXO` details from the `payment address` of the sender

```sh
cardano-cli shelley query utxo \
    --address $(cat addresses/payment1.addr) \
    --testnet-magic 42
```
Example result:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708     0        1000000000
```

##### **Step 3**: determine the appropiate `TTL` (Time to live)

```sh
export CARDANO_NODE_SOCKET_PATH=relay/db/node.socket
```

```sh
cardano-cli shelley query tip \
    --testnet-magic 42
```
Example result:
```sh
Tip (SlotNo {unSlotNo = 576560}) (ShelleyHash {unShelleyHash = HashHeader {unHashHeader = abf463f519a8d828d008f885ef8ef1598060f383155d62e3f01a107f183a4ee8}}) (BlockNo {unBlockNo = 27240})
```
Extract the current slot number `unSlotNo`, which is `576560` in this example. And increase it with 2000.
`--ttl` is:
```
576560 + 2000 = 578560
```

##### **Step 4**: calculate the `fee`

```sh
cardano-cli shelley transaction calculate-min-fee \
    --tx-in-count 1 \
    --tx-out-count 2 \
    --ttl 578560 \
    --testnet-magic 42 \
    --signing-key-file addresses/payment1.skey \
    --protocol-params-file configuration/protocol.json
```
Example result:
```sh
runTxCalculateMinFee: 167965
```
Which means that we need to pay a transaction fee `--fee` of `167965` Lovelace.

##### **Step 5**: decide the transfer amount and the remainder funds

In this example we will transfer `59000000` Lovelace to the receiver payment address `Alice's payment1.addr)`. The first `--tx-out` is:
```sh
--tx-out $(cat ../alice/addresses/payment1.addr)+59000000
```

We will use the UTXO `67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708` to transfer the funds:
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708     0        1000000000
...
```
`--tx-in` is:
```sh
--tx-in 67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708#0
```

The second `--tx-out` is the remainder funds, which need to be sent back to the sender payment address. Therefore we need to calculate the change first: `current total funds` - `transfer amount` - `transfer fee`.
```sh
1000000000 - 59000000 - 167965 = 940832035
```
Thus the second `--tx-out` can be constructed like this:
```sh
--tx-out $(cat addresses/payment1.addr)+940832035
```

##### **Step 6**: build the transaction
Now we have all required input parameters to build the transaction.
```sh
cardano-cli shelley transaction build-raw \
    --tx-in  67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708#0 \
    --tx-out $(cat ../alice/addresses/payment1.addr)+59000000 \
    --tx-out $(cat addresses/payment1.addr)+940832035‬‬ \
    --ttl 578560 \
    --fee 167965 \
    --tx-body-file transactions/tx1.txbody
```

`tx1.txbody` contains the output raw file.

##### **Step 7**: sign the transaction
We use the sender key `payment.skey` to sign the transaction file `tx1.txbody`.
```sh
cardano-cli shelley transaction sign \
    --tx-body-file transactions/tx1.txbody \
    --signing-key-file addresses/payment1.skey \
    --testnet-magic 42 \
    --out-file transactions/tx1.signed
```

`tx1.signed` contains the signed transaction file.

##### **Step 8**: submit the transaction
We submit the signed transaction file `tx1.signed`.
```sh
cardano-cli shelley transaction submit \
    --tx-file transactions/tx1.signed \
    --testnet-magic 42
```

##### **Step 9**: check funds
Check the UTXO of the `sender`.
```sh
cardano-cli shelley query utxo \
    --address $(cat addresses/payment1.addr) \
    --testnet-magic 42
```
Note that `TxHash` has changed from `67ff84a125f3634eda3bc39490a667bc2b532022ff8e33f8e15fa0c006087708` to `d6f2ec6c83d0833893fd9e19e3c0a9b6f83b2f43035a82a36b5758241f148460`. And `TxIx` has increased from `0` to `1`.
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
d6f2ec6c83d0833893fd9e19e3c0a9b6f83b2f43035a82a36b5758241f148460     1         940832035
...
```

Check the UTXO of the `receiver`.
```sh
cardano-cli shelley query utxo \
    --address $(cat ../alice/addresses/payment1.addr) \
    --testnet-magic 42
```
The receiver has received `1000000` Lovelace.
```
                           TxHash                                 TxIx        Lovelace
----------------------------------------------------------------------------------------
...
d6f2ec6c83d0833893fd9e19e3c0a9b6f83b2f43035a82a36b5758241f148460     0          59000000
...
```

