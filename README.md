# HingeStory

A joke dating app for MapleStory Classic. Fan parody, not affiliated with Hinge or Nexon. MapleStory assets © Nexon, served by [maplestory.io](https://maplestory.io). Character lookup by [ClassicRank](https://classicrank.com) (public API, no key).

Everything is in `index.html`, hosted on GitHub Pages. Players sign in with Google; profiles, likes, matches and chat live in Firebase (project `hingestory-b77c4`, free Spark plan).

## Firebase setup
- Authentication: Google sign-in on; `sammicodespuds.github.io` in Authorized domains.
- Firestore: paste `firestore.rules` into Firestore Database > Rules and Publish whenever it changes.
- Reports from players land in the `reports` collection (visible only in the Firebase console).

## Local testing
`firebase emulators:start --only auth,firestore`, serve this folder on `localhost`, and open `index.html?emu=1&as=<name>`.
