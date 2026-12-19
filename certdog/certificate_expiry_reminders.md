---
layout: default
title: Certificate Expiry Reminders
parent: Configuration
grand_parent: Certdog
keywords: ["expiry", "expiration", "expiring certificates", "renewal reminder", "notification"]
---

# Certificate Expiry Reminders

A reminder email can be sent to the certificate owner informing them of upcoming expiry of their certificate  

This is configured in the **Settings > Email** section (**Settings > Email Settings** before version 2.0)  

Refer to [Email Settings](email_settings.html) for more information on configuring the emails  

Note: From version 1.17 expiry reminders can also be configured from [Workflows](workflows.html). Via workflows, emails may also be sent, but other actions (such as sending Teams messages or running scripts) can also be performed

From version 2.0, reminders can also be shown in certdog's [notifications](notifications.html) (the bell), and the emails can be sent as one daily summary per recipient. See [Reminders in the Bell](#reminders-in-the-bell) and [One Daily Summary Email](#one-daily-summary-email) below

### Reminder Days

You can configure how many days before expiry a user is notified  

For example, you may want to inform users that their certificate is expiring 30 days before expiry and that's all  

In this case, in the Email Settings, you would set the *Send Notification on Day(s)* value to **30**

With this configuration a user will receive one email when their certificate has 30 days left before expiring and then no others

If you also wanted to reminder them closer the time e.g. 10 days before expiry, you would set *Send Notification on Day(s)* value to **30,10**

### Reminders in the Bell

> From version: 2.0.0

On each day that any of a user's certificates reach a reminder day, the user gets one notification under the bell, saying how many of their certificates are expiring soon. Clicking it opens the certificates view showing those certificates

<img src="./images/expiry_bell.png" alt="An expiry reminder under the bell" style="zoom:60%;" />

This uses the same *Send Notification on Day(s)* values as the emails, and does not change which emails are sent

Administrators switch this on or off for everyone with **Expiry Reminder Notifications** in **Settings > General** (on by default):

<img src="./images/expiry_general_settings.png" alt="Expiry Reminder Notifications in the General Settings" style="zoom:40%;" />

Each user can turn it off for themselves on their **Profile** page, under **Notifications**, with **Show reminders in my notifications (the bell)**:

<img src="./images/expiry_profile_switch.png" alt="The Certificate Expiry Reminders switch on the Profile page" style="zoom:40%;" />

### One Daily Summary Email

> From version: 2.0.0

By default, one email is sent for each certificate that reaches a reminder day. To send each recipient one email a day listing all of their certificates that reached a reminder day instead, set **Expiry Emails** to **One daily summary per recipient** in **Settings > Email**, and set the **Summary Email Subject** and **Summary Email Body**:

<img src="./images/expiry_summary_email_settings.png" alt="The daily summary email settings" style="zoom:40%;" />

The summary can use these tags:

* ``[CERTCOUNT]``: how many certificates are listed
* ``[CERTTABLE]``: the list of certificates (up to 200), each with *View* and *Renew* links
* ``[VIEWALLURL]``: a link that opens all of the expiring certificates in certdog
* ``[SYSTEMURL]``: the [System URL](settings.html)

### What Is Needed for Reminders to Be Sent

For a certificate's owner to be reminded:

* **Settings > Email**: *Send emails on certificate expiry* is ticked, *Send Notification on Day(s)* has at least one value, and the mail server settings are correct (only needed for the emails; the bell does not need them)
* The certificate has an **owner** who has an email address. Reminder emails go to the owner, the certificate's extra email addresses and the expiry CC addresses. The bell reminder goes to the owner. A certificate with no owner (for example one imported or synced without one) gets no reminder email or bell reminder until it is given one: it is then reminded at the next check. Expiry workflows do not need an owner
* The certificate is set to **track expiry** (the default) and is not revoked. A renewed certificate stops tracking expiry: its replacement is tracked instead
* The certificate's team does not have **Don't send reminder emails** set (this only stops the emails)
* For the bell: **Expiry Reminder Notifications** is on in **Settings > General** (the default) and the owner has not turned it off on their Profile page
* The check is not turned off in ``application.properties`` (``certexpirycheck.cron`` is not ``-``)

Certificates without an owner that are due a reminder are listed in the certdog log at each check (as a warning), so they can be given one

### How Reminders Are Worked Out

> From version: 2.0.0

At each check, every certificate that is within a reminder period (for example within 5 days of expiring) and has not yet had that reminder is reminded. certdog records each reminder it sends, so:

* No certificate is reminded twice for the same reminder day
* A certificate is not missed because certdog was switched off, however long for, or because it was imported, synced or given an owner after it had passed a reminder day. It is reminded at the next check
* If a certificate has passed more than one reminder day since its last reminder (for example it was imported 3 days before it expires, with reminder days of 30, 15 and 5), it gets one reminder, for the nearest (5 days). A reminder sent late says how many days are actually left
* Certificates that have already expired are not reminded

Expiry workflows work the same way, separately for each workflow and each of its *Expiring in* days

When a reminder day is added, or a new expiry workflow is created, certificates that had already passed that day are not all reminded at once: it applies to certificates reaching that day from then on. Likewise, upgrading from a version before 2.0 does not repeat the reminders the old version had already sent

### Check Schedule

By default, certificates are checked for expiry once a day at 2:15am  

To change this, you must update the following file:  

``[install location]/config/application.properties``

Within this file, locate the following section:  

```properties
# Check for cert expiry at 2:15AM every day
# It you want to change this ensure the cron setting is correct else, you could produce
# many unwanted emails - or none at all...
certexpirycheck.cron=0 15 2 * * ?
```

And update the ``certexpirycheck.cron`` value, then restart certdog. From version 2.0 the [manage-settings](manage_settings.html) script does both, and shows when the check will next run

Some knowledge of cron settings is required but as an example to change this to 10:15 am every day you would set the following:  

```properties
certexpirycheck.cron=0 15 10 * * ?
```

> Before version 2.0, do not set the cron value to run more than once per day as this will result in multiple emails being sent per day. From version 2.0 each reminder is only ever sent once, so the check can run more often (reminders then go out during the day, soon after each certificate reaches a reminder day)

> Always double check and verify any changes. Incorrect changes can result in missed reminders or many unwanted emails being sent

Note: where the clocks go forward from 2am to 3am (for example in the US and most of Europe), 2:15am does not exist on that day, so there is no check that day. Nothing is missed: the next day's check sends any reminders that were due

### If certdog Was Not Running at the Scheduled Time

> From version: 2.0.0

If certdog was not running when the check was due (for example, a server that is switched off overnight), the missed check is run two minutes after certdog starts again. certdog also looks for a missed check every hour

The late check sends every reminder that is due and has not been sent (see [How Reminders Are Worked Out](#how-reminders-are-worked-out)), so no reminders are missed and none are sent twice. Where several certdog servers share one database, only one of them runs it

To turn catching up off, so the check only runs at its scheduled time, set the following in ``application.properties``:

```properties
certexpirycheck.catchup.maxdays=0
```

The first check after upgrading to 2.0 only records a starting point: checks missed before the upgrade are not caught up
