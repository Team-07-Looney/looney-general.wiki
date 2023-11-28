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