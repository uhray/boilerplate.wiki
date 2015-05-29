I know that I rushed through my explanations for sake of time, and that I often quickly brush over things assuming you're seeing the picture the same way I am, so I'm not sure if anything I said about crud was even helpful.

Remember there are two versions to crud. Crud was built so that the backend server can easily create an RESTful API and the frontend can easily retrieve the data from that REST API and pass it to Ractive. Both are in the same repository on Github ([here](https://github.com/uhray/crud)). 
  * [Backend Documentation](https://github.com/uhray/crud#backend) - sounds like you don't need this for them.
  * [Frontend Documentation](https://github.com/uhray/crud#frontend) - this is what you could use if you choose.

The rest of wiki this will be about the process you'll need to go through to retrieve data when you're on the frontend.

I have never used frontend-crud for a REST API that is not ours, so I'm not sure how well it will play. However, I think it should be fine. If you run into a specific issue, you can try jquery's [getJSON](http://api.jquery.com/jquery.getjson/) function ... however since we are more used to crud, I think it would be best if you get it working.

## Configuring

Crud will need to be configured correctly to work with their API. It's usually done [here](https://github.com/uhray/boilerplate/blob/master/app/frontend/router.js#L14) in the router. That configuration must happen before you do any crud calls, which shouldn't be a problem if it's the router before Director gets initialized.

Crud's configuration documentation is [here](https://github.com/uhray/crud#configure). You'll probably need to configure each option there. My guess is something link this:

```json
crud.configure({
  base: 'api.oakfinancialcorp.com',
  // idGetter: IGNORE THIS ... it won't work with their API and we don't really use this functionality anyway
  protocol: 'https://',
  credentials: true,  // I believe this is true ... if you're getting weird errors, try false
  getData: function(d) {
    return d;
  },
  getError: function(d) {
    return d && d.errors && d.errors.length ? d.errors : null;
  }
});
```

For the getData and getError: with your APIs we usually respond like this if we'd be querying for customers. 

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

So the only way we know if there is an error is if the error array is non empty. So that's why the getError function is as it is. The get Data function would be nice to return the customers on a customer query, etc, but CRUD was not build to handle that. So we just return the datum.

This way, you'd get this:

crud('/man/customers').read({ token: loginToken }, function(e, d) {
  // e is null or the array of errors
  // d is the full response from their api
  // d.Customers is an array of customers.
})


