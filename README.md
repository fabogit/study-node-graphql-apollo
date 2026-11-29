# node-graphql-apollo

> A schema-first GraphQL API runtime built on Apollo Server 4, featuring relational type resolvers, nested graph queries, and interactive Apollo Sandbox exploration.

**Inception (First Commit):** `2025-02-12` • **Batch / Horizon:** `batch-2024-2025` • **Architecture Domain:** `GraphQL API Runtime / Apollo Sandbox`

---

## 📌 Architecture & Overview

`node-graphql-apollo` implements a schema-first GraphQL API runtime powered by Apollo Server 4 and `graphql` 16. It deconstructs relational graph modeling across video games, user reviews, and authors, demonstrating how nested graph edges are resolved declaratively on demand without over-fetching or under-fetching.

The server operates using modern ECMAScript Modules (ESM) with top-level `await` and Apollo Server's standalone HTTP server adapter.

```
                              +-----------------------------------------------+
                              |              node-graphql-apollo              |
                              |                 (Port: 4000)                  |
                              |                                               |
[ GraphQL Client / Sandbox ]  |  +--------------------+                       |
       |                      |  | Apollo Sandbox     |                       |
       | POST / (GraphQL Ops) |  | (Schema Introspect)|                       |
       v                      |  +---------+----------+                       |
+---------------------------+ |            |                                  |
| Apollo Standalone Engine  +-+->+---------v----------+                       |
| (ApolloServer 4)          | |  | GraphQL AST Parser |                       |
+---------------------------+ |  +---------+----------+                       |
                              |            |                                  |
                              |            v                                  |
                              |  +--------------------+                       |
                              |  | Query & Mutation   |                       |
                              |  | Root Resolvers     |                       |
                              |  +---------+----------+                       |
                              |            |                                  |
                              |            v                                  |
                              |  +--------------------+                       |
                              |  | Type-Level Field   |                       |
                              |  | Resolvers (Game,   |                       |
                              |  | Review, Author)    |                       |
                              |  +---------+----------+                       |
                              |            |                                  |
                              |            v                                  |
                              |  +--------------------+                       |
                              |  | In-Memory Data     |                       |
                              |  | Store (data.js)    |                       |
                              |  +--------------------+                       |
                              +-----------------------------------------------+
```

* **Context:** GraphQL runtime reference architecture designed to evaluate Apollo Server 4 migration patterns, nested relational field resolvers, and AST schema compilation.
* **Key Patterns:**
  * **Schema-First Design:** Complete GraphQL SDL (Schema Definition Language) authoring defining types, query entry points, mutations, and structured input types.
  * **Relational Field Resolvers:** Resolving graph connections (`Game.reviews`, `Author.reviews`, `Review.author`, `Review.game`) via dedicated type-level resolvers.
  * **Top-Level Await Lifecycle:** Native Node.js ESM server initialization via `startStandaloneServer`.
  * **Interactive Contract Exploration:** Full Apollo Sandbox explorer integration on port 4000.

---

## 🛠 Tech Stack

* **GraphQL Engine:** `@apollo/server` ^4.11.3, `graphql` ^16.10.0
* **Runtime & Modules:** Node.js (>= 20), Native ECMAScript Modules (`type: module`)
* **Development Tooling:** Node.js Native Watch Mode (`node --watch`)

---

## ✨ Features & Schema Interfaces

* **Bi-Directional Graph Queries:** Traversal across Games ↔ Reviews ↔ Authors.
* **Game Management Mutations:** Adding games (`addGame`), updating metadata (`updateGame`), and deleting entities (`deleteGame`).
* **Query Examples:** Bundled query catalog in [`examples.gql`](./examples.gql) showcasing deeply nested selections.
* **Interactive Sandbox:** Visual query authoring, schema documentation, and response introspection.

### Key GraphQL Operations

| Type | Operation Signature | Description |
|---|---|---|
| `QUERY` | `games: [Game]` | Fetch all game entities with optional nested reviews. |
| `QUERY` | `game(id: ID!): Game` | Fetch a single game by its unique ID. |
| `QUERY` | `authors: [Author]` | Fetch all registered authors and their reviews. |
| `QUERY` | `reviews: [Review]` | Query review catalog resolving author and game nodes. |
| `MUTATION` | `addGame(game: AddGameInput!): Game` | Add a new game record with platform array. |
| `MUTATION` | `updateGame(id: ID!, edits: EditGameInput!): Game` | Update properties on an existing game record. |
| `MUTATION` | `deleteGame(id: ID!): [Game]` | Delete a game record by ID and return updated list. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 20.0.0`
* pnpm (`npm install -g pnpm`)

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/study-node-graphql-apollo.git
cd study-node-graphql-apollo

# Install dependencies
pnpm install
```

### Running the GraphQL Server

```bash
# Start server with native Node watch mode
npm start
```

Navigate to [http://localhost:4000](http://localhost:4000) to access Apollo Sandbox.

### Example GraphQL Query

Paste into Apollo Sandbox:

```graphql
query GetGamesWithReviewsAndAuthors {
  games {
    id
    title
    platform
    reviews {
      rating
      content
      author {
        name
        isVerified
      }
    }
  }
}
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
