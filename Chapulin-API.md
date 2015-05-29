
I was working a short wiki for how to configure the frontend CRUD (the way we talked in the car). In the process, I found out this won't work because their API blocks CORS requests. If we talked to them and had them change stuff, it's possible we could get it working in time ... but instead we can just go through our server. It's not much harder and allows us better control anyway.

So all the API requests will do this:

```
  FRONTEND VIA CRUD ---> OUR API (written in CRUD) ---> CHAPULIN API  ---> BACK TO OUR SERVER --> BACK TO FRONTEND 
```

SO......... I made a bunch of changes to a branch of Chapulin to make this work for one of the API calls. It should be really easy to mimic the rest. The branch is [here](https://github.com/oak-financial/dashboard/tree/connectapi).

Important things to understand in the change:

## Configure Crud Frontend

Crud is configured [here](https://github.com/oak-financial/dashboard/blob/connectapi/app/frontend/router.js#L20).

For the getData and getError: with our APIs, we usually respond like this if we'd be querying for customers. 

```js
{ error: apiErrorOrNull, data: [ /* array of customers */ ] }
```

But they do like this:

```js
{
  errors: [ /* array or any errors */ ],
  Customers: [ /* array of customers */ ]
}
```

So the only way we know if there is an error is if the error array is non empty. So that's why the getError function is as it is. The get Data function would be nice to return the customers on a customer query, etc, but CRUD was not build to handle that. So we just return the full datum.

This way, you'd get this:

```js
crud('/customers').read(function(e, d) {
  // e is null or the array of errors
  // d is the full response from their api
  // d.Customers is an array of customers.
})
```

## Logging in

I provided a sample of frontend code to login [here](https://github.com/oak-financial/dashboard/blob/connectapi/app/frontend/pages/manageUsers/main.js#L14). Should be pretty self explanatory. `e` would be any errors and `d` is `true` if login is successful.

## Create API Routes on Our Server

For this whole thing to work, we need to create api routes on our server that mimic theirs, send the data to them, and then retrieve the response. I made an example for the users resource [here](https://github.com/oak-financial/dashboard/blob/connectapi/app/backend/api/resources/users.js#L13).

> The `tools.chapulinAPI` function ends up streaming the response back, so any `.pipe()` afterwards would not get called. I did this for efficiency, since we don't need to parse the JSON on our server just to send it to the frontend to parse again. I don't see any reason why we'd need to do a `.pipe()` afterward. Just a heads up.

> The `tools.chapulinAPI` function will make sure the user is logged in. If not, it will respond with an error.

You can see a sample of me using this [here](https://github.com/oak-financial/dashboard/blob/connectapi/app/frontend/pages/manageUsers/main.js#L23).

## How to tell if user is logged in

I know you were working on the two different shells yesterday (logged in, logged out). I put some notes [here](https://github.com/oak-financial/dashboard/blob/connectapi/server.js#L52) to explain how it would be done now.
