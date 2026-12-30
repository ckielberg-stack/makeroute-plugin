# Makeroute

Building something physical with an AI assistant? Makeroute helps your assistant pick real parts with published dimensions and check manufacturing limits before drawing CAD, tells you what stands between a design and an order part by part, and finds who can make or sell each part.

## Install it

In a terminal. Then start a new session, or type `/reload-plugins` in Claude Code.

Claude Code:

```sh
claude plugin marketplace add ckielberg-stack/makeroute-plugin && claude plugin install makeroute@makeroute
```

Codex:

```sh
codex plugin marketplace add ckielberg-stack/makeroute-plugin && codex plugin add makeroute@makeroute
```

Gemini CLI:

```sh
gemini extensions install https://github.com/ckielberg-stack/makeroute-plugin
```

Antigravity CLI. Made from Google's documentation, and not tried by us:

```sh
agy plugin install https://github.com/ckielberg-stack/makeroute-plugin
```

GitHub Copilot CLI:

```sh
copilot plugin marketplace add ckielberg-stack/makeroute-plugin && copilot plugin install makeroute@makeroute
```

Grok Build in the terminal. It asks for `--trust`, since a plugin can run scripts on your computer. We have not tried the desktop app, formerly Cursor:

```sh
grok plugin install ckielberg-stack/makeroute-plugin --trust
```

Any other agent: add `https://makeroute.app/mcp` as an MCP server over HTTP. Then add the skill, and choose your agent when the command asks. We tried this with OpenCode:

```sh
npx skills add ckielberg-stack/makeroute-plugin -g
```

## Use it

Describe what you want to build—or give your assistant an existing design—and ask how to design or get it made. Before drawing CAD, it can look up ready-made hardware components with real dimensions and check sourced manufacturing limits for your process and material. Once you have a design, it reads it and shows a build plan: which parts can be ordered now, which decisions are yours, what is missing, and every safety warning the design contains. It can measure a STEP, STL, 3MF or OBJ file and say whether the model is whole, how thin its walls are and whether it is small enough to make. It can measure a DXF or SVG drawing of a flat part too, and say whether the lines are closed and the holes large enough for the sheet. From the Gerber and drill files of a circuit board it says whether every layer is there and whether tracks, gaps and holes are large enough to make. It also compares the sizes where a circuit board meets its enclosure and battery. Ask who can make or sell a part to search the supplier directory. When you have chosen a company, it prepares a quote request for you to send.

- "I designed a device with AI. What is missing before I can order the parts?"
- "Who can print a PA12 part with MJF from a STEP file and deliver to Germany?"
- "Find shops that sell development boards and deliver to the United States."

Makeroute never places orders or takes payment. You order from the supplier. It certifies nothing as safe.

## What it contains

A skill and, in the plugin that you install from our repository, the connection to the Makeroute MCP server. The skill is instructions, and three scripts that measure a model file, a flat drawing or a circuit board's files. Your assistant runs them where the file is, which can be your computer. They read the file you name, print measurements and send nothing. For a STEP file it needs the free package `occt-import-js`, which your assistant installs from npm in a temporary folder. When the server cannot be reached, the skill falls back to its own checklists.

## Data

[Privacy](https://makeroute.app/privacy)

With the server connected, the assistant sends it a description of the design: title, file names, parts, sizes, materials, sources and safety warnings. The files are not sent, only measurements of them. The server stores the plan. No account is needed, and anyone who has a plan's id can read and change it. If you ask for a link to share, anyone who has the link can read the whole plan but not change it, until you ask for the link to be withdrawn. After an order, and only if you agree, the assistant can send a report of whether a part arrived, fit and worked. Reports are stored for review and not published. Part lookups, manufacturing limit lookups, supplier searches and quote requests send only the query parameters and are not stored. Makeroute sends nothing to any company. Without the server, the skill sends nothing to Makeroute. If you ask the assistant to search the directory on the website, the address it opens says what you need, such as material and country.
