# 🔌 MCP with n8n: AI Agent + MCP Server & Client

Two **n8n** workflows that show the **Model Context Protocol (MCP)** in action: one workflow **exposes tools as an MCP server**, and another workflow runs an **AI agent that uses those tools through an MCP client**.

With MCP, the agent doesn't need each tool wired into it directly. It connects to an MCP server and discovers the tools that server offers.

| MCP Server | n8n instance MCP |
|---|---|
| ![MCP Server](MCP%20server.png) | ![n8n instance MCP](MCP%20n8n%20instance.png) |

---

## 🧩 Workflows

### 1. MCP Server (`MCP Server.json`)
An **MCP Server Trigger** that exposes four tools:

| Tool | What it does |
|---|---|
| 🔍 Google search (SerpApi) | Live web search |
| 🛒 Amazon search (SerpApi) | Product search on Amazon |
| 🧮 Calculator | Math operations |
| ✉️ Gmail: send a message | Sends an email (the agent fills in the recipient and subject) |

### 2. MCP Client (`MCP Client (1).json`)
A chat-based **AI Agent** that uses:
- **Chat trigger:** talk to the agent in n8n's chat
- **OpenAI chat model:** `gpt-4.1-mini`
- **Simple memory:** remembers recent messages in the conversation
- **MCP Client tools:** connect to the MCP server above (and to the n8n instance's own MCP endpoint) to discover and call tools

```
User chat ──► AI Agent (gpt-4.1-mini + memory)
                 └──► MCP Client ──► MCP Server ──► Google search · Amazon search · Calculator · Gmail
```

## 💬 Example prompts

- "Search Google for the latest news on MCP and summarise it in 3 lines."
- "Find wireless earbuds under ₹2,000 on Amazon."
- "What is 18% GST on ₹12,450?"
- "Email the summary to me@example.com with the subject 'MCP notes'."

## 🏢 Instance-level MCP

This version also shows n8n's **instance-level MCP** access (see the screenshot above), where the n8n instance itself acts as an MCP server that the client can connect to, alongside the custom MCP Server workflow.

## 🚀 Setup

1. **Import** both JSON files into n8n (*Workflows → Import from file*).
2. **Add credentials:** OpenAI, SerpApi and Gmail (OAuth2).
3. In the **MCP Server** workflow, open the **MCP Server Trigger**, turn on **Authentication** (Bearer or Header auth), and **activate** the workflow.
4. Copy the trigger's **Production URL** into the **MCP Client** node (replacing the `YOUR-N8N-DOMAIN` / `YOUR-MCP-SERVER-PATH` placeholders) in the client workflow, and add the same authentication credential there.
5. Open the client workflow's **chat** and start asking.

## 🔐 Security note

An MCP server endpoint without authentication can be called by anyone who knows its URL. Because this server can **send emails from your Gmail** and **use your SerpApi quota**, always:
- enable authentication on the MCP Server Trigger,
- keep your server URL out of public repositories,
- remove tools you don't need (for example the Gmail tool when you're only testing).

## 🛠️ Tech stack

n8n · Model Context Protocol (MCP) · OpenAI `gpt-4.1-mini` · SerpApi · Gmail API
