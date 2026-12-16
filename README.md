# Warm-intro GPT

A custom GPT, built on ChatGPT, that let Mesh Systems employees search network connections across the entire company to find warm introductions. Results included names, roles, companies and locations. Later, an MCP connected The Swarm, a relationship intelligence platform, to the team's GPT workspace, and The Swarm read the whole team's LinkedIn network live through its own connections. Through the Clay connection, people could find someone and get their email in one motion.

To be upfront: this was built on ChatGPT rather than Claude.

---

## The problem

Mesh helped implement a relationship-led go-to-market strategy. In a relationship-led sale, the best way into an account is often through someone who already knows someone there. The trouble is that those connections are scattered. Each employee knows their own network, but nobody can see the whole company's network, so warm paths get missed.

Asking around in Slack or in meetings works for a few accounts and falls apart past that. I built a custom GPT so people could search network connections across the entire company and find warm introductions.

## Who used it

- **Built by:** me, as Growth Marketing Manager at Mesh Systems, as part of implementing the relationship-led go-to-market strategy.
- **Used by:** Mesh employees, who used it to search network connections across the company for warm introductions.
- **Adoption:** about 8 people used it actively, several times a week.

## Architecture

```mermaid
flowchart LR
    A[Team exports their<br/>LinkedIn connections] --> B[Connections loaded<br/>into the GPT]
    B --> C[Custom GPT on ChatGPT<br/>warm-introduction discovery]
    S[The Swarm reads the whole team's<br/>LinkedIn network live] -- MCP --> W[Team's GPT workspace]
    D[Employee searches for a person<br/>or company] --> C
    C --> E[Matching connections: names, roles,<br/>companies and locations]
    E --> F[Clay connection: find someone<br/>and get their email in one motion]
```

At first the team exported their LinkedIn connections and loaded them in. Later The Swarm read the whole team's LinkedIn network live through its own connections.

## How it worked, step by step

1. **Export the networks.** At first, I had our team export their connections from LinkedIn.
2. **Load them in.** Those exported connections were loaded into the GPT.
3. **Search across the company.** People searched network connections across the entire company to find warm introductions. Results included names, roles, companies and locations.
4. **Get contact details through Clay.** Through the Clay connection, people could find someone and get their email in one motion.
5. **Move to live network data.** Later The Swarm was able to read the entire team's LinkedIn network live through its own connections. An MCP connected The Swarm to the team's GPT workspace.

## The artifacts

A custom GPT can't be cloned from a GitHub repo and I no longer have a copy of the GPT or its instructions. So this repo publishes the parts that can be read and reused: a reconstruction of the instructions, sample data and a description of the Swarm connection.

| File | What it is |
|---|---|
| [`prompts/gpt-instructions-overview.md`](prompts/gpt-instructions-overview.md) | An illustrative reconstruction of how the GPT's instructions worked, written in December 2026. It is not the original. |
| [`prompts/conversation-starters.md`](prompts/conversation-starters.md) | Illustrative conversation starters for the GPT, written for this portfolio |
| [`sample-data/sample-combined-network.csv`](sample-data/sample-combined-network.csv) | A fictional combined network showing the kinds of fields people searched: names, roles, companies and locations |
| [`sample-data/sample-conversation.md`](sample-data/sample-conversation.md) | A sample exchange showing the kind of answer the GPT gives |
| [`mcp/swarm-mcp-overview.md`](mcp/swarm-mcp-overview.md) | What the MCP connecting The Swarm to the team's GPT workspace did |

### GPT configuration

- **Platform:** ChatGPT custom GPTs
- **Data at first:** LinkedIn connection exports from the team
- **Data later:** the whole team's LinkedIn network, read live by The Swarm through its own connections

## Results

- About 8 people used it actively, several times a week.
- It let people search network connections across the entire company to find warm introductions, including names, roles, companies and locations.
- Through the Clay connection, people could find someone and get their email in one motion.

## What I'd improve next

- Keep the exported LinkedIn connections current, since people change jobs. The later live connection through The Swarm addressed this.

## How to reproduce it

1. Create a custom GPT in ChatGPT.
2. Paste in the instructions from [`prompts/gpt-instructions-overview.md`](prompts/gpt-instructions-overview.md), which are an illustrative reconstruction.
3. Upload [`sample-data/sample-combined-network.csv`](sample-data/sample-combined-network.csv) as a knowledge file.
4. Ask one of the conversation starters and compare the answer with [`sample-data/sample-conversation.md`](sample-data/sample-conversation.md).

## About the data

Every person, company and connection in this repo is fictional sample data. No employee networks or contact data from Mesh Systems are published here. Network data is personal data, so any real version of this should only use connections people agreed to share.
