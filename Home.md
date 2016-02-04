```js
[ { appIdentifier: 'application bundleID',
    appName: 'ParseStarterProject',
    appVersion: '1.12.0',
    badge: 0,
    channels: [ 'production' ],
    createdAt: '2016-01-30T14:05:34.435Z',
    deviceToken: '<device token>',
    deviceType: 'ios',
    installationId: '<installation id>',
    localeIdentifier: 'en-JP',
    objectId: '<object id>',
    parseVersion: '1.12.0',
    timeZone: 'Asia/Tokyo',
    updatedAt: '2016-01-30T14:05:34.435Z' } ]
```

**Channels**

> Channels are a flexible way to send push notifications to segments of your users. Channels don’t need to be explicitly created and apps can subscribe to a channel with just one line of code! - [Channels and Targeted Push Notifications](http://blog.parse.com/announcements/targeted-push-notifications/)

↳ Channel is segment.

## Features

| Features                | Parse                | Amazon SNS  |
|:------------------------|:-------------------- |:----------- |
| Subscriptions           | YES - channel        | YES - topic |
| Advanced Targeting      | YES                  | NO          |
| Custom Segments         | YES - Saved Audiences| NO          |
| Scheduled Notifications | YES                  | NO          |
| A/B Testing             | YES                  | NO          |
| Push Localization       | YES                  | NO          |
| Badge Increment         | YES - (ios only)     | NO          |
| Expiration Date         | YES                  | YES         |
| Background/Silent Push  | YES                  | YES         |
| Sound                   | YES                  | YES         |
| Token/Endpoint Event Triggers | YES            | YES         |
| 100% Delivery Success/Failure Logging | NO     | YES