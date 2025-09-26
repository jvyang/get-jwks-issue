## Issue Reproduction

```sh
npm ci
npm run build
```

Error log:

```sh
node_modules/get-jwks/src/get-jwks.d.ts:27:25 - error TS2307: Cannot find module 'undici' or its corresponding type declarations.

27   fetchOptions?: import("undici").RequestInit
```
