# Tables of content
1. [JSON Web Token (JWT)](#json-web-token)
2. [Structure](#structure)
3. [Registration](#registration)
4. [Login](#login)
5. [Protected routes](#protected-routes)
6. [Authenticate the user](#authenticate-the-user)

# JSON Web Token
The current authentication of Looney is based on the JSON Web Token (JWT).
> JSON Web Token (JWT) is an open standard ([RFC 7519](https://tools.ietf.org/html/rfc7519)) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. The JWT consists of three parts - header, payload and signature. You can learn more about it [over here in the JWT documentation](https://jwt.io/introduction).

In the case of Looney, our JWT is saved in the cookie of the browser.

In order to generate a JWT, there is a param called `secret`. In our case we are using a param that is retrieved from the `variables.env` in the apigateway. 

PS: IF YOU ARE READING THIS BECAUSE YOUR AUTHENTICATION DOESN'T WORK PLEASE CHECK FIRST IF YOU HAVE YOUR FILE AND `JWT_SECRET` AND IT HAS A VALUE!

# Structure 
## Frontend - Svelte
Responsible for making sure that the cookie is properly set up. More about it below in the API Gateway part.

## User Microservice
One of the parts of our authentication is the user microservice. Using that microservice, we can create and find new users. 
* When a request is received for creating a new user, the microservice adds the new user to the database given that all input and conditions are correct. 

* When a request is received for retrieving a user based on the key (which can be the email or the id of the user) the microservice searches for the user within the database and returns it.

More about it below in the API Gateway part.

## API Gateway
The whole authentication process is handled within the gateway. More details check below.

# Registration
When the user is registering a request (from the Svelte frontend) with the credentials provided by the user is sent to the API Gateway - more specifically to `/register`.

Then the gateway will send a request to the users microservice to create a new user, using the data passed by the user. If everything is successful the gateway then will receive status 200 from the microservice response and then will continue with retrieving the newly created user. 

Using the email provided, the API gateway will send another request the the users microservice to retrieve the newly created user from the database and their details. 

After receiving 200 and the data, the gateway will then proceed to create a new JWT. After creating it, the gateway will return response with status 200 to the client (Svelte frontend) with response body containing the token.

## Setting Credential cookie
The frontend is then responsible to set up the cookie with the JWT credentials. Example from the `register/+page.server.js`
```
      const data = await axios.post('http://localhost:3011/register', {
        name: name,
        password: password,
        email: email,
      }, {
        headers: {
          "Content-Type": 'application/x-www-form-urlencoded' // The header is important!
        }
      });

      // Sets new cookie that contains the JWT token of the user
      cookies.set('jwt', data.data.data.token, {
        httpOnly: true,
        maxAge: 60 * 60 * 24
      });
```

So the registration flow goes something like this

<img width="1000" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/27f0faad-6df2-4474-b166-637e67eacad2">

# Login
When the user is logging in the system a request (from the Svelte frontend) is being sent to the API Gateway with the credentials the user gave just like in the registering. 

In the API Gateway then sends a request to the users microservice to retrieve the user record with the given email. If the email is not a valid user email error is returned.

Then after the gateway receives the user from the microservice, it runs a check on the passwords, the encrypted one from the database and the one provided by the input. If they don't match an error is sent.

If the passwords match then a token is generated for the user, and then that token is sent in the response body from the gateway to the frontend. Then within the frontend the cookie has to be set again.

<img width="1000" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/430990be-625b-4ffb-818e-efbecdfff71e">

# Protected routes
Since all request towards the microservices should go through the API Gateway, in the gateway a custom middleware is created - `requireAuth`. In order to protect a route to only authenticated users, you should put that middleware in the gateway `routes/index.js` when you are declaring the route.
```
router.use('/habits', cors(), requireAuth, habitProxy);
```

## Middleware
The request first goes through the `requireAuth` middleware in the API Gateway before continuing its journey to the next step. In that middleware it is  checked if 1) the request has authentication header; 2) the authentication header contains a JWT; 3) if the JWT token is valid. If either of the following fails, the middleware considers the request unauthorised and blocks the access to the next step of the request and returns 401.

# Authenticate the user
With these in mind, if you carefully followed so far you would notice that the cookie is being stored in the browser, therefore the API gateway has no idea about it. In order to "authenticate the user" so that the API Gateway doesn't cut off the request you need to send an authentication header with your request to the API gateway. 

This would imply that first you need to retrieve the cookie with key `jwt`, then set header in the request - `Authorization: 'Bearer ${jwt}'`. Just like in the example below. 
```
async ({ cookies }) => {
  try {
    const jwt = cookies.get('jwt');

    const response = await axios.get('http://localhost:3011/habits', {
      headers: {
        'Authorization': `Bearer ${jwt}`
      }
    });

  } catch (error) {
    if (error.response.status == 401) {
      throw redirect(302, '/login');
    }
  }
};
```