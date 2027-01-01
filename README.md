# Ahmed Obad

**Bug hunter and application security tester for web apps, APIs, Supabase and Android.** I test who can reach what, then verify the fixes. Reports in English and Arabic.

Can one customer see another customer's data? Can someone who left the company still get in? Does an app forget the last person who signed out? Did an AI assistant do more than it was told? Did a customer pay and get nothing? The projects below answer these questions with tests that anybody can run again.

**[Open the sample reports](https://ahmedsec8.github.io/)** in your browser, in English or [Arabic](https://ahmedsec8.github.io/ar/).

## Results on apps written by others

| App | What I checked | Result |
|---|---|---|
| [Open SaaS](https://github.com/wasp-lang/open-saas) | Stripe payments, with the app stopped at every step | [A customer paid and got nothing at 2 of 20 stop points](https://ahmedsec8.github.io/reports/paid-en.html). Others had reported it too. |
| [VAmPI](https://github.com/erev0s/VAmPI), a training API | API permissions, as every kind of user | [Five permission problems](https://ahmedsec8.github.io/reports/saas-vampi.html#en). Any user could change another user's password. |
| [Gitea](https://about.gitea.com) | Permissions between two organisations | [74 of 74 checks passed](https://ahmedsec8.github.io/reports/saas-gitea.html#en). Four settings changed on purpose were all noticed. |
| [Basejump](https://github.com/usebasejump/basejump) | Supabase row level security (RLS) | [480 checks matched its documentation](https://github.com/AhmedSec8/supabase-access-review/tree/main/examples/basejump) |
| Lissen, an audiobook player | Android: sign out, then another user signs in | [11 of 11 scenarios passed](https://github.com/AhmedSec8/android-session-isolation/tree/main/examples/lissen) |

## Bug hunting

I look for vulnerabilities on [HackerOne](https://hackerone.com/ahmedsec8) and [Intigriti](https://app.intigriti.com/profile/ahmed_sec1), and both have verified my identity.

- **What I look for:** broken access control (IDOR, BOLA), business logic flaws, and weak sign-in and session handling, in web apps, APIs and Android apps.
- **What I work with:** Burp Suite, JADX, Frida and ADB, on Kali Linux and a physical Android phone.
- **How I report:** I stay inside the program's scope, test with my own accounts and report only what I can reproduce. A finding goes to the program alone.

My record there is still new, so judge my work by the results above.

## Projects

### [paid-access-review](https://github.com/AhmedSec8/paid-access-review)

For apps that sell credits or subscriptions through Stripe: did everyone who paid get what they paid for? It sends signed payment events to a local copy of the app, stops the app at every database step, restores an old backup, and compares the database with the money. On Open SaaS it told the broken version from the fixed one for three publicly reported bugs, in three runs out of three.

### [supabase-access-review](https://github.com/AhmedSec8/supabase-access-review)

Who can reach what in a Supabase app: its users, another company, somebody who has left, and an AI assistant that works for one of them. The report names the rule to blame and the repair.

A report on its demo app, after four rules were loosened on purpose:

<a href="https://ahmedsec8.github.io/reports/supabase-before.html#en"><img src="https://raw.githubusercontent.com/AhmedSec8/supabase-access-review/main/docs/images/report-en.png" width="520" alt="First page of the report: do not launch yet. Invoices are open to anybody who opens an account."></a>

### [mcp-access-review](https://github.com/AhmedSec8/mcp-access-review)

An AI assistant works in a company's database, CRM and mail. Did it do only what an employee approved? Every change in the three systems is matched with the approvals, in both directions. It runs on open source programs by others: [Twenty](https://github.com/twentyhq/twenty), [postgres-mcp](https://github.com/crystaldba/postgres-mcp) and [mcp-email-server](https://github.com/ai-zerolab/mcp-email-server). [Open the report](https://ahmedsec8.github.io/reports/mcp-en.html).

### [saas-access-control-review](https://github.com/AhmedSec8/saas-access-control-review)

Two companies share one app. Seven people sign in and try its operations, and the PostgreSQL database is read to see what really changed. It works on any app that speaks HTTP, such as Gitea and VAmPI above.

### [android-session-isolation](https://github.com/AhmedSec8/android-session-isolation)

Can an old response show one user's data to the next user on the same phone? A Kotlin test kit with a demo app, the fix and a retest. On Lissen it checked the library screen, unchanged.

## How I work

- The scope is agreed in writing first: which roles, which workflows, which copy of the app.
- I use test accounts and invented data on a local or staging copy.
- The report has the steps, the evidence, the impact and a suggested fix. It also says what I did not test.
- After the repair I run the same checks again.

I am in the final year of a cybersecurity degree. The projects are tested on every change.

## Contact

For a review: [Upwork](https://www.upwork.com/freelancers/~0101a13ce67cd2cf15). For a job: [LinkedIn](https://www.linkedin.com/in/ahmedsec8/). For a private program: [HackerOne](https://hackerone.com/ahmedsec8) or [Intigriti](https://app.intigriti.com/profile/ahmed_sec1).
