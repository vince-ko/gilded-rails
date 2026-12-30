# Online play (two phones)

The game saves each online game in a free Firebase Realtime Database. Only the phone whose turn it is writes; the other phone checks every few seconds and loads the new position.

## One-time setup
1. Go to console.firebase.google.com, sign in, and create a project (no Google Analytics needed).
2. Build > Realtime Database > Create database. Pick a location (United States is fine), then start in **Test mode**.
3. Open the **Rules** tab, replace everything with the block below, and press **Publish**. (Test mode rules expire after about 30 days, so do this step.)
4. Copy the database address from the top of the **Data** tab. It looks like `https://something-default-rtdb.firebaseio.com` or `https://something-default-rtdb.europe-west1.firebasedatabase.app`.
5. Open `fb-config.js` in this repository, paste the address between the quotes, and commit.
6. Reopen the game. An **Online** button appears on the start screen. Tap **Test the connection** to check it.

```
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": true,
        ".write": true,
        "s": { ".validate": "newData.isString() && newData.val().length < 400000" }
      }
    }
  }
}
```

## Playing
- One player taps Online, then Create online game, and sends the invite (a link with a 5-letter code).
- The other player opens the link, picks their profile, and taps Join game.
- Take turns whenever. The game is saved online after every move, so either phone can close the app and come back later. Tap Resume game, or enter the code again.
- Up to 2 bots can join a two-player online game. Whoever moved last plays the bots; if that phone goes quiet, the other phone takes over after about 25 seconds.

## Good to know
- Rooms are only reachable with their code, but the database itself is open to anyone who has the address, and the address is in this public repository. That is fine for a casual game between friends. Do not store anything private in it.
- Each phone downloads the whole game state, including the other player's hidden cards. The screen never shows them.
- Both phones need the same version of the game. If one says "different version", refresh the page on both.
- There are no push notifications. Use the Nudge button to text the other player.
