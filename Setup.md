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

### External, public files 
In this setup, the files `Main.js` and `Main.css` get rendered into the corresponding `Public` folder.

### Inline, privates files
`Inline.css` and `Loader.Inline.js` get rendered into the Folder `Private/Templates/InlineAssets` because the name of the file as a) `Inline` or b) ends with `.Inline`. These files are meant to inline directly into your template. [Carbon.Eel](https://github.com/CarbonPackages/Carbon.Eel#readme) is an ideal package for this. Or, if you want it even more comfortable, you can use [Carbon.IncludeAssets](https://github.com/CarbonPackages/Carbon.IncludeAssets#readme).  
All the paths can be adjusted via a `yaml` configuration file.

# Ad a package to the build system

Every package who has a `Gulp.yaml` inside the `Configuration` folder, get
a entry into the configuration. If you don't want to overwrite the default settings,
you have to create an empty `Gulp.yaml` file like this:

```yaml
---
```

# Manipulate the configuration

You find the default settings in [config.yaml](https://github.com/CarbonPackages/Carbon.Gulp/blob/master/config.yaml). Please don't edit this file, because everything in the Build folder gets overridden in every update. **But you can adjust every setting in different files:**

* **`gulp_global.yaml`** in the root of your project. These configurations are set for the whole project. This file should be checked in into your versions system.
* **`gulp_local.yaml`** The same as `gulp_global.yaml`, but with the difference that this file should not be in the repository. You should only add here settings for your development environment. For example you own Browsersync configuration
* **`Gupl.yaml`** in the configuration folder of your neos package. (The same place you add your NodeTypes.yaml). In this file, you can adjust the settings in a per package basis

**The settings from the different yaml files get merged together.**

A file could like this:


```yaml
global:
  notifications: true
  browserSync:
    proxyRootFolder: false

tasks:
  js:
    rollup:
      plugins:
        commonjs:
          namedExports:
            "node_modules/barba.js/dist/barba.js":
              - Barba
```

This configuration adds a named export to `barba.js`, enable notifications and disable the
proxy based by the name of the project folder.

## Use custom functions for specific tasks

You are able to set an own function for each task. Just set `custom` in the config. For example:

```yaml
tasks:
  js:
    custom: 'Path/to/js/file/from/Root/MyOwnJsTask.js'
```

A Javscript with a custom task could look like this:

```js
module.exports = callback => {
    console.log("Do what you want");
    callback();
};
```