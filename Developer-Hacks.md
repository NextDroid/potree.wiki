# Intro

At times, it can be helpful to use POTree in a manner different than our clients, so we can hack it via Chrome DevTools console and local overrides.  Some of these may become client features once we have sufficient time to properly design and implement them.  Others will only be accessible via hacks.  This wiki serves to document various hacks developers have found useful.

# Console UI Hacks
(make sure your javascript context is set to `potree-viewer`
* Change playback speed
  * `animationEngine.playbackRate={rate multiplier}`
  * Default =`1.0`
  * Note: `2.0` is 2x real-time speed (fast-forward), `0.5` is 1/2 real-time speed (slow-motion)

* Adjust POTree point budget to anything you want
  * `Potree.pointBudget={point budget}`
  * Default = `1000000`
  * Note: Can use this to push the budget past the 10M point limit or to set it easily to a specific value

* Disable/Enable camera tracking with host vehicle
  * `window.updateCamera={0=disable, 1=enable}`
  * Default = `1`
  * Note: Once re-enabled, camera will move in coordination with host vehicle, but will not recenter on host vehicle.  Press `r` with potree in focus to reset camera to center on vehicle.

* Load additional lanes
  * `window.loadAdditionalLanes(bucket, dataset, version, filename)`
  * Example: `window.loadAdditionalLanes("veritas-test-2019-07-02", "SPP_test_GJ_F3_SLICE_640_740", 32, "lanes.fb")`
  * Note: The additional lanes will be loaded using the schema of the original lanes
  * The additional lanes will be in the "Additional Lanes" layer and have a blue color

# Chrome DevTools Local Override
Chrome DevTools allow you to make changes to sources, stash them locally, and then run them instead of the version sourced from the server.  This is a convenient way to make a minor tweak to code locally without running your own server.

* Load additional GT lanes files
  * Add `loadLanesHelper('<UI Name>', '<Flatbuffer name>.fb', <Color code=-1,1,2,3>);` per file to the `loadLanesCallback(...)` function
  * Example: `loadLanesHelper('Lanes-Original', 'original-lanes.fb', 1);  // <= LOCAL OVERRIDE: HACK ME`



