## User
- `/users`
    -  **POST** create a new user
- `/users/:id`
    - **GET** user profile
    - **PATCH** user information

- `/users/:id/favorites`
    - **GET** all favorited artist by user id
    - **DELETE** a favorited artist

## Artist
- `/artist`
    - **GET** all artist information

## Search
- `/search/:artistName`
    - **GET** a single artist by their name
-`/search/similar/:artistName`
    - **GET** multiple artist that are similar to the provided artist

## Messages
- `/messages/:username`
    - **GET** messages sent from a user
    - **POST** message to send to a user
    - **DELETE** a message sent to a user
