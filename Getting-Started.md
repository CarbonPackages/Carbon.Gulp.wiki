# Learning by doing: 
### [Here you find an example installation](https://github.com/jonnitto/CarbonGulpExample)

# Node.js, Yarn and nvm

Make sure that [Node.js](https://nodejs.org) and [Yarn](https://yarnpkg.com) are installed. It is recommended to use [nvm](https://github.com/creationix/nvm) to manage versions of the Node.js versions. If you use [Oh My Zsh](http://ohmyz.sh/), you should install the [zsh-nvm plugin](https://github.com/lukechilds/zsh-nvm).

# Installation

```bash
composer require --dev carbon/gulp
```

To install your development dependencies, you can simply run:

```bash
sh Build/Gulp/Distribution/Installer.sh
```

You need to run this command only once, because with the script your `composer.json` get adjusted to check and update the dependencies every time a package gets installed.

If you don't want to patch your `composer.json`, you can run

```bash
sh Build/Gulp/Distribution/Update.sh
```

These scripts copies all necessary files from the [Distribution](https://github.com/jonnitto/Carbon.Gulp/blob/master/Distribution)
folder into your root folder. If the file `package.json` already exist, the
dependencies will get merged with the `package.json` from the distribution.
Otherwise, it will create you a [`package.json`](https://github.com/jonnitto/Carbon.Gulp/blob/master/Distribution/Default/package.json)
with all the needed settings.

**Warning:** You need to install [json](https://www.npmjs.com/package/json) if
you want to merge the json automatically.

**It is essential that you will add your own dependencies with [`yarn add`](https://yarnpkg.com/en/docs/usage).
Development dependencies will be updated on every update of the package**

## Install Dependencies

```bash
# Enable the correct nvm
nvm use
# Install the package dependencies
yarn
```

## Overview of commands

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

# Setup

If you use Neos with the Mono-Repo approach ([Here you can read more about this](https://github.com/kitsunet/composer-mono-project)) it should work right out the box.  

Per default, the path to the local packages is set to `['src','.src','_src','Source','LocalPackages','DistributionPackages']`. That means if you have your local packages under one of these folders, Carbon.Gulp automatically generate the configuration for you. If you want to add another path, you can edit the config under the key `global.mergeConfigFromPackages`. So, for example, your installation is set like this:

```
DistributionPackages
   └──  Vendor.Theme
       ├──  Configuration
       │   └──  Gulp.yaml
       └──  Resources
           ├──  Private
           │   └──  Assets
           │      ├── Layout (Folder)
           │      ├── _Namespace.js
           │      ├── Main.js
           │      ├── Inline.scss
           │      ├── Loader.Inline.js
           │      └── Main.scss
           └──  Public
composer.json
gulp_global.yaml
gulp_local.yaml
package.json
```
 
In this setup, the files `Main.js` and `Main.css` get rendered into the corresponding `Public` folder.  
`Inline.css` and `Loader.Inline.js` get rendered into the Folder `Private/Templates/InlineAssets` because the name of the file as a) `Inline` or b) ends with `.Inline`. These files are meant to inline directly into your template. [Carbon.Eel](https://github.com/CarbonPackages/Carbon.Eel#readme) is an ideal package for this. Or, if you want it even more comfortable, you can use [Carbon.IncludeAssets](https://github.com/CarbonPackages/Carbon.IncludeAssets#readme).  
All the paths can be adjusted via a `yaml` configuration file.

## Manipulate the configuration

You find the default settings in [config.yaml](https://github.com/CarbonPackages/Carbon.Gulp/blob/master/config.yaml). Please don't edit this file, because everything in the Build folder gets overridden in every update. **But you can adjust every setting in different files:**

* **`gulp_global.yaml`** in the root of your project. These configurations are set for the whole project. This file should be checked in into your versions system.
* **`gulp_local.yaml`** The same as `gulp_global.yaml`, but with the difference that this file should not be in the repository
* **`Gupl.yaml`** in the configuration folder of your neos package. (The same place you add your NodeTypes.yaml). In this file, you can adjust the settings in a per package basis