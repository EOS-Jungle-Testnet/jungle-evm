# Jungle EVM Testnet

An EVM testnet on top of the Jungle 4 testnet (EOS / Vaulta): EOS EVM (`eosio.evm`, chain ID **15557**), run by CryptoLions
for the Jungle community. You use it like any EVM chain: MetaMask, Foundry, ethers, viem. Transactions sent through the RPC
land on Jungle 4 as `eosio.evm::pushtx` actions, and the gas token **A** moves between Jungle 4 accounts and EVM addresses over a
built-in bridge (a deposit is a token transfer to `eosio.evm`, see [Bridge reference](#bridge-reference)).

> **Status: public** since 2026-11-30. The RPC and the explorer are open to everyone, no sign-up, within the
> [limits](#rpc) below.

Testnet tokens have no value. Do not use keys or addresses that hold real funds.

## Contents
- [Network details](#network-details)
- [Rules](#rules)
- [Testers: step by step](#testers-step-by-step)
- [Developers](#developers)
- [Bridge reference](#bridge-reference)
- [Find an EVM transaction on Jungle 4](#find-an-evm-transaction-on-jungle-4)
- [Test DEX (Uniswap V2)](#test-dex-uniswap-v2)
- [Known differences and quirks](#known-differences-and-quirks)
- [Help](#help)

## Network details

| | |
|---|---|
| Network name | Jungle EVM Testnet |
| Chain ID | `15557` (`0x3cc5`) |
| RPC | `https://rpc.evm.jungletestnet.io` (HTTPS only: no WebSocket) |
| Currency | `A`, 18 decimals |
| Explorer | https://explorer.evm.jungletestnet.io |
| Gas price | 300 gwei now (set in the `eosio.evm` config; `eth_gasPrice` returns the current value), priority fee 0 |
| EVM version | Shanghai (no Cancun opcodes) |
| Block time | 1 second |
| Native side | Jungle 4, contract `eosio.evm`, token `A` of `core.vaulta` (4 decimals) |

## Rules
- Use it freely to test wallets, contracts and dApps.
- The limits below apply to everyone. Do not try to get around them, and ask in the Jungle Telegram group before any load test.
- Report bugs and vulnerabilities instead of exploiting them (see [Help](#help)).
- The service comes as is: it may be paused for maintenance.

## Testers: step by step

### 1. Add the network to your wallet
In MetaMask, add a custom network by hand with these values:

| Field | Value |
|---|---|
| Network name | `Jungle EVM Testnet` |
| Default RPC URL | `https://rpc.evm.jungletestnet.io` |
| Chain ID | `15557` |
| Currency symbol | `A` |
| Block explorer URL | `https://explorer.evm.jungletestnet.io` |

Rabby: add a custom network with the same values. MetaMask and Rabby are tested; other wallets that let you add a custom
network should work too.

MetaMask may warn that the symbol `A` does not match the expected `EOS`: its public chain list still has the old symbol for
chain 15557. This is expected here; keep `A`.

### 2. Get test A
**Faucet.** On the [Jungle Monitor](https://monitor.jungletestnet.io/), *Faucet → Get «wrapped» EVM tokens*: paste your
wallet's `0x…` address. You receive 99.99 A (100 A minus the 0.01 A bridge fee) about a second later, once per address every
6 hours. A mixed-case address must match its checksum; `0xbbbb…` addresses are refused.

**More A, or A from a Jungle 4 account.** Bridge it from Jungle 4:
1. **A Jungle 4 account.** Create one on the [Jungle Monitor](https://monitor.jungletestnet.io/) (*Account → Create Account*;
   *Key Pairs → Generate Keys* makes the keys), or in [Anchor](https://anchorwallet.io/networks/jungle4) on the Jungle 4 network.
2. **Tokens.** On the Monitor, *Faucet → Get «native» tokens*: 100 A, 100 EOS and 100 JUNGLE to the account name you enter,
   once per account every 6 hours. Already have EOS? Send it to `core.vaulta` and you get the same amount of A back (1:1).
3. **CPU.** A new account needs CPU to send anything: on the Monitor, *PowerUp → Get Resources* (free).
4. **Bridge A to your EVM address.** Transfer A to `eosio.evm` with your wallet's `0x…` address as the memo (exactly `0x` and
   40 hex digits; never one of the `0xbbbb…` bridge addresses). You receive the amount minus a 0.01 A bridge fee, about a
   second later. With `cleos`:
   ```
   cleos -u https://jungle4.cryptolions.io push action core.vaulta transfer \
     '["youraccount", "eosio.evm", "10.0000 A", "0xYourEvmAddress"]' -p youraccount@active
   ```
   `cleos` needs the account's active key in your local keosd wallet. If your key is in Anchor or another wallet, make the same
   transfer there: a token transfer of `A` (contract `core.vaulta`) to `eosio.evm` with the memo set. Rules: see
   [Bridge reference](#bridge-reference).

### 3. Send A, watch it in the explorer
- Send A from your wallet like on any EVM chain. A transfer costs 21,000 gas (0.0063 A at 300 gwei), also to an address that has
  never been used. Let the wallet estimate.
- In the explorer, search by address, transaction hash or block number. A transaction page has the tabs *Details*, *Token
  transfers*, *Internal txns*, *Logs*, *State* and *Raw trace*. Failed transactions show the revert reason.
- Bridge deposits show up as coming from `0xbbbbbbbbbbbbbbbbbbbbbbbb5530ea015b900000`, the EVM address of `eosio.evm`. Do not
  send anything to that address: A sent there is lost.
- To see the same transaction on Jungle 4, see [Find an EVM transaction on Jungle 4](#find-an-evm-transaction-on-jungle-4).

### 4. Send A back to Jungle 4
Every Jungle 4 account has an EVM address: `0xbbbbbbbbbbbbbbbbbbbbbbbb` followed by the account name as a 64-bit number (16 hex
digits). Send A to that address from your wallet and it arrives on Jungle 4. To get the address (the check refuses strings that
are not account names; it cannot catch a typo that is another valid name, so copy the exact account name from the Monitor or your
wallet):
```python
import re

def evm_address(account):
    if not re.fullmatch(r"[a-z1-5.]{0,11}[a-z1-5]|[a-z1-5.]{12}[a-j1-5]", account):
        raise ValueError("not a Jungle 4 account name: " + account)
    chars = ".12345abcdefghijklmnopqrstuvwxyz"
    v = 0
    for i in range(13):
        c = chars.index(account[i]) if i < len(account) else 0
        v |= (c & 0x1F) << (64 - 5 * (i + 1)) if i < 12 else (c & 0x0F)
    return "0x" + "bb" * 12 + f"{v:016x}"

print(evm_address("youraccount"))
```
Where the A lands depends on the account:
- a normal account: the A is transferred to it, and you see it in the account's token balance;
- an account with an open balance inside `eosio.evm` (created by `eosio.evm::open` and not closed since): the A is added to that
  balance, and the account takes it out with `eosio.evm::withdraw`.

Send whole multiples of 0.0001 A (the native token has 4 decimals). For the other rules, see [Bridge reference](#bridge-reference).

### 5. Try contracts from the explorer
A verified contract's page has *Contract → Read/Write contract*: read functions answer right away, and every function has a
*Simulate* button (a dry run, nothing is sent). The [test DEX](#test-dex-uniswap-v2) is verified, so you can query its router there.
The *Write* button is switched off on this explorer ("a wallet connector is not configured"): to send a transaction to a
contract, use Remix as in the next step, or your own tools.

### 6. Deploy, verify and call your own contract (Remix, nothing to install)
Tested on 2026-11-28 with Remix 2.6.17 and Rabby.
1. Open [Remix](https://app.remix.live), create a file and paste a contract, for example:
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity 0.8.34;

   contract HelloJungle {
       string public message = "Hello, Jungle!";
       address public owner = msg.sender;

       event MessageChanged(address indexed by, string message);

       function setMessage(string calldata newMessage) external {
           message = newMessage;
           emit MessageChanged(msg.sender, newMessage);
       }
   }
   ```
2. *Solidity compiler*: the compiler version must match the `pragma` (otherwise: "Source file requires different compiler
   version"). Under *Advanced Configurations* set **EVM version: shanghai**. Turn on *Optimization* (200 runs): it makes the code
   smaller and the deploy cheaper; with it this contract deploys for about 304,000 gas (≈ 0.09 A). Write down the version,
   the EVM version and the optimization settings: verification needs exactly the same. Then *Compile*.
3. *Deploy & run transactions*: *Environment* → *Browser Extension* and your wallet (for example "Rabby Wallet"). The wallet must be
   on Jungle EVM Testnet; the account line then shows your address and balance. *Deploy*, and confirm in the wallet.
4. *Deployed Contracts*: Remix lists the new contract there by itself (*Add Contract* is for contracts deployed elsewhere). Click
   it to unfold its functions: the orange buttons send transactions (for example `setMessage`, about 30,000 gas), the blue ones only
   read.
5. Verify it in the explorer: [Verify & publish contract](https://explorer.evm.jungletestnet.io/contract-verification) →
   address → *Solidity (Single file)* → the same *Compiler* version (with its commit, for example `v0.8.34+commit.80d5c536`),
   *EVM Version* `shanghai`, *Optimization enabled* and runs as in Remix, the contract code → *Verify & publish*.
   - "No contract could be verified with provided data": the code compiled from the form does not match the contract. Check the
     address and that the source is exactly what you deployed, then the settings; most often the optimization differs.
   - "Partially verified" is fine: the code matches byte for byte, only the metadata hash at its end differs (it covers file
     names and the exact source text). A full match needs the same compiler input as Remix used, file names included; the
     simplest route is *Standard JSON input* (we have not tried that path from Remix yet).
   - Remix's own messages about Etherscan ("API key not provided") and Sourcify ("Contract not found") can be ignored: those
     services do not cover this chain.

## Developers

### Differences from Ethereum that matter
- **Gas amounts are Ethereum's since 2026-12-03** (the same `eosio.evm` settings as EOS EVM mainnet): a new storage slot 20,000
  gas, contract code 200 per byte, contract creation 32,000; a transaction to an address never used before costs nothing extra
  (value sent from a contract to one costs 25,000 more, as on Ethereum). Older transactions were charged by a table based on the
  EOS RAM price (a new storage slot 1,129,476 gas, contract code 3,256 per byte), so their receipts show far more gas. The
  HelloJungle example above deploys for about 304,000 gas, the test DEX's OpenZeppelin ERC-20 (TTX) for about 664,000 (≈ 0.2 A).
  **Always take the gas limit from `eth_estimateGas` on this RPC, and add headroom.** Only the gas used is charged; if the state
  changes between the estimate and the transaction (for example, a storage slot that was empty at the estimate is written), the
  transaction may need more. Local simulations (for example `forge script` or a local fork) run a later hardfork than Shanghai by
  default, so take the limit from the node.
- **Shanghai at most.** Compile with `evmVersion: shanghai`. Recent solc versions default to Cancun or later. `MCOPY`, `TLOAD` and
  `TSTORE` fail with "invalid opcode" when execution reaches them: in a constructor the deploy fails, elsewhere the calls that run
  them fail. Why: see [Why Shanghai, not Cancun or Prague](#why-shanghai-not-cancun-or-prague).
- **No mempool.** `pending` means `latest`; a transaction is normally included within about a second or refused at once. Send one
  transaction at a time per address and wait for its receipt. If sending times out or answers an error, the transaction may
  still land: look up its hash and the account's nonce before you send it again or sign a replacement.
- **Fees.** The base fee is 300 gwei now (it is a contract setting and can change: read `eth_gasPrice` rather than hard-coding it),
  and `eth_maxPriorityFeePerGas` returns 0. Legacy (type 0) and EIP-1559 (type 2) transactions both work. A type-2 transaction with
  priority fee 0 pays the base fee per gas whatever its `maxFeePerGas` (a positive priority fee is paid on top, but never above
  `maxFeePerGas` in total; a `maxFeePerGas` below the base fee is refused); the balance check still uses `maxFeePerGas`. A legacy transaction pays its own gas
  price. `eth_feeHistory` is not available.
- **Reverts.** `eth_call` and `eth_estimateGas` return error code 3 with the revert reason. A reverted transaction that is sent
  anyway is included with status 0 and charged only the gas it used.

### Why Shanghai, not Cancun or Prague
The EVM rules are set by the `eosio.evm` contract on Jungle 4, not by the RPC: the EVM node only replays exactly what the contract
executes. The contract's `evm_version` setting is 2 on Jungle, and in the EOS EVM code version 0 runs Istanbul while versions 1 to 3
(the highest) all run Shanghai
([`eosevm/version.hpp`](https://github.com/VaultaFoundation/silkworm/blob/master/eosevm/version.hpp)). No released version runs
Cancun or Prague. Getting there would take new EOS EVM releases of both the contract and the node from the Vaulta Foundation;
the latest are `evm-contract` v2.1.0 and `evm-node` v2.0.0 (October 2025).

EOS EVM mainnet (chain ID 17777) runs the same contract code and, since 2026-12-03, the same gas settings, but at version 0
(Istanbul: no `PUSH0`, and storage and account access are priced as before Berlin) and at 900 gwei (December 2026). If you target
mainnet, compile for Istanbul there and take gas limits from its own RPC.

### Tools
**Foundry.** `foundry.toml`: `evm_version = "shanghai"`. cast and forge need explicit fees, because they ask for
`eth_feeHistory`. Set `ME` to the sender and `TO` to the recipient; `PRICE` is the current `eth_gasPrice` in wei. `--account`
uses a keystore made with `cast wallet import`; `--private-key` works too.
```
export ETH_RPC_URL=https://rpc.evm.jungletestnet.io
ME=0xYourAddress
TO=0xRecipientAddress
PRICE=$(cast gas-price)

cast send --legacy --gas-price "$PRICE" --account mykey "$TO" --value 1ether
```
For an EIP-1559 transaction, use `--gas-price "$PRICE" --priority-gas-price 0` instead of `--legacy --gas-price "$PRICE"`.

To deploy, run the first four lines above in the same shell (the transfer is not needed), and take the gas limit from the node
(plus headroom), not from a simulation. Constructor arguments follow the bytecode as a signature and values, the same for both
commands:
```
CODE=$(jq -r .bytecode.object out/My.sol/My.json)
GAS=$(cast estimate --from "$ME" --create "$CODE" 'constructor(string,uint256)' 'Name' 1000)
cast send --legacy --gas-price "$PRICE" --gas-limit $((GAS + GAS / 5)) --account mykey \
  --create "$CODE" 'constructor(string,uint256)' 'Name' 1000
```
(Without constructor arguments, leave out the signature and the values.)

**ethers v6.** Sending works with the defaults. Events (`contract.on`) need polling, because filters are not available:
```js
const provider = new ethers.JsonRpcProvider("https://rpc.evm.jungletestnet.io", 15557, { polling: true });
```
ethers sets `maxFeePerGas` to 600 gwei, so your balance must cover `gasLimit × 600 gwei` although 300 gwei is charged.

**viem.** Works with the defaults (it falls back from the missing filter methods by itself). Avoid `type: 'legacy'`: viem then
offers 360 gwei (300 + 20 %), and a legacy transaction pays its own gas price.

**Hardhat.** Not tested yet. In Hardhat 2 the network entry would be
`{ url: "https://rpc.evm.jungletestnet.io", chainId: 15557 }` (Hardhat 3 also needs `type: "http"`), and
`solidity.settings.evmVersion` must be `"shanghai"`.

### RPC
**25 methods**; everything else answers `-32601 method not available`:
- chain: `eth_chainId`, `net_version`, `net_listening`, `web3_clientVersion`, `eth_syncing`, `eth_accounts` (always empty), `eth_blockNumber`
- fees: `eth_gasPrice`, `eth_maxPriorityFeePerGas`
- blocks and transactions: `eth_getBlockByNumber`, `eth_getBlockByHash`, `eth_getBlockTransactionCountByHash`,
  `eth_getBlockTransactionCountByNumber`, `eth_getTransactionByHash`, `eth_getTransactionByBlockHashAndIndex`,
  `eth_getTransactionByBlockNumberAndIndex`, `eth_getTransactionReceipt`
- state: `eth_getBalance`, `eth_getTransactionCount`, `eth_getCode`, `eth_getStorageAt`
- execution: `eth_call`, `eth_estimateGas`, `eth_getLogs`, `eth_sendRawTransaction`

Not available: WebSocket and subscriptions, filters (`eth_newFilter` and the like), `eth_feeHistory`, `debug_*`, `trace_*`, state
overrides, non-empty access lists in `eth_call`/`eth_estimateGas`, and the block tags `safe` and `finalized`. `eth_estimateGas` works
on the latest block only. The explorer shows internal transactions and traces instead of `debug_*`/`trace_*`.

**Limits** (per client, where a client is an IPv4 address or an IPv6 /64):

| | |
|---|---|
| HTTP requests | 300 per 10 s, 10 at a time, 30 TLS connections |
| JSON-RPC calls | a budget of 100 points per second, bursts up to 400; every call in a batch counts. Most calls cost 1 point; `eth_getBlockByNumber`, `eth_getBlockByHash` and `eth_getTransactionReceipt` 2, `eth_call` 10, `eth_estimateGas` and `eth_getLogs` 20, `eth_sendRawTransaction` 25 |
| `eth_sendRawTransaction` | 1 per second on average, bursts up to 5 (for everybody together: 10 per second, bursts up to 40) |
| `eth_call`, `eth_estimateGas`, `eth_getLogs`, `eth_sendRawTransaction` | 2 at a time (4 per IPv4 /24 or IPv6 /48) |
| request body | 320 KiB; a batch holds at most 20 calls |
| calldata or signed transaction | 128 KiB |
| `eth_getLogs` | 5,000 blocks, 16 addresses, 4 topics with up to 16 alternatives each |
| gas cap | 50M for `eth_call`, 100M for `eth_estimateGas` |
| answer | 2 MiB per call, also inside a batch; 4 MiB for all results of a batch together |

What the errors mean:
- `-32005 rate limit exceeded`, `-32005 server busy` or HTTP 429: too much at once. Wait a moment and retry (for
  `eth_sendRawTransaction`, first check whether the transaction landed, see *No mempool* above).
- HTTP 413 (body too large), HTTP 400 (a batch above 20 calls or above the burst budget), `-32602 invalid params` (for example an
  `eth_getLogs` range above 5,000 blocks) and `-32005 response too large, narrow the request`: retrying the same request will not
  help. Split it or fix it.

### Verifying contracts
Solidity only: Vyper and Sourcify verification are not available.
- **In the explorer:** [Verify & publish contract](https://explorer.evm.jungletestnet.io/contract-verification). Use one of the
  three Solidity methods: *Single file* (flattened source), *Standard JSON input* or *Multi-part files*. A walk-through with
  Remix: [Testers, step 6](#6-deploy-verify-and-call-your-own-contract-remix-nothing-to-install).
- **With Foundry:**
  ```
  ADDR=0xYourContractAddress
  forge verify-contract --verifier blockscout \
    --verifier-url https://explorer.evm.jungletestnet.io/api/ "$ADDR" src/My.sol:My
  ```
  For a contract under `lib/`, point `FOUNDRY_SRC` at its directory (for example `FOUNDRY_SRC=lib/v2-core/contracts`).
- Limits per client: 20 verification requests per hour, 2 at a time, 10 MiB each. The upload must declare its size
  (`Content-Length`); streamed or chunked uploads get HTTP 400.

### Explorer API
Read-only (GET and HEAD), except contract verification. REST API v2 under `https://explorer.evm.jungletestnet.io/api/v2/`
(documentation: [/api-docs](https://explorer.evm.jungletestnet.io/api-docs)), and the Etherscan-style API under
`https://explorer.evm.jungletestnet.io/api?module=…&action=…`. Limits per client: 300 requests per minute, 20 at a time.

## Bridge reference
Both directions are handled by the `eosio.evm` contract
([source](https://github.com/VaultaFoundation/evm-contract)).

**Jungle 4 → EVM:** a transfer of `A` (token contract `core.vaulta`) to `eosio.evm` with the memo `0x` followed by 40 hex digits.
- The fee is 0.01 A; the transfer must be larger than that.
- Put the address of an EVM wallet you control in the memo. Never a `0xbbbbbbbbbbbbbbbbbbbbbbbb…` address (such as the bridge
  sender shown in the explorer): those are Jungle 4 accounts, so the A goes back out to Jungle 4 under the rules below, and
  `0xbbbb…bbbb5530ea015b900000` (`eosio.evm` itself) keeps it for good.
- A memo of 1 to 13 characters is not a deposit to the EVM: it is read as a Jungle 4 account name, and the full amount is added
  to that account's balance inside `eosio.evm` (only for accounts with an open balance there; no fee). An empty memo is refused.
- The deposit is an EVM transfer from `0xbbbb…bbbb5530ea015b900000` with a gas limit of 21,000. Bridge to a wallet address: a
  contract that needs more gas to receive makes the Jungle 4 transfer fail (nothing is lost).
- Only `A` is accepted.

**EVM → Jungle 4:** send A to `0xbbbbbbbbbbbbbbbbbbbbbbbb` + the 16 hex digits of the account name. Never send to
`0xbbbb…bbbb5530ea015b900000`, the address of `eosio.evm` itself (the sender of bridge deposits in the explorer): the A is added
to the contract's own balance and nobody can get it back for you.
- If the account has an open balance in `eosio.evm` right now (created by `eosio.evm::open`, not closed since), the A is added to
  that balance; take it out with `eosio.evm::withdraw`.
- Otherwise the A is transferred to the account directly. In that case:
  - the account must exist;
  - an account with a contract on it must be on the `eosio.evm` egress allow list;
  - the amount must be a whole multiple of 0.0001 A;
  - one EVM transaction can send to the same account at most 5 times;
  - the call data of each transfer to the account becomes the memo of the Jungle 4 transfer: for a plain send from a wallet,
    the transaction's `data`; for a send made by a contract, the data of that inner call.

If a rule is broken, Jungle 4 rejects the transaction: it is not included, and the A stays where it was.

## Find an EVM transaction on Jungle 4
Every EVM transaction is also part of a Jungle 4 transaction: `eosio.evm` records it in an `eosio.evm::evmtx` action whose
`rlptx` field holds the encoded EVM transaction. Jungle 4 explorers do not index EVM hashes, so look it up by time. You need
`curl`, `jq` and Foundry's `cast` (see [Tools](#tools)).

1. In the EVM explorer, note the block time of the transaction (UTC).
2. List the `evmtx` actions of the few seconds up to that time from the Jungle 4 history API (Hyperion). The Jungle 4 block
   time is slightly earlier than the EVM block time (up to a second in our checks), so set `FROM` a few seconds before the EVM
   block time and `TO` to the EVM block time:
   ```bash
   FROM=2026-11-28T11:39:19
   TO=2026-11-28T11:39:22
   J=$(curl -fsS "https://jungle4.cryptolions.io/v2/history/get_actions?filter=eosio.evm:evmtx&after=$FROM&before=$TO&limit=100") &&
     jq -r '.actions[] | "\(.trx_id) \(.act.data.event[1].rlptx)"' <<<"$J"
   ```
   A `curl:` message means the request failed, not that nothing matched. One request returns at most 100 actions: if you get
   100 lines without a match, narrow the window or fetch the next page with `&skip=100`.
3. Each line is a Jungle 4 transaction ID and an RLP. Yours is the one whose RLP hashes (Keccak-256) to the EVM transaction
   hash. Put that hash in `HASH`, in lower case as the explorer shows it; this prints the matching Jungle 4 transaction ID:
   ```bash
   HASH=0x1202a36e5d686cc7b2b3751b05ff32b1aa71d6a8b315c1ed975207efbc01de43
   jq -r '.actions[] | "\(.trx_id) \(.act.data.event[1].rlptx)"' <<<"$J" |
     while read -r ID RLP; do if [ "$(printf '0x%s' "$RLP" | cast keccak)" = "$HASH" ]; then echo "$ID"; fi; done | grep .
   ```
   It exits with status 1 when nothing matches.
4. Open it in the Jungle 4 explorer: `https://jungle4.cryptolions.io/v2/explore/transaction/<trx_id>`.

What the Jungle 4 transaction holds besides `evmtx`:
- A transaction sent through the RPC: `eosio.evm::pushtx`, signed by the miner account (`minerlionevm@evmminer`), which pays the
  Jungle 4 CPU and NET. Your own signature is inside `rlptx`.
- A bridge deposit: the transfer of `A` to `eosio.evm` with the address in the memo. Here `eosio.evm` builds the EVM
  transaction itself; it carries no signature of yours.

## Test DEX (Uniswap V2)
The official Uniswap V2 contracts, deployed to show that swaps work. There is no web interface; use the contracts directly (for
example through the explorer). All of them are verified in the explorer.

| Contract | Address |
|---|---|
| UniswapV2Router02 | `0xC5D7623daBA006a4ca74eD5432b279b08C574D13` |
| UniswapV2Factory | `0x833225a752cEF3a2A20a8ca74594e464cF2b7e9b` |
| WA (wrapped A, like WETH) | `0xcCf73966B93D62A549515D53ce9867aB12661B91` |
| TTX (test token) | `0xA0190A49E1e96fFA276bDeB9B8E813f2fcB648e4` |
| TTY (test token) | `0xEC2fB4325C35A74FA70E1D530BdfaE289aC1999d` |
| Pair TTX/TTY | `0x86E9AFf4F5bab0c321c05D217bAB5959c2354AFf` |
| Pair TTX/WA | `0x0aC3d82435aFbE012F1a419394AE1b0017Be2F27` |

The pair init code hash for `pairFor` (CREATE2) is `0xebbb57b6a690f83ffd539e4da21161871ddb886606cf3be46c5addcbdf6c30a3`, not
Uniswap's mainnet value. A swap of A for TTX costs about 126,000 gas, about 143,000 when the recipient has never held TTX (a new
storage slot).

## Known differences and quirks
- Block headers report `gasUsed` 0; the gas of each transaction is in its receipt.
- The *Swap* button of wallets does not work here: it relies on DEX aggregators that do not support chain 15557.
- Rabby labels a transfer to your own address "Cancel Pending Transaction" on custom networks. This is cosmetic.
- Remix shows chain 15557 as "EOS EVM Network Testnet" and the balance in "EOS" (from a public chain list; other tools may do the
  same). It is the same A.
- MetaMask works although `eth_feeHistory` is not available.

## Help
- Questions and bug reports: the Jungle Telegram group, https://t.me/jungletestnet.
- Security issues: please do not post details there. Ask in the group for a private contact.
- Jungle 4 itself: [Jungle Monitor](https://monitor.jungletestnet.io/) (faucet, accounts, resources, API endpoints).
- EOS EVM documentation from Vaulta: https://docs.vaulta.com/evm/.
