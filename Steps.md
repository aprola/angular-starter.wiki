Welcome to aprola angular-starter wiki!

## first add universal

```ng add @nguniversal/express-engine --clientProject angular-starter```

## add prerender.ts

```typescript
import 'zone.js/dist/zone-node';
import 'reflect-metadata';

import * as mkdirp from 'mkdirp';
import * as path from 'path';
import * as fs from 'fs';

const { AppServerModuleNgFactory, renderModuleFactory, provideModuleMap, LAZY_MODULE_MAP } = require('./dist/server/main');

const distFolder = path.join(process.cwd(), 'dist', 'browser');
const indexHtml = fs.readFileSync(path.join(distFolder, 'index.html')).toString();

// List of all routes we want to prerender
const routes = [
  '/'
];

// Run the render process for each of the routes
routes.forEach(route => renderRoute(indexHtml, route));

// This is the function that does the rendering
// and saves the result to the file system
async function renderRoute(document: string, route: string) {
  const html = await renderModuleFactory(
    AppServerModuleNgFactory,
    {
      document,
      url: route,
      extraProviders: [
        provideModuleMap(LAZY_MODULE_MAP)
      ]
    });

  const folder = path.join(distFolder, route);
  mkdirp.sync(folder);
  fs.writeFileSync(path.join(folder, 'index.html'), html);
}

```

## add renderModuleFactory to main.server.ts

```export { renderModuleFactory } from '@angular/platform-server';```

## add prerender to webpack.server.config.js

```
entry: {
    // This is our Express server for Dynamic universal
    server: './server.ts',
    prerender: './prerender.ts'
  },
```

## add app shell

```ng generate app-shell --client-project angular-starter --universal-project server-app --route app-shell```



