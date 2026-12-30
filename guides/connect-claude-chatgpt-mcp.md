# How to connect Claude, ChatGPT or Cursor to your HRMS with MCP

**MCP (Model Context Protocol)** is an open standard that lets an AI app use other software. Once your HRMS is connected, you can ask "who is on leave tomorrow?" in the AI app and get the answer from your real data.

This guide uses HakiHR. The idea is the same for any software with a remote MCP server.

## What you need

- A HakiHR company on the Growth plan or higher
- An AI app that supports **remote MCP servers**. Some AI apps offer this only on paid plans
- Five minutes

## Step 1: The admin turns it on

1. Open **Admin Console → Integrations → AI connector**.
2. Turn the connector on.
3. Choose who may connect.
4. Choose which parts can be **read** and which can be **changed**.

Start with reading only. Allow changes later, one part at a time.

## Step 2: Copy your address

Each person opens **My account → AI connections** and copies the **Connector URL**.

## Step 3: Add it to your AI app

Menu names change often. Look for **connectors**, **apps** or **MCP** in the settings.

**Claude:** open the connector settings, choose to add a custom connector and paste the URL.

**ChatGPT:** open the settings for apps or connectors, create one from an MCP server address and paste the URL. Your workspace admin may need to allow it.

**Cursor:** add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hakihr": {
      "url": "PASTE-YOUR-CONNECTOR-URL"
    }
  }
}
```

## Step 4: Sign in and approve

A HakiHR page opens. Sign in, read what the app is asking for, and approve. You do not paste a password or key into the AI app.

## Step 5: Try it

- "How many leaves do I have left?"
- "What are my open tasks for this week?"
- "Who in my team is on leave on Friday?"
- "Make a task to call the client tomorrow." *(needs permission to change tasks)*

## Use it safely

- The AI app sees only what **you** may see. A team lead's answers differ from HR's.
- Read a change before you confirm it.
- What the AI app reads is then handled under your agreement with its maker. Check it before you ask about people.
- Do not decide about a person's job from an AI answer alone.
- Lost a laptop? Open **My account → AI connections → Disconnect**.

## If it does not connect

| Problem | Try |
| --- | --- |
| No "AI connections" in your account | The admin has not turned it on, or you are not on the list |
| The AI app does not accept the URL | It may support only local MCP servers, or need a paid plan |
| It says it cannot find or open something | That part may be closed to AI, or your role cannot see it |
| It stopped working | Setting a new password ends AI connections. Connect again |

---

More: [AI and MCP connector](../features/ai-mcp-connector.md) · [Help article](https://hakihr.in/help/connect-ai-app) · [Security](../SECURITY.md) · [All guides](../README.md#free-guides)

Claude, ChatGPT and Cursor are names of their owners. HakiHR is not affiliated with them.
