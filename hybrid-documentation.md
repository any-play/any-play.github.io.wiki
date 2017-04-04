All methods available returns a promise... meaning everything is asynchronous 

app.getPlugins
----

This is a promise that resolves with an array with all the items<br>
Probably the only thing you will to know from calling this is the name
```js
app.getPlugins.then(...)

{
  ok: true,
  plugins: [
    {
      name: 'sample',
      code: '...',
      url: null,
      storage: 0.45161468771729996,
      id: 21
    }
  ]
}
```

app.postMessage(pluginName, msg)
-----

(Used internally) mostly by other all methods in this doc
It will lazy load the plugin if the plugin haven't loaded yet
```js
app.postMessage(pluginName, msg).then(...)
```

app.get(path)
-----

Request a matching route in one plugin<br>
The url must always begin with `/<pluginName>/` (this is not pre populated and must
be appended to all `src`)<br>
ex of getting the root: `app.get('/sample/')`

On the website this will reflect the path in the url bar<br>
The url can also be used to hijack/deeplink the url so you get into<br>
the app when you press such links

```js
app.get(path).then(...)

// /sample/
{
  ok: true,
  plugin: 'sample',
  data: {
    title: 'Chromecast example videos',
    links: [
      {
        src: '/big-buck-bunny',
        poster: 'https://example.com/poster.png',
        title: 'Big buck bunny animated video',
        description: '...'
      },
      {
        ...
      }
    ]
  }
}

// /sample/big-buck-bunny
{
  ok: true,
  plugin: 'sample',
  data: {
    title: 'Big buck bunny',
    video: {
      poster: 'https://example.com/poster.png',
      source: [
        {
          type: 'application/x-mpegurl',
          src: 'https://example.com/video.m3u8',
        }
        {
          ...
        }
      ]
    }
  }
}
```

app.addPlugin(code|url)
-----

Adds a new plugin to AnyPlay. The method will try to parse and see if
it matches a url, if it's then it will download the source and use that
The point of adding a url is that AnyPlay at some point will try to auto
update the plugin later

```js
app.addPlugin(code|url).then(...)
```

app.delete(pluginName)
----

Delete a plugin by its name

```js
app.delete(pluginName).then(...)
```

app.getSettings(pluginName)
----

This are supposed to be presented in a modal/dialog.
This can update anytime by the plugin itself, so don't cache this
 - name/value are what you should send back to to the plugin when you update
 - type corolates to html5 input [types][1]

```js
app.getSettings(pluginName).then(...)

{
  ok: true,
  settings: [
    {
      name: 'username',
      type: 'email',
      label: 'E-mail',
      defaultValue: '',
      value: ''
    },
    {
      name: 'password',
      type: 'password',
      label: 'Password',
      defaultValue: '',
      value: ''
    }
  ]
}
```

app.updateSettings(pluginName, settings)
----

The settings is not saved by AnyPlay, we simply pass
this along to the plugin and let them do whatever they want with it

```js
var settings = [['username', 'me@localhost'], ['password', '*****']]
app.updateSettings(pluginName, settings).then(...)
```

 
  [1]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_<input>_types