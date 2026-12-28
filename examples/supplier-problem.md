# Report: order emails arrived hours late

> This is a made-up example. Pinecup is an imaginary company of five people that sells mugs online.

- **Date of the problem:** Thursday, 8 October
- **Written by:** Customer support
- **Checked by:** Developer
- **Is it fixed?** Yes

## The short version

From 10:15 to 14:45, customers got no email after they ordered. The company that sends our emails had a problem. The orders were fine, and all 88 emails arrived in the afternoon. But 12 customers thought their order had failed and ordered again.

## What it meant for people

- **Who was affected:** everyone who ordered in that time
- **How many:** 88 orders
- **What they could not do:** see that their order had worked
- **What it cost:** 12 refunds and about three hours of support work

## What happened, step by step

All times are London time.

| Time | What happened |
|---|---|
| 10:15 | Our email company stops sending emails. |
| 11:05 | The third customer asks, "Did my order work?" Support tells the developer. |
| 11:15 | We find the problem on the email company's status page. |
| 12:30 | We add a note to the "thank you" page: "Your order worked. The email will be late." |
| 14:45 | The emails go out again. All 88 arrive by 15:10. |
| 16:00 | We found the 12 double orders and wrote to those customers. |

- **From start to finding out:** 50 minutes
- **From start to fixed:** 4 hours and 30 minutes

## Why it happened

1. Our email company had a problem. We cannot prevent that.
2. Customers ordered twice because our "thank you" page did not clearly say that the order had worked.
3. We knew the cause at 11:15 but changed the page only at 12:30. Nobody was sure who could decide that.

## What went well

- The note on the page worked. Nobody ordered twice after 12:30.

## Where we were lucky

- No password emails were needed that morning. Those would have been late too.

## What we will change

| Change | Who | By when | Done? |
|---|---|---|---|
| Always show "Your order worked" and the order number on the page | Developer | 16 October | Yes |
| Let support put a note on the website without asking | Owner | 9 October | Yes |
| Get the email company's problem alerts | Customer support | 9 October | Yes |
