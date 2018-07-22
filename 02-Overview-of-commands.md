| Command               | Watcher | Behaviour                                                      |
| --------------------- | :-----: | -------------------------------------------------------------- |
| `yarn start`          |    ✓    | Generates all Assets, Javascript and CSS files                 |
| `yarn tasks`          |         | Show all available tasks                                       |
| `yarn build`          |         | Generates all Assets, Javascript and CSS files                 |
| `yarn pipeline`       |         | Make files production ready                                    |
| `yarn watch`          |    ✓    | Start watch task                                               |
| `yarn beautify`       |    ✓    | Beautify and don't compress files                              |
| `yarn debug`          |    ✓    | Files don't get compressed                                     |
| `yarn nomaps`         |    ✓    | Don't write sourcemaps                                         |
| `yarn css`            |         | Render CSS Files                                               |
| `yarn js`             |         | Render Javascript Files                                        |
| `yarn scss`           |         | Render `_all.scss`, `_allsub.scss` and `_allFusion.scss` Files |
| `yarn optimizeImages` |         | Optimize images and overwrite them in the public folder        |
| `yarn optimizeSvg`    |         | Optimize SVGs and overwrite them                               |
| `yarn showConfig`     |         | Shows the merged configuration.                                |

**You can also run `yarn gulp GULP_TASK_NAME`, for example `yarn gulp watch --nomaps`.**

## `yarn tasks`

If you run `yarn tasks`, you should see something like this:

```bash
Tasks
├── showConfig       Show the merged configuration
│   --p, --path      … Pass path from the configuration file to reduce output. Slash ("/") seperated
├── css              Render CSS Files
│   --b, --beautify  … Beautify and don't compress files
│   --d, --debug     … Files don't get compressed
│   --n, --nomaps    … Don't write sourcemaps
├── scss             Render _all.scss, _allsub.scss and _allFusion.scss Files
├── js               Render Javascript Files
│   --b, --beautify  … Beautify and don't compress files
│   --d, --debug     … Files don't get compressed
│   --n, --nomaps    … Don't write sourcemaps
├── optimizeImages   Optimize images and overwrite them in the public folder
├── sprite           Create SVG Sprite
├── optimizeSvg      Optimize SVGs and overwrite them
├── build             Generates all  Assets, Javascript and CSS files
│   --b, --beautify  … Beautify and don't compress files
│   --d, --debug     … Files don't get compressed
│   --n, --nomaps    … Don't write sourcemaps
├── watch            Watch files and regenereate them
├─┬ default           Generates all  Assets, Javascript and CSS files &  watch them
│ │ --b, --beautify  … Beautify and don't compress files
│ │ --d, --debug     … Files don't get compressed
│ │ --n, --nomaps    … Don't write sourcemaps
│ └─┬ <series>
│   ├── build
│   └── watch
└─┬ pipeline         Make files production ready
  └─┬ <series>
    ├── build
    └── optimizeImages
```