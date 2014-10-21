You're able to compose hapi servers via a manifest. By default we only create one server. [Checkout the hapi docs](http://hapijs.com/api#packcomposemanifest-options-callback) to get all the details.

### Two servers requires a little more thought

If your web and api servers are hosted on different domains (or ports) you'll need to setup [CORS](http://www.w3.org/TR/cors/) if you want your web app to communicate with the api. Don't worry hapi supports CORS via some [server options](http://hapijs.com/api#server-options).

### Deeper into the rabbit hole

Get a little more insight and read [Walmart Mobile node.js Setup](https://gist.github.com/hueniverse/7686452).

### Use the Force

I hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.