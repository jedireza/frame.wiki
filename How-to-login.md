When you POST a `username` and `password` to `/login` successfully, you'll get a response like this:

```json
{
  "_id": "541f0d498f4c24020045d2b1",
  "username": "root",
  "key": "b6646029-9ebd-45b0-b960-9c858347243a",
  "time": "2014-09-21T17:39:21.344Z"
}
```

Now you can use your `username` and the `key` property from the response to authenticate future requests. By default Frame uses basic authentication.

_For more details on how basic authentication works see [this wikipedia page](http://en.wikipedia.org/wiki/Basic_access_authentication)._

Using Postman, I choose the "Basic Auth" tab and enter my `username` in the username field and the `key` in the password field, then click the `Refresh headers` button to save that header. Now future requests will use basic authentication.

[[images/how-to-login.png]]

### Use the Force

I hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.