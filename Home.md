# InitPHP Config — Wiki

Welcome to the official documentation for **`initphp/config`** — an
advanced configuration manager that gives PHP applications a single,
uniform API over configuration loaded from **arrays**, **PHP files**,
**whole directories**, and **class/object properties**, with
**dotted-path** access and **case-insensitive** keys.

It is built on top of [`initphp/parameterbag`](https://github.com/InitPHP/ParameterBag),
which provides the underlying nested store.

The package ships three entry points that all share the same read/write
contract:

| Type | Purpose |
| --- | --- |
| [`Classes`](Configuration-Classes) | Turn a class's own properties into configuration. |
| [`Library`](The-Library-Object) | An injectable object with the full loader API. |
| [`Config`](The-Config-Facade) | A static facade over a shared `Library` singleton. |

All three implement [`ConfigInterface`](API-Reference#configinterface), so
`get` / `set` / `has` / `remove` / `all` behave identically wherever you
use them.

```bash
composer require initphp/config
```

```php
use InitPHP\Config\Config;

Config::setArray('app', [
    'name' => 'demo',
    'db'   => ['host' => 'localhost', 'user' => 'root'],
]);

Config::get('app.name');               // 'demo'
Config::get('app.db.host');            // 'localhost'
Config::get('app.db.charset', 'utf8'); // 'utf8' (default — key absent)
Config::get('APP.DB.HOST');            // 'localhost' (case-insensitive)
```

## Start here

- **New to the package?** Read [Installation](Installation), then [Quick Start](Quick-Start).
- **Defining config as code?** See [Configuration Classes](Configuration-Classes).
- **Loading from files/dirs?** See [Loaders](Loaders) and the
  [Environment-Aware Config recipe](Recipe-Environment-Aware-Config).
- **Want global access?** Read [The Config Facade](The-Config-Facade).
- **Curious how keys are parsed?** Read [Keys & Dotted Paths](Keys-and-Dotted-Paths).
- **Upgrading from v1?** Read the [Migration Guide](Migration-Guide).
- **Looking for a specific method?** The full [API Reference](API-Reference)
  lists every class member.

## At a glance — entry-point matrix

| Capability | [`Classes`](Configuration-Classes) | [`Library`](The-Library-Object) | [`Config`](The-Config-Facade) |
| --- | :---: | :---: | :---: |
| `get` / `set` / `has` / `remove` / `all` | ✅ | ✅ | ✅ |
| Dotted-path keys (`db.host`) | ✅ | ✅ | ✅ |
| Case-insensitive keys | ✅ | ✅ | ✅ |
| Initial data source | subclass properties | constructor / loaders | loaders |
| Load array — [`setArray()`](Loaders#setarray) | ❌ | ✅ | ✅ |
| Load PHP file — [`setFile()`](Loaders#setfile) | ❌ | ✅ | ✅ |
| Load directory — [`setDir()`](Loaders#setdir) | ❌ | ✅ | ✅ |
| Load class/object — [`setClass()`](Loaders#setclass) | ❌ | ✅ | ✅ |
| Replace whole tree — `replace()` | ❌ | ✅ | ✅ |
| [Object-style access](Object-Access) (`$cfg->db->host`) | ❌ | ✅ | ❌ |
| Lifetime | per instance | per instance | process-wide singleton |

## Package metadata

- **License**: MIT
- **Minimum PHP**: 8.2 (tested on 8.2 – 8.6)
- **Runtime dependencies**: [`initphp/parameterbag`](https://packagist.org/packages/initphp/parameterbag) `^3.0`
- **Packagist**: [`initphp/config`](https://packagist.org/packages/initphp/config)
- **Source**: [github.com/InitPHP/Config](https://github.com/InitPHP/Config)
- **Issues**: [github.com/InitPHP/Config/issues](https://github.com/InitPHP/Config/issues)
- **Discussions**: [github.com/orgs/InitPHP/discussions](https://github.com/orgs/InitPHP/discussions)
- **Security**: [`SECURITY.md`](https://github.com/InitPHP/.github/blob/main/SECURITY.md)

If something in this wiki is unclear, ambiguous, or wrong, please
[open an issue](https://github.com/InitPHP/Config/issues/new) —
documentation fixes are reviewed eagerly.
