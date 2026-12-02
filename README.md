# Misago Static Pages Plugin
## V1.0.0
A simple plugin for the forum software [Misago](https://github.com/rafalp/Misago) that allows administrators to create and manage static pages through the Admin Control Panel (ACP).\\

Static pages are intended for informational content that does not deed to be published as a forum thread.

### Compatibility
Developed and tested wth Misago 0.39.6.

## Features
- Adds a **Static Pages** entry to the ACP sidebar.
- Create, edit and delete static pages.
- Uses the [Quill](https://quilljs.com/) rich text editor for formatting page content.
- Displays each page's URL in the ACP, allowing it to be copied and used in custom forum menu entries.
- Pages are accessible under /pages/<slug>/.
- Static pages integrate with the existing Misago forum layout and theme.

Note: Uploading or inserting images into page content is currently not supported.

Static pages can be used for additional information such as an Impressum or other informational content.

### Localization
- English (default)
- German (fully translated)

## Installation
The following instructions apply to installations based on [Misago Docker](https://github.com/rafalp/misago_docker). \
Run the commands from the root directory of your Misago Docker installation.
- Clone this repository into the misago/plugins/ directory:\
`git clone https://github.com/rolfmeles/misago-static-pages-plugin.git --depth=1`
- Rebuild the forum so Misago can load the plugin:\
`./appctl rebuild`
- Apply the database migrations:\
`./appctl manage.py migrate`\
- Collect the plugin's static files: \
`./appctl manage.py collectstatic`\
- Rebuild the forum once more:\
`./appctl rebuild`

The plugin should now be available in the ACP under **Static Pages**.

## Bugs
If you encounter any bugs, please open an issue in this GitHub repository or report it into the corresponding thread on the official Misago forum.

## Copyright and license
Misago Static Pages Plugin\
Copyright © 2026 Rolf T. Meles

This program comes with ABSOLUTELY NO WARRANTY.

This is free software, distributed under the terms of the **GNU General Public License, version 2.0 (GPL-2.0)**. See the LICENSE file for the full license text.
