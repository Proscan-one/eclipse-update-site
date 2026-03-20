# ProScan Eclipse Update Site

Eclipse P2 update site for the ProScan Security Scanner plugin.

## Install

In Eclipse:

1. Go to **Help > Install New Software...**
2. Click **Add...**
3. Enter:
   - Name: `ProScan`
   - Location: `https://proscan-one.github.io/eclipse-update-site/`
4. Click **Add**
5. Select **ProScan Security Scanner**
6. Click **Next** and follow the installation wizard
7. Restart Eclipse when prompted

## Requirements

- Eclipse 2023-12 (4.30) or newer
- Java 17+
- A running [Proscan](https://proscan.one) instance

## Configuration

After installation:

1. Go to **Window > Preferences > ProScan**
2. Set **Server URL** to your Proscan instance
3. Set **API Key** to a token from Proscan (Settings > API Tokens)

## Features

- Inline markers for security findings in the Problems view
- Findings view grouped by severity
- Quick-fix proposals with autofix from the Proscan server
- Auto-scan on build (configurable)
- Manual scan commands (Project > Scan Project with ProScan)

## Links

- Website: [proscan.one](https://proscan.one)
- Documentation: [Proscan-hub/docs](https://github.com/Proscan-hub/docs)
