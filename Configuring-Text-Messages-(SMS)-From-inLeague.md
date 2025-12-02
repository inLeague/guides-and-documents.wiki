While future enhancements are likely to rely on inLeague's mobile app more than text messages, inLeague can support 'text message blasts' through the email manager with some configuration performed in advance.

To enable inLeague's text message features, your league must have two things:

1) An **outgoing phone number** from which your messages will be sent;
2) A configured **messaging service** that identifies you to Twilio, enables you to comply with relevant regulations, and configures your phone number to work with inLeague.

The regulatory compliance burden imposed by phone carriers makes it more efficient (and cheaper) for our leagues to manage their own phone numbers, primarily because the fees associated with each message depend on their 'campaign usage,' or the purpose of the message, and mobile phone carriers have better pricing for nonprofits and youth organizations than for software companies.

**Replies:** inLeague will automatically process 'SMS commands' like **STOP, UNSUBSCRIBE,** or **START**. inLeague does not supply a mechanism to engage in conversations or view messages sent to your Twilio number.

This guide will walk you through **creating a Twilio account**, **buying a phone number**, and **configuring a messaging service**. At the end of that process, you'll send inLeague your account ID, an authorization token, and your phone number, and then your service will be live!

## Creating a Twilio Account

Visit [Twilio](https://www.twilio.com/try-twilio) to create an account. Twilio will require a credit card which it will automatically refill once it drops below a threshold they determine.

## Buying a Number ($1-$2/month)

Select 'Buy a number' from the Twilio menu:

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/ab743d41c592e135145c0ae2987656da/image.png" alt="image">

Un-check the 'voice' and 'fax' boxes; 'SMS' is the only capability inLeague supports, but you may wish to retain MMS capability for future expansion or your own use.

It doesn't matter what area code or location you select. You may select a **short code** if you prefer; these are usually more expensive, but it doesn't matter to inLeague what the number is.

## Create a Messaging Service

Allowing an application like inLeague to use your phone number requires establishing a **messaging service**, which is just the mechanism Twilio uses to communicate information about your phone number to mobile phone carriers and handle billing.

1. Under the '**Messaging** menu', select **Services** and then **Create Messaging Service**.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/1978c6519fcef5e104c3c36532c305dd/image.png" alt="image">

2. Give your messaging service a name like 'inLeague Integration' and under 'What do you want to use this Messaging Service for,' keep the default selection of **Notify my users**.
3. Under '**senders**,' select the phone number you bought in the previous section.
4. Under '**integration**', for **Messaging Configuration**, under 'configure with', select 'Webhook, TwiML, Bin...' and under 'A message comes in,' select 'webhook' and for URL enter  **https://yourleague.inleague.io/api/public/sms/** (HTTP POST) -- this allows inLeague to handle opt-out (or opt-back-in) requests via SMS. 
5. Under **A2P Campaigns**, complete your **Business Profile**, **US A2P Brand**, and **Campaign Use Case**. We recommend selecting **Customer Care** (sometimes called **Low Volume Mixed)** from **Available A2p campaign use cases** and then describing your use case as:

A volunteer youth sports organization sending periodic communications to active participants only.

Provide sample messages appropriate to how you intend to use the email manager to send text messages (e.g. '103rd St Riverside field is rained out; games rescheduled for Sunday.'

Under **'how do end-users consent to receive messages'**, provide a link to your inLeague instance and **enter this text:**

```
Screenshot: https://drive.google.com/file/d/17T0-mU86U3NndZPZytNBaERpXVDF7xvS/view?usp=sharing End users must complete two explicit steps to receive messages: 1) Establish a relationship with our league by registering a player to participate or themselves as a volunteer; 2) expressly opt-in to receive SMS messages in their account profile prior to creating or updating their account. They are shown the message adjacent to the opt-in radio button: 'I opt-in to receiving SMS messages concerning my players' registration(s), weather, or games from (our league name). Message frequency may vary but will be pertinent to my AYSO membership. Standard rates may apply.' The 'Yes' value is not pre-selected. Messages are infrequent and only occur during registration or an active season of Soccer and range between 0-2 messages per week as they only occur when a last-minute change has been made or registration is about to close (i.e. a maximum of 2 promotional messages per year and 1-2 game-related messages per week, only during weeks with games). The privacy policy is linked from the web application (inLeague): https://inleague.io/about-contact/privacy-policy/ All end-users receiving SMS content will have a current relationship with the league and will have asked to receive updates via SMS. Only league administrators (< 5 people) are authorized to send these messages at all.
```

Under **opt-out keywords/messages** and **help keywords/messages**, enter whatever you like; Twilio supports **advanced opt-out management** which can handle these requests for you, but they are not communicated to inLeague.

Note that regulatory approval may take between a few hours and a week, depending on how quickly Twilio can verify your identity and the status of your league. Once that is complete, proceed to the last step.

## Send Credentials to inLeague

First, retrieve your account **authorization token** from the **Account** menu on the top navbar, and select '**API Keys & Tokens**'.

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/7c918309be42f75b2b46693682936720/image.png" alt="image">

Your auth token is masked by default; click the eyeball icon under **Auth token** to view it. Send your **Account SID**, auth token, and Twilio phone number to inLeague Support at support@inleague.org.

inLeague will apply your credentials to your inLeague instance and you will be able to send text messages from the Messaging menu.