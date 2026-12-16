# AddLeads privacy policy

Effective date: 16 December 2026

AddLeads is a browser extension. It saves the LinkedIn profile you have open as a Lead or a Contact in your company's Zoho CRM, or as a Candidate in your company's Zoho Recruit. This page explains what it reads, what it keeps, and where the data goes.

## The short version

- AddLeads reads profile details only when you press **Read**. When the panel opens, it checks only the profile link against your Zoho.
- If you press **Allow on LinkedIn**, AddLeads also reads the profile or company page you open while its panel is open on that tab. Nothing in the background.
- It sends data only to your company's Zoho, over HTTPS.
- Aplikasi has no server for AddLeads and receives none of your data.
- No analytics, no ads, and your data is never sold.

## Who we are

AddLeads is published by Aplikasi (KUMPULAN APLIKASI SEMPURNA SDN BHD). In this policy, "we" and "us" mean Aplikasi.

AddLeads is not made or endorsed by LinkedIn or Zoho. LinkedIn and Zoho are trademarks of their owners.

## What AddLeads reads, and when

AddLeads does nothing on a LinkedIn page until you click its icon. Your click gives it access to that one tab only. It has no standing permission to read LinkedIn pages unless you allow it (see below).

### If you allow LinkedIn access

The panel shows **Allow on LinkedIn**. If you press it, your browser asks you to let AddLeads read linkedin.com. With that allowed, while the AddLeads panel is open on a tab, AddLeads reads each profile or company page you open in that tab, the same way as pressing Read, and checks it against your Zoho. It reads nothing in other tabs, nothing when the panel is closed, and nothing in the background. What it reads goes nowhere except to your company's Zoho, and only when you press Save. You can remove this access in Settings or in your browser's extension settings. Your company can turn this option off. If you also turn on **Show on the LinkedIn page** in Settings, AddLeads adds its button and a card with its panel to LinkedIn pages. The button reads nothing on the page.

### When the panel opens: the profile link

AddLeads looks at the page address to tell whether the tab shows a profile. This stays in your browser.

When you open the panel on a profile and you are signed in, or press **Try again**, AddLeads takes the page address (the profile link) and checks it against your company's Zoho. This shows whether the person is already saved. It does not read the page itself for this check. Your company can turn this check off.

### When you press Read

AddLeads reads these parts of the profile you have open:

- name
- company
- current job title, only from the Experience section (LinkedIn loads that section as the page scrolls, so Read scrolls the profile down to it and then back to where you were)
- location
- profile link

On a company page, Read takes the company name, website, industry, company size, location and the page link instead.

It does not collect past jobs, the headline, posts or anything from other pages. Messages are read only when you press Save chat (below). If a value looks wrong, AddLeads leaves the box blank for you to type. You can check and change every value before you save.

### Email and phone

When you press Read, AddLeads also opens the profile's Contact info window, reads the email and phone number shown there, and closes the window again. If you already opened it yourself, Read uses it as it is. The automatic read with Allow on LinkedIn never opens it. Your company can turn email and phone reading off.

### When you press Save chat to Zoho

When you open a LinkedIn conversation and press **Save chat to Zoho** (Zoho CRM only), AddLeads reads the messages shown on screen in that conversation: who sent each one, whether you sent or received it, its time and its text. It also reads the other person's name and profile link from the conversation header. Nothing is read from a conversation until you press the button, and AddLeads never types, sends, reacts to or marks anything in your messages. Your company can turn Save chat off.

### When you run Self-test

Self-test, in the account menu, reads the profile parts of the page the same way as Read, to check that AddLeads still works on it. It shows only which parts were found. The values themselves are not shown or kept.

### What AddLeads never does on LinkedIn

- It never types into or changes anything on the page. The only page actions are the ones Read takes on the profile you have open: scrolling to Experience and back, and opening and closing Contact info.
- It never sends requests to LinkedIn and never opens hidden tabs.
- It never reads other tabs, and it never reads pages in the background.
- It reads only profile pages, company pages and, when you press Save chat, the conversation you have open. It does not run on Sales Navigator or Recruiter pages.

## What goes to your Zoho

Everything AddLeads sends goes to your company's Zoho account and nowhere else. Zoho holds that data under your company's agreement with Zoho.

### Sign-in

You sign in with Zoho in a Zoho window. AddLeads never sees your Zoho password. Sign-in starts at accounts.zoho.com, and Zoho then tells AddLeads which Zoho data centre holds your account. From then on, AddLeads talks only to that data centre. The one exception: when you sign in again, AddLeads asks the data centre of your earlier sign-in to end it. If Zoho names an address that is not on AddLeads' fixed list of Zoho addresses, sign-in stops.

When you sign in, Zoho asks you to allow AddLeads to read, create and update Leads, Contacts and Accounts, to add, read and update notes, to add, read and complete tasks, to read tags, to search records, and to read your organisation's users, organisation details and CRM settings. AddLeads changes a record only when you press a button for it, as described below, and it never deletes a record in Zoho.

### Set up Zoho (optional, for Zoho admins)

Setup check can show a **Set up Zoho** button in Zoho CRM. Only a Zoho admin can use it, and only when they press it. It opens a second Zoho sign-in that asks to create fields, update fields and read organisation details. AddLeads uses that sign-in once to add a "LinkedIn URL" field to Leads and Contacts where it is missing, and to add your company's Lead Source value where it is missing. It changes Zoho settings only, never a record. Right after, AddLeads asks Zoho to end that sign-in. It is never stored, and your normal sign-in keeps its own permissions. If the admin picks a different organisation on the Zoho page, nothing changes.

If you pick Zoho Recruit instead, your browser first asks you to let AddLeads reach Zoho Recruit. Zoho then asks you to allow AddLeads to read and create Candidates, search records, and read your organisation's users, organisation details and Candidate fields and layouts. AddLeads asks for one product's permissions at a time: switching product signs you out, and the next sign-in asks only for that product.

### Checks before you save

To check whether you can save, AddLeads reads your Zoho organisation ID, your Zoho user name, and the Lead and Contact settings, fields and layouts (in Zoho Recruit, the Candidate fields and layouts).

To find people who are already in Zoho, AddLeads searches the Leads and Contacts you can see (in Zoho Recruit, the Candidates). It searches by profile link. After you press Read, and again when you press Save, it also searches by email and by name plus company, using the values in the form. Zoho sends back each match's name, owner, status, last change date, whether the person asked not to be contacted and, for a link search, the saved profile link. The panel shows these to you and does not keep them.

### When you press Save as Lead, Save as Contact or Save as Candidate

AddLeads checks for duplicates once more, then creates one Lead or Contact (in Zoho Recruit, one Candidate) in your Zoho with the values in the form. Contact is offered only when you tick it in Settings and your company allows it. By default the values go into these fields:

- first name and last name (by default the full name goes in Last Name, and you can change it in the form)
- company and job title
- city, state and country
- email and phone (or mobile)
- LinkedIn profile link, in your Zoho's LinkedIn field. If the module has no such field yet, the link goes into Description as one line that starts with "LinkedIn:".
- a Lead Source value set by your company ("LinkedIn" unless your company changes it). In Zoho Recruit this is the Source value, sent only when your Recruit already has it.

Empty boxes are not sent.

In Settings you can change which Zoho field each value goes into, join several values in one field, or leave a value out. AddLeads only offers fields you can edit in Zoho, and never the owner, the source, the status or the email opt out. Settings only moves the values listed above: it never makes AddLeads read anything more from LinkedIn.

You can also tick tags from your Zoho's tag list; the ticked tags are added to the new record. Your company can tick some by default.

For a Contact, AddLeads searches the Accounts you can see by company name or website and shows you the matches. You pick one, create the company as a new Account, or save the Contact without an Account.

### When you press Save on a company page

AddLeads creates one Account in your Zoho with the company name, website, industry, location and the page link. Without a LinkedIn field on Accounts, the link and the company size go into Description. If an Account with the same name or website already exists, AddLeads shows it instead of creating a second one.

### When the person is already in Zoho

The panel shows the matching Lead or Contact. Each of these changes that record only when you press its button, and each shows you what will change first:

- **Link this record** writes the profile link of the page you have open into the record's LinkedIn field. **Unlink** clears it.
- **Update this record** writes the form values you ticked that differ from the record.
- The match card shows up to five fields your company picked in Settings. You can edit them there.
- The match card shows the record's last five notes and its open tasks. **Mark done** completes a task.
- **Add note** adds the text you typed as a note on the record. **Add task** adds a task with the subject, due date, priority and owner you chose.
- **Convert** turns a Lead into a Contact and an Account in Zoho, reusing a Contact or Account that already matches. It never creates a Deal.

Notes, tasks and Convert are in Zoho CRM only. In Zoho Recruit, Update this record works on Candidates.

### When you press Save chat to Zoho

AddLeads finds the other person in your Zoho Leads or Contacts by their profile link or, if that finds no one, shows you name matches to pick from. It then saves the messages as one note on that Lead or Contact: each message's sender, time and text, and the conversation link as the last line. When you press Save chat again on the same conversation, AddLeads reads that note and adds only the messages it does not hold yet.

### How it is sent

Every request uses HTTPS and goes only to the Zoho addresses written into the extension. AddLeads blocks any other address. Your browser's Zoho cookies are not sent with these requests: AddLeads uses only the sign-in token Zoho gave it.

**Open in Zoho** opens the record in a new tab on your Zoho CRM or Zoho Recruit site.

## What Aplikasi receives

Nothing. AddLeads has no Aplikasi server, no database, no analytics, no tracking and no remote settings. It does not send anything to Aplikasi.

Sign-in uses a Zoho sign-in client that Aplikasi registered with Zoho. The sign-in tokens go straight from Zoho to your browser and never pass through Aplikasi. Your company can choose to use its own Zoho sign-in client instead.

If AddLeads cannot read a page, or after a Self-test, the panel offers a **Copy page report** button. The report holds the extension version, the reader version, which parts were found (yes or no), your browser's user agent (browser and system version) and your browser language. It holds no names or contact details. It goes to your clipboard only, and reaches us only if you choose to paste it into an email to us.

## What is kept in your browser

AddLeads never writes profile details to disk. Here is everything it keeps:

**Zoho sign-in tokens, your Zoho data centre, organisation ID, Zoho user ID and name**
Where: the browser's session storage, held in memory. So you stay signed in after closing Chrome, the same details without the short-lived access token are also kept in the extension's local storage on your computer. Your company can turn this off, and then nothing is written to disk.

How long: until you sign out, AddLeads asks for new Zoho permissions, or the extension is removed.

**The times of recent sign-in token requests (no personal data)**
Why: Zoho allows 10 token requests in 10 minutes, so AddLeads counts them to stay under the limit.

Where: session storage. Only the last 10 minutes count. They stay after sign-out and go when the browser closes.

**That you accepted the notice (a version number)**
Where: the extension's local storage in your browser.

How long: until you remove the extension.

**Which Zoho product you picked (CRM or Recruit)**
Where: local storage, until you remove the extension. It is kept only after you pick one.

**Which Zoho record you picked for a chat (no name or LinkedIn ID)**
Why: so Save chat on the same conversation goes to that record without asking again. AddLeads keeps a one-way code made from your Zoho organisation and the chat's member link, with the record's type (Lead or Contact) and Zoho record number. The code cannot be turned back into the person's name or link.

Where: local storage, at most 500 chats. How long: until you remove the extension, or the record is deleted in Zoho.

**Whether you last saved as a Lead or a Contact**
Where: local storage, until you remove the extension. It is kept only when your Settings offer both.

**Your AddLeads settings: Save to, and which Zoho field each value goes into**
What: module names, Zoho field names and value names only. Never profile details.

Where: the browser's sync storage. If you turned on sync in your browser, the browser copies these settings to your other signed-in browsers. Aplikasi does not receive them.

How long: until you remove the extension or change them.

**Whether Show on the LinkedIn page is on**
Where: local storage, until you remove the extension. It is kept only after you turn the switch on or off.

**How many saves you made today (a number and the date)**
Why: AddLeads limits saves per day: 100, unless your company sets another number.

Where: local storage, until you remove the extension. The count starts again each day.

**The details in the form, and matches from Zoho**
Where: the panel's memory only.

How long: until you close the panel or sign out. The form also clears after a save.

**Zoho settings, your Zoho user details and the names of record owners**
Where: the extension's memory only, so it does not ask Zoho again on every step.

How long: until you sign out, or until Chrome stops the extension's background worker when it is idle.

**Settings from your company's IT team**
If your company manages your browser, it can set options for AddLeads, such as which Zoho organisation is allowed or a daily save limit. AddLeads only reads these settings.

## Permissions and why

**`sidePanel`**
Shows the AddLeads panel beside the page.

**`activeTab`**
Lets AddLeads see the tab you clicked the icon on, only after your click, and only that tab.

**`scripting`**
Runs the read-only reader on that tab when you press Read or Self-test, or, with LinkedIn access allowed, when you open a profile or company page in the tab the panel is open on.

**`identity`**
Opens the Zoho sign-in window.

**`storage`**
Keeps the stored items listed above, and reads the settings your company's IT team sets.

**Zoho addresses**
The Zoho accounts and API addresses for 10 Zoho data centres. AddLeads uses them to sign you in and to read and save in your Zoho.

**Zoho Recruit addresses (optional)**
The Zoho Recruit addresses for the same 10 data centres. AddLeads asks for them only when you pick Zoho Recruit, and your browser shows that request. If you say no, AddLeads keeps working with Zoho CRM. You can remove this access in your browser's extension settings.

**LinkedIn (optional)**
linkedin.com, asked only when you press Allow on LinkedIn, and your browser shows that request. AddLeads uses it to see the address of the tab its panel is open on and to read the profile or company page you open there while the panel is open. If you say no, AddLeads works as before: you click its icon and press Read. You can remove this access in Settings or in your browser's extension settings.

AddLeads cannot see your browsing history. Its only content script is the button from Show on the LinkedIn page, which runs on linkedin.com only after you turn it on, and reads nothing.

## Signing out

- Choose **Sign out** in the account menu. AddLeads asks Zoho to revoke its access, then clears the sign-in tokens from your browser. If Zoho cannot be reached, the tokens are still cleared.
- If you sign in again while still signed in, AddLeads asks Zoho to revoke the earlier sign-in.
- You can also remove AddLeads' access at any time in your Zoho account settings, where Zoho lists the apps connected to your account.
- Closing the browser does not sign you out: AddLeads keeps the sign-in so you stay signed in (unless your company turned this off, in which case the browser forgets the tokens when it closes). Remove the extension or choose Sign out to end it.

## Deleting data

- **In your browser:** remove the extension. Your browser then deletes everything AddLeads kept. Signing out clears the sign-in tokens.
- **In Zoho:** records you saved or changed belong to your company. To change or delete them, use Zoho or ask your Zoho admin. Aplikasi has no copy and cannot delete them for you.
- **If your details were saved:** if a company saved your details with AddLeads, ask that company. It holds the record in its own Zoho. Aplikasi does not hold your data.

## Your part

Save only people you have a lawful business reason to contact. You and your company are responsible for that reason, and for how you use the records in Zoho. The panel shows the same reminder before you start.

If a matching person is marked Email Opt Out in Zoho, AddLeads treats them as having asked not to be contacted and does not let you save them.

Using browser tools on LinkedIn can go against LinkedIn's User Agreement, and LinkedIn may limit your account.

## Limited Use

The use and transfer of information received from this extension adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

In plain terms, the data AddLeads handles is:

- used only to save people to your company's Zoho, the one thing AddLeads does
- never sold
- never used for ads
- never used to decide credit or lending
- never transferred to anyone, except to your company's own Zoho to provide this feature
- never read by anyone at Aplikasi, because it never reaches us

## Children

AddLeads is a work tool for business users. It is not meant for children.

## Changes to this policy

If we change this policy, we will post the new version on this page with a new effective date. If a change affects what AddLeads reads or where data goes, we will also update the notice in the panel, and AddLeads will show it to you again before you continue.

## Contact

Questions about this policy or about AddLeads: [cares@aplikasi.us](mailto:cares@aplikasi.us)

## This website

This page has no cookies, analytics or scripts. GitHub hosts it and may log your IP address when it delivers the page. AddLeads itself never contacts this website.

AddLeads by Aplikasi. [cares@aplikasi.us](mailto:cares@aplikasi.us)
