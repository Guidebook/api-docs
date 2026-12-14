# Space Notifications

A `SpaceNotification` is sent to everyone who has your `Space` in a mobile app, signed in or not. It is always a push notification and is also shown in the app's notification inbox. To message the attendees of a single `Guide`, use [Messages](#messages).

Only admins of the Organization that owns the `Space` can manage its notifications, and the `Space` must have an active subscription.

## Creating a `SpaceNotification`

```python
import requests

space_notifications_url = 'https://builder.guidebook.com/open-api/v1.1/space-notifications/'
api_key = 'API_KEY'
post_data =
{
  "space": 12,
  "title": "Monthly safety check",
  "message": "Open the app today to renew your session and complete your checks.",
  "scheduled_send_time": "2027-02-01T09:00:00",
  "timezone": "America/New_York"
}

response = requests.post(space_notifications_url, data=post_data, headers={'Authorization': 'JWT ' + api_key})
```

> The above command returns JSON structured like this:

```json
{
  "id": 1000000042,
  "space": 12,
  "title": "Monthly safety check",
  "message": "Open the app today to renew your session and complete your checks.",
  "scheduled_send_time": "2027-02-01T14:00:00.000000+0000",
  "timezone": "America/New_York"
}
```

This endpoint creates a `SpaceNotification` and sends it now or at the time you choose. To send the same notification every month, create one for each send.

### HTTP Request

`POST https://builder.guidebook.com/open-api/v1.1/space-notifications/`

### Model Fields

Parameter       | Required  | Type    | Description
---------       | --------  | ------- | -----------
space           | yes | integer  | The `Space` to notify. See section on [Spaces](#spaces) for more info.
title           | yes | string  | A short title, shown as the push notification's title. Limited to 80 characters.
message         | no  | string   | The message body. Limited to 1024 characters.
scheduled_send_time | no | datetime | When to send the notification. If left blank, or in the past, it is sent immediately. A time with a UTC offset (`2027-02-01T09:00:00-05:00`) is used as is; a time without one (`2027-02-01T09:00:00`) is read in `timezone`. Returned in UTC.
timezone        | no  | string   | The timezone the send time was chosen in, such as `America/New_York`. See section on [Timezones](#timezones-utc). Defaults to `UTC`.

## Listing `SpaceNotifications`

```python
space_notifications_url = 'https://builder.guidebook.com/open-api/v1.1/space-notifications/?space=12'
api_key = 'API_KEY'

response = requests.get(space_notifications_url, headers={'Authorization': 'JWT ' + api_key})
```

> The above command returns JSON structured like this:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1000000042,
      "space": 12,
      "title": "Monthly safety check",
      "message": "Open the app today to renew your session and complete your checks.",
      "scheduled_send_time": "2027-02-01T14:00:00.000000+0000",
      "timezone": "America/New_York"
    },
    {
      "id": 1000000017,
      "space": 12,
      "title": "Monthly safety check",
      "message": "Open the app today to renew your session and complete your checks.",
      "scheduled_send_time": "2027-01-04T14:00:00.000000+0000",
      "timezone": "America/New_York"
    }
  ]
}
```

This endpoint lists the scheduled and sent notifications of the `Spaces` you manage, latest `scheduled_send_time` first. A notification whose `scheduled_send_time` has passed has been sent.

### HTTP Request

`GET https://builder.guidebook.com/open-api/v1.1/space-notifications/`

### Filtering data by `Space` id

Including a query parameter `space` returns only that `Space`'s notifications (`Space` 12 in the following example):

`GET https://builder.guidebook.com/open-api/v1.1/space-notifications/?space=12`

## Retrieving a `SpaceNotification`

To retrieve an individual `SpaceNotification` object issue a `GET` request like:

`GET https://builder.guidebook.com/open-api/v1.1/space-notifications/1000000042/`

## Updating a `SpaceNotification`

You can change the `title`, `message`, `scheduled_send_time` and `timezone` of a notification until its `scheduled_send_time`. After that it has been sent, and the request returns a `400` error. The `space` can't be changed.

To modify a scheduled notification, issue a `PATCH` request with only the fields you are changing:

`PATCH https://builder.guidebook.com/open-api/v1.1/space-notifications/1000000042/`

## Cancelling a `SpaceNotification`

To cancel a scheduled notification, issue a `DELETE` request. It is deleted and will not be sent. A notification that has already been sent can't be cancelled, and the request returns a `400` error.

`DELETE https://builder.guidebook.com/open-api/v1.1/space-notifications/1000000042/`
