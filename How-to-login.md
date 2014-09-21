When you post a `username` and `password` to `/login` successfully, you'll get a response like this:

```json
{
  _id: "541f0d498f4c24020045d2b1",
  username: "root",
  key: "b6646029-9ebd-45b0-b960-9c858347243a",
  time: "2014-09-21T17:39:21.344Z"
}
```

Now you can use your `username` and that `key` property to authenticate requests using basic auth.