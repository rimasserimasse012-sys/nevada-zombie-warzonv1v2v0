# THE LAST NIGHT: NEVADA ZOMBIE — UPGRADE TEST REPORT

**Build:** 1.1.1 — live 3D menu showcase  
**Base:** `THE-LAST-NIGHT-NEVADA-COOP-FIXES.zip`

## Automated verification

| Check | Result | Details |
|---|---|---|
| Static checks | PASS | JavaScript syntax, relative imports, required files, DOM IDs and Three.js entry point. |
| Logic unit tests | PASS | 16/16 tests, including party host authority, kick permission, revive validation and economy. |
| Multiplayer integration | PASS | Two real WebSocket clients; party create/join/start, roster, movement, chat relay, zombie sync (including new Toxic variant), party chat, loot, shop, host transfer and cleanup. |
| Chat relay | PASS | Party-only broadcast tested with two clients; messages are plain-text rendered in the browser. |
| ZIP integrity | PASS | Verified with `unzip -t` after packaging. |
| Menu showcase code | PASS | Uses existing survivor/zombie 3D rigs, idle animation, stage lighting and menu-only visibility. |

## Implemented in this upgrade

- Added a live 3D survivor and walker zombie showcase to the main menu, with idle animation, a lit display platform and a subtle camera movement. The showcase hides during gameplay and returns on menu exit.

- Primary menu choices: solo, create party, join party, settings.
- Server-timestamp-aligned day/night cycle and street lighting.
- First-person / third-person toggle (V), with touch camera control.
- Tactical minimap and schematic full map (M).
- Server-validated party chat with message length cap and rate limit.
- Enterable small storefronts with collision-aware door openings and basic interiors.
- More detailed procedural survivor models and role accessories.
- Six additional zombie variants with different stats and visual silhouettes.
- Existing party codes, host permissions, host kick, host transfer, economy, rewards and revive system retained.

## Known limitations — be transparent

- Characters, zombies, buildings, vehicles and weapons are still procedural low-poly Three.js assets. The reference images were used as design direction; they are not imported AAA-quality scanned models.
- The large multi-storey buildings are exterior structures and are not fully enterable. The smaller storefronts are enterable.
- Vehicles are environmental props and are not drivable in this build.
- Zombie variants share the existing navigation/attack controller; they have different stats and appearance, but not every named variant has a fully unique special ability.
- The map screen is a schematic 2D map, not a high-resolution satellite/cartographic map.
- Automated tests do not replace a real visual test on multiple physical devices. Third-person camera feel, lighting appearance and mobile touch layout should still be checked in Chrome on desktop and Android.
- Browser startup requires internet access to load Three.js from the CDN in the current architecture.

## Deployment

```bash
npm start
```

Open the hosted public URL in a browser. No desktop game client or engine installation is required.


## Verification note

Automated static, logic and two-client WebSocket tests were run for this build and passed. A full visual browser playthrough was not completed in this environment; the new menu scene should still be visually checked in Chrome on desktop and Android.
