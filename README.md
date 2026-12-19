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

Create a player with a username and password. Saves are stored in that browser's local storage and do not sync to another device. This prototype does not have server-side accounts, password recovery, or online multiplayer; use a made-up password.

The original beasts are Voltiger (available immediately), Emberclaw (unlock at level 4), NovaHorn (level 9), then Prismfang, Duskwing, Ironmaw, Tidebyte, Thornback, Frostflare, Stormpelt, Voidclaw, Starforge, and Riftwarden (level 100). Clear arena waves to reach levels and unlock the full roster; each beast has a distinct look and battle stats.
