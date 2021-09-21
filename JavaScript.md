```js
const { Gtuber } = imports.gi;

let client = new Gtuber.Client();
let info;

try {
  info = client.fetch_media_info("https://www.example.com/video?v=123", null);
} catch(err) {
  logError(err);
}

if (info) {
  let streams = info.get_streams();

  log(`TITLE: ${info.title}`);
  log(`DURATION: ${info.duration}\n`);

  for(let stream of streams) {
    const [success, vcodec, acodec] = stream.get_codecs();
    if(success) {
      log("VIDEO CODEC: " + vcodec);
      log("AUDIO CODEC: " + acodec);
    }
    log(`RESOLUTION: ${stream.width}x${stream.height}@${stream.fps}`);
    log(`URI: ${stream.uri}\n`);
  }
}
```