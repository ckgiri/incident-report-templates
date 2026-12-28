# Report: our website showed a security warning for 55 minutes

> This is a made-up example. Pinecup is an imaginary company of five people that sells mugs online.

- **Date of the problem:** Tuesday, 3 March
- **Written by:** Shop manager
- **Checked by:** Developer
- **Is it fixed?** Yes

## The short version

From 08:00 to 08:55, everyone who opened our website saw a big security warning instead of the shop. The website's security certificate had run out. This is the file that lets a browser trust a site, and it must be renewed. We renewed it, and the shop came back.

## What it meant for people

- **Who was affected:** everyone who opened the shop
- **How many:** about 400 visitors, going by a normal Tuesday morning
- **What they could not do:** open the shop without clicking past a warning
- **What it cost:** about 15 orders. We got 3, and a normal Tuesday brings about 18 in that time.

## What happened, step by step

All times are London time.

| Time | What happened |
|---|---|
| 08:00 | The certificate runs out. Visitors start to see the warning. |
| 08:25 | A customer sends us an email with a screenshot. |
| 08:32 | The shop manager reads the email and calls the developer. |
| 08:40 | We post a message on social media. |
| 08:45 | The developer finds the cause. |
| 08:55 | The new certificate works. The shop is back. |
| 09:05 | We checked the shop on two phones and a laptop. All fine. |

- **From start to finding out:** 32 minutes
- **From start to fixed:** 55 minutes

## Why it happened

1. The certificate ran out because nobody renewed it.
2. Nobody renewed it because the reminder emails went to a colleague who left in November.
3. It lasted longer because nothing tells us when the shop is down. We waited for a customer to do that.

## What went well

- The customer's screenshot showed us the problem at once.
- The manager called the developer and did not send an email.

## Where we were lucky

- It was a quiet Tuesday. Our spring sale started two days later.

## What we will change

| Change | Who | By when | Done? |
|---|---|---|---|
| Renew the certificate automatically | Developer | 6 March | Yes |
| Get a text message when the shop does not open | Developer | 10 March | Yes |
| Send all reminders to a shared mailbox | Shop manager | 13 March | No |
| Add "move their reminders" to the list for when someone leaves | Owner | 13 March | No |
