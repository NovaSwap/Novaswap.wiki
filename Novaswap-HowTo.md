# Novaswap HowTo

## Prerequisites

### Configure MetaMask

Please configure your MetaMask plug-in according to GeneChain's documentation [MetaMask](https://github.com/genechain-io/geneth/wiki/Metamask).

You can find network configuration at the end of the page. Currently Novaswap has released for GeneChain test network. Please configure according to the Adenine Testnet below for testing.

* Main Genenet
  * Network Name: GeneChain
  * New RPC URL: https://rpc.genechain.io
  * Chain ID: 80
  * Currency Symbol: RNA
  * Block Explorer URL: https://scan.genechain.io
* Adenine Testnet
  * Network Name: GeneChain Adenine Testnet
  * New RPC URL: https://rpc-testnet.genechain.io
  * Chain ID: 8080
  * Currency Symbol: tRNA
  * Block Explorer URL: https://scan-testnet.genechain.io

### Get tRNA through faucet

[Faucet](https://github.com/genechain-io/geneth/wiki/Faucet) - View and find out how to get tRNA from testnet faucet. 
After you get your tRNA from faucet, you can get ready for `Novaswap testnet`.

## Novaswap 

### UI

Visit https://novaswap.finance to open Novaswap app. The entire interface is displayed as below.

![swap.png](./swap.png)

1. Area ① is the menu area to select different functions
    * Swap - Used for swap transactions
    * Pool - Used for `Add/Remove` Liquidity
    * Nova - Used for Liquidity mining
    * Vote - Used for Governance
    * Charts - Used for Chart statistics(Opening soon).
2. Area ② is the Account information area
    * NOVA balance
    * RNA balance
    * Account address
3. Area ③ is the UI settings menu
    * Theme for Night/Day
    * Language for English/Chinese
4. Area ④ is the Main operating area

### Swap

<img src="https://github.com/NovaSwap/Novaswap/wiki/swap1.png" width="400px"/>

1. Choose the token you want to pay
2. Select the token you want to get
3. If you swap for the first time, you need to click Approve to add trust
4. After confirming the exchange amount, click `Swap`, and after reconfirming, click `Confirm Swap`
5. Metamask plug-in will pop up, confirm and send the transaction
6. Waiting for the transaction confirmation. A prompt will pop up on the page after that, You can click the link to view the transaction detail on [GeneChain Scan](http://scan-testnet.genechain.io/) (optional)

<img src="https://github.com/NovaSwap/Novaswap/wiki/swap_result.png" width="350px"/>

#### Configuration
Click the gear icon to open the Swap settings.

<img src="https://github.com/NovaSwap/Novaswap/wiki/swap_conf.png" width="400px"/>

1. Slippage tolerance
    * Your transaction will faile if the price changes unfavorably by more than this percentage
2. Transaction deadline
    * Your transaction will revert if it is pending for more than this long
3. Interface Settings
    1. Toggle Expert Mode - Bypasses confirmation modals and allows high slippage trades. 
    2. Disable Multihops - Restricts swaps for direct pair only

### Pool

A liquidity pool is made up of reserves of two ERC-20 tokens. When a pool contract is created, its balances of each token are 0; in order for the pool to begin facilitating trades, someone must seed it with an initial deposit of each token. This first liquidity provider is the one who sets the initial price of the pool.

When other liquidity providers add to an existing pool, they must deposit pair tokens proportional to the current price. 

Users who provide liquidity to a poll will get 3‰ fee of the trader as a reward.

<img src="https://github.com/NovaSwap/Novaswap/wiki/pool.png" width="600px"/>

1. Create a Pair - For trading pairs that have not been created. You can set the initial price for the pair.
2. Add Liquidity - For trading pairs that have been created. You can only set liquidity according to the current price of the pair.
3. Manage - Manage your current liquidity pools. You can add or remove the pool here.

Like `Swap`, you need to call the metamask plug-in to complete the transaction.

### NOVA - Liquidity Mining

Users who provide liquidity for the pool will get NOVA-LP as a proof of providing liquidity. In order to encourage users to provide liquidity, liquidity mining will be started for a period of time, and users will be rewarded with NOVA tokens by depositing the NOVA-LP token.

<img src="https://github.com/NovaSwap/Novaswap/wiki/mining1.png" width="600px"/>

On the page of `NOVA` you can manage your participating liquidity mining pools. We have started a 60-day mining reward for the `RNAVBC` trading pair on Novaswap testnet.

If you have already provided liquidity for the trade pair `RNAVBC`, then you can participate liquidity mining on this page. Depositing your LP token got from providing liquidity for trade pair `RNAVBC`.

<img src="https://github.com/NovaSwap/Novaswap/wiki/mining3.png" width="600px"/>

After successfully depositing, you can view your NOVA rewards.

<img src="https://github.com/NovaSwap/Novaswap/wiki/mining2.png" width="600px"/>

1. Click `Withdraw` button to get back your NOVA-LP token. 
2. Click `Claim` to get your `NOVA` reward to your address.

### Vote - Goverance

Novaswap protocol is goverened and upgraded by NOVA token holders. Any addresses with more than 1M NOVA delegated to it may propose governance actions, which contain finished, executable code. When a proposal is created, the community can cast their votes during a 3 day voting period. If a majority, and at least 4M votes are cast for the proposal, it is queued in the Timelock, and may be executed in a minimum of 2 days.

<img src="https://github.com/NovaSwap/Novaswap/wiki/vote1.png" width="600px"/>

Click `Unlock Voting` to set a delegator, any address can be set to be a delegator including your own address. Account can submit proposals only if the number of votes delegated exceeds 1M.

<img src="https://github.com/NovaSwap/Novaswap/wiki/proposal.png" width="600px"/>

We now open the Vote for testing only. For mainnet, users should post theirs proposals to the [Forum for governance](https://forum.dera.finance/category/10) first. After discussion, proposals can be submitted, accounts can vote on this page.