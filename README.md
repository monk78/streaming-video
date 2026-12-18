# Streaming Video

A Twitch-style live streaming app. Users sign in with Google, create streams, and broadcast to them from OBS. Viewers watch the stream live in the browser.

![React](https://img.shields.io/badge/React-Redux-764ABC)
![Node](https://img.shields.io/badge/Node-node--media--server-339933)
![json-server](https://img.shields.io/badge/API-json--server-lightgrey)

## Architecture

The project has three separate parts, and each one runs on its own:

```mermaid
flowchart LR
    OBS[OBS Studio] -- RTMP :1935 --> RTMP[rtmpserver<br/>node-media-server]
    RTMP -- HTTP-FLV :8000 --> Client[client<br/>React + Redux]
    Client -- REST :3001 --> API[api<br/>json-server + db.json]
    Client -- OAuth --> Google[Google Sign-In]
```

| Folder | What it is | Port |
|---|---|---|
| `client/` | React front end: list streams, create, edit and delete them, and watch | 3000 |
| `api/` | `json-server` REST API that stores stream records in `db.json` | 3001 |
| `rtmpserver/` | `node-media-server` that receives RTMP from OBS and serves it as HTTP-FLV | 1935 (RTMP), 8000 (HTTP) |

## Features

- **Google sign-in** through `gapi.auth2`. The signed-in user's ID is stored in Redux.
- **CRUD for streams.** Signed-in users can create streams. Only a stream's owner sees its Edit and Delete buttons.
- **Forms** built with `redux-form`, with validation.
- **Delete confirmation** in a modal that is rendered through a React portal into the `#modal` element in `public/index.html`.
- **Live playback** with `flv.js` from `http://localhost:8000/live/<streamId>.flv`.
- **Routing** with `react-router-dom` and a shared `history` object, so actions can redirect after create, edit or delete.

## Client structure

```
client/src/
├── apis/streams.js          # Axios instance → http://localhost:3001
├── actions/                 # signIn/signOut, create/fetch/edit/deleteStream (redux-thunk)
├── reducers/
│   ├── authReducer.js       # isSignedIn, userId
│   └── streamReducer.js     # Streams stored as an object keyed by ID (lodash mapKeys/omit)
├── components/
│   ├── App.js               # Routes: /, /streams/new, /streams/edit/:id, /streams/delete/:id, /streams/:id
│   ├── Header.js, GoogleAuth.js, Modal.js
│   └── streams/             # StreamList, StreamCreate, StreamEdit, StreamDelete, StreamShow, StreamForm
└── history.js
```

## Getting started

Requirements: Node.js and npm, plus [OBS Studio](https://obsproject.com/) to broadcast.

Start each part in its own terminal:

```bash
# 1. REST API
cd api && npm install && npm start            # http://localhost:3001/streams

# 2. RTMP media server
cd rtmpserver && npm install && npm start     # rtmp://localhost/live, http://localhost:8000

# 3. React client
cd client && npm install && npm start         # http://localhost:3000
```

### Broadcast from OBS

1. In the app, sign in and create a stream. Note its ID from the URL, for example `/streams/36`.
2. In OBS, go to **Settings → Stream** and set:
   - **Service:** Custom
   - **Server:** `rtmp://localhost/live`
   - **Stream key:** the stream ID, for example `36`
3. Click **Start Streaming**, then open the stream in the app.

## Notes

- **Google sign-in needs updating.** The app uses the `gapi.auth2` Google Sign-In library, which Google has deprecated, so sign-in will probably fail with new OAuth client IDs. You'll need to move it to [Google Identity Services](https://developers.google.com/identity/gsi/web). Also put your own OAuth client ID in `client/src/components/GoogleAuth.js`.
- **`node_modules` is committed** in `api/` and `rtmpserver/`. Running `npm install` works anyway, but you can safely delete those folders and add them to `.gitignore`.
- The app is set up for local development only. The URLs point to `localhost`, and `db.json` holds sample data.

## Built with

React 16.8, Redux, Redux Thunk, Redux Form, React Router 5, Axios, Lodash, flv.js, Semantic UI, json-server and node-media-server.
