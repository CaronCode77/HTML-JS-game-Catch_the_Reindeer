# Catch the Reindeer

**Catch the Reindeer** is a Christmas story and flying game made with HTML, CSS, and JavaScript. The game is contained in the single file [Catch the Reindeer.html](./Catch%20the%20Reindeer.html); it has no build step or required downloads, and can be played without an internet connection.

## The story

Choose **GIRL** or **BOY**, enter your name, and wake up to jingling bells. You spot reindeer flying past your window, head outside, and meet Santa, who asks, “Hey kid, can you help me get my reindeer back?”

- Say **NO** and Santa gets sad. The story ends with a **RESTART** button.
- Say **YES** and a magical mini sled appears. Fly through the snowy city to catch all nine reindeer, one at a time, from easiest to hardest: **Dasher, Dancer, Prancer, Vixen, Cupid, Comet, Donner, Blitzen, and Rudolph**.

Each reindeer has a different trick: Dancer twirls, Prancer bounces, Vixen flickers out of sight, Cupid drops hearts for bonus points, Comet dashes away, Donner makes storm clouds, and Blitzen zaps and teleports. Rudolph brings darkness to the city; follow his glowing red nose. Caught reindeer share a funny line and fly behind your sled.

After catching them all, return to find Santa missing. Search the city and discover him at a Winter Market buying carrots. Santa says you can keep the sled, then he and the reindeer disappear with a *POOF*. Fly home at sunrise, where Mom is making pancakes.

## Gameplay

- The **Santa-Meter** ranges from “Freezing” to “On Fire!” while you search; snowmen point the way.
- Hold **Space** for turbo. Collect candy canes to refill it.
- The tougher reindeer tire and slow down if you chase them long enough, so you can always catch them. The only way to lose is to answer **NO** to Santa.
- Collect presents, watch the timer, earn a star rating, and try to beat your saved best time.
- Jingle Bells music and sound effects play during the game. Use the sound button in the top corner or press **M** to mute or unmute.

## Controls

| Action | Keyboard | Touchscreen |
| --- | --- | --- |
| Fly | Arrow keys or **W A S D** | Drag on the left side of the screen |
| Turbo | Hold **Space** | Tap and hold **TURBO** |
| Pause | **P** (or **Escape**) | Use the on-screen pause button |
| Mute/unmute | **M** or the sound button | Tap the sound button |

## Run in GitHub Codespaces

1. Open this repository in a Codespace.
2. In the Codespace terminal, start a local web server:

   ```sh
   python3 -m http.server 8000
   ```

3. Open the **Ports** tab, find port **8000**, and select **Open in Browser**. If prompted, make the port visible to your browser.
4. On the directory page, select **Catch the Reindeer.html** to start the game.

Stop the server with **Ctrl+C** in the terminal when you are finished. The server runs locally in the Codespace; the game does not need internet access.

## Run locally

Download or clone the repository, then double-click **Catch the Reindeer.html** (or open it from your browser). No installation, build, or local server is required.

The game generates its music and sound effects in the browser. It also requests Google Fonts for its typefaces when internet is available; if offline, the game still works and uses its built-in system-font fallbacks. Your name, mute preference, and best time are saved in the browser on that device.
