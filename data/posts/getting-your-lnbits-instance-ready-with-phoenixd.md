---
title: 'Getting your LNbits instance ready with phoenixd'
date: '2026-12-06T00:00:00.000Z'
summary: 'Make your first deposit, check what you can spend, and test a payment back to your own wallet.'
image: '/static/images/phoenixd-setup/lnbits-phoenixd.webp'
---

## TL;DR — get your instance running

1. Log in with your **Super-User account** and check **Server → Funding**. Make sure **phoenixd** is selected.

2. In your normal LNbits account, create a Lightning invoice for **at least 30,000 sats** and pay it from an external wallet. Allow more if the current liquidity estimate calls for it.

3. With the default liquidity setting, phoenixd automatically opens a channel with roughly **two million sats of inbound capacity**. Part of your payment covers ACINQ’s service and the on-chain transaction. If those costs total around 25,000 sats, a 30,000-sat deposit leaves around **5,000 sats on your side for sending**, before sending fees.

4. Check the remaining balance and send a small payment back to your external wallet. Once it arrives, you’ve tested the setup in both directions.

The amounts above are a starting guide, not a fixed price or guaranteed remainder. See [phoenixd’s automatic liquidity explanation][liquidity] for how the purchase works. ACINQ also has a [Phoenix fee FAQ][faq]; the server-specific liquidity page is the relevant starting point for phoenixd.

### Keep your admin login separate

Use the Super-User account for settings and managing the instance. Make extensions available to your users there, but activate and use them in your normal account rather than using the Super-User account for everyday activity. [13]

A simple way to keep the two apart: open the **Super-User login in an incognito/private window**, and your **normal user account in the regular browser window**. Both can stay logged in without replacing each other’s session. When you finish the admin work, close all private windows to end that private browsing session.

![Private window for Super-User settings. Regular window for everyday wallets and extensions.](/static/images/phoenixd-setup/browser-windows.webp)

The steps above are enough to get started. The rest explains what happens to the deposit, what to check if a payment gets stuck, and how to keep your setup recoverable.

## Before your first deposit

phoenixd handles the Lightning channels behind your instance. You don’t have to open them yourself, but there is a cost when it first arranges the receiving capacity you need. With the default setup, expect more than 20,000 sats in initial liquidity costs. The actual amount varies, so get a current estimate before choosing your deposit. [1] [2]

A very small first payment can be swallowed entirely by **fee credit**. Those sats go towards future liquidity fees rather than becoming money you can spend. The credit is non-refundable; it is not a deposit that comes back once the channel opens. [1]

So allow for both the starting costs and the sats you actually want to use. If you only need LNbits briefly or for a small amount, it’s worth doing that calculation before paying in.

## 1. Check your instance

In the private window, open **Server → Funding** with your Super-User account and check that phoenixd is selected. Enable **Node UI**, save and reload the page. You should then see a node entry in the menu, commonly at `/node`. Open it to view the channels and the backing balance. The exact layout depends on your LNbits version. [7]

On a fresh setup, there may be no channel yet. On an existing setup, you may already have funds and room to receive, so another initial purchase might not be necessary. Look at the spendable balance, any fee credit and the current liquidity estimate. If your version doesn’t show the estimate, the command for checking it is further down.

Before continuing, save your recovery information and check your hosting renewal date. You’ll want to know that you can recover the setup later, especially if you plan to leave vouchers or other tools running for a while.

## 2. Make the first deposit

Keep another Lightning wallet handy. You’ll use it to pay into LNbits and to receive a small payment back afterwards.

In the regular browser window, log in with your normal user account. Open one of your own LNbits wallets, choose **Receive** and create an invoice for the amount you’ve decided to put in. Pay that invoice from your other wallet.

**This is funding the phoenixd wallet behind your instance.** The channel and liquidity it establishes serve the LNbits setup as a whole. LNbits also records the deposit in the wallet where you created the invoice, giving you a balance to use for the test. [3] [6]

Once the payment completes, check both the LNbits transaction and the node overview. Some sats may have paid for liquidity, so the amount left to spend can be lower than what you sent. If there is only fee credit and no usable balance, check the remaining cost before sending more. Repeated tiny deposits won’t avoid the setup fee.

![The first deposit reaches the backing wallet. Some sats pay setup costs and the remainder is available to spend.](/static/images/phoenixd-setup/first-deposit.webp)

_Conceptual illustration. The icons do not represent exact amounts or fee proportions._

## 3. Send a little back

Create a small invoice in your other wallet. Back in LNbits, choose **Send**, paste or scan it and pay. Leave enough balance for the sending fee rather than trying to empty the wallet immediately.

Check that LNbits shows success and that the sats arrived in the receiving wallet. With that working, you’ve tested the connection in both directions and can move on to your vouchers, payment cards or other extensions.

Try your chosen tool yourself before handing it to someone else. A voucher that will be redeemed later still needs backing funds and a running instance when that day comes.

That’s the practical setup. Read on if a payment gets stuck, or if you want to understand the costs and recovery options better.

## 4. When a payment doesn’t behave as expected

### You paid in, but can’t spend the sats

Start with the node overview. Check whether the payment became fee credit, paid liquidity fees or added to the spendable balance. Compare that with the transaction recorded in LNbits.

A successful payment on the sending side tells you it was received, but not how much is now available to spend. Get that breakdown before putting more in. You can then decide whether it makes sense to cover the remaining setup cost.

### An outgoing payment stays pending

Keep the original payment hash from the transaction details. Use it to find the same payment in phoenixd’s history and compare the result with LNbits. A channel that looks healthy doesn’t tell you whether this particular payment arrived.

| Result in phoenixd | What to do next                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| Successful         | Check the matching receipt in the destination wallet; investigate why LNbits still shows pending |
| Failed             | Check why LNbits hasn’t released the pending debit                                               |
| Still pending      | Check the connection and unresolved payment before trying again                                  |
| No matching record | Check the hash and that you’re looking at the correct backend                                    |

**Don’t send a replacement while the first result is unknown.** A fresh invoice could leave you paying twice if the original eventually succeeds.

The recipient’s invoice expiring does not mean an already started payment has finished. Likewise, sats missing from the available LNbits balance may still be reserved for the pending send. There is no general refund deadline measured from invoice expiry, and adding more funds does not resolve the original payment. [4] [5] [6]

If you need hosting support, send the hash, amount, time and the status shown on both sides. Keep your recovery seed, admin keys and unredeemed vouchers out of public support messages.

## 5. A little more about liquidity

LNbits keeps the accounts and provides the tools in your browser. phoenixd holds the bitcoin backing those accounts and connects to Lightning through ACINQ. It is the server application, separate from the Phoenix app on your phone. [3] [7]

All the LNbits wallets using this funding source share that backing wallet. Adding a wallet for another user doesn’t mean buying another channel. It does mean keeping track of how much each wallet is owed.

Three figures help make sense of the node overview:

| Figure            | What it means                                                     |
| ----------------- | ----------------------------------------------------------------- |
| Spendable balance | Sats available to send, allowing for fees and payment constraints |
| Fee credit        | Sats committed towards future liquidity fees; not withdrawable    |
| Inbound liquidity | Room to receive more sats; not money you own                      |

![A tray holds sats at one end. The free space shows how much more the channel can receive.](/static/images/phoenixd-setup/inbound-liquidity.webp)

_A visual metaphor for the difference between balance and receiving capacity, not a channel-size calculation._

Receiving uses up some of that room; sending generally creates room again. If a later incoming payment needs more capacity, phoenixd can enlarge the channel for a fee. A small payment needing that enlargement can become fee credit too. The initial setup therefore isn’t necessarily the last liquidity purchase you’ll ever make. [1] [8]

You’ll often hear “around 20,000 sats” because the reference version, phoenixd v0.9.3, defaults to requesting two million sats of additional receiving capacity. A 1% component on that alone is 20,000 sats. Mining fees, other applicable service components and the payment size affect the final cost. Use the live estimate rather than treating that rough figure as a price tag. [1] [2] [8]

Once you have enough receiving room, an incoming payment doesn’t need another liquidity purchase. Sending fees, hosting charges and any configured LNbits service fees still apply.

## 6. Keeping your setup recoverable

Back up both phoenixd and LNbits. The phoenixd recovery seed protects access to the backing wallet; LNbits data preserves the accounts, balances, vouchers and extension settings. Recovering the bitcoin alone won’t reconstruct who owns which balance.

ACINQ documents recovery of the channel and balance from the seed. Its full-backup guidance also includes the database for payment history. Follow the recovery procedure for the installed version, and never run the same seed in two active phoenixd/Phoenix instances. [1] [9]

### Moving or leaving

You can move the same phoenixd wallet through a supported backup and restore, preserving its identity and potentially its channels. Arrange a consistent backup, stop the original and verify the restored setup before resuming payments.

Sending the sats to a new wallet is a different route. The old channel and fee credit do not travel with that payment. Changing the selected funding source in LNbits doesn’t transfer the backing funds either, so account for all balances and unredeemed vouchers before switching.

If you’re letting the subscription end, deal with outstanding balances and vouchers first. Hosting expiry, data deletion and channel closure are separate things. On-chain withdrawal or closure can also cost mining fees, and neither refunds spent liquidity fees or unused fee credit. [1] [7]

If you plan to leave the channel unused for a long time, check ACINQ’s current inactivity policy before relying on it to receive payments later.

## 7. Looking directly at phoenixd

If you have command-line access to the server running phoenixd, these commands show more detail than the LNbits interface. Run them on that server using the correct wallet data directory.

```sh
phoenix-cli getinfo
phoenix-cli getbalance
phoenix-cli estimateliquidityfees --amountSat 2000000
phoenix-cli getoutgoingpayment --paymentHash ORIGINAL_PAYMENT_HASH
```

The balance response separates `balanceSat` from `feeCreditSat`. The estimate gives mining and service fees; it does not buy liquidity and may differ from the eventual payment-triggered purchase. [10] [11]

For an outgoing payment, read the two completion fields together: [4]

| completedAt | isPaid | Status    |
| ----------- | ------ | --------- |
| null        | false  | Pending   |
| Timestamp   | false  | Failed    |
| Timestamp   | true   | Succeeded |

If phoenixd reports a finished payment while LNbits remains pending, check how your installed LNbits version handles that result. An HTTP timeout alone isn’t proof of failure, and a balance correction needs the actual final outcome.

For a manually connected deployment, the settings are:

```dotenv
LNBITS_BACKEND_WALLET_CLASS=PhoenixdWallet
PHOENIXD_API_ENDPOINT=http://127.0.0.1:9740/
PHOENIXD_API_PASSWORD=YOUR_FULL_ACCESS_HTTP_PASSWORD
```

Use the full-access `http-password`; the limited-access password cannot send. With separate containers, use the appropriate private service address. Keep the spending API protected and the wallet data persistent across restarts. [3] [7]

Be careful with old configuration guides. Liquidity options vary by release, and turning automatic liquidity off doesn’t give you free receiving capacity. Direct on-chain funding needs a supported version—swap-in was added in v0.9.0—and still needs accounting in LNbits. [1] [3] [12]

## Sources

The commands and default settings described here refer to phoenixd v0.9.3.

1. [phoenixd startup notices and liquidity settings][1]
2. [ACINQ: minimum auto-liquidity discussion and historical fee estimate][2]
3. [LNbits phoenixd adapter][3]
4. [ACINQ: outgoing payment states][4]
5. [BOLT11: invoice expiry][5]
6. [LNbits payment accounting][6]
7. [LNbits funding-source documentation][7]
8. [ACINQ: incoming liquidity and fee-credit handling][8]
9. [ACINQ: seed and full backup][9]
10. [phoenixd API implementation][10]
11. [phoenixd CLI commands][11]
12. [phoenixd releases][12]
13. [LNbits Admin UI and server-wide extension controls][13]

Further reading: [phoenixd Auto Liquidity][liquidity] and [Phoenix fee FAQ][faq]. Mobile-wallet fee details should not be assumed to apply unchanged to phoenixd.

[liquidity]: https://phoenix.acinq.co/server/auto-liquidity
[faq]: https://phoenix.acinq.co/faq
[1]: https://github.com/ACINQ/phoenixd/blob/66420dea6e4e0556c6fbb41366b70cefe488f61f/src/commonMain/kotlin/fr/acinq/phoenixd/Phoenixd.kt
[2]: https://github.com/ACINQ/phoenixd/issues/222
[3]: https://github.com/lnbits/lnbits/blob/d73cc663b9a0063f7533adcb4d7f6ed5d065bc56/lnbits/wallets/phoenixd.py
[4]: https://github.com/ACINQ/phoenixd/discussions/164
[5]: https://github.com/lightning/bolts/blob/master/11-payment-encoding.md
[6]: https://github.com/lnbits/lnbits/blob/d73cc663b9a0063f7533adcb4d7f6ed5d065bc56/lnbits/core/services/payments.py
[7]: https://docs.lnbits.org/guide/wallets.html
[8]: https://github.com/ACINQ/lightning-kmp/blob/9dacdc0b4ac981dcb8fed9be23b53e6994eab27a/modules/core/src/commonMain/kotlin/fr/acinq/lightning/payment/IncomingPaymentHandler.kt
[9]: https://github.com/ACINQ/phoenixd/discussions/109
[10]: https://github.com/ACINQ/phoenixd/blob/66420dea6e4e0556c6fbb41366b70cefe488f61f/src/commonMain/kotlin/fr/acinq/phoenixd/Api.kt
[11]: https://github.com/ACINQ/phoenixd/blob/66420dea6e4e0556c6fbb41366b70cefe488f61f/src/commonMain/kotlin/fr/acinq/phoenixd/cli/PhoenixCli.kt
[12]: https://github.com/ACINQ/phoenixd/releases
[13]: https://docs.lnbits.org/guide/admin_ui.html
