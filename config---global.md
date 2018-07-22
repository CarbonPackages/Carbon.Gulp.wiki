# Global settings

Default configuration:

```yaml
global:
  mergeConfigFromPackages:
    - src
    - .src
    - _src
    - Source
    - LocalPackages
    - DistributionPackages
  notifications: false
  browserSync:
    enable: true
    proxy: "127.0.0.1:8081"
    proxyRootFolder: "https://"
    open: false
    xip: false
  chmod:
    owner:
      read: true
      write: true
      execute: false
    group:
      read: true
      write: false
      execute: false
    others:
      read: true
      write: false
      execute: false
```

***

## Merge configuration from local packages

Per default, the path to the local packages is set to `['src','.src','_src','Source','LocalPackages','DistributionPackages']`. That means if you have your local packages under one of these folders, Carbon.Gulp automatically generate the configuration for you. If you want to add another path, you can edit the config under the key `global.mergeConfigFromPackages`.

***

## Notifications

If you want to enable desktop notification, you can set `global.notifications` to `true`.

***

## Browsersync

Per default, the folder name gets used for the proxy for [Browsersync](https://browsersync.io). To turn this behavior of, you have to set `global.browserSync.proxyRootFolder` to `false`:

```yaml
global:
  browserSync:
    proxyRootFolder: false
```

To disable Browsersync completely, you can set `global.browserSync.enable` to `false`

***

## File permissions of generated files

In this object you can edit the file permissions of the generates files. You can read more about chmod [here](https://en.wikipedia.org/wiki/Chmod)