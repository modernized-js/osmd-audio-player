# Make the package loadable in Node.js

## Problem

The package is an ES module, but its built files import each other without file extensions. Node.js requires the extension, so `import("@modernized/osmd-audio-player")` fails with `Cannot find module '.../dist/PlaybackEngine'`. Vite adds extensions itself, which is why the demos work.

## Change

- Every relative import in `src` names its file, ending in `.js`.
- `tsconfig.json` uses `NodeNext` for `module` and `moduleResolution`, so a missing extension is a type error.
