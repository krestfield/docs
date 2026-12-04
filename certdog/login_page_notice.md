---
layout: default
title: Sign-in Page Notice
parent: Configuration
grand_parent: Certdog
---
# Sign-in Page Notice

The certdog sign-in page shows a short notice under the sign-in form. By default it reads:

> For authorised users only.

You can change this text, for example to your organisation's acceptable use statement, or hide it.

## Changing the notice

On the certdog server, open the UI's ``config.json`` file:

``[certdog install]\tomcat\webapps\certdog#ui\config\config.json``

E.g.

``C:\certdog\tomcat\webapps\certdog#ui\config\config.json``

Set the ``loginNotice`` value to the text you want shown:

```json
{
  "apiUrl" : "../api/",
  "loginNotice" : "Authorised users only. Activity on this system is monitored and logged."
}
```

To show no notice, set it to an empty value:

```json
{
  "apiUrl" : "../api/",
  "loginNotice" : ""
}
```

If ``loginNotice`` is not in the file, the default notice is shown.

Save the file. There is no need to restart certdog, but users may need to refresh their browser (or clear its cache) to see the change.

**Note:** the sign-in page is shown before anyone has signed in, so anyone who can reach the server can read the notice. Do not include anything you would not want seen publicly, such as server names or contact details for internal systems.

The ``config.json`` file is kept when certdog is upgraded, so your notice stays in place.

If you have [OAuth configured](oauth_integration.html), the same file also holds the *oauth* section. Keep both, separated by a comma:

```json
{
  "apiUrl" : "../api/",
  "loginNotice" : "For authorised users only.",
  "oauth": {
    "server": "[ISSUER-URI]",
    "clientId": "[CLIENT-ID]",
    "redirectUri": "[REDIRECT-URL]",
    "scope": "[API-SCOPE]"
  }
}
```
