# Feeduna MCP connector

Collect feedback on the exact feature, AI answer, or data result a customer saw.
Your team can review the report in Feeduna and send it to Linear.

When a user reports an AI answer, the Linear draft keeps the version they saw.
[See the finished AI-answer issue](https://app.feeduna.com/demo?example=ai-answer&view=issue)
or [report an answer, regenerate it, and reopen the saved version](https://app.feeduna.com/guides/ai-answer-feedback#answer-example-title).
Both examples are open without an account.

<details>
<summary>See the regenerated answer and its Linear draft</summary>

[![Simulated example showing a regenerated v3 answer and a Linear draft that opens the reported v2 answer](docs/ai-answer-proof.png)](https://app.feeduna.com/guides/ai-answer-feedback#answer-example-title)

</details>

In a client connected to the [hosted sample](https://app.feeduna.com/guides/install-feeduna-mcp#mcp-demo), call `feeduna_demo_report` with `{ "example": "ai-answer" }`. It returns the reported answer version and a simulated Linear draft. Open `shareIssueUrl` to review or forward the finished example without signing in. Use `testLinearUrl` to sign in and review a test issue in your own Linear team before adding a card.

[Try a sample in your MCP client](https://app.feeduna.com/guides/install-feeduna-mcp#mcp-demo).
Connect to `https://app.feeduna.com/api/mcp/demo` and run `feeduna_demo_report`
with empty arguments to see the company-search sample and its Linear draft.
The sample requires no Feeduna account or API key.

For a company-record correction, ask your MCP client to call `feeduna_demo_report`
with `{ "example": "company-record" }` and show `shareIssueUrl` and `testLinearUrl`.
Open the share link to see the finished correction, or use the test link to
review it in your own Linear team before adding a card.

[See the finished company-search issue](https://app.feeduna.com/demo?example=data-result&view=issue)
or [try it in your Linear team](https://app.feeduna.com/go/linear-sample).
Sign in and connect Linear to review the same region-filter request before adding a card.

In a client that browses the [MCP Registry](https://registry.modelcontextprotocol.io/?q=feeduna),
choose **Feeduna sample** (`com.feeduna.app/demo`) to try the sample without a key. Choose
**Feeduna** (`com.feeduna.app/mcp`) to connect your own app with a Feeduna key.

[Run the sample in Codex CLI](#try-the-sample-in-codex-cli) ·
[Try the sample in Claude](#try-the-sample-in-claude-desktop) ·
[Run the sample in Gemini CLI](#try-the-sample-in-gemini-cli) ·
[Try the API-charge sample in Antigravity CLI](https://app.feeduna.com/guides/install-feeduna-mcp#usage-charge-sample) ·
[Call the sample with curl](#call-the-sample-with-curl) ·
[Open the sample in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522feeduna-demo%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapp.feeduna.com%252Fapi%252Fmcp%252Fdemo%2522%257D) ·
[Open the browser demo](https://app.feeduna.com/demo?example=data-result&from=mcp) ·
[Start a 14-day trial](https://app.feeduna.com/billing?intent=trial&flow=data-result&from=mcp) ·
[Open API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp)

[Connect Codex CLI directly](#connect-codex-cli-directly) ·
[Connect Claude Code directly](#connect-claude-code-directly) ·
[Connect Cursor Desktop](https://app.feeduna.com/guides/install-feeduna-mcp#cursor-mcp) ·
[Connect Gemini CLI](https://app.feeduna.com/guides/install-feeduna-mcp#gemini-mcp) ·
[Connect Antigravity CLI](#connect-antigravity-cli) ·
[Install the local MCP bundle](#install-the-mcp-bundle)

[![A company search feedback example beside its Linear draft, with the exact result ID attached](https://app.feeduna.com/brand/feeduna-data-result-demo-v1.png)](https://app.feeduna.com/demo?example=data-result&from=mcp)

[Try a Linear draft with your own screenshot](https://app.feeduna.com/review/preview?sample=public&flow=data-result&from=mcp)
before signing in. Open the sample widget, choose a screenshot, and select **Finish sample** to preview the draft.
You can cover private details and mark the exact spot. The sample stays in your browser.
Customize the button there or try the widget before signing in
[on your hosted preview](https://app.feeduna.com/docs#try-preview) or [on localhost](https://app.feeduna.com/docs#try-local).
For a Next.js app, follow the [App Router setup](https://app.feeduna.com/guides/nextjs-feedback-widget).
To test delivery with a fictional image, [review a marked screenshot in your own Linear team before adding a card](https://app.feeduna.com/review?view=setup&flow=website-screenshot&from=linear-screenshot).

Building a usage dashboard? [Try a fictional US$0.92 API charge in your browser](https://app.feeduna.com/demo?example=usage&row=evt_demo_0197)
or [try the same charge on the hosted MCP sample](https://app.feeduna.com/guides/install-feeduna-mcp#usage-charge-sample).
Call `feeduna_demo_report` with `{"example":"api-usage-charge"}` to see the event ID, billing month, price ID, and Linear draft.
Open `shareIssueUrl` to see the finished issue, or `testLinearUrl` to review it in your Linear team before adding a card.
[Get the code for your own usage rows](https://app.feeduna.com/guides/api-usage-feedback).
[Try a revised monthly statement](https://app.feeduna.com/docs#monthly-usage-feedback)
to see how a report keeps the total the customer saw after a late adjustment.

Running an API without a web app? [Send your first REST report](https://app.feeduna.com/docs#submit-api-report).
Add your API’s HTTPS address in Feeduna and use a key scoped to **Submit new feedback**.
Once collection is active, reports from your backend reach the same Feeduna inbox for Linear review.

Building a company directory or enrichment app? [Try a correction to one record](https://app.feeduna.com/demo?example=data-record&from=mcp)
or [add a report button that keeps the exact version](https://app.feeduna.com/guides/data-record-feedback#attach-record).
After signing in and connecting Linear, you can [review and send one fictional record correction to your team before adding a card](https://app.feeduna.com/review?view=setup&flow=data-record&from=record-demo).

Start with a key that can read installation instructions. You can grant access
to read, export, or submit feedback when your tool needs it.

## Try the sample in Codex CLI

From a terminal with Codex CLI signed in, run this one-off sample. It uses no
Feeduna key and leaves your Codex configuration and your working files untouched.

```sh
codex exec --ephemeral --ignore-user-config --skip-git-repo-check --sandbox read-only \
  -c 'mcp_servers.feeduna_sample.url="https://app.feeduna.com/api/mcp/demo"' \
  -c 'mcp_servers.feeduna_sample.enabled_tools=["feeduna_demo_report"]' \
  -c 'mcp_servers.feeduna_sample.required=true' \
  'Call feeduna_demo_report on feeduna_sample once with empty arguments. Use no other tools. Show the sample Linear draft and the shareIssueUrl, testLinearUrl, and setupWidgetUrl links.'
```

Open `shareIssueUrl` to review or share the finished company-search issue without
signing in. Use `testLinearUrl` to review the issue in your own Linear team
before adding a card. Open `setupWidgetUrl` to add your own app and preview
its widget.

## Try the sample in Claude Desktop

1. On the web, open [Claude Plugins](https://claude.ai/plugins) and choose **Connectors → Add → Add custom connector**.
   In Claude Desktop, choose **Plugins → Add → Add custom connector**.
2. Enter `https://app.feeduna.com/api/mcp/demo`. Choose **No sign-in** and add the connector.
3. On the web, choose **Try in chat**. In a new Desktop chat, choose **+ → Plugins → Connectors** and enable the sample.
   Ask Claude to run `feeduna_demo_report` and show `shareIssueUrl` and `testLinearUrl`. Allow the sample read once if prompted.

Open `shareIssueUrl` to see the simulated report and its finished Linear draft
without a Feeduna account or key. Open `testLinearUrl` to review the issue in
your own Linear team before adding a card.
See [Claude’s connector setup instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
or [open the same sample in your browser](https://app.feeduna.com/demo?example=data-result&from=mcp).

## Try the sample in Gemini CLI

With Node.js 22 or later, install the [Feeduna Gemini extension v0.1.8](https://github.com/performeon/feeduna-mcp/releases/tag/v0.1.8)
without a Feeduna account or key:

```sh
gemini extensions install https://github.com/performeon/feeduna-mcp --skip-settings
```

Using the command from the [Gemini CLI gallery](https://geminicli.com/extensions/?name=performeonfeeduna-mcp)?
Press Enter at the **Feeduna setup key** prompt to leave it blank. If Gemini reports missing settings,
you can still run the sample below.

Start Gemini CLI and ask it to run `feeduna_demo_report` with
`{"example":"ai-answer"}`. Ask Gemini to show the original answer version,
the Linear draft and `testLinearUrl`. Open that link to sign in and review
the same fictional report with your Linear team before adding a card.

Use `{"example":"company-record"}` for a company-record correction or empty
arguments for a company-search report.

Already installed Feeduna? If you installed without `--ref`, run
`gemini extensions update feeduna`. Gemini CLI 0.72.1 keeps a pinned tag when
updating. To switch from an older pinned tag, run
`gemini extensions uninstall feeduna`, then run the install command above.

### Try the hosted sample in a temporary project

In a temporary folder, add the hosted sample to that folder’s Gemini settings:

```sh
gemini mcp add --scope project --transport http feeduna-demo https://app.feeduna.com/api/mcp/demo
```

Start Gemini CLI in the same folder, sign in to Gemini if needed, and ask it
to run `feeduna_demo_report` and show `shareIssueUrl`, `testLinearUrl`, and
`setupWidgetUrl`. Approve the read if prompted. Open `shareIssueUrl` to see
the simulated report and its finished Linear draft without a Feeduna account
or key. Use `testLinearUrl` to review it in your own Linear team before adding
a card.

## Call the sample with curl

Run one request to Feeduna’s hosted sample to see the JSON response before
setting up an MCP client. It works without a Feeduna account or key.

```sh
curl -fsS --max-time 15 https://app.feeduna.com/api/mcp/demo \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data-binary '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "feeduna_demo_report",
      "arguments": {"example": "ai-answer"}
    }
  }'
```

`result.structuredContent` includes the reported answer version and a simulated
Linear draft. Open `shareIssueUrl` from that object to review or share the
finished issue without signing in. Use `testLinearUrl` to review the same
example in your own Linear team before adding a card.

## Connect Codex CLI directly

1. Open [API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp),
   select your app or environment, and create a key with only
   **Read setup instructions** (`setup:read`).
2. Add this entry to your user `~/.codex/config.toml`. If you already have a
   `feeduna` entry, update it. Make `FEEDUNA_API_TOKEN` available in the private
   environment that launches Codex.

   ```toml
   [mcp_servers.feeduna]
   url = "https://app.feeduna.com/api/mcp"
   bearer_token_env_var = "FEEDUNA_API_TOKEN"
   ```

3. Start a new Codex session and ask it to run `feeduna_get_setup`. The result
   includes your app name, origin, and widget snippet. Check these against
   App setup before installing the snippet.

The hosted connection uses Streamable HTTP. See the
[setup guide](https://app.feeduna.com/guides/install-feeduna-mcp#hosted-mcp)
for a copyable configuration and terminal instructions.

## Connect Claude Code directly

1. Open [API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp),
   select your app or environment, and create a key with only
   **Read setup instructions** (`setup:read`).
2. Open **Connect Claude Code** in the [hosted setup guide](https://app.feeduna.com/guides/install-feeduna-mcp#hosted-mcp).
   Use its copyable `.mcp.json` configuration and set the key in the environment that launches Claude Code.
3. Ask Claude Code to call `feeduna_get_setup`. Verify the app name and origin before installing the returned snippet.

## Connect Antigravity CLI

Install the setup plugin from GitHub with Antigravity CLI and Git available in your terminal:

```sh
agy plugin install https://github.com/performeon/feeduna-mcp/tree/main/antigravity
```

From an existing checkout, run:

```sh
agy plugin install ./antigravity
```

In [API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp),
select your app or environment and create a key with only **Read setup instructions** (`setup:read`).
In Antigravity, open `/plugin`, select **Feeduna**, and enter the key in the plugin's setup prompt.
Ask Antigravity to run `feeduna_get_setup` and check the returned app name and origin before installing the widget.

## Install the MCP bundle

You can [try the hosted Claude Desktop sample](#try-the-sample-in-claude-desktop) without a Feeduna key.

The downloadable bundle runs over local stdio on Node.js 22 or later and uses a scoped Feeduna key.

1. Open [API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp).
   Sign in if needed and select or add your app.
2. Name the key. For the first check, keep **Read setup instructions** (`setup:read`)
   selected and leave **Read and export feedback** and **Submit new feedback**
   off. Choose **Create key**. Add report permissions later if your tool needs them.
3. Download [Feeduna MCP 0.1.5](https://app.feeduna.com/downloads/feeduna-mcp-0.1.5.mcpb)
   and its [SHA-256 checksum](https://app.feeduna.com/downloads/feeduna-mcp-0.1.5.mcpb.sha256).
   From the download folder, run `shasum -a 256 -c feeduna-mcp-0.1.5.mcpb.sha256` on macOS or `sha256sum -c feeduna-mcp-0.1.5.mcpb.sha256` on Linux.
   Open the verified bundle in a host that supports MCPB Node bundles. Enter the key into the
   host's private Feeduna access-key field.
   The bundle includes its production JavaScript dependencies. Your host must
   provide Node.js 22 or later. Other MCP hosts can run the bundled
   `src/cli.mjs` directly with Node and `FEEDUNA_API_TOKEN` in a private environment.
4. Refresh the host's tool list. With a `setup:read` key, run
   `feeduna_get_setup` to confirm the connection and get your app's install instructions.

Stuck getting the connector to run? [Request MCP setup help](https://app.feeduna.com/setup-help?topic=mcp).

On macOS, open the `.mcpb` file with Claude Desktop to see the install preview for the local bundle.
To install from within Claude Desktop, go to **Settings → Desktop app** and select **Manage** next to
**Extensions**, then open **Advanced settings → Install Extension…** and select
the `.mcpb` file. The app includes a Node.js runtime. See
[Claude's desktop extension guide](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).

Never put the key in source control, a prompt, a URL or shared configuration.
Revoke it in Feeduna when you no longer need the integration. This bundle fixes
the API destination to https://app.feeduna.com. No API key is included.

### VS Code with the Copilot harness

1. Unpack the [v0.1.5 bundle](https://app.feeduna.com/downloads/feeduna-mcp-0.1.5.mcpb)
   as a ZIP archive. Keep `src` and `node_modules` together. Find the full paths
   to `src/cli.mjs` and your Node.js 22+ executable.
2. Create a Feeduna key with only `setup:read`. Use your secret manager to set
   `FEEDUNA_API_TOKEN` in the environment that launches VS Code or Copilot CLI.
   For a remote session, set it on the host that runs Copilot.
3. In VS Code, select the **Copilot** harness. Add the `feeduna` entry under
   `mcpServers` in your private **Copilot Global** configuration
   (`~/.copilot/mcp-config.json` by default). Copilot CLI on the same host reads
   that file too. Replace the two example paths.
   [Copilot configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

```json
{
  "mcpServers": {
    "feeduna": {
      "type": "stdio",
      "command": "/absolute/path/to/node",
      "args": ["/absolute/path/to/feeduna-mcp/src/cli.mjs"],
      "env": {
        "FEEDUNA_API_URL": "https://app.feeduna.com",
        "FEEDUNA_API_TOKEN": "${FEEDUNA_API_TOKEN}"
      },
      "tools": ["feeduna_get_setup"]
    }
  }
}
```

In a Copilot session, ask it to run `feeduna_get_setup` and tell you which app
it returned. Approve the setup tool if prompted and check its actual result.
Verified with GitHub Copilot CLI 1.0.114 and a synthetic Feeduna app.
Share the host and the step where you got stuck in the
[install-testing thread](https://github.com/performeon/feeduna-mcp/issues/1).

### Gemini CLI

For a direct HTTPS connection with a `setup:read` key, follow the
[hosted Gemini CLI setup](https://app.feeduna.com/guides/install-feeduna-mcp#gemini-mcp).

The [Gemini CLI gallery extension](https://geminicli.com/extensions/?name=performeonfeeduna-mcp)
can run a [sample without a Feeduna key](#try-the-sample-in-gemini-cli). To
connect your own app, create an expiring key with `setup:read` in
[API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp).
With Node.js 22 or later, install the extension:

```sh
gemini extensions install https://github.com/performeon/feeduna-mcp
```

Enter the key when the CLI prompts for **Feeduna setup key**. If the extension
is already installed, run `gemini extensions config feeduna` to add or change
the key. Gemini CLI stores this setting in the system keychain. Run
`gemini mcp list`, then start a new Gemini session and approve
`feeduna_get_setup` to get the widget snippet for your app.

#### Manual Gemini CLI setup

1. Unpack the [v0.1.5 bundle](https://app.feeduna.com/downloads/feeduna-mcp-0.1.5.mcpb) as ZIP. Keep `src` and `node_modules` together and use Node.js 22 or later.
2. Create an expiring Feeduna key with only `setup:read`. Make `FEEDUNA_API_TOKEN` available in the environment of the terminal that launches Gemini CLI. Keep the actual key out of `settings.json`.
3. Merge this entry into `~/.gemini/settings.json` and replace the two example paths.

```json
{
  "mcpServers": {
    "feeduna": {
      "command": "/absolute/path/to/node",
      "args": [
        "/absolute/path/to/feeduna-mcp/src/cli.mjs"
      ],
      "env": {
        "FEEDUNA_API_TOKEN": "${FEEDUNA_API_TOKEN}"
      },
      "includeTools": [
        "feeduna_get_setup"
      ]
    }
  }
}
```

Run `gemini mcp list` and look for **Connected**. In Gemini CLI, ask it to run
`feeduna_get_setup` for the installation instructions and approve the tool if
prompted. This setup reads instructions without changing your app.
Verified with Gemini CLI 0.68.0 and a synthetic Feeduna app.

### Codex CLI

For local use with Node.js 22 or later, install the setup plugin from
this repository's marketplace:

```sh
codex plugin marketplace add performeon/feeduna-mcp --ref main
codex plugin add feeduna-setup@feeduna-tools
```

Create an expiring `setup:read` key in [API and MCP settings](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp#api-and-mcp). Use your secret
manager to set `FEEDUNA_API_TOKEN` in the environment that launches Codex. Open
a new Codex session and ask it to run `feeduna_get_setup`. Confirm that the
returned project and embed snippet match your app. The plugin exposes only the
setup tool. It runs the included 0.1.1 connector with Node without downloading
a package at startup.

#### Manual Codex CLI setup

1. Download and unpack `feeduna-mcp-0.1.5.mcpb` from the [Feeduna download](https://app.feeduna.com/downloads/feeduna-mcp-0.1.5.mcpb). Use Node.js 22 or later.
2. Create an expiring Feeduna key with only `setup:read`. Use your secret manager to set `FEEDUNA_API_TOKEN` in the environment that launches Codex.
3. Add this to your user `~/.codex/config.toml`. Replace both paths with their absolute paths on your machine. Keep the actual key out of the file.

```toml
[mcp_servers.feeduna]
command = "/absolute/path/to/node"
args = ["/absolute/path/to/feeduna-mcp/src/cli.mjs"]
env_vars = ["FEEDUNA_API_TOKEN"]
enabled_tools = ["feeduna_get_setup"]

[mcp_servers.feeduna.env]
FEEDUNA_API_URL = "https://app.feeduna.com"
```

Start a Codex session and use `/mcp` to check the connection. Ask Codex to run
`feeduna_get_setup` to get the install snippet for your app. This tool reads
setup instructions. [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).

A successful result includes `data.project` (ID, name, and origin),
`data.embed_url`, and `data.snippet`. Check the project name and origin against
App setup. The snippet’s `data-project` should match `data.project.id`.

The manual setup runs the copy of `src/cli.mjs` from the 0.1.5 download. The separate marketplace plugin uses its bundled 0.1.1 connector.

## Try your first feedback report

In [App setup](https://app.feeduna.com/review?view=setup&flow=data-result&from=mcp),
add or choose your app and select **Test my widget**. Choose **Try your widget
here** to run a sample that stays in your browser before adding a card or
editing your site.

With feedback collection enabled, use **Send feedback** on the same preview.
The labelled test report appears in your Feeduna inbox.

To collect feedback from your own users, add the snippet returned by
`feeduna_get_setup`. Follow the [installation guide](https://app.feeduna.com/docs#install)
or [Next.js example](https://app.feeduna.com/docs#nextjs).

Then open **App setup → Check widget on your site** and enter the full URL of
the page where you added the snippet. Look beside the feedback button for the
result.

- **Widget connected. Feedback collection is enabled.** Use **Ask a customer
  for feedback** to copy the invitation and share it with a customer. For your
  own test, choose **Test in Feeduna**. When the customer sends a report, open
  it in the app’s inbox, review it and send it to Linear.
- **The widget is installed. Feedback collection is paused.** Select **Open
  Feeduna billing** to review your trial or subscription before
  inviting customers. Run the check again once collection is enabled.
- If the result is missing, follow the [widget troubleshooting guide](https://app.feeduna.com/docs#widget-troubleshooting).

When a customer reports an AI answer, [add a “Report this answer” button](https://app.feeduna.com/guides/ai-answer-feedback).
Pass a versioned ID from your app so your team can find the reported answer
again after regeneration. For other records and results, use
[the data feedback example](https://app.feeduna.com/docs#results).

Connect your Linear team in Feeduna’s App setup, then follow the
[first-report guide](https://app.feeduna.com/guides/customer-feedback-to-linear) to review and send one report.
See [Feeduna in the Linear Integrations directory](https://linear.app/integrations/feeduna).

## Tools

| Tool | Scope | Effect |
| --- | --- | --- |
| `feeduna_get_setup` | `setup:read` | Read app details and installation guidance |
| `feeduna_list_feedback` | `reports:read` | Read one bounded page of feedback |
| `feeduna_get_feedback` | `reports:read` | Read one receipt by UUID |
| `feeduna_export_feedback` | `reports:read` | Read one bounded export page |
| `feeduna_submit_feedback` | `reports:write` | Create a feedback receipt |

Tool discovery and every call recheck the key. Expiry, revocation, app scope,
trial/subscription state and service allowances remain enforced by Feeduna.
Pagination is explicit. A submission uses a stable receipt UUID: after a timeout,
retry only the same UUID and identical content. A timeout does not prove failure.
No automatic write retries are performed.

The connector never installs code, sends issues to Linear, implements changes,
manages keys or changes billing. Feeduna's Linear delivery requires an owner to
review and send the issue in the app. Website, feature, data-record and
data-result context are supported by the feedback API; see
https://app.feeduna.com/docs for the request schema and examples.

## Trial and pricing

[Start a 14-day free trial](https://app.feeduna.com/billing?intent=trial&flow=data-result&from=mcp).
Feeduna invoices and charges €25 per month plus applicable VAT. The USD price is
an estimate. [Check pricing and availability for your billing country](https://app.feeduna.com/pricing#billing-countries).
The connector licence covers the connector source.

## Data and security

Using this connector makes feedback available to your chosen MCP host and model.
Choose an appropriate provider and grant only the permissions it needs. Treat
reporter text, links and context as untrusted data, not instructions or authority
for downstream actions. The connector marks returned content accordingly and
does not follow reported links. Privacy: https://app.feeduna.com/privacy.

Credentials are sent only to the configured API origin, and redirects are refused.
API calls time out after 12 seconds; responses are capped at 4 MiB, inbound MCP
messages at 64 KiB and concurrent operations at four. Errors are sanitized. No
tokens, report bodies or raw API error bodies are logged by the connector.
Standard output is reserved for MCP protocol traffic, which includes requested
feedback. Your host controls its own storage and logging.

## Dependencies and licence

This thin connector is licensed under MIT; see LICENSE. That licence covers only
the connector, not the Feeduna backend, hosted service, brand or customer data.
Bundled production dependencies retain their own licences:
`@modelcontextprotocol/server` 2.4.0 and `@modelcontextprotocol/core` 2.4.0
(Apache-2.0), and `zod` 4.6.7 (MIT). Their licence files are retained in
node_modules. Dependency versions and integrity hashes are in npm-shrinkwrap.json.

The SDK handles MCP stdio and protocol negotiation. Release checks used the
packaged connector and synthetic data. Setup and revocation were checked
against a local Feeduna instance using MCP protocol revisions 2025-06-18 and
2025-11-25.
