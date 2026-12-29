# InkbirdLink

Shows Inkbird IBT-4XS temperatures on another phone over the internet. No own server. Personal project, not affiliated with INKBIRD.

- Grill phone: Chrome on Android, near the thermometer, plugged in, screen on. Close the Inkbird app first.
- Your phone: open the same address, type the code.
- "Try with made-up temperatures" shows made-up temperatures without the thermometer.

The page must be opened from an https address, because Chrome allows Bluetooth only there.
The two phones find each other over public Nostr relays (Trystero, MIT) and then talk directly over WebRTC.
Optional alerts go through ntfy.sh.
