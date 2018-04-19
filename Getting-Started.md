# Learning by doing: 
### [Here you find an example installation](https://github.com/jonnitto/CarbonGulpExample)

# Node.js, Yarn and nvm

Make sure that [Node.js](https://nodejs.org) and [Yarn](https://yarnpkg.com) are installed. It is recommended to use [nvm](https://github.com/creationix/nvm) to manage versions of the Node.js versions. If you use [Oh My Zsh](http://ohmyz.sh/) you should install the [zsh-nvm plugin](https://github.com/lukechilds/zsh-nvm).

# Installation
If you use Neos with the Mono-Repo approach ([Here you can read more about this](https://github.com/kitsunet/composer-mono-project)) it should work right out the box.  

Per default, the path to the local packages is set to `['src','.src','_src','Source','LocalPackages','DistributionPackages']`. That means if you have your local packages under one of these folders, Carbon.Gulp automatically generate the configuration for you. If you want to add another path, you can edit the config under the key `global.mergeConfigFromPackages`. So, for example, your installation is set like this:

```
src
   └──  Vendor.Theme
       ├──  Configuration
       │   └──  Gulp.json
       └──  Resources
           ├──  Private
           │   └──  Assets
           │      ├── Main.js
           │      └── Main.scss
           └──  Public
composer.json
package.json
```
 
In this setup, the files `Main.js` and `Main.scss` gets rendered into the corresponding `Public` folder. All the paths can be adjusted via a `yaml` configuration file.
