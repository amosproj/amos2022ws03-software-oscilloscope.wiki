# Prettier / Linter / Formatting

We use ESLint for linting and Prettier for VSCode.
Both are configured to apply the same rules and work together.

## Running manually

- Run ESLint: ```npm run lint```
- Run ESLint with auto-fixing: ```npm run lint:fix```
- Run Prettier: ```npm run prettier```
- Run Prettier with auto-fixing: ```npm run prettier:fix```
- Run both with auto-fixing: ```npm run format```

## Better: Running automatically

For VSCode:
- Install Prettier and ESLint Extensions
- Enable "Editor: Format on Save" in Settings
- To enable formatting on .svelte files, add this into your settings.json top level: 
  ```"[svelte]": {"editor.defaultFormatter": "svelte.svelte-vscode"}```

# Time Sweep Calculation

The Time-Sweep is calculated in Waves#updateBuffer:
* Assumption: MIN_SWEEP is in [0,1] and MAX_SWEEP is >= 1
* $timeSweep[channelIndex] is bind to the i-th sliders which gives a value from 0 to 10
* Divided by 5 and subtracted 1 gives -1 to +1
* For Sweep speed faster then default (slider moved to right), we want to factor for multiplying DEFAULT_STEP_SIZE (=1) with to be in range [1, MAX_SWEEP]. For this, we compute sweep (range [0,+1]) times MAX_SWEEP-1. This gives us a value in range [0,MAX_SWEEP-1]. Then we make +1.0
* If sweep is < 0 (slider moved to left) this works analogue: we need the factor to be in range [MIN_SWEEP,1] and as sweep < 0, we need to be careful with the sign

(Still not sure if this is correct.)
