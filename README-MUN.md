# Brightspace connector for Memorial University (MUN)

This is a copy of the Brightspace connector that signs in to MUN (`https://online.mun.ca`) by itself.
MUN opens a page with a **MUN Login** button first. The creator's version never clicked it. This copy does, then fills in MUN's login form at `login.mun.ca`.

## Install (Mac or Windows)

1. Install [Node.js](https://nodejs.org/) 22 or newer, and Git.
2. In a terminal:

```bash
git clone https://github.com/sjlhillyard-source/brightspace-mcp-server.git
cd brightspace-mcp-server
npm ci
npm run build
node build/setup.js --mun
```

3. Setup asks for your MUN Login ID and password. **You type the password yourself, in the terminal.** It goes into your computer's password store (Keychain on Mac), never into a file and never into a chat. On a Mac, when Keychain asks about `node`, choose **Always Allow**.
4. Setup connects the tool to Claude. Check that the `brightspace` entry runs your local copy: `node /full/path/to/brightspace-mcp-server/build/index.js`, with the setting `D2L_NO_UPDATE_CHECK=1`. That setting must stay on. Without it, an update check can swap this copy for the creator's version, which has no MUN fix.
5. Restart Claude.

## Test the sign-in once

```bash
D2L_NO_UPDATE_CHECK=1 node build/auth-cli.js
```

Then ask Claude: "Sign in to Brightspace and list my courses."

## Safety rules in the code

- The password only goes to `https://login.mun.ca`.
- If MUN rejects the password, it stops after one try, so your account does not get locked.
- If MUN ever sends the login to Microsoft, the normal Microsoft steps take over.

## Updating

```bash
git pull
npm ci
npm run build
```

Then restart Claude.
