
## USER ROUTES

---

### Authenticate

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/auth/`
- Description: Authenticates a user.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Sign Up

- Request:
    - Method: POST
    - URL: `{{base_url}}/api/auth/signup`
    - Body: form-data
- Description: Creates a new user and logs them in.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Login

- Request:
    - Method: POST
    - URL: `{{base_url}}/api/auth/login`
    - Body: form-data
- Description: Logs a user in.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Logout

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/auth/logout`
- Description: Logs a user out.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Unauthorized

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/auth/unauthorized`
- Description: Returns unauthorized JSON when flask-login authentication fails.
- Response:
    - Status Code: 401
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get User by ID

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/users/{{id}}`
- Description: Retrieves a user by ID.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get All Users

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/users/`
- Description: Retrieves all users.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

## FLIGHT ROUTES

---

### Get All Flights

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/flights/all`
- Description: Returns all flights, most recent at the top.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get Flights by Site

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/flights/by-site/{{site_id}}`
- Description: Returns all flights at a given site.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get Flights by User

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/flights/by-user/{{user_id}}`
- Description: Returns all flights for a given user.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get Flight Details

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/flights/detail-view/{{flight_id}}`
- Description: Returns the details of a flight, thoroughly.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Create a New Flight

- Request:
    - Method: POST
    - URL: `{{base_url}}/api/flights/new`
    - Body: form-data
- Description: Creates a new flight in the database from a flight object, returns the created flight as a dictionary.
- Response:
    - Status Code: 201
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Update a Flight

- Request:
    - Method: POST
    - URL: `{{base_url}}/api/flights/update/{{flight_id}}`
    - Body: form-data
- Description: Updates a flight in the database from a flight object, returns the updated flight as a dictionary.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Delete a Flight

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/flights/delete/{{flight_id}}`
- Description: Deletes a flight in the database from a flight object, returns the deleted flight as a dictionary.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

## SITE ROUTES

---

### Get All Sites

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/sites/all`
- Description: Returns dictionaries of all the sites in the database.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get Site Details

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/sites/details/{{site_id}}`
- Description: Returns a very detailed view of a site.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Create a New Site

- Request:
    - Method: POST
    - URL: `{{base_url}}/api/sites/new`
    - Body: form-data
- Description: Creates a new site in the database from the form data in the SiteCreateForm.
- Response:
    - Status Code: 201
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Update a Site

- Request:
    - Method: POST
    - URL: `{{base_url}}/api/sites/update/{{site_id}}`
    - Body: form-data
- Description: Updates an existing site in the database from the form data in the SiteCreateForm.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Delete a Site

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/sites/delete/{{site_id}}`
- Description: Deletes a site from the database.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Get Sites by User

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/sites/by-user/{{user_id}}`
- Description: Returns dictionaries of all the sites in the database created by a given user.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

## MISC ROUTES

---

### Help

- Request:
    - Method: GET
    - URL: `{{base_url}}/api/docs`
- Description: Returns all API routes and their doc strings.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: application/json
    - Body:

```json
```

### Root

- Request:
    - Method: GET
    - URL: `{{base_url}}/`
- Description: Directs to the public directory in the React builds in the production environment for favicon or index.html requests.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: text/html
    - Body:

```json
```

### Path

- Request:
    - Method: GET
    - URL: `{{base_url}}/{{path}}`
- Description: Directs to the public directory in the React builds in the production environment for favicon or index.html requests.
- Response:
    - Status Code: 200
    - Headers:
        - Content-Type: text/html
    - Body:

```json
```
