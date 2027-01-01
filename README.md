<p align="center">
  <a href="https://bot.cloudtab.tech"><img src="assets/cloudtab.png" width="820" alt="CloudTab: give your AI a real browser. Signed in to your sites, on your own cloud computer."></a>
</p>

<h1 align="center">CloudTab</h1>

<p align="center">
  <b>Give ChatGPT, Claude or Cursor a real Chrome browser.</b><br>
  It runs on a cloud computer you own, signed in to the sites you choose, while you watch.
</p>

<p align="center">
  <a href="https://bot.cloudtab.tech/register"><b>Start free</b></a> ·
  <a href="#connect-your-ai">Connect your AI</a> ·
  <a href="examples.md">Example prompts</a> ·
  <a href="#questions">Questions</a>
</p>

<p align="center">
  <img src="assets/demo.gif" width="760" alt="Animated walkthrough: a person asks Claude to post an update, and Claude does it in a CloudTab browser, then works on other sites.">
  <br><sub>An animated walkthrough of how it works, with made-up data.</sub>
</p>

## What your AI can do with it

- **Use real websites.** It opens pages, clicks, types, scrolls, fills in forms and moves files.
- **Work where you're signed in.** Sign in once and save the session. Your AI starts signed in, and it can't read or copy the saved login.
- **Let you watch and take over.** See the screen while it works, and take control whenever you like.
- **Ask when it's stuck.** For a code, a captcha or an unusual login, it stops and asks you. It can't see the screen while you type.

CloudTab isn't another AI. It's the browser for the AI you already use.

## Connect your AI

You need a free [CloudTab account](https://bot.cloudtab.tech/register) and an AWS account (the browser runs there). You can skip the AWS step at sign-up, but you need it before your AI can open a browser. Connecting Discord, for support, is optional.

Every app uses the same address:

```
https://bot.cloudtab.tech/mcp
```

<details open>
<summary><b>ChatGPT</b> (free plan included)</summary>

1. On ChatGPT's website, open **Plugins → Add → Add custom MCP server**.
2. Name it `CloudTab` and paste the address above as the **Server URL**.
3. Keep **OAuth**, tick the box and choose **Create as a plugin**.
4. Sign in to CloudTab and choose **Allow**.

</details>

<details>
<summary><b>Claude</b> (free plan included)</summary>

1. Open **Settings → Connectors → Add custom connector**.
2. Name it `CloudTab`, paste the address above and choose **Add**.
3. Choose **Connect**, sign in to CloudTab and choose **Allow**.

Claude's free plan allows one custom connector.

</details>

<details>
<summary><b>Cursor</b></summary>

Add this to `~/.cursor/mcp.json`. Cursor opens a sign-in page the first time it connects.

```json
{
  "mcpServers": {
    "cloudtab": {
      "url": "https://bot.cloudtab.tech/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Claude Code</b></summary>

Create a token in CloudTab under **Settings → AI access**, then run:

```bash
claude mcp add --transport http cloudtab https://bot.cloudtab.tech/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

Keep the token private. Anyone who has it can use your browser.

</details>

Then try your first task:

> Use CloudTab to open wikipedia.org, search for "octopus", and tell me the first sentence of the article.

More ideas: [example prompts](examples.md).

## What it costs

| | Price |
|---|---|
| **CloudTab Free** | $0, with [limits](https://bot.cloudtab.tech/#pricing): 6,000 AI actions a month, 1 AI app, 3 saved logins |
| **CloudTab Pro** | Removes those limits. See [pricing](https://bot.cloudtab.tech/#pricing) |
| **Your cloud computer** | Paid to AWS, not to us. Usually $3 to $10 a month for a few hours a day. It stops itself when nothing is running |
| **Your AI** | The plan you already have. No API key needed |

Every new account starts with 7 days of Pro, with no card.

## Where your data lives

| In your own AWS account | On CloudTab's server |
|---|---|
| The browser itself | Your account details |
| Your saved logins | What your AI did: its steps and recent screenshots |
| Your files | Your settings and access tokens |

- Your AI app sees whatever the browser shows it, so its own privacy policy applies too.
- You can remove an app's access, delete a chat's history or disconnect AWS at any time.

The full details are in the [privacy policy](https://bot.cloudtab.tech/privacy).

## What it can't do

- **Some sites block cloud computers.** You can send those sites through your own home internet instead.
- **Google sign-in doesn't work in the AI's browser.** Sign in yourself on CloudTab's Session page and save it.
- **It doesn't solve captchas for you.** It asks you to do them.
- **Your AI can make mistakes.** Check important work, and keep an eye on anything that posts, buys or deletes.
- **It works while your AI chat is working.** It doesn't run by itself in the background.

Please follow the rules of the websites you use it on.

## Questions

<details>
<summary><b>Is CloudTab open source?</b></summary>

No. CloudTab is a hosted service, and its code is private. This page is for setup help, examples, questions and bug reports.

</details>

<details>
<summary><b>Why does it need my AWS account?</b></summary>

So the computer and your saved logins belong to you, not to us. You approve it once in AWS, and you can remove CloudTab's access from your AWS account at any time.

</details>

<details>
<summary><b>Which tools does my AI get?</b></summary>

Tools for browsers and tabs, reading pages, clicking and typing, files and downloads, asking you for help, and running code in a separate workspace. The [full list](tools.md) is here.

</details>

**Something else?** [Open an issue](../../issues/new/choose). Please don't include passwords, tokens or private screenshots, because issues are public.

---

<sub>CloudTab is an independent product. It isn't made or endorsed by OpenAI, Anthropic, Cursor, AWS or any other company named here. Their names and logos belong to them.</sub>
