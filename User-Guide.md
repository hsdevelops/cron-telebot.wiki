![image](https://user-images.githubusercontent.com/25633486/195342735-c71f9405-27ef-4475-8d23-02d9afebe908.png)

**RM Bot** ([@cron_telebot](https://t.me/cron_telebot)) is a Telegram bot that schedules recurring Telegram messages. :sparkles:

## Create a Recurring Message
<img src="https://user-images.githubusercontent.com/25633486/195360849-3d771a12-7af4-45ae-96c2-a187c032f332.png" align="left" hspace="10" vspace="6">

### Private chat with [@cron_telebot](https://t.me/cron_telebot)
Run the `/start` command and register your current timezone. You only need to specify this once.

Then run the `/add` command to start the message creation process. Creating a recurring message only requires 3 steps — to set your job name, message content and message schedule. 

The created recurring message will be sent to this same private chat.

### Group chats

>_To add a bot to a group, use the Telegram mobile app or Telegram desktop; Telegram web does not support this._

After adding [@cron_telebot](https://t.me/cron_telebot) to the group, run the `/start` command and register your current timezone. This timezone will be used for all messages in the group chat. You only need to specify this once per group.

Then run the `/add` command to start the message creation process. Creating a recurring message only requires 3 steps — to set your job name, message content and message schedule. 

The created recurring message will be sent to the group where the message is created.

### Channels (NEW!!)
In your private chat with [@cron_telebot](https://t.me/cron_telebot), run the `/start` command and register your current timezone if you haven't done so. If you have done this before the bot will prompt you to `/add` a recurring message, you may ignore this as channels follow a different message creation process. 

Add [@cron_telebot](https://t.me/cron_telebot) to the channel as an admin and allow it to _Change Channel Info_ and _Post Messages_.

Craft and send your custom message **to the channel**. 

Then **forward the message** from the channel to [@cron_telebot](https://t.me/cron_telebot) to start the message creation process. The job name is pre-populated for channel-type recurring messages so you'll only need to specify your message schedule.

The created recurring message will be sent to the same channel where the message is created.

## Manage Created Messages
Channel and private messages are to be managed in your private chat with [@cron_telebot](https://t.me/cron_telebot), while group messages are to be managed in their respective groups. RM bot supports viewing and deletion of messages:
* `/list` — retrieve the list of created messages and their message details
* `/delete` — delete a message

## Thank you for using RM bot 💕

Found a bug or want to request a new feature? Please contact the bot owner at [hs.develops.1@gmail.com](mailto:hs.develops.1@gmail.com).

Enjoying the bot? You can [buy the RM team a coffee](https://www.buymeacoffee.com/rmteam)!