# Build Error Fix: "Can't resolve 'firebase-admin'"

## Cause

`firebase-admin` is listed in `package.json` but was never installed. It does not exist in `node_modules`.

## Fix

Run this in your terminal from the project folder:

```bash
cd C:\Users\abhin\nightmare-bots
npm install
```

If you get cache errors (`ENOTCACHED` or `only-if-cached`):

```bash
npm cache clean --force
npm install
```

Then run the dev server or build:

```bash
npm run dev
# or
npm run build
```

## Verify

After `npm install`, you should see `node_modules\firebase-admin` in the project. The build should then succeed.
