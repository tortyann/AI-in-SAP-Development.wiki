**[I take no personal responsibility for any information shared here. Usage of information is under complete and solely under your own responsibility.]**

# How To

## Index
A1. Install the ABAP Remote Filesystem extension in Visual Studio Code

A2. Find Server URL for Visual Studio Code

A3. Use Claude to perform code review in Visual Studio Code

A4. Enable Eclipse ADT MCP Server



## A1. To install the ABAP Remote Filesystem extension in Visual Studio Code
To install the ABAP Remote Filesystem extension in Visual Studio Code, follow these steps.

### 1. Install the extension from VS Code Marketplace

Open VS Code and:

1. Go to the **Extensions** panel
   (`Ctrl + Shift + X`)

2. Search for:

   ```
   ABAP Remote Filesystem
   ```

3. Install the extension published by `murbani`.

Official Marketplace page:

[[ABAP Remote Filesystem Marketplace Page](https://marketplace.visualstudio.com/items?itemName=murbani.vscode-abap-remote-fs&utm_source=chatgpt.com)](https://marketplace.visualstudio.com/items?itemName=murbani.vscode-abap-remote-fs&utm_source=chatgpt.com)

The extension allows direct ABAP development against SAP systems from VS Code using ADT APIs. ([[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=murbani.vscode-abap-remote-fs&utm_source=chatgpt.com)][1])

---

### 2. Alternative: Install via command line

If you prefer terminal installation:

```bash
code --install-extension murbani.vscode-abap-remote-fs
```

You can also install a downloaded `.vsix` manually:

```bash
code --install-extension vscode-abap-remote-fs-1.7.20.vsix
```

VSIX installation is supported directly in VS Code. ([[vsixhub.com](https://www.vsixhub.com/vsix/5293/?utm_source=chatgpt.com)][2])

---

### 3. Prerequisites in SAP System

Your SAP backend must support:

* **ADT (ABAP Development Tools)**
* HTTPS access
* SICF services for ADT activated

Typical ADT endpoint:

```text
https://<host>:<port>/sap/bc/adt
```

Usually available on:

* SAP S/4HANA
* SAP NetWeaver AS ABAP
* SAP BTP ABAP Environment

You also need:

* SAP username/password
* Developer authorizations
* ADT authorizations (`S_ADT_RES` etc.)

---

### 4. Connect to SAP System

After installation:

1. Open Command Palette:

   ```
   Ctrl + Shift + P
   ```

2. Run:

   ```text
   ABAP FS: Connect to an ABAP System
   ```

3. Enter:

   * System URL
   * Client
   * Username
   * Password

Example:

```text
https://myserver.company.com:443
Client: 100
```

---

### 5. Trust Certificates (Important)

Many SAP systems use corporate/self-signed certificates.

If connection fails with SSL errors:

#### Option A — Import certificate into OS trust store

Recommended for enterprise environments.

#### Option B — Temporarily disable strict SSL

In VS Code settings:

```json
"http.proxyStrictSSL": false
```

or Node setting:

```bash
NODE_TLS_REJECT_UNAUTHORIZED=0
```

Only use this temporarily in development environments.

---

### 6. Common Issues

#### “Could not connect to ADT”

Check:

* `/sap/bc/adt` reachable in browser
* HTTPS certificate validity
* VPN connectivity
* SAP ICM active

---

#### “403 Forbidden”

Usually authorization issue.

Required:

* ADT developer roles
* Repository access
* Package/object authorization

---

#### “Cannot load object”

Often caused by:

* Missing transport layer authorization
* Unsupported backend release
* Inactive ADT services

---

### 7. Recommended Companion Extensions

Useful alongside ABAP FS:

* GitLens
* ESLint
* Prettier
* GitHub Copilot

ABAP FS also increasingly integrates with AI tooling and MCP workflows. ([[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=murbani.vscode-abap-remote-fs&utm_source=chatgpt.com)][1])

---

### 8. Important Architectural Note

ABAP Remote Filesystem is **not** a full replacement for ABAP Development Tools yet.

Compared to ADT:

* Strong for lightweight editing and AI-assisted workflows
* Good for Git-centric development
* Still less mature for enterprise debugging and deep repository tooling

Community discussions consistently mention this tradeoff. ([[Reddit](https://www.reddit.com/r/abap/comments/1c7qfqe/adt_in_vs_code/?utm_source=chatgpt.com)][3])

---

### 9. GitHub Repository

Official source code and documentation:

[[ABAP Remote Filesystem GitHub Repository](https://github.com/marcellourbani/vscode_abap_remote_fs?utm_source=chatgpt.com)](https://github.com/marcellourbani/vscode_abap_remote_fs?utm_source=chatgpt.com)

[1]: https://marketplace.visualstudio.com/items?itemName=murbani.vscode-abap-remote-fs&utm_source=chatgpt.com "ABAP remote filesystem - Visual Studio Marketplace"
[2]: https://www.vsixhub.com/vsix/5293/?utm_source=chatgpt.com "ABAP Remote Filesystem 1.7.20 VSIX (Latest Version) - VsixHub"
[3]: https://www.reddit.com/r/abap/comments/1c7qfqe/adt_in_vs_code/?utm_source=chatgpt.com "ADT in VS Code"

## A2. Find server URL for Visual Studio Code - Getting Started with ABAP FS
In 'Getting Started with ABAP FS', one needs to 'Open Connection Manager'. Here, a server URL needs to be provided. How can that be found? 

1. Run SMICM.
2. Goto --> Services
3. Replace "server" in 'https://server:44300' with the corresponding server you see.





## A3. Use Claude to perform code review in Visual Studio Code


### Option 1: /code-review slash command (built-in skill)
Select your ABAP code in the editor, then in the Claude Code chat:


/code-review
Or with effort levels:


/code-review high
Levels: low, medium (default), high, max, ultra (deep multi-agent, cloud-billed).

Add --fix to auto-apply suggestions, or --comment to post as inline PR comments.


### Option 2: Direct chat with selection

Select the ABAP code you want reviewed in your editor
Ask Claude directly, e.g.:
"Review this ABAP for performance issues"
"Check this SELECT statement for missing index hints"
"Is this BAPI call handling errors correctly?"
The selected code is automatically included as context.


### Option 3: Open a file and ask
With the file open, just ask:

"Review <file> for common ABAP anti-patterns"

Claude can read the file and give targeted feedback.

Tips for ABAP-specific reviews
Be explicit about what you want checked, since ABAP has specific concerns:

"Check for SELECT * usage and missing WHERE clauses"
"Look for missing COMMIT WORK / ROLLBACK WORK patterns"
"Review this for CDS view best practices"
"Check for hardcoded client or language keys"
"Does this follow the clean ABAP style guide?"

Limitation
Claude Code doesn't run or compile ABAP — it reviews statically. For runtime behavior, you still need an SAP system. But for logic, style, and pattern review it works well.


## A4. Enable Eclipse ADT MCP Server
1. Installed ADT for Eclipse
2. Windows -> Preferences -> ABAP Development -> MCP Server
3. Here, check 'Enable ADT MCP Server' and 'Apply'

4. GitHub Copilot --> MCP 
  "servers": {
     "abap-mcp": {
      "url": "http://localhost:2234/mcp",
       "requestInit": {
         "headers": {
           "Authorization": "Bearer <TOKEN>"
         }
       }
      }

5. When clicking on 'Apply', a pop-up appears.
6. If a pop-up appears, check the reason. If no pop-up appears, then everything is good. Clicl 'Apply & Close'.

Reference: https://help.sap.com/docs/abap-ai/generative-ai-in-abap-cloud/enabling-adt-mcp-server-6f6e72852b9746ffbe083d5a818fbbec