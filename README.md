# Movie Collection API

## Overview

The Movie Collection API is a RESTful API developed using **Node.js**, **Express.js**, and **Firebase Firestore**. It allows users to manage movie information, genres, directors, actors, movie casts, and reviews.

The API supports basic CRUD operations:

- **Create** – Add new records.
- **Read** – Retrieve existing records.
- **Update** – Modify existing records.
- **Delete** – Remove records.

## Technologies Used

- Node.js
- Express.js
- Firebase Firestore
- JavaScript
- REST API

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd your-project-folder
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Firebase

Set up your Firebase project and configure your Firestore connection in:

```text
configuration/firebaseConfig.js
```

### 5. Start the Server

```bash
node server.js
```

The API will run on:

```text
http://localhost:3000
```

## API Base URL

```text
http://localhost:3000
```

## API Endpoints

All collections support the following HTTP methods:

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/` | Retrieve all records |
| GET | `/:id` | Retrieve a record by ID |
| POST | `/` | Create a new record |
| PUT | `/:id` | Update an existing record |
| DELETE | `/:id` | Delete a record |

### 1. Movies

Base Endpoint: `/movies`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/movies` | Get all movies |
| GET | `/movies/:id` | Get a movie by ID |
| POST | `/movies` | Add a new movie |
| PUT | `/movies/:id` | Update a movie |
| DELETE | `/movies/:id` | Delete a movie |

**Movie Fields:**

| Field | Data Type | Description |
|---|:---:|---|
| movieId | Number | Unique movie identifier |
| title | String | Movie title |
| description | String | Movie description |
| releaseYear | Number | Year of release |
| genreId | Number | Associated genre ID |
| directorId | Number | Associated director ID |
| duration | Number | Movie duration |
| rating | Number | Movie rating |
| receivedOscar | Boolean | Oscar award status |
| posterURL | String | Movie poster URL |

**Example POST Request:**

```json
{
  "movieId": 1,
  "title": "Inception",
  "description": "A thief who steals information through dreams.",
  "releaseYear": 2010,
  "genreId": 1,
  "directorId": 1,
  "duration": 148,
  "rating": 8.8,
  "receivedOscar": true,
  "posterURL": "https://example.com/poster.jpg"
}
```

### 2. Genres

Base Endpoint: `/genres`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/genres` | Get all genres |
| GET | `/genres/:id` | Get a genre by ID |
| POST | `/genres` | Add a new genre |
| PUT | `/genres/:id` | Update a genre |
| DELETE | `/genres/:id` | Delete a genre |

**Genre Fields:**

| Field | Data Type | Description |
|---|:---:|---|
| genreId | Number | Unique genre identifier |
| genreName | String | Name of the genre |
| description | String | Genre description |

**Example POST Request:**

```json
{
  "genreId": 1,
  "genreName": "Action",
  "description": "Movies featuring exciting action sequences."
}
```

### 3. Directors

Base Endpoint: `/directors`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/directors` | Get all directors |
| GET | `/directors/:id` | Get a director by ID |
| POST | `/directors` | Add a new director |
| PUT | `/directors/:id` | Update a director |
| DELETE | `/directors/:id` | Delete a director |

**Director Fields:**

| Field | Data Type | Description |
|---|:---:|---|
| directorId | Number | Unique director identifier |
| firstName | String | Director's first name |
| lastName | String | Director's last name |
| nationality | String | Director's nationality |
| birthyear | Number | Director's birth year |

**Example POST Request:**

```json
{
  "directorId": 1,
  "firstName": "Christopher",
  "lastName": "Nolan",
  "nationality": "British",
  "birthyear": 1970
}
```

### 4. Actors

Base Endpoint: `/actors`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/actors` | Get all actors |
| GET | `/actors/:id` | Get an actor by ID |
| POST | `/actors` | Add a new actor |
| PUT | `/actors/:id` | Update an actor |
| DELETE | `/actors/:id` | Delete an actor |

**Actor Fields:**

| Field | Data Type | Description |
|---|:---:|---|
| actorId | Number | Unique actor identifier |
| firstName | String | Actor's first name |
| lastName | String | Actor's last name |
| nationality | String | Actor's nationality |
| birthyear | Number | Actor's birth year |

**Example POST Request:**

```json
{
  "actorId": 1,
  "firstName": "Leonardo",
  "lastName": "DiCaprio",
  "nationality": "American",
  "birthyear": 1974
}
```

### 5. Movie Actors

Base Endpoint: `/movieActors`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/movieActors` | Get all movie actors |
| GET | `/movieActors/:id` | Get a movie actor by ID |
| POST | `/movieActors` | Add a movie actor |
| PUT | `/movieActors/:id` | Update a movie actor |
| DELETE | `/movieActors/:id` | Delete a movie actor |

**Movie Actor Fields:**

| Field | Data Type | Description |
|---|:---:|---|
| movieActorId | Number | Unique movie actor identifier |
| movieId | Number | Associated movie ID |
| actorId | Number | Associated actor ID |
| characterName | String | Character played by the actor |

**Example POST Request:**

```json
{
  "movieActorId": 1,
  "movieId": 1,
  "actorId": 1,
  "characterName": "Dom Cobb"
}
```

### 6. Reviews

Base Endpoint: `/reviews`

| Method | Endpoint | Description |
|:---:|---|---|
| GET | `/reviews` | Get all reviews |
| GET | `/reviews/:id` | Get a review by ID |
| POST | `/reviews` | Add a new review |
| PUT | `/reviews/:id` | Update a review |
| DELETE | `/reviews/:id` | Delete a review |

**Review Fields:**

| Field | Data Type | Description |
|---|:---:|---|
| reviewId | Number | Unique review identifier |
| movieId | Number | Associated movie ID |
| reviewerName | String | Name of the reviewer |
| rating | Number | Review rating |
| comment | String | Review comment |
| reviewDate | String | Date of the review |

**Example POST Request:**

```json
{
  "reviewId": 1,
  "movieId": 1,
  "reviewerName": "John",
  "rating": 9,
  "comment": "A great movie with an interesting story.",
  "reviewDate": "2026-12-20"
}
```

## Testing the API

You can test the API endpoints using:

- Postman
- Thunder Client
- Browser (for GET requests)

For example, to retrieve all movies:

```http
GET http://localhost:3000/movies
```

To retrieve a specific movie:

```http
GET http://localhost:3000/movies/1
```

To add a movie, send a POST request with a JSON body to:

```http
POST http://localhost:3000/movies
```

## Important Notes

- All data is stored in Firebase Firestore.
- The API uses JSON for request and response data.
- The `:id` parameter in the URL refers to the Firestore document ID.
- Numeric identifiers such as `movieId`, `actorId`, and `genreId` are separate fields stored inside documents.
- Each collection has its own controller and route file.

## Author

Developed as a Movie Collection API project using Express.js and Firebase Firestore.
