As a D.T Admin, I want all @mentions and assignments to be sent over sms by default.

I need to:

### Twilio Setup

Login to D.T administration dashboard and navigate to the Twilio settings page, where the following details must be specified.

**Twilio Account SID**

A String Identifier (SID) is a unique key that is used to identify specific resources.

Twilio generates an Account String Identifier (SID) and an Auth token when you create a Twilio account. This key is for all intents and purposes a master key that can be used to perform any function available in the Twilio API.

**Twilio Auth Token**

When you create a new account or subaccount, Twilio generates an Account SID and Auth token for that account. You can find these API credentials on the dashboard page of your account.

**Service Type**

Default service carrier type to be used during message dispatches; which can be overridden during notification setup.

The following types are currently supported:
  - SMS
  - WhatsApp

**Twilio Messaging Service**

![Screenshot 2024-02-29 at 10 38 04](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/88cdc2cd-402e-4c28-839b-6902c507aba1)

Messaging Services is a free Twilio feature designed to make it easier to send messages at-scale, as well as across multiple countries. In short, a Messaging Service is a container for multiple Twilio message senders (e.g. phone numbers, WhatsApp senders).

Therefore, you'll need to create a new messaging service from within your Twilio account; which will then be automatically detected by the plugin, following a refresh.

See the [Getting Started With Twilio Messaging Services](https://github.com/DiscipleTools/disciple-tools-channels-twilio/wiki/Getting-Started-With-Twilio-Messaging-Services) guide, for more details.

Update settings and proceed to D.T notification setup.

### Site Notifications Setup

Navigate to the Site Notifications section within the General Settings tab of the D.T Settings page.

From there, simply check the channels which are required for the given notification type. In our case, SMS messages for newly assigned contacts and @mentions.

![Screenshot 2024-02-29 at 10 41 05](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/4b7defea-fc21-4cdc-9bde-d3fe215770f5)

Alternatively, the SMS channel can be left unchecked; providing users with a manual opt-in option, as described in the following section.

### User Settings

In order to opt-in for SMS notifications, users must navigate to their respective settings page and manually select the required channel for the given notification type, as show below.

![Screenshot 2024-02-29 at 10 53 12](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/fc5d3006-2669-4edb-bf85-cd84483ca0a1)

### Test Notifications

Once setup, users should start receiving emails and SMS messages for the various notification types; as shown below.

![Screenshot 2024-02-29 at 11 16 51](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/71e7722e-7af8-42be-b8e6-287c9f25b856)

![Screenshot 2024-02-29 at 11 18 57](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/14079060-ef89-48f6-a05a-c6e6ee5e0860)

<img width="391" alt="Screenshot 2024-02-29 at 11 19 16" src="https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/6dafa75c-019e-4a8a-b29a-e104835ea114">

Ensure user contact records contain valid international telephone numbers in the [E.164](https://www.twilio.com/docs/glossary/what-e164) format.