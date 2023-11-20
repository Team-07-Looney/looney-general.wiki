The following file has been created simultaneously with the creation of the authentication for the system. The documentation is based on a tutorial that will be linked below.

# Directory
The authentication needs to be created within the API Gateway. In project looney, the directory for this is `backend/api-gateway`.

# Packages
In order for the authentication to be created we'll be using (alongside express which is a given at this point) the following npm packages:
* `morgan` -  HTTP request logger middleware for Node.js. It helps log requests made to your server, providing details such as request method, status code, response time, and more
* `cors` - configure the server to allow or restrict cross-origin requests based on defined policies, like specifying which origins are permitted, which HTTP methods are allowed, and what headers can be exposed or allowed in requests.

