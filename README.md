**English** · [Русский](README.ru.md)

# SonicWave

Open an album from your [Navidrome](https://www.navidrome.org/) or Subsonic library and start a track. The mini-player stays on screen while you browse. Tap it to open the full player, then check what plays next.

<p align="center">
<img src="docs/preview/browse.png" width="32%" alt="Browse albums with the mini-player open">
<img src="docs/preview/playback.png" width="32%" alt="Full player with playback controls and favorite button">
<img src="docs/preview/queue.png" width="32%" alt="Queue with the current track and seven more songs">
</p>

*The web app running with a fictional library and a silent test track. SonicWave also runs on iOS and Android.*

You need a server, a music library and an account. Your music stays on your own server. The Express service in this repository forwards browser requests to it.

## Run locally

Install [Bun](https://bun.sh/) and a Node.js version compatible with Expo SDK 54.
Use a trusted network and a test account while developing. The shell commands
below assume a POSIX environment.

```sh
git clone https://github.com/gulldan/subsonic-player.git
cd subsonic-player
bun install
```

| Target | Start from the project root | Connection |
| --- | --- | --- |
| iOS | `bun run start`, then press `i` for the simulator on macOS with Xcode | Device or simulator connects directly to your server |
| Android | `bun run start`, then press `a` with the Android emulator running | Device or emulator connects directly to your server |
| Web | Run `bun run server:dev` and `bun run web` in separate terminals | Metro forwards `/api/` to Express on port 5000 |

For a physical device, open the Expo development URL in a client compatible
with SDK 54. In the browser, use the URL printed by Expo (usually
`http://localhost:8081`). [Metro](metro.config.js) expects the Express proxy
at `localhost:5000`. If you change `PORT`, update the proxy target too.

At sign-in, enter the music server's base URL, username and password. Use an
address reachable from the device, or from the proxy for web. On a physical
phone, `localhost` points to the phone. After signing in, search for a track,
start playback and open the queue.

**Account storage.** The [session code](features/auth/contexts/AuthContext.tsx)
saves the server URL, username and password in Expo SecureStore on native
devices and AsyncStorage on web. The web store is accessible to the browser.
The client uses Subsonic token and salt authentication and can retry over HTTP
if HTTPS fails. Use a trusted server and network. Keep the development proxy
private and avoid shared browser profiles.

## Features and limits

- Browse albums, artists, genres and playlists. The home screen shows random,
  recent and frequently played albums. Search by artist, album or track.
- Seek, shuffle, repeat one track or the whole queue, reorder or remove tracks,
  and use the full-screen or mini-player. Mobile playback supports background audio.
- Star tracks, albums and artists, save bookmarks, create or delete playlists,
  share links, listen to radio stations and report plays to the server.
  Library scans and sharing depend on server permissions.
- Switch between English, Japanese and Russian.

The [API review](API_REVIEW.md) dated 20 February 2026 covers 57
[Navidrome endpoints](https://www.navidrome.org/docs/developers/subsonic-api/).
The [client](shared/api/subsonic/subsonic.ts) implemented all 57 at review time.
The review lists 23 without a corresponding screen or user action, including
downloads and lyrics.

## Code map

| Area | Where to look |
| --- | --- |
| Routes | [app/](app/) contains Expo Router 6 entry points |
| Screens and behavior | [features/](features/) groups authentication, home, library, player, search and settings |
| Shared code | [shared/](shared/) contains the API client, TanStack Query 5, UI components, theme and translations |
| Browser requests | [server/routes.ts](server/routes.ts) forwards requests to Subsonic through Express 5 |
| Build and checks | [scripts/](scripts/) contains packaging, duplicate code and coverage checks |

The project uses strict TypeScript, Expo 54, React Native 0.81, React Native Web,
`expo-audio` and Reanimated 4. Routes delegate to features. Shared modules
stay independent of screens. See [architecture rules](AGENTS.md) for import
boundaries and exceptions. Aliases `@/*` and `@shared/*` resolve to the repository
root and `shared/`, respectively.

## Checks

I [configured Playwright to compare screenshots and Lighthouse to test the exported web app](https://github.com/gulldan/subsonic-player/commit/00c856ada4a1a688ef8fb0cfc5a5b4de9caaa289).

```sh
bun run check
bun test --reporter=dot
```

- `bun run check` runs Biome, TypeScript and the duplicate-code check.
  [Git hooks](lefthook.yml) run `biome:fix` and `typecheck` before commit
  and `verify` before push.
- `bun run verify` adds checks for unused code (`knip`), dependencies between
  layers (`depcruise`) and package advisories (`audit`).
- `bun run verify:full` also runs `check:coverage` (80% lines and functions),
  `e2e` (Playwright), `a11y` (axe), `size` and `perf` (Lighthouse).
  [Playwright](playwright.config.ts) targets Chromium and can start Expo web.

## Builds

The [static build script](scripts/build.js) prepares Expo bundles and manifests
for iOS and Android. It uses Node.js and npm. Set a deployment hostname with
`EXPO_PUBLIC_DOMAIN` outside Replit. The script also recognizes
`REPLIT_INTERNAL_APP_DOMAIN` and `REPLIT_DEV_DOMAIN`.

```sh
bun run expo:static:build
bun run server:build
bun run server:prod
```

The Express scripts set `NODE_ENV`. `DATABASE_URL` is for the optional
`bun run db:push` PostgreSQL schema command. You can skip that step for playback.

Native builds use Expo Application Services (EAS CLI 18+). Configure your own
Expo account, project, signing credentials and application identifiers in
[app.json](app.json) before starting a remote build. [eas.json](eas.json)
defines an internal Android APK profile and a production profile.

```sh
bunx eas-cli build --platform android --profile apk
bunx eas-cli build --platform ios --profile production
```

## License

The source is visible on GitHub. The repository has no open-source license.
