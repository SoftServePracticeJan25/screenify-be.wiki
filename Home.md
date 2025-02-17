Welcome to the screenify-be wiki!
# Screenify API Documentation

## **Account Endpoints**

### **1. User Login**
`POST /api/account/login`
- **Description:** Logs a user into the system.
- **Request Body:**
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- **Response:** Returns username,email,JWT token.

### **2. User Registration**
`POST /api/account/register`
- **Description:** Creates a new user account.
- **Request Body:**
  ```json
  {
    "username": "string",
    "email": "string",
    "password": "string"
  }
  ```
- **Response:** 200, returns username,email,JWT token.

### **3. Get User Information**
`GET /api/account/user-info`
- **Description:** Returns the information of the currently authenticated user.
- **Response:**
  ```json
  {
    "email": "user@example.com"
    "photoUrl": "https://example.com",
    "username": "Tempest",
    "id": "000adae0-cac0-000b-ae0-d00fb0b",
    "reviewCount": 0,
    "transactionCount": 0,
    "role": "User"
  }
  ```
### **4. Get All Users**
`GET /api/account/user-info`
- **Description:** Returns the information of all users.
- **Response:**
  ```json
  {
    "email": "user@example.com",
    "photoUrl": "https://screenifystorage.blob.core.windows.net/avatars/717f4679-9544-4023-8b23-b11a1dde7bc5.png",
    "username": "tempest",
    "id": "df000c00-0e00-0000-be00-0f00e00b0efd",
    "reviewCount": 0,
    "transactionCount": 0,
    "role": [
      "User",
      "Admin"
    ],
    "emailConfirmed": false
  },
  ```

### **5. Refresh Access Token**
`POST /api/account/refresh-token`  
- **Description:** Generates a new access token using a valid refresh token.  
- **Role:** `[AllowAnonymous]`  
- **Request Body:**  
  ```json
  {
    "refreshToken": "string"
  }
  ```
- **Response:**  
  ```json
  {
    "accessToken": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "253809f9-92f0-4b8e-8523-7efb11970fd3"
  }
  ```

---

### **6. Confirm Email**
`GET /api/account/confirm-email`  
- **Description:** Confirms a user's email via a token.  
- **Role:** `[AllowAnonymous]`  
- **Query Parameters:**  
  - `userId` (string) - The unique ID of the user.  
  - `token` (string) - The email confirmation token.  
- **Response:**  
  ```json
  {
    "message": "Email confirmed successfully."
  }
  ```

---

### **7. Change Password**
`POST /api/account/change-password`  
- **Description:** Updates the authenticated user's password.  
- **Role:** `[Authorize]`  
- **Request Body:**  
  ```json
  {
    "oldPassword": "string",
    "newPassword": "G]/]S.R So.tKie*HUq<^nn-051JE)*v}>o/@,:9@cHXN/_PFbN\"T@2lNd<2Un]]QRDI].IEJ)B}Prlp~m}jp? ",
    "confirmPassword": "string"
  }
  ```
- **Response:**  
  ```json
  {
    "message": "Password changed successfully."
  }
  ```

---

### **7. Change Username**
`POST /api/account/change-username`  
- **Description:** Updates the authenticated user's username.  
- **Role:** `[Authorize]`  
- **Request Body:**  
  ```json
  {
    "newUsername": "QM2CAiL4.5wdOG8CG_iW"
  }
  ```
- **Response:**  
  ```json
  {
    "message": "Username updated successfully."
  }

---

## **Avatar Endpoints**

---

### **1. Upload Avatar**
`POST /api/user/upload-avatar`  
- **Description:** Uploads a new avatar image for the authenticated user.  
- **Role:** `[Authorize]`  
- **Request Body (multipart/form-data):**  
  - `file` (binary) - The avatar image file to upload.

- **Response:**  
  ```json
  {
    "message": "Avatar uploaded successfully."
  }
  ```

---

### **2. Get Avatar URL**
`GET /api/user/get-avatar-url`  
- **Description:** Retrieves the URL of the authenticated user's avatar.  
- **Role:** `[Authorize]`  
- **Response:**  
  ```json
  {
    "avatarUrl": "https://screenifystorage.blob.core.windows.net/avatars/717f4679-9544-4023-8b23-b11a1dde7bc5.png"
  }

---
## **Movies Endpoints**

### **1. Get Movies List**
`GET /api/Movies`
- **Description:** Returns a list of all movies.
- **Query Parameters:**  
  - `genreId` (int) - The ID of the genre.  
- **Role** [AllowAnonymous].
- **Response:**
  ```json
  [
    {
      "id": 1,
      "title": "Blockbuster",
      "duration": 110,
      "posterUrl": "string",
      "genres": [
        {
          "id": 1,
          "name": "Comedy"
        }
      ],
      "actors": [
        {
          "actor": {
            "name": "Johnny Depp",
            "bio": null,
            "birthDate": "2023-02-05T00:51:50.22",
            "photoUrl": "https://example.com"
          },
          "roleName": {
            "roleName": "Main character"
          },
          "characterName": "CoolMan"
        }
      ]
    }
  ]
  ```

### **2. Get Movie by ID**
`GET /api/Movies/{id}`
- **Description:** Retrieves movie details by its ID.
- **Role** "User,Admin".
- **Parameters:**
  - `id` (required integer) - Movie ID.
- **Response:**
  ```json
  [
    {
      "id": 1,
      "title": "Blockbuster",
      "duration": 110,
      "posterUrl": "string",
      "genres": [
        {
          "id": 1,
          "name": "Comedy"
        }
      ],
      "actors": [
        {
          "actor": {
            "name": "Johnny Depp",
            "bio": null,
            "birthDate": "2023-02-05T00:51:50.22",
            "photoUrl": "https://example.com"
          },
          "roleName": {
            "roleName": "Main character"
          },
          "characterName": "CoolMan"
        }
      ]
    }
  ]
  ```

### **3. Add a New Movie**
`POST /api/movies`
- **Description:** Adds a new movie to the system.
- **Role** "Admin".
- **Request Body:**
  ```json
  {
    "title": "string",
    "duration": 0,
    "posterUrl": "string",
    "genreIds": [
      0
    ],
    "actors": [
      {
        "actorId": 0,
        "actorRoleId": 0,
        "characterName": "string"
      }
    ]
  }
  ```
- **Response:** 200 Created.

### **4. Update a Movie**
`PUT /api/movies/{id}`
- **Description:** Updates movie information.
- **Role** "Admin".
- **Parameters:**
  - `id` (required integer) - Movie ID.
- **Request Body:**
  ```json
  {
    "title": "The Matrix Reloaded",
    "duration": 138,
    "posterUrl": "string",
    "genreIds": [
      2
    ],
    "actors": [
      {
        "actorId": 1,
        "actorRoleId": 2,
        "characterName": "Neo"
      }
    ]
  }
  ```
- **Response:** 200 OK.

### **5. Partially Update a Movie**  
`PATCH /api/movies/{id}`  

- **Description:** Allows partial updates to a movie, modifying only the provided fields without affecting others.  
- **Role** "Admin".
- **Parameters:**  
  - `id` (required integer) - Movie ID.  

- **Request Body (any combination of fields can be sent):**  
  ```json
  {
    "title": "New Title",
    "duration": 120,
    "posterUrl": "https://example.com/new-poster.jpg",
    "genreIds": [1, 3, 5]
  }

### **6. Delete a Movie**
`DELETE /api/movies/{id}`
- **Description:** Deletes a movie by its ID.
- **Role** "Admin".
- **Parameters:**
  - `id` (required integer) - Movie ID.
- **Response:** 204 No Content.

### **7. GetRecommendations**  
`GET /api/movies/recommended`  

- **Description:** send the list of movies recommended by genres matching.  
- **Role** [AllowAnonymous].

---

## **Actors Endpoints**

### **1. Get Actors List**
`GET /api/actor`
- **Description:** Returns a list of all actors.
- **Role** [AllowAnonymous].
- **Response:**
  ```json
  [
    {
      "id": 1,
      "name": "Johnny Depp",
      "bio": "famous actor",
      "birthDate": "2025-02-05",
      "photoUrl": "https://example.com"
    },
    {
      "id": 2,
      "name": "Keanu Reevs",
      "bio": "famous actor",
      "birthDate": "2025-02-05",
      "photoUrl": "https://example.com"
    }
  ]
  ```

### **2. Get Actor by ID**
`GET /api/actor/{id}`
- **Description:** Retrieves actor details.
- **Role** [AllowAnonymous].
- **Parameters:**
  - `id` (required integer) - Actor ID.
- **Response:**
  ```json
  {
    "id": 1,
      "name": "Johnny Depp",
      "bio": "famous actor",
      "birthDate": "2025-02-05T00:51:50.22",
      "photoUrl": "https://example.com"
  }
  ```

### **3. Add a New Actor**
`POST /api/actor`
- **Description:** Adds a new actor.
- **Role** "Admin".
- **Request Body:**
  ```json
   {
     "name": "string",
     "bio": "string",
     "birthDate": "2025-02-05T11:49:33.967Z",
     "photoUrl": "string"
   }
  ```
- **Response:** 200 OK.

### **4. Update an Actor**
`PUT /api/actor/{id}`
- **Description:** Updates actor information.
- **Role** "Admin".
- **Parameters:**
  - `id` (required integer) - Actor ID.
- **Response Body:**
  ```json
  {
    "id": 1,
    "name": "Johnny Depp",
    "bio": "famous actor",
    "birthDate": "2023-02-05T00:51:50.22",
    "photoUrl": "https://example.com"
  }
  ```
- **Response:** 200 OK.

### **5. Delete an Actor**
`DELETE /api/actor/{id}`
- **Description:** Deletes an actor by ID.
- **Role** "Admin".
- **Parameters:**
  - `id` (required integer) - Actor ID.
- **Response:** 204 No Content.

---

## **ActorRole Endpoints**

### **1. Get Actor Roles**
`GET /api/actor-role`
- **Description:** Retrieves a list of all actor roles.
- **Role** "Admin".

### **2. Get Actor Role by ID**
`GET /api/actor-role/{id}`
- **Description:** Retrieves details of a specific actor role.
- **Role** "Admin".

### **3. Add a New Actor Role**
`POST /api/actor-role`
- **Description:** Adds a new actor role.
- **Role** "Admin".

### **4. Update an Actor Role**
`PUT /api/actor-role/{id}`
- **Description:** Updates an existing actor role.
- **Role** "Admin".

### **5. Delete an Actor Role**
`DELETE /api/actor-role/{id}`
- **Description:** Deletes an actor role by ID.
- **Role** "Admin".

---

## **CinemaType Endpoints**

### **1. Get Cinema Types**
`GET /api/cinematype`
- **Description:** Retrieves a list of all cinema types.
- **Role** [AllowAnonymous].

### **2. Get Cinema Type by ID**
`GET /api/cinematype/{id}`
- **Description:** Retrieves details of a specific cinema type.
- **Role** "User,Admin".

### **3. Add a New Cinema Type**
`POST /api/cinematype`
- **Description:** Adds a new cinema type.
- **Role** "Admin".

### **4. Update a Cinema Type**
`PUT /api/cinematype/{id}`
- **Description:** Updates an existing cinema type.
- **Role** "Admin".

### **5. Delete a Cinema Type**
`DELETE /api/cinematype/{id}`
- **Description:** Deletes a cinema type by ID.
- **Role** "Admin".

---

## **Genres Endpoints**

### **1. Get Genres**
`GET /api/genres`
- **Description:** Retrieves a list of all movie genres.
- **Role** [AllowAnonymous].

### **2. Get Genre by ID**
`GET /api/genres/{id}`
- **Description:** Retrieves details of a specific genre.
- **Role** "User,Admin".

### **3. Add a New Genre**
`POST /api/genres`
- **Description:** Adds a new genre.
- **Role** "Admin".

### **4. Update a Genre**
`PUT /api/genres/{id}`
- **Description:** Updates an existing genre.
- **Role** "Admin".

### **5. Delete a Genre**
`DELETE /api/genres/{id}`
- **Description:** Deletes a genre by ID.
- **Role** "Admin".

---

## **MovieActor Endpoints**

### **1. Get All Movie-Actor Relationships**
`GET /api/movie-actor`
- **Description:** Retrieves all movie-actor relationships.
- **Role** "Admin".

### **2. Get Specific Movie-Actor Relationship**
`GET /api/movie-actor/{movieId}/{actorId}`
- **Description:** Retrieves the relationship between a specific movie and actor.
- **Role** "Admin".
- **Parameters:**
  - `movieId` (required integer) - Movie ID.
  - `actorId` (required integer) - Actor ID.

### **3. Add Movie-Actor Relationship**
`POST /api/movie-actor`
- **Description:** Adds an actor to a movie.
- **Role** "Admin".
- **Request Body:**
  ```json
  {
    "movieId": 0,
    "actorId": 0,
    "actorRoleId": 0,
    "characterName": "string"
  }
  ```
- **Response:** 200 OK.

### **4. Update Movie-Actor Relationship**
`PUT /api/movie-actor/{movieId}/{actorId}`
- **Description:** Updates an existing relationship between a movie and an actor.
- **Role** "Admin".
- **Parameters:**
  - `movieId` (required integer) - Movie ID.
  - `actorId` (required integer) - Actor ID.
- **Request Body:**
  ```json
  {
    "actorRoleId": 0,
    "characterName": "string"
  }
  ```
- **Response:** 200 OK.

### **5. Delete Movie-Actor Relationship**
`DELETE /api/movie-actor/{movieId}/{actorId}`
- **Description:** Removes an actor from a movie.
- **Role** "Admin".
- **Parameters:**
  - `movieId` (required integer) - Movie ID.
  - `actorId` (required integer) - Actor ID.
- **Response:** 204 No Content.

---

## **Review Endpoints**

### **1. Get All Reviews**
`GET /api/review`
- **Description:** Retrieves all reviews for movies.
- **Role** [AllowAnonymous].
- **Query Parameters:**  
  - `movieId` (id) -  ID of the movie.  
  - `AppUserId` (string) - The unique ID of the user.
- **Response:**
  ```json
  [
    {
      "id": 3,
      "rating": 6,
      "comment": "Test",
      "creationTime": "2025-02-05T01:59:19.992",
      "likes": 5,
      "movieId": 1,
      "madeBy": "TopTeamEver",
      "appUserId": "0d6160b7-2332-407e-b4f0-14ff8a2b3137",
      "photoUrl": ""
    },
  ]
  ```

### **2. Get Review by ID**
`GET /api/review/{id}`
- **Description:** Retrieves a specific review by its ID.
- **Role** [AllowAnonymous].
- **Parameters:**
  - `id` (integer) - Review ID.
- **Response:**
  ```json
     {
      "id": 3,
      "rating": 6,
      "comment": "Test",
      "creationTime": "2025-02-05T01:59:19.992",
      "likes": 5,
      "movieId": 1,
      "madeBy": "TopTeamEver",
      "appUserId": "0d6160b7-2332-407e-b4f0-14ff8a2b3137",
      "photoUrl": ""
    },
  ```

### **3. Add a New Review**
`POST /api/review`
- **Description:** Adds a new review for a movie.
- **Role** "User,Admin".
- **Request Body:**
  ```json
   {
      "rating": 0,
      "comment": "string",
      "creationTime": "2025-02-05T12:34:46.276Z",
      "likes": 0,
      "movieId": 0,
      "appUserId": "string"
   }
  ```
- **Response:** 200 OK.

### **4. Update a Review**
`PUT /api/review/{id}`
- **Description:** Updates an existing review.
- **Role** "User(the owner of review),Admin".
- **Parameters:**
  - `id` (integer) - Review ID.
- **Request Body:**
  ```json
  {
    "rating": 4,
    "comment": "Good, but could be better.",
    "likes": 1
  }
  ```
- **Response:** 200 OK.

### **5.Partially Update a Review**
`PATCH /api/review/{id}`
- **Description:** Partially Updates an existing review.
- **Role** "User(the owner of review),Admin".
- **Parameters:**
  - `id` (integer) - Review ID.
- **Request Body:**
  ```json
  {
    "rating": 4,
    "comment": "Good, but could be better."
  }
  ```
- **Response:** 200 OK.

### **6. Delete a Review**
`DELETE /api/review/{id}`
- **Description:** Deletes a review by ID.
- **Role** "User(the owner),Admin".
- **Parameters:**
  - `id` (integer) - Review ID.
- **Response:** 204 No Content.

---

## **Session Endpoints**

### **1. Get All Sessions**
`GET /api/session`
- **Description:** Retrieves all movie sessions.
- **Query Parameters:**  
  - `StartDate` (string) -  StartDate of the session.  
  - `EndDate` (string) -  EndDate of the session.
  - `StartTime` (string) -  StartTime of the session.  
  - `EndTime` (string) - EndTime of the session.
  - `GenreId` (string) -  ID of the genre.  
  - `MovieId` (string) -  ID of the movie.
- **Role** [AllowAnonymous].
- **Response:**
  ```json
  [
    {
      "Id":1,
      "startTime": "2025-02-05T12:38:29.76Z",
      "price": 20,
      "movieId": 1,
      "roomId": 1,
      "roomName":Blue
    }
  ]
  ```

### **2. Get Session by ID**
`GET /api/session/{id}`
- **Description:** Retrieves a specific movie session by its ID.
- **Role** [AllowAnonymous].
- **Parameters:**
  - `id` (integer) - Session ID.
- **Response:**
  ```json
    {
      "Id":1
      "startTime": "2025-02-05T12:38:29.76Z",
      "price": 20,
      "movieId": 1,
      "roomId": 1,
      "roomName":Blue
    }
  ```

### **3. Add a New Session**
`POST /api/session`
- **Description:** Adds a new movie session.
- **Role** "Admin".
- **Request Body:**
  ```json
  {
      "startTime": "2025-02-05T12:38:29.76Z",
      "price": 20,
      "movieId": 1,
      "roomId": 1
  }
  ```
- **Response:** 200 OK.

### **4. Update a Session**
`PUT /api/session/{id}`
- **Description:** Updates an existing movie session.
- **Role** "Admin".
- **Parameters:**
  - `id` (required integer) - Session ID.
- **Request Body:**
  ```json
  {
      "startTime": "2025-02-05T12:38:29.76Z",
      "price": 20,
      "movieId": 1,
      "roomId": 1
  }
  ```
- **Response:** 200 OK.

### **5. Delete a Session**
`DELETE /api/session/{id}`
- **Description:** Deletes a movie session by ID.
- **Role** "Admin".
- **Parameters:**
  - `id` (integer) - Session ID.
- **Response:** 204 No Content.

---

## **Ticket Endpoints**

### **1. Get All Tickets**
`GET /api/ticket`
- **Description:** Retrieves all purchased tickets.
- **Query Parameters:**  
  - `UserId` (string) -  The unique ID of the user.  
  - `MovieId` (int) -  ID of the movie.
- **Role** "Admin".
- **Response:**
  ```json
  [
    {
      "id": 7,
      "seatNum": 0,
      "transactionId": 1,
      "userId": "966adae2-cac5-407b-ae16-d8206fb9202b",
      "sessionId": 2,
      "transactionTime": "2025-02-05T12:46:00.499",
      "movieId": 1,
      "title": "The Matrix Reloaded",
      "duration": 148,
      "posterUrl": "https://m.media-amazon.com/images/M/MV5BNjAxYjkxNjktYTU0YS00NjFhLWIyMDEtMzEzMTJjMzRkMzQ1XkEyXkFqcGc@._V1_FMjpg_UX1000_.jpg",
      "startTime": "2025-02-05T12:38:29.76",
      "price": 20,
      "roomName": "Mirage"
    },
  ]
  ```

### **2. Get Ticket by ID**
`GET /api/ticket/{id}`
- **Description:** Retrieves a specific ticket by its ID.
- **Role** "User(owner of ticket),Admin".
- **Parameters:**
  - `id` (required integer) - Ticket ID.
- **Response:**
  ```json
  {
      "id": 7,
      "seatNum": 0,
      "transactionId": 1,
      "userId": "966adae2-cac5-407b-ae16-d8206fb9202b",
      "sessionId": 2,
      "transactionTime": "2025-02-05T12:46:00.499",
      "movieId": 1,
      "title": "The Matrix Reloaded",
      "duration": 148,
      "posterUrl": "https://m.media-amazon.com/images/M/MV5BNjAxYjkxNjktYTU0YS00NjFhLWIyMDEtMzEzMTJjMzRkMzQ1XkEyXkFqcGc@._V1_FMjpg_UX1000_.jpg",
      "startTime": "2025-02-05T12:38:29.76",
      "price": 20,
      "roomName": "Mirage"
    },
  ```

### **3. Purchase a Ticket**
`POST /api/ticket`
- **Description:** Purchases a new ticket for a movie session.
- **Role** "User,Admin".
- **Request Body:**
  ```json
  {
    "seatNum": 0,
    "transactionId": 0,
    "sessionId": 0
  }
  ```
- **Response:** 200 OK.

### **4. Update a Ticket**
`PUT /api/ticket/{id}`
- **Description:** Updates an existing ticket.
- **Role** "User(owner),Admin".
- **Parameters:**
  - `id` (integer) - Ticket ID.
- **Request Body:**
  ```json
  {
    "seatNum": 15,
    "transactionId": 7,
    "sessionId": 4
  }
  ```
- **Response:** 200 OK.

### **5. Cancel a Ticket**
`DELETE /api/ticket/{id}`
- **Description:** Cancels a ticket by ID.
- **Role** "User(owner),Admin".
- **Parameters:**
  - `id` (integer) - Ticket ID.
- **Response:** 204 No Content.

---

## **Rooms Endpoints**

---

### **1. Get All Rooms**  
`GET /api/rooms`  
- **Description:** Returns a list of all available rooms.  
- **Role:** `[AllowAnonymous]`  
- **Response:**  
  ```json
  [
    {
      "id": 1,
      "name": "Mirage",
      "seatsAmount": 70,
      "cinemaTypeName": "2D"
    },
    {
      "id": 2,
      "name": "Red",
      "seatsAmount": 66,
      "cinemaTypeName": "3D"
    },
    {
      "id": 3,
      "name": "Yellow",
      "seatsAmount": 55,
      "cinemaTypeName": "3D"
    }
  ]
  ```

---

### **2. Get Room by ID**  
`GET /api/rooms/{id}`  
- **Description:** Retrieves details of a specific room.  
- **Role:** `[AllowAnonymous]`  
- **Parameters:**  
  - `id` (required integer) - The unique identifier of the room.  
- **Response:**  
  ```json
  {
    "id": 1,
    "name": "Mirage",
    "seatsAmount": 70,
    "cinemaTypeName": "2D"
  }
  ```

---

### **3. Create a Room**  
`POST /api/rooms`  
- **Description:** Creates a new room.  
- **Role:** `[Authorize(Roles = "Admin")]`  
- **Request Body:**  
  ```json
  {
    "name": "IMAX Hall",
    "seatsAmount": 150,
    "cinemaTypeId": 1
  }
  ```
- **Response:**  
  ```json
  {
    "id": 4,
    "name": "IMAX Hall",
    "seatsAmount": 150,
    "cinemaTypeName": "IMAX"
  }
  ```

---

### **4. Update a Room**  
`PUT /api/rooms/{id}`  
- **Description:** Updates an existing room.  
- **Role:** `[Authorize(Roles = "Admin")]`  
- **Parameters:**  
  - `id` (required integer) - The ID of the room to update.  
- **Request Body:**  
  ```json
  {
    "name": "VIP Hall",
    "seatsAmount": 120,
    "cinemaTypeId": 2
  }
  ```
- **Response:**  
  ```json
  {
    "id": 4,
    "name": "VIP Hall",
    "seatsAmount": 120,
    "cinemaTypeName": "3D"
  }
  ```

---

### **5. Delete a Room**  
`DELETE /api/rooms/{id}`  
- **Description:** Deletes a room by ID.  
- **Role:** `[Authorize(Roles = "Admin")]`  
- **Parameters:**  
  - `id` (required integer) - The ID of the room to delete.  
- **Response:**  
  - **`204 No Content`** (Room successfully deleted)  
  - **`404 Not Found`** (If the room does not exist)  

---


---

## **Transaction Endpoints**

### **1. Get All Transactions**
`GET /api/transaction`
- **Description:** Retrieves all transactions.
- **Role** "Admin".
- **Response:**
  ```json
  [
    {
      "id": 1,
      "sum": 20,
      "creationTime": "2025-02-05T12:46:00.499",
      "appUserId": "000adae0-cac0-000b-ae00-d0000fb0000b"
    }
  ]
  ```

### **2. Get Transaction by ID**
`GET /api/transaction/{id}`
- **Description:** Retrieves a specific transaction by its ID.
- **Role** "User(owner of transaction),Admin".
- **Parameters:**
  - `id` (required integer) - Transaction ID.
- **Response:**
  ```json
  {
    "id": 1,
    "sum": 20,
    "creationTime": "2025-02-05T12:46:00.499",
    "appUserId": "000adae0-cac0-000b-ae00-d0000fb0000b"
  }
  ```

### **3. Create a Transaction**
`POST /api/transaction`
- **Description:** Creates a new transaction.
- **Role** "User,Admin".
- **Request Body:**
  ```json
  {
   "sum": 20,
   "creationTime": "2025-02-05T12:46:00.499Z",
   "appUserId": "000adae0-cac0-000b-ae00-d0000fb0000b"
  }
  ```
- **Response:** 201 Created.

### **4. Update a Transaction**
`PUT /api/transaction/{id}`
- **Description:** Updates an existing transaction.
- **Role** "Admin".
- **Parameters:**
  - `id` (integer) - Transaction ID.
- **Request Body:**
  ```json
  {
   "sum": 20,
   "creationTime": "2025-02-05T12:46:00.499Z",
   "appUserId": "000adae0-cac0-000b-ae00-d0000fb0000b"
  }
  ```
- **Response:** 200 OK.

### **5. Delete a Transaction**
`DELETE /api/transaction/{id}`
- **Description:** Deletes a transaction by ID.
- **Role** "Admin".
- **Parameters:**
  - `id` (required integer) - Transaction ID.
- **Response:** 204 No Content.

---

## **Statistic Endpoints**

### **1. Best-Selling Movies**
`GET /api/statistic/best-selling-movies`
- **Description:** Returns a list of the best-selling movies based on the number of tickets sold.
- **Role:** "Admin".
- **Query Parameters:**
  - StartDate string($date-time).
  - EndDate string($date-time).
- **Response:**
  ```json
  [
    {
       "movieId": 1,
       "ticketsSold": 89
    }
  ]


### **2. Best-Rated Movies**
`GET /api/statistic/best-rated-movies`
- **Description:** Returns a list of the best-rated movies based on the rating.
- **Role:** "Admin".
- **Query Parameters:**
  - StartDate string($date-time).
  - EndDate string($date-time).
- **Response:**
  ```json
  [
    {
       "movieId": 1,
       "rating": 6.5
    }
  ]

### **3. Most-Popular genres**
`GET /api/statistic/most-popular-genres`
- **Description:** Returns a list of the most popular genres based on the number of tickets with such genre sold.
- **Role:** "Admin".
- **Query Parameters:**
  - StartDate string($date-time).
  - EndDate string($date-time).
- **Response:**
  ```json
  [
    {
       "genreId": 1,
       "ticketsSold": 92
    }
  ]