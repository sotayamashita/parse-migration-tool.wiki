```js
[ { appIdentifier: 'application bundleID',
    appName: 'ParseStarterProject',
    appVersion: '1.12.0',
    badge: 0,
    channels: [ 'free' ],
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

| Features                | Growth Push      | Parse                 | Amazon SNS  |
|:------------------------|:-----------------| :-------------------- |:----------- |
| Subscriptions           | YES              | YES - channel         | YES - topic |
| Advanced Targeting      | YES              | YES                   | NO          |
| Custom Segments         | YES              | YES - Saved Audiences | NO          |
| Scheduled Notifications | YES              | YES - (andorid, windowns) | NO      |
| A/B Testing             | YES              | YES                   | NO          |
| Push Localization       | NO               | YES                   | NO          |
| Badge Increment         | YES              | YES - (ios only)      | NO          |
| Expiration Date         | YES              | YES                   | YES         |
| Background/Silent Push  | NO               | YES                   | YES         |
| Sound                   | YES              | YES                   | YES         |
| Token/Endpoint Event Triggers | YES        | YES                   | YES         |
| 100% Delivery Success/Failure Logging | NO | NO                    | YES         |

* [Migrating from Parse Push to Amazon SNS](http://mobile.awsblog.com/post/Tx3NE69QDHI7LJK/Migrating-from-Parse-Push-to-Amazon-SNS)