# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

NL2SQL (Natural Language to SQL) — a Chinese-language CLI chatbot that converts natural language questions into SQL queries using LangGraph/LangChain, executes them against a MySQL database (Chinook sample database), and returns human-readable answers. See `README.md` for full details.

### Services

| Service | Purpose | How to start |
|---|---|---|
| **MySQL** | Database backend (Chinook sample DB) | `sudo mysqld --user=mysql &` (wait ~3s for startup) |
| **LLM API** | External cloud API (DeepSeek/Qwen/OpenAI) | Requires valid API key in `.env` |

### MySQL setup (one-time, already done in snapshot)

MySQL must run with `lower_case_table_names=1` (config at `/etc/mysql/mysql.conf.d/lowercase.cnf`). The Chinook database SQL was sourced from `github.com/lerocha/chinook-database` with database name changed from `Chinook_AutoIncrement` to `chinook`. Tables are: album, artist, customer, employee, genre, invoice, invoiceline, mediatype, playlist, playlisttrack, track.

### Running MySQL

```bash
sudo mysqld --user=mysql &
sleep 3
# Verify: sudo mysql -u root -e "SELECT 1;"
```

MySQL connects with user `root`, no password, on `localhost:3306`, database `chinook`.

### Environment configuration

Copy `.env.example` to `.env` and set at minimum:
- `LLM_PROVIDER` (deepseek, qwen, or openai)
- The corresponding API key (e.g. `DEEPSEEK_API_KEY`)
- MySQL credentials are pre-configured for root with no password

### Running the application

```bash
python3 nl2sql_chat.py
```

The app checks both DB and LLM connectivity at startup. Without a valid LLM API key, it will exit with an error.

### Running tests

Tests are in `test/` and are standalone scripts (not pytest). Some are interactive (prompt for y/n input). Pipe input to avoid hangs:

```bash
echo "y" | python3 test/test_sandbox.py    # DB-only, no LLM needed
echo "n" | python3 test/test_guardrail.py  # Mostly local, skips LLM integration
```

Tests requiring LLM API calls (`test_graph.py`, `test_answer.py`, `test_clarify.py`, `test_join.py`) need a valid API key in `.env`.

### Gotchas

- Python packages install to user site-packages (`~/.local/lib/python3.12/site-packages`) since system site-packages is not writable. Use `pip install --user` or just `pip install` (defaults to user).
- The test scripts use `input()` prompts for interactive sections. Always pipe input (e.g. `echo "y"` or `echo "n"`) to avoid blocking.
- `lower_case_table_names=1` is critical — the application and tests use lowercase table names but the Chinook SQL creates PascalCase tables by default.
- LLM-dependent tests (`test_graph.py`, `test_join.py`, etc.) can take 30-90s per test case due to LLM API latency. Use `timeout` when running them.
- The `test_graph.py` script uses stdout buffering; run with `python3 -u` when redirecting output to a file.
- When running `nl2sql_chat.py` non-interactively, pipe input with `printf 'question\nquit\n' | python3 nl2sql_chat.py`.
