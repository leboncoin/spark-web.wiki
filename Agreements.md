## Managing Dependencies within Spark components

- Use **fixed version** for (external packages) **dependencies** or **devDependencies**, except for [StoryBook dependencies](https://github.com/search?q=repo%3Aadevinta%2Fspark+%22%40storybook&type=code), they should be set with the **range** version (^) and need to be updated with an [upgrade script](https://storybook.js.org/docs/react/configure/upgrading#upgrade-script): `npx storybook@latest upgrade`.
- Use **range version** (^) for **peerDependencies** or when referencing **Spark** packages.

***

Example:
```json
"dependencies": {
  "@radix-ui/some-component": "1.0.2",
  "@spark-ui/button": "^1.13.0",
  "@spark-ui/internal-utils": "^1.6.0",
},
"devDependencies": {
  "svgo": "3.0.2",
},
"peerDependencies": {
  "react": "^16.8 || ^17.0 || ^18.0",
  "react-dom": "^16.8 || ^17.0 || ^18.0",
},
```

## Managing Storybook Dependencies:
storybook@latest upgrade`.
- Use **range version** (^)
- When an update is needed, run the [dedicated script](https://storybook.js.org/docs/react/configure/upgrading#upgrade-script): `npx storybook@latest upgrade`.