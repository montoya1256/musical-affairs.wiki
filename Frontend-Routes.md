### `/`
#### Home page
This page is a basic landing page where on the nav bar there will be buttons to either login or signup using a modal.
- `GET /`
___

### `/artist`
#### You will have the option to either search an artist or load random artist so that you can like them
- `GET /artist`
____

### `/favorites/:userId`
#### You will be able to see all the artist that you have favorited
- `GET /favorites/:userId`
- `POST /favorites/:userId` (unfavorite an artist)
___

### `/chat/:senderId/:recipentId`
#### you will be able to chat with another person
- `GET /chat/:senderId/:recipentId` (load all messages)
- `POST /chat/:senderId/:recipentId` (post a new message)
- `POST /chat/:senderId/:recipentId/:chatId` (delete / edit a message sent)