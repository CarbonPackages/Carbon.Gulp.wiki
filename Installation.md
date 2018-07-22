# Requirements

## [Node.js](https://nodejs.org), [Yarn](https://yarnpkg.com) and [nvm](https://github.com/creationix/nvm)

Make sure that [Node.js](https://nodejs.org) and [Yarn](https://yarnpkg.com) are installed. It is recommended to use [nvm](https://github.com/creationix/nvm) to manage versions of the Node.js versions. If you use [Oh My Zsh](http://ohmyz.sh/), you should install the [zsh-nvm plugin](https://github.com/lukechilds/zsh-nvm).

## [JSON](https://www.npmjs.com/package/json)
Carbon.Gulp with an auto-update feature. If you want to use this, you should install [json](https://www.npmjs.com/package/json) to enable automatic merge of the [`package.json`](https://github.com/CarbonPackages/Carbon.Gulp/blob/master/package.json) file.

# Installation

To install Carbon.Gulp simply run following command in the root of your project:

```bash
composer require --dev carbon/gulp
```

To install your development dependencies, you can simply run:

```bash
sh Build/Gulp/Distribution/Installer.sh
```

You need to run this command only once because with the script your `composer.json` get adjusted to check and update the dependencies every time a package gets installed.

If you don't want to patch your `composer.json`, you can run

```bash
sh Build/Gulp/Distribution/Update.sh
```

These scripts copies all necessary files into your root folder. If the file `package.json` already exist, the
dependencies will get merged with the `package.json` from the distribution.
Otherwise, it will create you a [`package.json`](https://github.com/CarbonPackages/Carbon.Gulp/blob/master/Distribution/Default/package.json)
with all the needed settings.


## Install javascript dependencies

```bash
# Enable the correct nvm
nvm use
# Install the package dependencies
yarn
```

**It is important that you will add your own dependencies with [`yarn add`](https://yarnpkg.com/en/docs/usage).
Development dependencies will be updated on every update of the package**