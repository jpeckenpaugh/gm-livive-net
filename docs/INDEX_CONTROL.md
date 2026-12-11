# INDEX control bridge

Gem Miner publishes a small control surface from GDScript through
`JavaScriptBridge`, so it works in the normal Web export without a custom HTML
shell or a post-export wrapper.

```js
window.gemminer = {
  version: 1,
  control: {
    getState(),   // plain object snapshot of the board
    startDemo(),  // scripted rotate + safe-cell probing loop
    stopDemo(),   // returns whether the demo was running
    restart(),    // reset the current board
  },
};
```

## Demo

`startDemo()` runs a deterministic-ish loop at roughly one action every 0.55 s:

- rotate the geode a quarter turn every eight steps;
- otherwise left-click an unresolved cell on the visible face, preferring
  face-local zero cells once gems are populated;
- stop automatically on win or loss.

Any real keyboard, mouse-button, or screen-touch input stops the demo
immediately. The demo calls the game's own click/rotate functions directly, so
it never generates input events that would stop itself.

## State

`getState()` reads `window.__gmState`, which GDScript refreshes four times a
second (and immediately after a control action). Key fields:

`demo`, `game_over`, `game_won`, `difficulty`, `strikes`, `max_strikes`,
`face`, `face_name`, `score`, `gems_staked`, `gems_cracked`, `gems_total`,
`rock_excavated`, `rock_total`, `misplaced_marks`, `resolved_cells`,
`total_cells`, `faces_complete`, `surveyed_faces`.

## Events

`window` receives `CustomEvent("gemminer:event")` with
`detail = { v: 1, type, ...state }`:

| type | meaning |
|---|---|
| `turn` | an excavation changed the board |
| `score` | staked/cracked gem count changed |
| `state` | visible face changed, demo started/stopped, restart |
| `win` | board completed |
| `lose` | strike limit reached |

## Notes

- The bridge is guarded by `OS.has_feature("web")`; desktop and headless test
  runs never touch `JavaScriptBridge`.
- Haptics/audio feedback are not exposed; only the state/events above.
- The browser export still works with no INDEX present.
