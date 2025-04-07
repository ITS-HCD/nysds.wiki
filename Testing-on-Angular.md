1. From the NYSDS repo: `npm run build:all`
2. Copy the files from `./dist/nysds.js`, `nysds.es.js`, and `/packages/styles/dist/nysds-full.min.css`
3. Paste the JS files into the angular app at: `node_modules/@nysds/components/dist` and the styles file at: `node_modules/@nysds/styles/dist`
4. Goto the angular app, disable cache: `npx ng cache disable` and start the app: `npm run start`  you should be loading your newly updated file