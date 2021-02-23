# Server 
### Note: Use DigiBackend server instead of Server

## Application 1: userapi

Maintain student(user) registration process, authentication, control resource access

### Features

#### 1. API endpoint for registering new users:

(POST Operation with the following endpoint)

/user/register/

#### 2. API endpoint for user login (Use email for login):

/user/auth/login/

#### 3. API endpoint for listing all users:

(GET Operation with the following endpoint)

/user/register/

#### 4. API endpoint for updating a user:

(PUT operation with the following endpoint)

/user/register/int/

Here int is the id of the user 

#### 5. API endpoint for deleting a user:

(DELETE operation with the following endpoint)

/user/register/int/

Here int is the number of the user 

#### 6. API endpoint to update password (for user):

/user/changepassword/int/

Here int is the id of the user 

#### 7. Verify Google Account


## Application 2: classapi

provide google class services

#### 1: API endpoint for google login:

/class/googlelogin/

Before calling this endpoint follow the following procedures:

Create a folder (name: credentials) inside the main directory. 

Then create a folder (name: tokens) inside the credentials folder. 

Save the Google API auth2 credentials as a son file inside the credentials folder in the name of credentials.json. 


## Application 3: queryapi

#### 1: API endpoint for custom search:

/query/customsearch/<str:query>/

#### 2: API endpoint for google search:

/query/googlesearch/<str:query>/

