# FreeLLMAPI on Android with Termux

A step-by-step, community-made guide to install and run
[FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) natively on
Android using Termux, then connect it to [Claude
Code](https://docs.anthropic.com/en/docs/claude-code/overview) through
[Claude Provider
Manager](https://github.com/aliasnull/claude-provider-manager).

> **Unofficial guide:** This repository is not affiliated with or
> maintained by the FreeLLMAPI, Termux, Anthropic, or Claude Provider
> Manager projects. The Android/Termux installation is experimental and
> community-supported. Follow the upstream documentation for the latest
> platform-specific requirements.

## What this guide covers

-   Installing FreeLLMAPI in native Termux on Android.
-   Keeping your existing global Node.js installation unchanged by using
    Node.js 22 specifically for FreeLLMAPI.
-   Creating a short `freellmapi` command to start the server.
-   Completing the initial dashboard setup and configuring providers and
    fallback routing.
-   Connecting FreeLLMAPI to Claude Provider Manager.
-   Completely removing FreeLLMAPI and its additional Node.js 22
    installation.

Claude Provider Manager installation is **not** covered here. Visit its
[official GitHub
repository](https://github.com/aliasnull/claude-provider-manager) and
follow its current installation instructions for Termux.

## Before you begin

-   An Android device with Termux installed.
-   Internet access.
-   Around 1 GB or more of free storage is recommended.
-   A working Termux Node.js/npm installation.
-   Provider API keys for any paid or key-required upstream providers
    you intend to use.

Use Termux and its add-ons from a compatible source. Avoid mixing
installations from different app stores. See the [Termux
project](https://github.com/termux/termux-app) for current installation
guidance.

## 1. Update Termux

Open Termux and run:

``` bash
pkg update
pkg upgrade -y
```

## 2. Install the Termux User Repository (TUR)

The `nodejs-22` package used in this guide is provided by TUR.

``` bash
pkg install -y tur-repo
pkg update
```

## 3. Check your existing global Node.js and npm

Do this before installing Node.js 22:

``` bash
node --version && npm --version
```

Keep a note of the output. npm is needed to install and run FreeLLMAPI.
This guide keeps your existing global Node.js/npm installation in place
and uses the separate Node.js 22 binary only for FreeLLMAPI.

## 4. Install Node.js 22 and Git

``` bash
pkg install -y nodejs-22 git
```

The Node.js 22 binary is installed under:

``` text
$PREFIX/opt/nodejs-22/bin/
```

The startup launcher created later will use this Node.js 22 installation
without changing the normal global `node` and `npm` commands.

## 5. Clone FreeLLMAPI

``` bash
cd ~
git clone https://github.com/tashfeenahmed/freellmapi.git
cd ~/freellmapi
```

## 6. Install dependencies

``` bash
cd ~/freellmapi
PATH="$PREFIX/opt/nodejs-22/bin:$PATH" npm install --no-audit --no-fund
```

On Android, a warning about the optional `better-sqlite3` package may be
harmless because FreeLLMAPI can use Node's built-in SQLite support on
this platform. If npm explicitly asks you to approve dependency install
scripts, approve the `esbuild` script and run the install command again.

## 7. Create a short startup command

Instead of typing the full startup command every time, create a launcher
named `freellmapi` once:

``` bash
mkdir -p "$PREFIX/bin"
cat > "$PREFIX/bin/freellmapi" <<'EOF'
#!/data/data/com.termux/files/usr/bin/bash
cd "$HOME/freellmapi" || exit 1
export PATH="$PREFIX/opt/nodejs-22/bin:$PATH"
exec npm run dev
EOF
chmod +x "$PREFIX/bin/freellmapi"
```

After creating it, start FreeLLMAPI whenever you need it with:

``` bash
freellmapi
```

Keep that Termux session open while using the server. Press `Ctrl + C`
in that session to stop it.

## 8. Open the dashboard

With FreeLLMAPI running, open this address in your Android browser:

**Dashboard:** <http://localhost:5173>

The local API server listens on:

**API server:** <http://localhost:3001>

API base URLs:

  API compatibility        Base URL
  ------------------------ ----------------------------
  OpenAI-compatible        `http://localhost:3001/v1`
  Anthropic Messages API   `http://localhost:3001`

## 9. Complete the first-time setup

1.  Open the dashboard at <http://localhost:5173>.
2.  Complete the first-run account setup. This creates the local
    dashboard account.
3.  Open **Keys** and add the credentials for the upstream providers you
    want to use. Some keyless providers may already be enabled,
    depending on the current catalog.
4.  Configure the **Fallback Chain** and choose the provider order you
    want.
5.  Copy the **Unified API Key** from the Keys page and store it
    securely. Do not share it or commit it to a public repository.
6.  If you plan to use Claude Code through an Anthropic-compatible
    client, configure the Anthropic model-family mappings. Use `auto`
    for the relevant family when you want FreeLLMAPI to choose from its
    configured routing and fallback setup.

Provider availability, model compatibility, and routing behavior depend
on the current FreeLLMAPI catalog and the providers you have enabled.

## 10. Connect Claude Provider Manager

Claude Provider Manager is a separate project. Visit its official
repository for installation instructions:

**<https://github.com/aliasnull/claude-provider-manager>**

After installing Claude Provider Manager in Termux, add a provider with
these settings:

  -----------------------------------------------------------------------
  Setting                             Value
  ----------------------------------- -----------------------------------
  Provider name                       `FreeLLMAPI` (or your preferred
                                      name)

  Provider type                       `Anthropic`

  Base URL                            `http://localhost:3001`

  API key                             The Unified API Key copied from
                                      FreeLLMAPI

  Default model                       A supported Claude model alias, for
                                      example `claude-sonnet-4-5`
  -----------------------------------------------------------------------

Keep the relevant Anthropic model-family mapping in FreeLLMAPI set to
`auto` if you want FreeLLMAPI to handle upstream model selection and
fallback. Then activate the FreeLLMAPI provider in Claude Provider
Manager and launch Claude Code using your usual workflow.

> **Note:** The default model name sent by Claude Code and the upstream
> model selected by FreeLLMAPI are different layers. Automatic upstream
> routing depends on the FreeLLMAPI mapping and Fallback Chain
> configuration.

## 11. Stop FreeLLMAPI

In the Termux session running FreeLLMAPI, press:

``` text
Ctrl + C
```

If you enabled a Termux wake lock, release it with:

``` bash
termux-wake-unlock
```

## 12. Complete cleanup / uninstall

> **Warning:** These steps permanently delete the FreeLLMAPI project
> directory, its local database, generated encryption key, dashboard
> account data, stored provider credentials, and installed project
> dependencies. Back up anything you need before continuing.

### 12.1 Stop the server

Press `Ctrl + C` in the Termux session running FreeLLMAPI.

### 12.2 Remove FreeLLMAPI and its local data

``` bash
rm -rf ~/freellmapi
```

### 12.3 Uninstall the additional Node.js 22 package

``` bash
pkg uninstall nodejs-22
```

Confirm the removal if prompted.

### 12.4 Remove any remaining Node.js 22 directory

``` bash
rm -rf "$PREFIX/opt/nodejs-22"
```

This targets the isolated Node.js 22 directory used by this guide. Do
**not** delete `$PREFIX/bin/node` or uninstall the regular `nodejs`
package unless you intentionally want to remove or change your global
Node.js installation.

### 12.5 Optional: uninstall TUR

Only do this if you installed TUR solely for this setup and no other
installed package or workflow depends on it:

``` bash
pkg uninstall tur-repo
```

If you use other packages from TUR, leave it installed.

## Important notes

-   This guide uses the development command supplied by the project
    (`npm run dev`). Keep the Termux session running while FreeLLMAPI is
    in use.
-   Android may suspend Termux in the background. If needed, install
    Termux:API from a compatible source and use `termux-wake-lock` while
    the server is running. Release it with `termux-wake-unlock` after
    stopping the server.
-   Keep the dashboard and API bound to local access unless you
    understand the security implications of exposing them to other
    devices.
-   Do not expose the development server directly to the public
    internet.
-   Never publish your Unified API Key or upstream provider credentials.
-   Project commands, dashboard labels, provider availability, and model
    catalogs may change. Check the upstream documentation if a step
    differs from your version.

## Official project links

-   [FreeLLMAPI repository](https://github.com/tashfeenahmed/freellmapi)
-   [FreeLLMAPI Android / Termux installation
    guide](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/install/02-android-termux.md)
-   [Claude Provider Manager
    repository](https://github.com/aliasnull/claude-provider-manager)
-   [Termux project](https://github.com/termux/termux-app)
-   [Termux User Repository
    (TUR)](https://github.com/termux-user-repository/tur)
