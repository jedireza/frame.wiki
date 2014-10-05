You're able to compose hapi servers via a manifest. To help demonstrate this, the manifest Frame comes with composes a web server and api server. [Checkout the hapi docs](http://hapijs.com/api#packcomposemanifest-options-callback) to get a full understanding.

### One server works too

You don't have to ship your app with separate web and api servers. You could change the manifest and have your api and web plugins in one server. Heroku for example doesn't let you bind to more than one port for each app, so in that case it might be good to have only one server.

### Two servers requires some thought

If your web and api servers are hosted on different domains (or ports) you'll need to setup [CORS](http://www.w3.org/TR/cors/). Don't worry hapi supports CORS via some [server options](http://hapijs.com/api#server-options).

### Deeper into the rabbit hole

Get a little more insight and read [Walmart Mobile node.js Setup](https://gist.github.com/hueniverse/7686452).

### Use the Force

I hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.