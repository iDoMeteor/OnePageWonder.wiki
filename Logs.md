# Log Menu

While in the #OnePageWonder editor, click on the 'Logs' button and you will be presented with a clickable list of the available logs, each with a badge indicating the number of unread entries.

# Commonalities

Log entries are generally consolidated into one line containing the most pertinent information, accompanied by a data toggle and a mark as read feature.

## Mark as Read

Clicking a log entry will mark it as read and remove it from your active view, unless you are in the raw log menu in which case you intentionally are lacking the mark as read feature (otherwise it wouldn't be raw anymore!).

## Data Toggle

Clicking the little arrow will expand a new row containing the entire log object, as a nicely nested set of key/value pairs.  Click the little arrow again to contract it.

## Debug Messages

Logs with type 'debug' are never saved to the database.  They are only logged to the client console if the configuration option clientSideConsoleLogs is set to true.

# Admin Notifications

Any OPW.log({}) calls with notifyAdmin set to true will generate an entry in the admin notification log.  If so configured, it will also send the admin an email.

# Authentication Logs

Log events with the other property set to true will show up in the authentication logs.  All successful and failed logins via the modal authentication window are logged by default.

# Contact Requests



# Raw Logs



# Security Logs


# Example Log Object

```
{
  "_id": "f6dS4qKmTHMM78BPA",
  "message": "Authentication failed.",
  "data": {
    "email": "admin",
    "error": {
      "error": 403,
      "reason": "Incorrect password",
      "message": "Incorrect password [403]",
      "errorType": "Meteor.Error"
    }
  },
  "date": "2016-02-23T18:50:25.675Z",
  "notifyAdmin": true,
  "notifyUser": true,
  "sendEvent": true,
  "eventTag": "Login Failure",
  "auth": true,
  "security": true,
  "type": "danger",
  "alertType": "danger"
}
```