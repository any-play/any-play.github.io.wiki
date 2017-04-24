```
└── PluginName
    ├── Channel 1
    │   ├── Live IPTV
    │   ├── Show 1
    │   │   ├── Season 1
    │   │   │   ├── S01E01
    │   │   │   └── S01E02
    │   │   └── Season 2
    │   │       ├── S02E01
    │   │       └── S02E02
    │   └── Show 2
    │       ├── ...
    └── Channel 2
    │   ├── Live IPTV
    │   ├── Show...
```

<details>
  <summary>Template</summary>

```js
const API = 'https://...'
const CDN = 'https://...'
const app = new AnyPlay.Plugin('name')

/* Uncomment if you need to provide settings for the plugin

if (!storage.username) storage.username = ''
if (!storage.password) storage.password = ''

app.settings = [
  {name: 'username', type: 'email', label: 'E-mail', defaultValue: '', get value(){ return storage.username }},
  {name: 'password', type: 'password', label: 'Password', defaultValue: '', get value(){ return storage.password }},
]

app.updateSettings = formdata => {
  const username = formdata.get('username')
  const passowrd = formdata.get('password')

  // Bail early
  if (!passowrd) return

  // Login to the service provider
  return fetch('https://example.com/auth/login', {
    method: 'POST',
    body: formdata
  })
  .then(res => res.json())
  .then(json => {
    // Store username and credentials in storage 
    if (json.success) {
      storage.username = username
      storage.token = json.token
    }
  })
}
*/



// Returns all channels avalible when requesting the root of the plugin
app.route('/', function* () {
  const res = yield fetch(`${API}/channels`)
  const channels = yield res.json()
  const title = 'All animals channels'

  // Reformat the response to something AnyPlay can understand
  const links = channels.map(channel => ({
    src: '/' + channel.id,    // Always start with /
    title: channel.title,     // Title 
    poster: channel.poster,   // Thumbnail, poster
    description: channel.desc // Description
  }))

  return {links, title}
})



// Returns all shows avalible when entering a channel
app.route('/:channel', function* (params) {
  const res = yield fetch(`${API}/shows?channel=${params.channel}`)
  const shows = yield res.json()
  const title = 'All cat shows'

  // Reformat shows to something AnyPlay can understand
  const links = shows.map(show => ({
    src: `/${params.channel}/${show.id}`,
    title: show.title,
    poster: show.poster,
    description: show.desc
  }))

  /* if you have a live IPTV channel then here would be a good place to add it
  links.unshift({
    src: `/${params.channel}/live`,
    title: 'Live TV',
    poster: poster,
    description: desc
  })
  */
 
  return {links, title}
})



/* Uncomment if you have some live IPTV channel
// Returns the video property for a live IPTV channel
app.route('/:channel/live', function* (params) {
  const res = yield fetch(`${API}/live?channel=${params.channel}`)
  const json = yield res.json()
  const title = 'CNN Live TV'

  // Return a video property will make the app show a media player
  return {
    title,
    video: {
      poster: json.poster,
      source: [
        {src: json.hls, type: 'application/mpegURL'}
      ]
    }
  }
})
*/



// Returns all seasons avalible from a channel
app.route('/:channel/:show', function* (params) {
  const res = yield fetch(`${API}/seasons?show=${params.show}`)
  const seasons = yield res.json()
  const title = 'All puss in boots seasons'

  // Reformat seasons to something AnyPlay can understand
  const links = seasons.map(season => ({
    src: `/${params.channel}/${params.show}/${season.id}`,
    title: season.title,
    poster: season.poster,
    description: season.desc
  }))
 
  return {links, title}
})



// Returns all episodes from one season
app.route('/:channel/:show/:season', function* (params) {
  const res = yield fetch(`${API}/episodes?season=${params.season}`)
  const episodes = yield res.json()
  const title = `All puss in boots episodes from season ${params.season}`

  // Reformat seasons to something AnyPlay can understand
  const links = episodes.map(episode => ({
    src: `/${params.channel}/${params.show}/${params.season}/${episode.id}`,
    title: episode.title,
    poster: episode.poster,
    description: episode.desc
  }))
 
  return {links, title}
})



// Plays the video from one episode
app.route('/:channel/:show/:season/:episode', function* (params) {
  const res = yield fetch(`${API}/episodes/${params.episode}`)
  const episode = yield res.json()
  const title = `Puss in boots S02E14`

  return {
    title,
    video: {
      poster: episode.poster,
      source: [
        {src: episode.hls, type: 'application/mpegURL'}
      ]
    }
  }
})
```
</details>