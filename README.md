# Firework Show

Tap the night sky to set off fireworks that wake the stars. A multiplayer starter game for little kids (ages 2 to 5) from [Multiplayer Agent](https://multiplayeragent.com): 2D, drop-in, 1–8 players, with animal buddies that help when your child plays alone.

![Firework Show](poster.jpg)

## Who it is for

Children aged 2 to 5, on a phone or tablet, with a grown-up or a sibling on a second device (in the same room or far away). Nothing to read, nothing to lose, no timer and no score. It collects nothing: no names, no chat, no scores, no logins.

## How it plays

Your child taps the sky to launch a firework or drags for a sparkler trail; every burst wakes a sleepy star, and when the star picture is finished it comes alive with a grand finale. No reading needed, nothing to lose.

Each player is an animal with its own colour (Red Fox, Blue Bunny, ...) and sees everyone else's animal holding a sparkler where their finger is. The fireworks come in rings, chrysanthemums, willows, hearts, stars, smiley faces and spirals. The pictures are a bear, a sailboat, a kite, a fish, a butterfly and a crown, then a new one starts by itself.

**Controls:** Tap or drag with one finger (or several); the mouse works too. The 🔊 button turns the sound off.

## Make it yours in the Game Builder

Open the [Game Builder](https://multiplayeragent.com), choose **Start from a starter game** and pick Firework Show. It opens as version 1 in your studio, ready to play and publish. Then ask for changes, for example:

- Make the star pictures dinosaurs instead
- Add purple sparkles, my child's favourite colour
- Make the grand finale last longer, with a drum roll

## Run it yourself

1. Get a free publishable key (`pk_…`) at [multiplayeragent.com](https://multiplayeragent.com).
2. In `index.html`, put it in place of `pk_REPLACE_ME` in the `MP_CONNECT` block.
3. Open `index.html` in a browser. No build step and no server needed.

Without a key it still runs, offline with the animal buddies.

## How it is built

- One `index.html`. The comment at the top of the script maps the code and explains the multiplayer.
- The star pictures are data (`PICTURES`: points and lines), so adding one is a few lines.
- **Bots:** Animal buddies on the hill launch a firework now and then and leave the stars to your child.
- **Live sync:** You see each other's animal and every firework, in your colours, at once.
- **Host-run rounds:** One player's browser keeps the star picture; if it leaves, the next takes over with the same stars awake.
- `?attract` runs it offline with the buddies only. The preview video is recorded from it.

## License

MIT.
