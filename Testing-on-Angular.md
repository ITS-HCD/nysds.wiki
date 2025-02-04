1. From the Excelsior repo: `npm run build:all`
2. Copy the files from `./dist/excelsior.js`, `excelsior.es.js`, and `/packages/styles/dist/excelsior-full.min.css`
3. Paste the JS files into the angular app at: `node_modules/@nys-excelsior/components/dist` and the styles file at: `node_modules/@nys-excelsior/styles/dist`
4. Goto the angular app, disable cache: `npx ng cache disable` and start the app: `npm run start`  you should be loading your newly updated file