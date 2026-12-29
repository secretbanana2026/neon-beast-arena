# RiftRun: Beastbound

A no-install, single-page arena survival game for desktop and mobile browsers.

## Run it

Open `index.html` in a recent browser. If local password hashing is unavailable from a `file://` URL, serve this folder from localhost:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Controls

- Desktop: WASD or arrow keys to move; Space or click the arena to strike.
- Mobile: use the on-screen direction pad and Strike button.
- Music: the original, synthesized pop-style instrumental starts when a run begins. Use the Music button to toggle it; the setting is remembered in this browser.

Create a player with a username and password. Saves are stored in that browser's local storage and do not sync to another device. This prototype does not have server-side accounts, password recovery, or online multiplayer; use a made-up password.

The beast roster unlocks as you reach each level: Voltiger at 0, Emberclaw at 4, NovaHorn at 9, Prismfang at 10, Duskwing at 20, Ironmaw at 30, Tidebyte at 40, Thornback at 50, Frostflare at 60, Stormpelt at 70, Voidclaw at 80, Starforge at 90, and Riftwarden at 100. Your best level is saved immediately, even before a run ends. The side panel shows the next unlock and lets you scroll through the full roster.

The game music is generated with the browser's Web Audio API and does not include third-party song recordings.
