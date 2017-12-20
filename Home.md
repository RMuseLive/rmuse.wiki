RMuse API Endpoints:

# Login
<dl>
  <dt>URL</dt>
  <dd>https://rmuse.live/api/1/login</dd>
  <dt>POST</dt>
  <dd>
    Submitting a POST request to api/1/login will authenticate the user and return a JWT token. The following JSON 
    payload is expected (*bold* fields are required):

    <dl>      
      <dt>*username*</dt>
      <dd>
        The username that was selected by this user when they signed up. This username will be used for the user's
        main profile page. So, if a user signs up with the username "meow", then navigating to https://rmuse.live/meow 
        will land you at their profile.
      </dd>

      <dt>*email*</dt>
      <dd>The email to be used for this account.</dd>

      <dt>*password*</dt>
      <dd>
        The password to be used for this account. WARNING: the backend will happily set whatever is given in this
        field as the user's password. It is up to the frontend clients to validate password entries!
      </dd>
    </dl>

    When a POST request is submitted and the user is successfully authenticated, the backend will return HTTP STATUS 
    200 and a JSON payload with the following fields:

    <dl>
      <dt>token</dt>
      <dd>
        The authentication token required for all subsequent requests to the backend. The token is valid for one week 
        from the time it is created.
      </dd>
    </dl>

    If the authentication fails, the backend will return HTTP STATUS 422 and a JSON payload with a single "error" 
    field (which will say "invalid email/password", there won't be any variation to this, so if you see HTTP 422, you 
    can just ignore the payload).
  </dd>
</dl>

# User Operations
<dl>
  <dt>URL</dt>
  <dd>https://rmuse.live/api/1/user</dd>
  <dt>POST</dt>
  <dd>
    Submitting a POST request to api/1/user will attempt to add the user to the database and then return a JWT token.
    A JSON payload with the following fields is expected:

    <dl>
      <dt>username</dt>
      <dd>
        
      </dt>

      <dt>email</dt>
      <dd>The user's email. This field is required.</dd>

      <dt>password</dt>
      <dd>The user's password. This field is required.</dd>
    </dl>

    When a POST request is submitted and the user is successfully created the backend will return HTTP STATUS 200
    and a JSON payload with the following fields:

    <dl>
      <dt>token</dt>
      <dd>
        The authentication token required for all subsequent requests to the backend. The token is valid for one week 
        from the time it is created.
      </dd>
      <dt>username</dt>
      <dd>The username that was selected by this user when they signed up.</dd>
    </dl>

    If creating the user fails, the backend will return HTTP STATUS 422 and a JSON payload with which parts of the
    process failed.
  </dd>
</dl>