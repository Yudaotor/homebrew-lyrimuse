# homebrew-lyrimuse

Homebrew Cask tap for [Lyrimuse](https://github.com/Yudaotor/lyrimuse), a macOS
menu-bar app that shows real-time, word-synced desktop lyrics for Apple Music,
Spotify, Amazon Music, YouTube Music and many other players.

```bash
brew install --cask yudaotor/lyrimuse/lyrimuse
```

That one command adds this tap and trusts only the Lyrimuse cask.

Releases are signed with the project's own certificate, not an Apple Developer
ID. See the [main repo's README](https://github.com/Yudaotor/lyrimuse#readme)
for details.
Installing via this tap clears the one-time Gatekeeper quarantine
automatically, so the app opens with no "unidentified developer" prompt and
there's no manual step after `brew install` finishes.
