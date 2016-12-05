The NMedia API provides a desktop-independent, universal and safe way for handle media elements like playing audio or video.

## API Reference ##

### NMediaPlayFreedesktopSound ###

```
@[NoThrows]
any NMediaPlayFreedesktopSound(string sound_name);
```

Plays (but **not** waits for) a sound with the name `sound_name` in the current sound theme. `sound_name` should be one in the [Freedesktop Sound Theme Naming spec](http://0pointer.de/public/sound-naming-spec.html).

The backend is not required to play any sound (specially when the users mutes the audio) and the volume is not software-configurable.

For example:

```javascript
NMediaPlayFreedesktopSound("desktop-screen-lock"); // See http://0pointer.de/public/sound-naming-spec.html
```
