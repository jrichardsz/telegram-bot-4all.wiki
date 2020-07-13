If you see this log:

```
mesage was not send. BOT_MODE env is development
```

It means that you are in a development mode. In this mode you can't receive "real" messages in your telegram chat!!

# Why?

Because, in order to reply a chat you need the message.chat.id and this value is "created" when user is performing a chat with your bot. In development mode, there is no real user because you are executing directly the `http://localhost:8080/new-message`

# Hahaha

![https://thumbs.gfycat.com/BlushingSpitefulDragonfly-size_restricted.gif](https://thumbs.gfycat.com/BlushingSpitefulDragonfly-size_restricted.gif)

There is a minimal possibility to run this bot in your laptop and receive messages in your telegram app. Steps

- Deploy you bot in some server (heroku)
- Register it in telegram
- Chat with it
- Save the message.chat.id (sending to the log all the [body](https://github.com/jrichardsz/telegram-bot-starter/wiki/newMessage-real-body-sent-by-telegram) sent by telegram). Line 13 /../telegram-bot-starter/endpoints/IncomingNewMessageEndpoint.js
- Hardcode  the chat id in the line 25: /../telegram-bot-starter/common/TelegramBotActions.js
- npm run start (in another shell because probably **BOT_MODE** has a 'development' value)
