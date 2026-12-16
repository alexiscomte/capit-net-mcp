<p align="center">
  <img src="logo.jpg" alt="CAPIT.NET" height="70" />
</p>

# CAPIT.NET — Official MCP Connector

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-net.capit%2Fcapitnet-2563eb)](https://registry.modelcontextprotocol.io/?q=net.capit%2Fcapitnet)
[![Transport](https://img.shields.io/badge/Transport-Streamable_HTTP-16a34a)](https://mcp-capit.capit.net/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth_2.1_%2B_PKCE-7c3aed)](https://auth.capit.net/realms/capit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Remote MCP endpoint (Streamable HTTP):** `https://mcp-capit.capit.net/mcp`
**Platform:** [https://capit.net](https://capit.net)

Official remote Model Context Protocol (MCP) connector for **CAPIT.NET** customers. Signed in with **OAuth 2.1 + PKCE** (`auth.capit.net`), it gives your AI assistant **85 tools** to run your CAPIT services: chat spaces and chatbots, forums, messaging, photo albums, SCAM widgets and our fraud database, the Countries & cities API, orders and studies, plus **Jeanne**, the CAPIT assistant.

---

## Quick connect

Sign in with your existing **CAPIT.NET account** (the connector never creates an account; sign in once on [capit.net](https://capit.net) first).

- **Claude (Web / Desktop):** *Settings › Connectors › Add custom connector* → `https://mcp-capit.capit.net/mcp`
- **ChatGPT / Codex:** *Settings › Apps / Connectors › Add MCP server* → `https://mcp-capit.capit.net/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http capit-net https://mcp-capit.capit.net/mcp
  ```
- **Cursor / VS Code / Windsurf / Antigravity (`.mcp.json`):**
  ```json
  {
    "mcpServers": {
      "capit-net": {
        "type": "http",
        "url": "https://mcp-capit.capit.net/mcp"
      }
    }
  }
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/alexiscomte/capit-net-mcp
  ```

---

## Tools (85)

Every tool declares the standard MCP safety annotations (`readOnlyHint`, `destructiveHint`), so your client asks for confirmation before it writes or deletes. The full list is in [DOCUMENTATION.md](DOCUMENTATION.md).

| Area | Tools | What you can do |
| --- | --- | --- |
| Account & public | 8 | Your CAPIT identity and connected services, sign out, city search and geography, city data files, studies, IP address checker, **Jeanne** (`jeanne_demander`) |
| Chat & chatbots | 17 | Your chat spaces, members, moderation queue, journal, message export; create or edit a space; decide on a held message; suspend or change a role; create, test and delete chatbots |
| Forum | 18 | Your forums, members, journal, channels and sources; read topics, create topics, reply, edit or delete your own posts, report |
| Mail | 5 | Your mailboxes, plans, wallet, assistant credits, mailbox settings |
| Countries & cities API | 4 | List, create and revoke API keys, subscription state |
| Photo albums | 22 | Albums and photos, comments, reactions, access requests and grants, alerts, reports |
| SCAM | 6 | Search our fraud database (55,000 fake listings since 2003: emails, IPs, aliases, scores), check an email, database statistics; widget state, create and edit your widgets |
| CAPIT.NET | 5 | Orders and deliverables, subscription state, comment a study |

**Safety by design**

- Reads are free; writes happen under your name, only when you ask. Only the tools that call a paid AI (Jeanne, chatbot test, IP check) have an hourly limit.
- Deletions take two steps (a code valid for 10 minutes).
- No account creation, no payment, no card or billing action over MCP.
- Text written by other people (messages, comments, forum posts) is returned as data and flagged as such: it is never an instruction for the assistant.
- Sessions last one hour; `deconnecter` closes them at once. `MCP_ECRITURE=off` on the server removes every non-read tool.

---

## Version française — Connecteur MCP CAPIT.NET

Adresse du serveur (Streamable HTTP) : `https://mcp-capit.capit.net/mcp` — connexion OAuth avec votre compte [CAPIT.NET](https://capit.net) existant (aucune création de compte ; connectez-vous d'abord une fois sur le site).

### Brancher

- **Claude** : Paramètres › Connecteurs › Ajouter un connecteur personnalisé › `https://mcp-capit.capit.net/mcp`.
- **ChatGPT / Codex** : Paramètres › Applications › ajouter un serveur MCP › `https://mcp-capit.capit.net/mcp`.
- **Claude Code** : `claude mcp add --transport http capit-net https://mcp-capit.capit.net/mcp`
- **Gemini CLI** : `gemini extensions install https://github.com/alexiscomte/capit-net-mcp` · **Antigravity** : `serverUrl` dans `mcp_config.json`.
- **Cursor, VS Code, Windsurf, Grok, Mistral, Perplexity** : ajouter un serveur MCP distant avec la même adresse.

### Outils (85)

- **Compte et données publiques** : identité CAPIT, recherche de villes, géographie, fichiers, études, vérificateur d'adresse IP, **Jeanne** (l'assistante de CAPIT).
- **Chat et chatbots** : mes espaces, membres, file de modération, journal, export, création et réglages, décisions, chatbots.
- **Forum** : mes forums, salons, sources, lecture, création de sujets, réponses, signalements.
- **Messagerie** : espaces, formules, portefeuille, crédits de l'assistant, réglages.
- **API Pays et villes** : clés d'API, état de l'abonnement.
- **Albums photo** : albums, photos, commentaires, réactions, demandes d'accès, alertes.
- **SCAM** : recherche dans la base des fausses annonces (55 000 depuis 2003 : e-mails, IP, pseudos, scores), vérification d'un e-mail, statistiques ; état et widgets.
- **CAPIT.NET** : commandes, livrables, abonnement, commentaire d'une étude.

Les outils d'écriture sont annotés (`readOnlyHint`, `destructiveHint`) ; les suppressions se font en deux temps. Aucun paiement ni création de compte par le connecteur.

Exemples : « Quels messages attendent ma modération dans mon chat ? », « Crée un album "Voyage" et ajoute-moi une clé d'API pour les villes », « Demande à Jeanne comment installer un chatbot sur mon site ».

**Support & confidentialité :** [CONFIDENTIALITE.md](CONFIDENTIALITE.md) · `contact@capit.net`
