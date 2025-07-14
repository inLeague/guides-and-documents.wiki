While future enhancements are likely to rely on inLeague's mobile app more than text messages, inLeague can support 'text message blasts' through the email manager with some configuration performed in advance.

To enable inLeague's text message features, your league must have two things:

1) An **outgoing phone number** from which your messages will be sent;
2) A configured **messaging service** that identifies you to Twilio, enables you to comply with relevant regulations, and configures your phone number to work with inLeague.

Prior to 2023, inLeague managed both of these for our leagues and passed on the costs. Changes in the regulatory environment make it more efficient (and cheaper) for our leagues to manage their own phone numbers, primarily because the fees associated with each message depend on their 'campaign usage,' or the purpose of the message, and mobile phone carriers have better pricing for nonprofits and youth organizations than for software companies.

**Limitations**: There is no facility for inLeague to process replies to texts sent to your Twilio phone number. You can configure a mechanism to handle responses on the Twilio side, but inLeague is not able to assist.

This guide will walk you through **creating a Twilio account**, **buying a phone number**, and **configuring a messaging service**. At the end of that process, you'll send inLeague your account ID, an authorization token, and your phone number, and then your service will be live!

## Creating a Twilio Account

Visit [Twilio](https://www.twilio.com/try-twilio) to create an account. Twilio will require a credit card which it will automatically refill once it drops below a threshold they determine.

## Buying a Number ($1-$2/month)

Select 'Buy a number' from the Twilio menu:

![image](uploads/ab743d41c592e135145c0ae2987656da/image.png)

Un-check the 'voice' and 'fax' boxes; 'SMS' is the only capability inLeague supports, but you may wish to retain MMS capability for future expansion or your own use.

It doesn't matter what area code or location you select. You may select a **short code** if you prefer; these are usually more expensive, but it doesn't matter to inLeague what the number is.

## Create a Messaging Service

Allowing an application like inLeague to use your phone number requires establishing a **messaging service**, which is just the mechanism Twilio uses to communicate information about your phone number to mobile phone carriers and handle billing.

1. Under the '**Messaging** menu', select **Services** and then **Create Messaging Service**.

![image](uploads/1978c6519fcef5e104c3c36532c305dd/image.png)

2. Give your messaging service a name like 'inLeague Integration' and under 'What do you want to use this Messaging Service for,' keep the default selection of **Notify my users**.
3. Under '**senders**,' select the phone number you bought in the previous section.
4. Under '**integration**', for **incoming messages** we recommend selecting **Drop the message**. Otherwise, you will be billed for all incoming text messages, even if they don't 'go anywhere' usable to you. Alternatively, you can '**send a webhook** to **https://yourleague.inleague.io/smsReply.cfm**. which will respond with a generic message that the inbox is not monitored.
5. Under **A2P & Compliance**, complete your **Business Profile**, **US A2P Brand**, and **Campaign Use Case**. We recommend selecting **Low Volume Mixed** from **Available A2p campaign use cases** and then describing your use case as:

A volunteer youth sports organization sending periodic communications to active participants only.

Provide sample messages appropriate to how you intend to use the email manager to send text messages (e.g. '103rd St Riverside field is rained out; games rescheduled for Sunday.'

Under **'how do end-users consent to receive messages'**, provide a link to your inLeague instance and explain that 'users register family members to participate in our league and explicitly agree to receive text messages related to their player or volunteer activity.'

Do not provide **opt-in keywords** or an **opt-in message**.

Under **opt-out keywords/messages** and **help keywords/messages**, enter whatever you like; you are responsible for monitoring Twilio for periodic requests like these as inLeague cannot monitor them for you. Twilio supports **advanced opt-out management** which can handle these requests for you, but they are not communicated to inLeague.

Note that regulatory approval may take between a few hours and a week, depending on how quickly Twilio can verify your identity and the status of your league. Once that is complete, proceed to the last step.

## Send Credentials to inLeague

First, retrieve your account **authorization token** from the **Account** menu on the top navbar, and select '**API Keys & Tokens**'.

![image](uploads/7c918309be42f75b2b46693682936720/image.png)

Your auth token is masked by default; click the eyeball icon under **Auth token** to view it. Send your **Account SID**, auth token, and Twilio phone number to inLeague Support at support@inleague.org.

inLeague will apply your credentials to your inLeague instance and you will be able to send text messages from the Messaging menu.