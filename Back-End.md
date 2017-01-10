
## Nginx
Nginx instructions to will be added here soon...


## Routes

### Authorization
##### /auth/login
Login route that takes `userName` and `password` parameters. Returns a web token that contains permissions and login time.

### Users
##### /users/:id
Returns single user by id.

##### /users
Returns all businesses. No authorization required.

##### /users/new
Creates a new business. Must use admin web token in the `Authorization` header. Business object should follow the schema: 
    {
      userName: '',
      password: '',
      description: '',
      category: '',
      businessName: '',
      city: '',
      state: '',
      zip: #####,
      phone: ###-###-####
    }

##### /users/update
Update a business based on id. Include the id in the body of the request, along with any properties to update. Note that after a user object saves to the database, the object will have the following schema:
     ``` bash {
         userName: '',
         password: '',
         admin: false,
         enabled: true,
         info: {
            description: '',
            category: '',
            businessName: '',
            city: '',
            state: '',
            zip: #####,
            phone: ###-###-####
         }
     }```