## important notice

**Every REST API endpoint is prefixed with `/api` and for better readability I will not include it in the documentation, therefore keep in mind that `/example` path in the docs in reality is `/api/example`.**

## swagger2 json

Dynamic REST documentation is generated using SpringFox. You can acces documentation json at `/docs` path. You can later paste it <a href="https://editor.swagger.io/">here</a> to view in human readable form.

## paths

- `/auth` - authentication related endpoints 
- `/acitvate` - account email activation related endpoints 
- `/user` - account registration and management related endpoints 
- `/flashcard` - flashcards management related endpoints 
- `/deck` - flashcard decks management related endpoints
- `/revision` - endpoints used when user is studying his flashc

## endpoints
### auth endpoints

- **POST** `/auth` - retrieves JWT token for specified credientials

Example request body: `{"email": "user@email.com", "password": "password"}`

### user endpoint

- **POST** `/user` - registers new account

Example request body: `{"email": "user@email.com", "password": "password"}`

### activation endpoint

- **POST** `/activate/{emailActivationToken}` - activates account with specified emailActivationToken

### flashcard endpoint

- **POST** `/flashcard/{deckId}` - adds flashcard to deck with specified id
- **GET** `/flashcard/{id}` - returns flashcard with specified id 
- **PUT** `/flashcard/{id}` - updates flashcard with specified id
- **DELETE** `/flashcard/{id}` - deletes flashcard with specified id

Example request body: `{"title": "title", "front": "front", "back": "back"}`

### deck endpoint

- **POST** `/deck` - creates new deck
- **GET** `/deck` - returns all decks owned by currently logged in user 

Example request body: `{"title": "title"}`

### revision endpoint

- **GET** `/revise/{deckId}` - returns all due flashcards from deck with specified id
- **POST** `/revise/{id}` - processes answer for flashcard with specified id

Example request body: `1` (answerQuality)