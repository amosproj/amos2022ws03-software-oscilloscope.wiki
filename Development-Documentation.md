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