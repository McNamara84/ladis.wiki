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
[GH:clone]: https://docs.github.com/en/get-started/git-basics/about-remote-repositories
[Git:config]: https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration
[VSC:cp]: https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette
[Laravel:db]: https://laravel.com/docs/12.x/database
[SQLite]: https://www.sqlite.org
[Laravel:conf]: https://laravel.com/docs/12.x/configuration#environment-configuration
[Artisan]: https://laravel.com/docs/12.x/artisan
[Vite]: https://vite.dev
[concurrently]: https://www.npmjs.com/package/concurrently
[Environment variable]: https://en.wikipedia.org/wiki/Environment_variable
[Git:Tagging]: https://git-scm.com/book/en/v2/Git-Basics-Tagging
<!-- End References Index -->

## Introduction

This guide provides a step-by-step explanation for installing and setting up the local development environment for LADIS.

> [!NOTE]
> We try to make this as easy and thorough as possible but we simply can't cover each and every detail of every tool used in the setup.

## Prerequisites

Before you can start developing, you'll need to install several tools. Follow this order for a smooth setup experience:

### Git & GitHub – Version Control (Required)

[Git] can be installed in various ways. Choose one option based on your comfort level. The [Downloads page][Git:downloads] offers installers for the command-line interface and also GUI applications.

> [!TIP]
> - The [GitHub Desktop] application provides a user-friendly GUI and uses a bundled version of Git, so you don't have to install Git manually.
> - For users comfortable with terminal commands,  [GitHub CLI] provides an efficient way to interact with remote repositories and is a nice companion to `git`.

> [!NOTE]
> On macOS you might need to install the Xcode Command Line Tools. Run `xcode-select --install`.

### PHP (Required)

[PHP] is the core programming language for this project. As with many tools, the [installation procedure][PHP:downloads] differs depending on your OS. For Windows, [prebuilt binaries][PHP:windows] are available. On [Unix][PHP:unix] and [macOS][PHP:mac] you have to rely on your favorite package manager.

> [!IMPORTANT]
> The minimum version is `PHP 8.2` or higher as per the composer configuration (`composer.json`).

1. [Download][PHP:downloads] and install PHP
2. Verify the installation by running `php -v` in your terminal. You should see a line like this: `PHP 8.4.7 (cli) (built: May  6 2025 12:31:58) (NTS)`

> [!TIP]
> Please refer to the [PHP Installation and Configuration manual][PHP:installation] for details.

### Node.js (Required)

**You must install [Node.js][Node] before proceeding** – this project requires it for frontend asset compilation and build processes.

> [!NOTE]
> This project requires Node.js version `18.0` or higher. Version `22.0` or higher is recommended.

Node.js is a free, open-source, cross-platform [JavaScript][JS] runtime environment that allows running JS outside the browser. It comes with [NPM], a package and dependency manager that will be installed automatically with Node.js.

#### Installation Steps

1. **Download Node.js**: Visit the [downloads page][Node:download] and choose an LTS (Long Term Support) version
2. **Install**: Follow the installation instructions for your operating system
3. **Verify installation**: Open your terminal and run these commands:
   ```bash
   node -v
   npm -v
   ```
   You should see version numbers displayed (e.g., `v20.11.0` and `10.2.4`)

> [!NOTE]  
> **Common Issues:**
> - If `node` or `npm` commands are not recognized after installation, you may need to restart your terminal or add Node.js to your system PATH
> - On macOS, you might need to restart your terminal or run `source ~/.zshrc` (or `source ~/.bash_profile`) after installation

> [!TIP]
> Advanced users might want to use a Node.js version manager (like nvm, fnm, or volta) for easier version management across multiple projects.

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
> XDebug isn't installed automatically.
> - Install and setup XDebug manually
> - or disable this extenison.

#### Additional Extensions

These aren't required and are general recommendations to make working with common file types more comfortable in VSC:

- [Markdown All in One][VSX:MD] enhances the [built-in language features for markdown editing][VSC:md].
- [Even Better TOML][VSX:TOML] makes editing TOML files even better.

## Initial Installation

Once you have all the prerequisites installed, you can set up the project locally. This process involves cloning the repository and installing the required dependencies.

### Step 1: Clone the Repository

First, you need to get a local copy of the project. You can do this using [Git] from the command line or through a GUI application like [GitHub Desktop].

> [!IMPORTANT]
> A repository can be cloned using [different URLs][GH:clone]. Which one you should use depends on your [git config][Git:config].

#### Using Git Command Line

1. Open your terminal or command prompt
2. Navigate to the directory where you want to store the project
3. Clone the repository:
   ```bash
   # Replace <URL> with the actual URL!
   git clone <URL>
   cd cleanup-laser-database
   ```

#### Using GitHub Desktop

1. Open [GitHub Desktop]
2. Click **File** → **Clone repository**
3. Enter the repository URL or search for it if you have access
4. Choose your local path and click **Clone**

### Step 2: Install PHP Dependencies

This project uses [Composer] to manage PHP dependencies. The `composer.json` file contains all the required packages for the application to run properly.

1. Navigate to the project directory in your terminal
2. Install PHP dependencies:
   ```bash
   composer install
   ```

> [!NOTE]
> If you installed the [PHP Tools][PHP Tools:composer] extension, [Composer] should be available automatically. Otherwise, make sure Composer is installed and available in your system `PATH`.
> 
> PHP Tools also exposes Composer commands via the [Command Palette][VSC:cp]. This way it's possible to run Composer commands and scripts even if the executable is not in `PATH` and thus not available in the terminal.

The installation process will:
- Download all PHP packages defined in `composer.json`
- Create a `vendor/` directory with all dependencies
- Generate the Composer autoloader for efficient class loading

### Step 3: Install JavaScript Dependencies

The project uses [Node.js][Node] and [NPM] for managing frontend assets and build tools.

> [!NOTE]
> Make sure you have completed the [Node.js installation](#nodejs-required) from the Prerequisites section before running this command.

In the same project directory, install JavaScript dependencies:

```bash
npm install
```

This command will:
- Read the `package.json` file for dependency definitions
- Download and install all required Node packages
- Create a `node_modules/` directory with the dependencies
- Generate or update the `package-lock.json` file for dependency locking

> [!NOTE]
> The installation might take a few minutes depending on your internet connection and the number of dependencies.

### Step 4: Preparing the Database

Laravel provides first-party support for [five different databases][Laravel:db].

> [!TIP]
> By far the simplest method is to use [SQLite] and we'll assume this database type in this guide. Feel free to choose any other DB if you're comfortable with running your own local DB server.

Create the SQLite database by running this command in the project's root directory:

```bash
touch database/database.sqlite
```

SQLite is an in-process library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. Creating the file is all that's necessary.

In the next step we'll update the Laravel environment and configure the database connection.

### Step 5: Environment Configuration

Laravel applications [use environment files to manage configuration settings][Laravel:conf] that vary between different users and environments (development, staging, production). Per-user settings are store in `.env`.

> [!CAUTION]
> Never commit your `.env` file to version control as it may contain sensitive information like database credentials and API keys.

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Open the `.env` file **in your code editor** and configure the database connection.
   ```ini
   DB_CONNECTION=sqlite
   DB_DATABASE=database/database.sqlite
   ```

#### E-Mail Configuration

Update the email configuration in your `.env` file:

```ini
MAIL_MAILER=smtp
MAIL_SCHEME=null
MAIL_HOST=MAILSERVERHOST
MAIL_PORT=465
MAIL_USERNAME=MAILSERVERUSERNAME
MAIL_PASSWORD=MAILSERVERPASSWORD
MAIL_FROM_ADDRESS="ladis@fh-potsdam.de"
MAIL_FROM_NAME="${APP_NAME}"
```

> [!IMPORTANT]
> Note that `MAILSERVERHOST`, `MAILSERVERUSERNAME` and `MAILSERVERPASSWORD` are placeholders. Replace them with your actual mail server credentials. Depending on the mail server configuration you might also have to update `MAIL_PORT` and some servers require 2FA.

You can always use `MAIL_MAILER=log` instead of a real email server. You'll find the messages in `storage/logs/laravel.log`.

### Step 6: Generate Application Key

[Laravel] requires a unique application key for encryption and security purposes. This key is generated with [Artisan], the command line interface included with Laravel. 

Generate the application key:

```bash
php artisan key:generate
```

This command will automatically update your `.env` file with a new `APP_KEY` value.

### Step 7: Database Setup

Before you can use the application, you need to set up the database structure. Again `artisan` provides a command for that.

Run the database migrations:

```bash
php artisan migrate
```

This will create all the necessary database tables as defined in the project's migration files.

> [!NOTE]
> Make sure your database connection is properly configured in the `.env` file before running migrations.

## Start the Development Server

[Laravel] includes a built-in development server for local testing.

> [!IMPORTANT]
> The Laravel server alone is not enough for our setup. Read the whole section to get the full picture.

### TL;DR

1. **Run the dev server:**
   ```bash
   composer run-script dev
   ```
2. Navigate to [http://localhost:8000](http://localhost:8000)

### Details

The Laravel server is started by running the following command:

```bash
php artisan serve
```

If you navigate to `http://localhost:8000` right now, you'll see an error message complaining that the file `public/build/manifest.json` is missing. This `manifest.json` is generated by [Vite], the frontend build tool used in our project.

In the `package.json` file you can see that there are two scripts configured for Vite, `build` and `dev`:

1. `"build": "vite build"`: This command will run the build process once.
2. `"dev": "vite"`: This starts the Vite dev server with hot reloading.

This is a pretty common configuration. Run any of those NPM scripts like this:

```bash
npm run <script-name>
```

Instead of starting the two servers (Laravel and Vite) manually, we'll utilize the scripts defined in `composer.json`.

The `dev` command executes a Node.js script called `dev-server.js`. This script automatically reads the current version [tag from Git][Git:Tagging] (when available) and exposes it as an [environment variable] to the development processes. The script then starts Laravel, the queue worker, and Vite in parallel using [concurrently]. We use this approach because not all contributors have Git installed via command line (some may only use GitHub Desktop), and the logic was becoming too complex for inline composer scripts.

### Start the dev server with hot reloading:

```bash
composer run-script dev
```

You'll see exactly what the command does:

![Output of the PROJECTNAME development server](assets/dev-server-logs.png)

Open your web browser and navigate to [http://localhost:8000](http://localhost:8000)

> [!TIP]
> The development server will continue running until you stop it with `Ctrl+C` in your terminal.

### Verification

If everything is set up correctly, this is what you should be able to see without any errors:

![The laser app front-page](assets/app-welcome.png)

## References

- [PHP: Hypertext Preprocessor][PHP]
- [PHP: Downloads][PHP:downloads]
- [PHP: Installation and Configuration - Manual][PHP:installation]
- [PHP For Windows: Binaries and sources Releases][PHP:windows]
- [PHP: Installation on macOS - Manual][PHP:mac]
- [PHP: Installation on Unix systems - Manual][PHP:unix]
- [Git][Git]
- [Git - Downloads][Git:downloads]
- [GitHub Desktop | Simple collaboration from your desktop][GitHub Desktop]
- [GitHub CLI | Take GitHub to the command line][GitHub CLI]
- [Visual Studio Code - Code Editing. Redefined][VSC]
- [Extensions for Visual Studio family of products | Visual Studio Marketplace][VSC:market]
- [Use extensions in Visual Studio Code][VSC:ext]
- [VSCodium - Open Source Binaries of VSCode][VSCodium]
- [Open VSX Registry][OVSX]
- [EditorConfig][EditorConfig]
- [editorconfig/editorconfig-vscode: EditorConfig extension for Visual Studio Code][EditorConfig:VSC]
- [PHP Tools for Visual Studio and VS Code by DEVSENSE][PHP Tools]
- [Laravel - The PHP Framework For Web Artisans][Laravel]
- [Composer – Open VSX Registry][PHP Tools:composer]
- [IntelliPHP - AI Autocomplete for PHP – Open VSX Registry][PHP Tools:intelli]
- [PHP Profiler – Open VSX Registry][PHP Tools:profiler]
- [Composer][Composer]
- [Command-line interface / Commands - Composer][Composer:ev]
- [Packagist][Packagist]
- [Xdebug - Debugger and Profiler Tool for PHP][Xdebug]
- [Markdown and Visual Studio Code][VSC:md]
- [markdown-all-in-one – Open VSX Registry][VSX:MD]
- [Even Better TOML – Open VSX Registry][VSX:TOML]
- [Node.js — Run JavaScript Everywhere][Node]
- [Node.js — Download Node.js®][Node:download]
- [npm | Home][NPM]
- [ECMA-262 - Ecma International][JS]
- [About remote repositories - GitHub Docs][GH:clone]
- [Git - Git Configuration][Git:config]
- [Command Palette | VS Code User Interface][VSC:cp]
- [Database: Getting Started - Laravel 12.x - The PHP Framework For Web Artisans][Laravel:db]
- [SQLite Home Page][SQLite]
- [Configuration - Laravel 12.x - The PHP Framework For Web Artisans][Laravel:conf]
- [Artisan Console - Laravel 12.x - The PHP Framework For Web Artisans][Artisan]
- [Vite | Next Generation Frontend Tooling][Vite]
- [concurrently - npm][concurrently]
- [Environment variable - Wikipedia][Environment variable]
- [Git - Tagging][Git:Tagging]
