# RMuse API Endpoints:

There is a test user in the database. The login info is:

meh@meow.com

badpassword

## Login
URL: https://rmuse.live/api/1/login

### POST
Submitting a POST request to api/1/login will authenticate the user and return a JWT token. The following JSON 
payload is expected (**bold** fields are required):

 - **email**:

   The email associated with this account.

- **password**:
  
   The user's password.
    

When a POST request is submitted and the user is successfully authenticated, the backend will return HTTP STATUS 
200 and a JSON payload with the following fields:

- token:
  
  The authentication token required for all subsequent requests to the backend. The token is valid for one week 
  from the time it is created.
  
If the authentication fails, the backend will return HTTP STATUS 422 and a JSON payload with a single "error" 
field (which will say "invalid email/password", there won't be any variation to this, so if you see HTTP 422, you 
can just ignore the payload).

## User Operations
URL: https://rmuse.live/api/1/user

### POST
Submitting a POST request to api/1/user will attempt to add the user to the database and then return a JWT token.
A JSON payload with the following fields is expected:

 - **username**:

   The username that was selected by this user when they signed up. This username will be used for the user's
   main profile page. So, if a user signs up with the username "meow", then navigating to https://rmuse.live/meow 
   will land you at their profile.

 - **email**:

   The email to be used for this account.

 - **password**:
  
   The password to be used for this account. WARNING: the backend will happily set whatever is given in this
   field as the user's password. It is up to the frontend clients to validate password entries!

When a POST request is submitted and the user is successfully created the backend will return HTTP STATUS 200
and a JSON payload with the following fields:

 - token:

   The authentication token required for all subsequent requests to the backend. The token is valid for one week 
   from the time it is created.
  

If creating the user fails, the backend will return HTTP STATUS 422 and a JSON payload with which parts of the
process failed.