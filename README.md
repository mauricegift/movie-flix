# MovieFlix releases and updates

This public repository is the official MovieFlix Android **release and update-feed repository**. It hosts the public update manifest (`movieflix.json`) and APK assets attached to GitHub Releases. Application source code is maintained separately in a private repository.

## Download MovieFlix

Visit the official website at [movieflix.gifted.co.ke](https://movieflix.gifted.co.ke), or download the latest stable APK from [GitHub Releases](https://github.com/mauricegift/movie-flix/releases/latest). 

## Screenshots

<p align="center">
  <table>
    <tr>
      <td align="center"><img src="assets/framed/home.png" width="240" alt="Home" /><br /><sub><b>Home</b></sub></td>
      <td align="center"><img src="assets/framed/menu.png" width="240" alt="Browse Menu" /><br /><sub><b>Browse Menu</b></sub></td>
      <td align="center"><img src="assets/framed/movie_details.png" width="240" alt="Movie Details" /><br /><sub><b>Movie Details</b></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/framed/download_quality.png" width="240" alt="Download Quality" /><br /><sub><b>Download Quality</b></sub></td>
      <td align="center"><img src="assets/framed/football.png" width="240" alt="Football" /><br /><sub><b>Football</b></sub></td>
      <td align="center"><img src="assets/framed/sport_stream.png" width="240" alt="Sport Stream" /><br /><sub><b>Sport Stream</b></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/framed/music.png" width="240" alt="Music" /><br /><sub><b>Music</b></sub></td>
      <td align="center"><img src="assets/framed/novels.png" width="240" alt="Novels" /><br /><sub><b>Novels</b></sub></td>
      <td align="center"><img src="assets/framed/downloads.png" width="240" alt="Downloads" /><br /><sub><b>Downloads</b></sub></td>
    </tr>
  </table>
</p>

## Update manifest

`movieflix.json` is read by the Android app’s update checker. Its current schema is:

```json
{
  "latestVersion": "1.0.3",
  "minimumVersion": "1.0.0",
  "forceUpdate": false,
  "message": "MovieFlix 1.0.3: More reliable sports streams with match search and sorting, live-football alerts, improved downloads with multi-episode selection and next-episode playback, bulk phone saving with optional subtitle export, and refined audio-dub, offline playback, privacy, and cache controls.",
  "downloadUrl": "https://github.com/mauricegift/movie-flix/releases/latest/download/movieflix-v1.0.3.apk"
}
```

For a release, publish a signed APK as a GitHub Release asset named `movieflix-vX.Y.Z.apk`, then set `latestVersion`, `minimumVersion` (normally unchanged), `message`, and `downloadUrl` in `movieflix.json`. App builds must increment both `versionName` and `versionCode`; Android’s updater rejects equal or lower build codes.

## Maintainer and contact

**Maurice Gift**  
Email: [maurice@gifted.co.ke](mailto:maurice@gifted.co.ke)  
GitHub: [github.com/mauricegift](https://github.com/mauricegift)  
Telegram: [t.me/mauricegift](https://t.me/mauricegift)  
WhatsApp Channel: [Join MovieFlix updates](https://whatsapp.com/channel/0029VbCpYtZLtOj5LDuj7Q1p)

This repository is for app distribution and update metadata only. MovieFlix depends on upstream services; availability and compatibility may change.
