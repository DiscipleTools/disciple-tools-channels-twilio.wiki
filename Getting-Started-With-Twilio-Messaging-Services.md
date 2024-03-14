Messaging Services is a free Twilio feature designed to make it easier to send messages at-scale, as well as across multiple countries. In short, a Messaging Service is a container for multiple Twilio message senders (e.g. phone numbers, WhatsApp senders).

The following sections will walk you through the required steps to be taken, in order to setup messaging services to be used within the D.T Twilio plugin.

### Step 1: Create a Messaging Service

Log into the Twilio admin console and navigate towards the Messaging Services page, where any previous services will be listed; as well as having the ability to create new services.

![Screenshot 2024-03-14 at 13 53 53](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/82c33327-9ca2-48f3-bd6c-2fd0d1ef6c56)

Start the creation process by clicking on the Create Messaging Service button in the top righthand corner.

### Step 2: Messaging Service Setup

A four step setup process will then be shown; requesting setup information. This information can also be edited at any time after the setup.

***2.1: Create Messaging Service***

![Screenshot 2024-03-14 at 15 51 46](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/2a6a3948-b61b-4674-a33e-9d12f3212e74)

- Specify a service friendly name; which will be shown within the Twilio plugin.
- Select the reason why the messaging service is being created. For example: For notifying your users.

***2.2: Add Senders***

A Sender represents a channel, number type, or messaging type that can receive and send messages using the Twilio Messaging API.

![Screenshot 2024-03-14 at 15 57 26](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/30947fe2-4b29-4857-aab8-548449e394e2)

- Specify the type of sender channels that will be making use of the messaging service. For Example: Phone Numbers.

![Screenshot 2024-03-14 at 15 58 29](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/3adcb3ed-e448-4e4a-9c62-57652140049b)

- Available sender channel types, are as follows:
  - Phone Numbers
  - Short Codes
  - Alpha Senders
  - WhatsApp Numbers
  - FB Messenger Messages

- In the case of phone number channels, you may need to purchase new Twilio numbers if none have not already been setup.

***2.3: Setup Integration***

Typically, the messaging service is to be used on an outgoing basis; however, in the event incoming messages are recieved, this step allows you to specify how they are to be handled. Unless you have a specific use case, keeping the defaults should be sufficient.

![Screenshot 2024-03-14 at 16 05 09](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/4bb8493a-3fc8-42f5-b21b-ef85a3898284)

***2.4: Add Compliance Info***

If required, ensure to register the messaging service against the relevant compliance requirements; to avoid any unwanted disruptions to the service.

![Screenshot 2024-03-14 at 16 09 34](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/9e72e499-e3e4-4fd2-a64d-1e37e49475a7)

Once the messaging service has been created, you should be free to start sending out messages.

![Screenshot 2024-03-14 at 16 23 53](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/9293a079-a2b3-489f-bb0f-d28307cc887b)

![Screenshot 2024-03-14 at 16 28 13](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/cf7a94f8-ff53-4bd9-90e7-9e48c504ca4e)

### Step 3: D.T Twilio Plugin

As a final sanity check, the new messaging service should appear when you next access the Twilio plugin.

![Screenshot 2024-03-14 at 16 30 08](https://github.com/DiscipleTools/disciple-tools-channels-twilio/assets/19330800/a6e170b3-d67a-4966-93b5-e4a08e2a4781)


