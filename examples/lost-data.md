# Report: we deleted saved addresses by mistake

> This is a made-up example. Pinecup is an imaginary company of five people that sells mugs online.

- **Date of the problem:** Wednesday, 15 April
- **Written by:** Developer
- **Checked by:** Customer support
- **Is it fixed?** Partly. 31 customers must enter their address again.

## The short version

At 14:10, a clean-up job deleted the saved addresses of all 2,600 customers. It was meant for our test shop, but it ran on the real one. We brought the addresses back from last night's backup by 16:00. Addresses that were added or changed after the backup are gone, and that affects 31 customers.

## What it meant for people

- **Who was affected:** all customers with a saved address
- **How many:** 2,600 for almost two hours, and 31 for good
- **What they could not do:** order without typing their address again
- **What it cost:** one afternoon of work for two people. No order went to a wrong address.

## What happened, step by step

All times are London time.

| Time | What happened |
|---|---|
| 02:00 | The nightly backup runs, as always. |
| 14:10 | The developer starts the clean-up job. It deletes the real addresses. |
| 14:14 | The developer sees that the number of deleted addresses is far too high and stops everything. |
| 14:20 | We switch off saved addresses, so that nothing else can change. |
| 14:50 | The first try to restore the backup fails. The written steps are out of date. |
| 16:00 | The addresses are back, as they were at 02:00. |
| 16:40 | We compared the backup with today's orders and found the 31 customers. |
| 17:30 | All 31 customers have an email from us. |

- **From start to finding out:** 4 minutes
- **From start to fixed:** 1 hour and 50 minutes

## Why it happened

1. The job ran on the real shop because the test shop and the real shop look the same on screen.
2. Nothing asked "are you sure?" before it deleted thousands of addresses.
3. The repair took longer because nobody had tried to restore a backup for a year.

## What went well

- The developer told everyone within minutes. That saved us hours.
- The backup was there, and it was complete.

## Where we were lucky

- The job deleted addresses only. The same mistake could have deleted orders.

## What we will change

| Change | Who | By when | Done? |
|---|---|---|---|
| Give the real shop a red bar at the top of the screen | Developer | 17 April | Yes |
| Stop any job that deletes more than 50 things, until a second person agrees | Developer | 30 April | No |
| Practice restoring a backup every three months | Developer | First time on 4 May | No |
