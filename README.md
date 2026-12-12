# Messages

<img src="docs/screenshot.png" width="270" alt="SMS thread with a delivery indicator and message composer">

A Qt 6 SMS client for Linux phones. Browse conversations, search by contact name, send and retry messages and check delivery reports. The composer estimates the number of SMS parts for GSM and Unicode text.

## How it connects

[Phone](https://github.com/BLTs-Ice/phone) runs the user agent that owns `org.omarchy.Phone`. It manages the modem connection, SMS submission, delivery reports and the database. Messages reads `~/.local/share/phone/phone.sqlite` in read-only mode and requests changes through D-Bus. If the agent is unavailable, saved conversations remain readable.

The [provider guide](https://github.com/BLTs-Ice/phone/blob/main/docs/modems.md) explains how to attach a different modem service. No board paths or SIM credentials are required in Messages. The hardware integration was tested on a Linux iPhone 8 Plus (D211). Other models need a compatible provider.

Names come from the shared [Contacts](https://github.com/BLTs-Ice/contacts) vCard directory. Add an unknown number from the conversation view. The single window accepts `sms:` and `smsto:` links and exposes `Show` and `Open(number)` on `org.omarchy.MessagesApp`. Portrait mode uses one page at a time. In landscape, the list and conversation share the screen.

## Build and install

Use a C++17 compiler, CMake 3.21 or newer, Qt 6 with Quick Controls, QML, Network, D-Bus, SVG, image formats, SQLite and Qt Test. The [test workflow](.github/workflows/test.yml) lists the Arch Linux packages.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --build build -j2
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software ctest --test-dir build --output-on-failure
cmake --install build
```

## Try sample data

The demo uses a temporary directory. Run it in a separate session with no active telephony agent.

```sh
dir="$(mktemp -d)"
tools/demo-store "$dir/demo.sqlite"
MESSAGES_STORE="$dir/demo.sqlite" dbus-run-session -- ./build/messages
```

## Language and appearance

[English](src/i18n/en.json) and [Turkish](src/i18n/tr.json) are embedded in the app. The language follows `~/.config/omarchy/language`. English is the fallback. For a new language, add the translated JSON next to these files and register it in [resources.qrc](src/resources.qrc). Preserve placeholders and plural categories. Run the catalog tests before submitting a change.

All three apps honor `PHONE_COUNTRY_CODE`. A Turkish system locale or the value `90` enables Turkish national number formatting. In other regions national numbers pass through as dialled. An explicit international prefix is preserved. Use the same setting for the agent and all three apps.

The [icon template](share/messages.svg.tpl) follows the Omarchy palette. A package can place it at `$OMARCHY_PATH/icons/papercraft/messages.svg.tpl` and in the corresponding Arcade directory. Per-user overrides live in `~/.config/omarchy/icons/<set>/`. Omarchy leaves an existing user SVG in place. Keep a backup of the stock [SVG](share/messages.svg) when converting a local installation. Reinstalling Messages preserves an existing theme link.

## Shortcuts

| Key | Action |
| --- | --- |
| `N`, `Ctrl+N` | Write a new message |
| `/` | Search the conversations |
| `↑` `↓` | Pick a conversation |
| `Enter` | Open it, or send what is written |
| `Shift+Enter` | Start a new line |
| `Esc` | Leave the field, or go back |
| `?`, `F1` | Show or hide the shortcuts |
| `Q`, `Ctrl+Q` | Quit |

## License

[MIT](LICENSE).
