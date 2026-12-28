<h1 align="center"><img src="assets/banner.svg" alt="Incident Report Templates: what to write after something breaks" width="100%"></h1>

<p align="center">
  <b>Something broke. It is fixed now. What do you write down?</b><br>
  5 templates and 6 filled-in examples for small teams, in plain English.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
  <a href="https://github.com/ckgiri/incident-report-templates/stargazers"><img src="https://img.shields.io/github/stars/ckgiri/incident-report-templates?style=social" alt="GitHub stars"></a>
</p>

<p align="center">

[Start here](#start-here-five-questions) · [Templates](#pick-a-template) · [Examples](#see-how-others-would-write-it) · [While it is broken](#while-it-is-still-broken) · [How to write it](#how-to-write-a-good-one) · [Questions](#questions-people-ask) · [References](#references)

</p>

---

Your website was down for an hour. Or a payment failed, or someone deleted the wrong thing. You fixed it, everyone is tired, and you all want to forget it.

Then it happens again three months later, and nobody remembers what you did the first time.

An **incident report** prevents that. It is a short page that says what broke, why, and what you will change. Big companies often call it a "postmortem".

You do not need a big company to write one. You need five short answers.

## Start here: five questions

In a hurry? Copy these five questions into an email or a team chat and answer each one in a sentence or two. For a small problem, that is a complete report.

```text
1. What broke, and when?
2. Who noticed, and what could they not do?
3. How did we fix it, and when?
4. Why did it happen?
5. What will we change, who does it, and by when?
```

Here is what that looks like:

> 1. The contact form stopped working on Monday at 9:00.
> 2. A customer called us at 11:00. Nobody could send us a message until we fixed it.
> 3. We switched the form back to the old version at 11:20.
> 4. We changed the form on Monday and did not send a test message.
> 5. Priya will add "send a test message" to our checklist by Friday.

## Pick a template

For anything bigger, use one of these. The Word files also open in Google Docs.

| What happened | Read it here | Download | Time |
|---|---|---|---|
| A small problem, quickly fixed | [Short report](templates/short-report.md) | [Word](https://github.com/ckgiri/incident-report-templates/raw/main/word/short-report.docx) | 10 minutes |
| Many people noticed, or you lost money or data | [Full report](templates/full-report.md) | [Word](https://github.com/ckgiri/incident-report-templates/raw/main/word/full-report.docx) | 30 to 60 minutes |
| It is still broken, and people are asking | [Messages to send now](templates/live-updates.md) | [Word](https://github.com/ckgiri/incident-report-templates/raw/main/word/live-updates.docx) | 2 minutes each |
| It is fixed, and customers should know | [Email to customers](templates/customer-email.md) | [Word](https://github.com/ckgiri/incident-report-templates/raw/main/word/customer-email.docx) | 15 minutes |
| Someone got in, or private data got out | [Security report](templates/security-report.md) | [Word](https://github.com/ckgiri/incident-report-templates/raw/main/word/security-report.docx) | Start on the first day |

**To use one:** download the Word file, replace the yellow parts in [brackets], and delete what you do not need. Not sure which one? Take the short report. You can always add more later.

## See how others would write it

An empty template is hard to start. These are finished reports from Pinecup, an imaginary company of five people that sells mugs online.

| Example | What went wrong |
|---|---|
| [The website was down](examples/website-down.md) | Visitors saw a security warning for 55 minutes |
| [Data was deleted](examples/lost-data.md) | A clean-up job ran in the wrong place |
| [Payments failed](examples/failed-payments.md) | The "Pay" button did nothing on iPhones, all night |
| [An account was stolen](examples/stolen-account.md) | A fake login page fooled a colleague |
| [A supplier had a problem](examples/supplier-problem.md) | Order emails came hours late, and people ordered twice |
| [It almost went wrong](examples/near-miss.md) | A discount for 84 people nearly went to 8,400 |

## While it is still broken

Fix first, write later. These five things help:

1. **Choose one person to lead.** They decide what happens next. In a team of two, that still helps.
2. **Tell people early.** "We know, and we are working on it" is enough. [Here are messages you can copy](templates/live-updates.md).
3. **Say when the next update comes.** Then send it, even if there is no news.
4. **Write down times as you go.** One line in your team chat is fine: "14:20, switched off the form". Tomorrow you will not remember.
5. **Save the proof before you clean up**, if someone may have got in.

## How to write a good one

### Write it soon

Write it within two or three days, while people still remember. A simple report this week is better than a perfect one next month.

### Do not blame a person

When people are afraid of trouble, they hide mistakes. Then you find out late, or never. Write about what made the mistake easy to make.

| Instead of this | Write this |
|---|---|
| "Sam deleted the customer list." | "The real shop and the test shop look the same, so the wrong list was deleted." |
| "Support forgot to tell us." | "Support did not know who to call in the evening." |
| "The developer should have tested it." | "We only test on a laptop, so we did not see the problem on phones." |

This does not mean that nobody is responsible. Every change you plan still needs a name next to it.

### Keep asking "why?"

The first answer is rarely the useful one.

- The website was down. **Why?** Its security certificate ran out.
- **Why?** Nobody renewed it.
- **Why?** The reminder went to someone who left in November.

Now you have something you can fix. Stop when you reach something you can change. If you find two or three reasons, write them all down.

### Plan two or three changes, not ten

Long lists never get done. Give each change a name and a date.

| Too vague | Better |
|---|---|
| "Be more careful" | "Ask for a second person before deleting more than 50 things" |
| "Improve testing" | "Buy something on a phone after every change to the payment page" |
| "Watch the website" | "Send a text message to Sam when the shop does not open, by 10 March" |

### Look at it again

Put a date in your calendar, two or three weeks later. Open the report and ask one thing: did we do what we said?

## If private data got out

Some laws give you very little time, and the clock may start when you find out:

- **European Union:** tell the data protection authority within 72 hours, where feasible, unless a risk to people is unlikely ([GDPR, Article 33](https://gdpr-info.eu/art-33-gdpr/)). If the risk to people is high, tell them too ([Article 34](https://gdpr-info.eu/art-34-gdpr/)).
- **India:** many kinds of security incidents must be reported to CERT-In, the government's cyber security team, within 6 hours of noticing them ([official directions](https://www.cert-in.org.in/Directions70B.jsp)).
- **Other places:** the rules differ by country, and in the United States also by state.

This is general information and not legal advice. Laws change, so ask a lawyer early.

## Questions people ask

<details>
<summary><b>Which problems need a report?</b></summary>

<br>

Write one when customers noticed, when you lost money or data, when it took more than an hour to fix, or when it happened before. For everything else, the short report or one line in your notes is fine.

</details>

<details>
<summary><b>Who should write it?</b></summary>

<br>

Someone who was there. Ask the others to read it and add what they saw. It should not be a punishment for the person who made the mistake.

</details>

<details>
<summary><b>Do we need a meeting?</b></summary>

<br>

For a big problem, yes: 30 minutes, with the draft already written. Read it together, correct it, and agree on the changes. For a small one, sharing the page is enough.

</details>

<details>
<summary><b>What if we do not know why it happened?</b></summary>

<br>

Say so. Write what you checked, what you think, and how you will notice it if it comes back. A guess that looks like a fact is worse than "we do not know yet".

</details>

<details>
<summary><b>Should we show it to customers?</b></summary>

<br>

Send them the short [email](templates/customer-email.md) if it affected them. Some companies publish the full report, and people often respect that. Take out names, private data and anything that helps an attacker.

</details>

<details>
<summary><b>I work alone. Is this still useful?</b></summary>

<br>

Yes. Use the short report. You are writing to yourself in six months, and that person has forgotten everything.

</details>

<details>
<summary><b>Where should we keep the reports?</b></summary>

<br>

In one shared folder that the whole team can open, with the date in the file name. Keep security reports in a private place.

</details>

## References

**Guides**

- [Blameless postmortems](https://sre.google/sre-book/postmortem-culture/): why blame makes things worse, from Google's book on running reliable services
- [Postmortem best practices](https://docs.pagerduty.com/ops-guides/postmortem-best-practices): a full guide from PagerDuty, with advice on running the meeting
- [Postmortems](https://www.atlassian.com/incident-management/handbook/postmortems): how Atlassian does it, from its own handbook

**Real reports to learn from**

- [GitLab's lost database](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/): a very open report from 2017, after a mistake that affected about 5,000 projects
- [A collection of postmortems](https://github.com/danluu/post-mortems): a long list of public reports from many companies
- [Google's example report](https://sre.google/sre-book/example-postmortem/): made up, but shows how a large company writes one

**Security problems**

- [Data breach response](https://www.ftc.gov/business-guidance/resources/data-breach-response-guide-business): steps for businesses, from the US consumer protection agency
- [Incident management](https://www.ncsc.gov.uk/collection/incident-management): advice from the UK's National Cyber Security Centre

## Help this page grow

Is a template missing, or is a sentence hard to understand? [Tell us about it](https://github.com/ckgiri/incident-report-templates/issues). You do not need to know how to code.

If this page helped you, give it a star and send it to the person who fixed the last problem.

**More plain-English guides:** [SaaS Launch Checklist](https://github.com/ckgiri/saas-launch-checklist) for new software products, and [Dark Patterns](https://github.com/ckgiri/dark-patterns) for fair website design.

## License

[MIT](LICENSE). Use the templates at work and change them as you like. Pinecup and its problems are made up.
