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