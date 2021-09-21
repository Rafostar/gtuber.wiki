```py
import gi
gi.require_version('Gtuber', '0.0')
from gi.repository import GLib, Gtuber

client = Gtuber.Client()
info = None

try:
    info = client.fetch_media_info("https://www.example.com/video?v=123", None)
except GLib.Error as err:
    print(err.message)

if info:
    streams = info.get_streams()

    print("TITLE: {}".format(info.props.title))
    print("DURATION: {}\n".format(info.props.duration))

    for stream in streams:
        [success, vcodec, acodec] = stream.get_codecs()
        if success:
            print("VIDEO CODEC: {}".format(vcodec))
            print("AUDIO CODEC: {}".format(acodec))

        print("RESOLUTION: {}x{}@{}".format(stream.props.width, stream.props.height, stream.props.fps))
        print("URI: {}\n".format(stream.props.uri))
```