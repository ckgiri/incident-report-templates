# Security report: someone got into a support mailbox

> This is a made-up example. Pinecup is an imaginary company of five people that sells mugs online.

- **Written by:** Owner
- **Who may read this:** Owner, developer, our lawyer
- **Is it over?** Yes

## What we know

- **What happened:** A colleague got an email that looked like it came from our email provider. The link led to a fake login page. Someone used the password to open our support mailbox.
- **When it started:** Monday, 7 September, 10:20 London time
- **When we found out:** Monday, 7 September, 13:05 London time
- **How we found out:** The colleague saw a "new login" message from another country and told us at once.

## What they could reach

| What | Whose | How many people | Are we sure? |
|---|---|---|---|
| Names, email addresses and delivery addresses in support emails | Customers | About 1,100 | Yes, we counted the emails in the mailbox |
| Card numbers | Nobody | 0 | Yes, we searched the mailbox. Our payment company keeps them. |

We do not know which emails they opened. We treat all of them as seen.

## What we did

| Time | What we did | Who |
|---|---|---|
| 13:10 | Changed the password and logged out every device | Developer |
| 13:20 | Found and removed a rule that sent copies of new emails to a stranger | Developer |
| 13:45 | Saved the login list and the fake email | Developer |
| 14:30 | Called our lawyer | Owner |
| 16:00 | Turned on a second login step for everyone | Developer |

## What we saved as proof

- The fake email, the list of logins, and a screenshot of the forwarding rule. They are in the owner's private folder.

## Who we must tell

| Who | Do we have to? | Deadline | Told on |
|---|---|---|---|
| The data protection authority | Yes, our lawyer says so | Thursday, 10 September, 13:05 | Tuesday, 8 September, 11:00 |
| The people affected | Our lawyer said it was a close call. We chose to tell them. | As soon as we can | Tuesday, 8 September, 15:00 |
| Our insurance company | Yes, it is in our contract | Within 7 days | Wednesday, 9 September, 09:30 |

## Why it was possible

1. The fake page looked real, and a password was all that anyone needed to get in.
2. The mailbox held four years of customer emails that we no longer needed.

The colleague did the most useful thing of the day: they spoke up at once.

## What we will change

| Change | Who | By when | Done? |
|---|---|---|---|
| Second login step for every account | Developer | 7 September | Yes |
| Delete support emails after one year | Owner | 30 September | No |
| Let people report strange emails with one click | Developer | 30 September | No |
