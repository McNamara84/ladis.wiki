<!-- References Index -->
[PHP]: https://php.net/
[PHP:downloads]: https://www.php.net/downloads.php
[PHP:installation]: https://www.php.net/manual/en/install.php
[PHP:windows]: https://windows.php.net/download/
[PHP:mac]: https://www.php.net/manual/en/install.macosx.php
[PHP:unix]: https://www.php.net/manual/en/install.unix.php
[Git]: https://git-scm.com
[Git:downloads]: https://git-scm.com/downloads
[GitHub Desktop]: https://github.com/apps/desktop
[GitHub CLI]: https://cli.github.com
[VSC]: https://code.visualstudio.com
[VSC:market]: https://marketplace.visualstudio.com/VSCode
[VSC:ext]: https://code.visualstudio.com/docs/getstarted/extensions
[VSCodium]: https://vscodium.com
[OVSX]: https://open-vsx.org
[EditorConfig]: https://editorconfig.org
[EditorConfig:VSC]: https://github.com/editorconfig/editorconfig-vscode
[PHP Tools]: https://www.devsense.com/en/features#vscode
[PHP Tools:composer]: https://open-vsx.org/extension/devsense/composer-php-vscode
[PHP Tools:intelli]: https://open-vsx.org/extension/devsense/intelli-php-vscode
[PHP Tools:profiler]: https://open-vsx.org/extension/devsense/profiler-php-vscode
[Composer]: https://getcomposer.org
[Composer:ev]: https://getcomposer.org/doc/03-cli.md#environment-variables
[Packagist]: https://packagist.org
[Xdebug]: https://xdebug.org
[VSC:md]: https://code.visualstudio.com/docs/languages/markdown
[VSX:MD]: https://open-vsx.org/extension/yzhang/markdown-all-in-one
[VSX:TOML]: https://open-vsx.org/extension/tamasfe/even-better-toml
[Node]: https://nodejs.org/
[Node:download]: https://nodejs.org/en/download
[NPM]: https://www.npmjs.com
[JS]: https://ecma-international.org/publications-and-standards/standards/ecma-262/
[Laravel]: https://laravel.com
<!-- End References Index -->

# Development Environment Setup

This guide provides a step-by-step explanation for installing and setting up the local development environment for PROJECTNAME.

> [!NOTE]
> We try to make this as easy and thorough as possible but we simply can't cover each and every detail of every tool used in the setup.

## Prerequisites

Before you can start developing, you'll need to install several tools. Follow this order for a smooth setup experience:

### Git & GitHub – Version Control (Required)

[Git] can be installed in various ways. Choose one option based on your comfort level. The [Downloads page][Git:downloads] offers installers for the command-line interface and also GUI applications.

> [!TIP]
> The [GitHub Desktop] application provides a user-friendly GUI and uses a bundled version of Git, so you don't have to install Git manually.

For users comfortable with terminal commands,  [GitHub CLI] provides an efficient way to interact with remote repositories and is a nice companion to `git`.

### PHP (Required)

[PHP] is the core programming language for this project. As with many tools, the [installation procedure][PHP:downloads] differs depending on your OS. For Windows, [prebuilt binaries][PHP:windows] are available. On [Unix][PHP:unix] and [macOS][PHP:mac] you have to rely on your favorite package manager.

> [!IMPORTANT]
> The minimum version is `PHP 8.2` or higher as per the composer configuration (`composer.json`).

> [!TIP]
> Please refer to the [PHP Installation and Configuration manual][PHP:installation] for details.

1. [Download][PHP:downloads] and install PHP
2. Verify the installation by running `php -v` in your terminal. You should see a line like this: `PHP 8.4.7 (cli) (built: May  6 2025 12:31:58) (NTS)`

### Node.js (Required)

[Node.js][Node] (*Node*) is a free, open-source, cross-platform [JavaScript][JS] (*JS*) runtime environment. It allows running JS outside the browser. This project uses Node for frontend asset compilation.

Pick a suitable installation method from the [downloads page][Node:download] and choose one of the LTS (long-term support) versions.

> [!NOTE]
> Node comes with its own package and dependency manager called [NPM]. it will be installed automatically.

> [!TIP]
> Advanced users might want to use a version manager for the installation.

Once you have Node installed, verify it by running `node -v` and `npm -v` in your terminal.

### Code Editor/IDE (Required)

> [!NOTE]
> Choosing a code editor is a very personal thing for some people and we don't want to tell which one you should use. These are just recommendations to to get contributors started. 

We recommend using [Visual Studio Code][VSC] (*VS Code* or simply *VSC*). It's available on many platforms, widely adopted, and offers an extensive [extension ecosystem][VSC:market].

> [!TIP]
> If you're *camp libre*, consider using [VSCodium] (*Codium*), a community-driven, freely-licensed binary distribution of VS Code.

### IDE Extensions (Highly Recommended)

Extensions can be installed directly from the [Extensions view][VSC:ext] in VSC (`⇧⌘X`) or from the [Extensions Marketplace][VSC:market].

> [!TIP]
> [Open VSX][OVSX] is an open-source registry for extensions for VS Code compatible editors. It's the preferred registry for Codium.

Once you have your VSC installed, add these extensions for a better development experience:

#### EditorConfig Extension

[EditorConfig] is a plain-text file with simple declarations for maintaining consistent coding styles between different editors and IDEs.

Install the [EditorConfig for Visual Studio Code][EditorConfig:VSC]. VSC will adopt the settings from the configuration file, overriding any options in its own settings.

#### PHP Tools Extension

[PHP Tools for Visual Studio Code][PHP Tools] (*PHP Tools*) is an extension bundle that provides advanced PHP development features including debugging and IntelliSense. It also integrates support for [Composer] and [Laravel].

> [!CAUTION]
> Offers both free and premium (aka paid) features! Stick with the free version.

The bundled extensions are:

##### [Composer for Visual Studio Code][PHP Tools:composer]

The extension provides complete integration of [Composer], a dependency manager for PHP, and [Packagist], the main Composer repository. The `composer` executable itself is downloaded automatically.

> [!TIP]
> Make sure to set [`COMPOSER_HOME`][Composer:ev] before installation, if you want to keep your user home directory clean.

##### [IntelliPHP for Visual Studio Code][PHP Tools:intelli]

IntelliPHP offers AI-assisted *intelligent* code predictions for PHP.

> [!CAUTION]
> This is a premium feature. Feel free to disable this extension.

##### [PHP Profiler for Visual Studio Code][PHP Tools:profiler]

[Xdebug] profiles contain information about PHP code performance. PHP Profiler enables inspecting of profile files in VSC and it also highlights hot paths in your code.

> [!WARNING]
> XDebug **MUST** be installed separately!

#### Additional Extensions

These aren't required and are general recommendations to make working with common file types more comfortable in VSC:

- [Markdown All in One][VSX:MD] enhances the [built-in language features for markdown editing][VSC:md].
- [Even Better TOML][VSX:TOML] makes editing TOML files even better.

## A lot more to come …

… next steps in progress

## References

- [PHP: Hypertext Preprocessor](https://www.php.net/)
- [PHP: Downloads](https://www.php.net/downloads.php)
- [PHP: Installation and Configuration - Manual](https://www.php.net/manual/en/install.php)
- [PHP For Windows: Binaries and sources Releases](https://windows.php.net/download/)
- [PHP: Installation on macOS - Manual](https://www.php.net/manual/en/install.macosx.php)
- [PHP: Installation on Unix systems - Manual](https://www.php.net/manual/en/install.unix.php)
- [Git](https://git-scm.com/)
- [Git - Downloads](https://git-scm.com/downloads)
- [GitHub Desktop | Simple collaboration from your desktop](https://github.com/apps/desktop)
- [GitHub CLI | Take GitHub to the command line](https://cli.github.com/)
- [Visual Studio Code - Code Editing. Redefined](https://code.visualstudio.com/)
- [Extensions for Visual Studio family of products | Visual Studio Marketplace](https://marketplace.visualstudio.com/VSCode)
- [Use extensions in Visual Studio Code](https://code.visualstudio.com/docs/getstarted/extensions)
- [VSCodium - Open Source Binaries of VSCode](https://vscodium.com/)
- [Open VSX Registry](https://open-vsx.org/)
- [EditorConfig](https://editorconfig.org/)
- [editorconfig/editorconfig-vscode: EditorConfig extension for Visual Studio Code](https://github.com/editorconfig/editorconfig-vscode)
- [PHP Tools for Visual Studio and VS Code by DEVSENSE](https://www.devsense.com/en/features#vscode)
- [Laravel - The PHP Framework For Web Artisans](https://laravel.com/)
- [Composer – Open VSX Registry](https://open-vsx.org/extension/devsense/composer-php-vscode)
- [IntelliPHP - AI Autocomplete for PHP – Open VSX Registry](https://open-vsx.org/extension/devsense/intelli-php-vscode)
- [PHP Profiler – Open VSX Registry](https://open-vsx.org/extension/devsense/profiler-php-vscode)
- [Composer](https://getcomposer.org/)
- [Command-line interface / Commands - Composer](https://getcomposer.org/doc/03-cli.md#environment-variables)
- [Packagist](https://packagist.org/)
- [Xdebug - Debugger and Profiler Tool for PHP](https://xdebug.org/)
- [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
- [markdown-all-in-one – Open VSX Registry](https://open-vsx.org/extension/yzhang/markdown-all-in-one)
- [Even Better TOML – Open VSX Registry](https://open-vsx.org/extension/tamasfe/even-better-toml)
- [Node.js — Run JavaScript Everywhere](https://nodejs.org/en)
- [Node.js — Download Node.js®](https://nodejs.org/en/download)
- [npm | Home](https://www.npmjs.com/)
- [ECMA-262 - Ecma International](https://ecma-international.org/publications-and-standards/standards/ecma-262/)
