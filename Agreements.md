## Managing Dependencies within Spark components

- use **fixed version** for (external packages) **dependencies** or **devDependencies**
- use **range version** (^) for **peerDependencies** or when referencing **Spark** packages

example:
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