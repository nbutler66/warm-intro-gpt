# MCP connecting The Swarm to the team's GPT workspace

## What it was

At Mesh, an MCP connected The Swarm platform to the team's GPT workspace.

MCP (Model Context Protocol) is a standard way to connect an AI assistant to an outside tool or data source, so the assistant can look things up in that tool directly.

## What it did

At first, the team exported their LinkedIn connections and loaded them into the GPT. Later The Swarm was able to read the entire team's LinkedIn network live through its own connections. Through the MCP, the team's GPT workspace could use that live network data, so people could search network connections across the entire company to find warm introductions, including names, roles, companies and locations.

## Who used it

About 8 people used the warm-intro GPT actively, several times a week.

## Diagram

```mermaid
flowchart LR
    A[Team's GPT workspace] -- MCP --> B[MCP connection]
    B --> C[The Swarm]
    C -- reads live --> D[Whole team's<br/>LinkedIn network]
    C -- relationship data --> B
    B -- results --> A
```
