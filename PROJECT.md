# PostgreSQL Query Coach MCP Server

> An MCP server that gives Claude Desktop direct access to your local PostgreSQL, turning it into a **query optimization coach** and **SQL practice partner**.

---

## 📚 Learning Context (Read This First!)

**This project has TWO goals:**

1. **Build something genuinely useful** — A tool for daily PostgreSQL practice and query optimization learning
2. **Learn MCP deeply** — Understand all MCP concepts (Tools, Resources, Prompts, Transports) through hands-on building

### Who is building this?

- A 4th-year SWE student at SUST, Bangladesh
- Currently on a DBA track, spending 9hrs/day learning PostgreSQL deeply
- Practicing LeetCode SQL 50
- Learning: WAL, MVCC, query plans, indexes, schema design
- Wants to build intuition for query optimization

### Why this project?

- **Not a toy demo** — Must be useful enough to use daily
- **Tight feedback loop** — Claude can run queries, explain plans, suggest improvements
- **No context switching** — Everything happens in one conversation
- **Practical learning** — Build MCP skills while solving a real problem

### For future chats:

If continuing this project, the priority is:
1. Make it actually useful (not just "working")
2. Explain MCP concepts as we implement them
3. Keep it focused on query optimization & LeetCode practice

---

## 🎯 Problem Statement

When learning PostgreSQL query optimization:
- You run queries in pgAdmin/terminal
- Copy results to Claude for explanation
- Context is lost between tools
- No tight feedback loop for building intuition

**Solution:** An MCP server that lets Claude execute queries, analyze plans, and coach you — all in one conversation.

---

## 👤 Target Users

1. **You** — 9hrs/day on Postgres, doing LeetCode SQL 50, learning internals
2. **SQL learners** — Students practicing for interviews
3. **Junior devs** — Understanding query performance

---

## 🛠️ Core Features

### Phase 1: MVP

| Tool | Description |
|------|-------------|
| `run_query` | Execute SELECT, CREATE, INSERT, etc. Returns results as table |
| `run_explain` | Execute EXPLAIN ANALYZE, return execution plan |
| `list_tables` | Show all tables in current database |
| `describe_table` | Show columns, types, indexes for a table |
| `reset_database` | Drop all tables (clean slate for new problem) |

### Phase 2: Optimization Coach

| Tool | Description |
|------|-------------|
| `suggest_indexes` | Analyze a slow query, suggest indexes |
| `compare_plans` | Run two queries, compare their execution plans |
| `get_table_stats` | Row counts, dead tuples, bloat info |

### Phase 3: Practice Mode (Future)

| Tool | Description |
|------|-------------|
| `load_problem` | Load pre-built schema for practice |
| `check_solution` | Compare query output to expected result |

---

## 🏗️ Technical Stack

- **Runtime:** Python 3.11+
- **MCP SDK:** `mcp` (official Python SDK)
- **Database:** `psycopg` (modern PostgreSQL adapter)
- **Transport:** stdio (for Claude Desktop)
- **Async:** `asyncio` + `asyncpg` for non-blocking queries

---

## 📁 Project Structure

```
mcp_first/
├── src/
│   ├── server.py          # MCP server entry point
│   ├── db.py              # PostgreSQL connection pool
│   └── tools/
│       ├── __init__.py
│       ├── run_query.py
│       ├── run_explain.py
│       ├── list_tables.py
│       ├── describe_table.py
│       └── reset_database.py
├── pyproject.toml         # Dependencies & project config
├── requirements.txt       # For pip install
└── README.md
```

---

## 🔒 Safety Considerations

| Risk | Mitigation |
|------|------------|
| Destructive queries on production | **Local-only** — connect to localhost only |
| DROP DATABASE accidents | Require explicit confirmation for destructive ops |
| SQL injection | Parameterized queries where possible |
| Long-running queries | Timeout after 30 seconds |

---

## 🎓 MCP Concepts You'll Learn

| Concept | Where We'll Use It |
|---------|-------------------|
| **Tools** | All query/explain functions |
| **Input schemas** | Validating SQL input, table names |
| **Error handling** | Database errors, connection failures |
| **Async patterns** | Database queries are async |
| **Stdio transport** | Claude Desktop communication |

---

## 🔗 Claude Desktop Integration

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "postgres-coach": {
      "command": "python",
      "args": ["d:/Explorations/mcp_first/src/server.py"],
      "env": {
        "PGHOST": "localhost",
        "PGPORT": "5432",
        "PGUSER": "postgres",
        "PGPASSWORD": "your_password",
        "PGDATABASE": "practice"
      }
    }
  }
}
```

---

## ✅ Success Criteria

1. Can run LeetCode SQL problems entirely through Claude
2. Claude explains EXPLAIN ANALYZE output in plain English
3. Get index suggestions for slow queries
4. Zero context switching — everything in one conversation
5. Actually use it daily (not a demo)

---

## 🚀 Build Milestones

- [ ] **M1:** Project setup (package.json, tsconfig, basic structure)
- [ ] **M2:** Database connection working
- [ ] **M3:** `run_query` tool working
- [ ] **M4:** `run_explain` tool working
- [ ] **M5:** Test with Claude Desktop
- [ ] **M6:** Add schema management tools
- [ ] **M7:** Add optimization suggestions
