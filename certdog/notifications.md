---
layout: default
title: Sending Notifications
parent: Administration
grand_parent: Certdog
keywords: ["notifications", "bell", "announcement", "broadcast", "message users"]
---

# Sending Notifications

> This feature is available from certdog 2.0

certdog shows notifications under the **bell** at the top right of every page. certdog raises some itself (for example, when a request needs approval or has been approved, or when a [Revocation Monitor](revocation_monitor.html) check fails). Administrators can also send their own, for example to warn users of planned CA maintenance

From the menu, under **Management**, select **Notifications**

The page is shown to users whose role includes ``POST /admin/notifications/add`` (for example, *Global Admin*). See [Roles](roles.html)

## Sending a Notification

<img src="./images/notifications_send.png" alt="Send a Notification" style="zoom:67%;" />

* **Send To**. **Everyone**, chosen **Teams** or chosen **Users**. For teams and users, type part of a name and click it to add it (click the **x** to remove one)
  * Below the choice, certdog says how many users the notification reaches now and, if *Also Email* is ticked, how many of them have an email address
  * A notification sent to a team is also seen by anyone who joins the team before it expires
* **Severity**. **Info**, **Warning** or **Critical**. This sets its colour and icon under the bell
* **Title**. Up to 200 characters
* **Message**. Optional. Up to 4,000 characters, shown as plain text
* **Expires After**. 1, 3, 7, 14, 30 or 90 days. It is then removed from everyone's notifications
* **Also Email**. Also email it to the recipients who have an email address, using the mail server in [Email Settings](email_settings.html). Emails are queued and cannot be recalled

Click **Preview** to see the notification as recipients will see it:

<img src="./images/notifications_preview.png" alt="Preview" style="zoom:67%;" />

Click **Send**, then confirm. The notification appears under each recipient's bell straight away

Every notification sent is recorded in the [Logs](logs.html) with its title and who sent it

## Sent Notifications

<img src="./images/notifications_sent.png" alt="Sent Notifications" style="zoom:67%;" />

Below the form, **Sent Notifications** lists the notifications sent, with their severity, who they were sent to, how many of the recipients have read them (**Read by**), who sent them and when they expire. Type in the search box to search titles, messages and recipients

Tick **Show certdog's own notifications** to include those certdog raised itself

Click a notification to see it in full, including how many it was emailed to

### Withdrawing a Notification

Click the notification, then **Withdraw** and confirm. It is removed from every recipient's notifications. An email that was already sent cannot be recalled. Withdrawals are recorded in the logs, with who withdrew it

## Using the API

| End point | Description |
| --- | --- |
| ``POST /admin/notifications/add`` | Sends a notification to everyone, teams or users. Set ``email`` to true to also email it |
| ``GET /admin/notifications`` | Lists the notifications sent, with the names of their recipients, ``recipientCount`` and ``readCount``. Add ``includeSystem=false`` to leave out certdog's own |
| ``GET /admin/notifications/targets`` | Lists the teams and users that notifications can be sent to |
| ``POST /admin/notifications/recipients`` | Counts how many users a notification would reach |

Users can also send notifications to themselves and their own teams with ``POST /currentuser/notifications/add``, for example from a script. This has no page in the UI and cannot email
