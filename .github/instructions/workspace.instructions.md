---
applyTo: "**"
---

# Workspace Instructions: Soc Ops Bingo Game

## ✅ Development Checklist (Mandatory Before Commit)

```bash
uv run ruff check .                    # Lint check
uv run ruff format .                   # Auto-format
uv run pytest                          # Run all tests
```

All three must pass. Use `--fix` with ruff if needed: `uv run ruff check . --fix`

---

## Quick Start

```bash
uv sync                                # Install dependencies
uv run uvicorn app.main:app --reload   # Start dev server (http://localhost:8000)
uv run pytest                          # Run tests
```

**Never use VS Code Simple Browser** — HTMX requires a full browser.

---

## Project Overview

**Soc Ops** is an interactive bingo game for in-person mixers. Players find people matching questions and mark cards to win (5 in a row).

**Stack**: FastAPI + Starlette + Pydantic (backend) | Jinja2 + HTMX (frontend) | Custom CSS utilities | pytest + uv

---

## Directory Structure

```
app/
├── main.py              # FastAPI entry point & routes
├── models.py            # Pydantic models (GameState, MoveRequest)
├── game_logic.py        # Pure functions (generate_board, check_win, mark_cell)
├── game_service.py      # Game state management
├── data.py              # Static questions & answers
├── static/
│   ├── css/app.css      # Custom CSS utility classes
│   └── js/htmx.min.js   # HTMX library
└── templates/
    ├── base.html, home.html
    └── components/ (start_screen, game_screen, bingo_board, bingo_modal)

tests/
├── test_api.py          # API endpoint tests
└── test_game_logic.py   # Game logic unit tests
```

---

## Key Concepts

### Backend Architecture
- **game_logic.py**: Pure algorithms — `generate_board()`, `mark_cell()`, `check_win()`, `is_valid_move()`
- **game_service.py**: Orchestrates game state, player tracking, move validation
- **models.py**: Pydantic validation for `GameState`, `MoveRequest`, `GameResponse`

### Frontend Architecture
- **HTMX**: `hx-get`/`hx-post` for dynamic updates, `hx-target` for partial DOM swaps
- **CSS Utilities**: `.grid-cols-5`, `.p-*`, `.bg-marked`, `.text-green-600` (see css-utilities.instructions.md)

---

## Common Tasks

| Task | Steps |
|------|-------|
| **Add Question** | Edit `app/data.py` → restart server |
| **Modify Board UI** | Edit `app/templates/components/bingo_board.html` → preserve HTMX attrs |
| **New API Endpoint** | Add route in `main.py` → create model in `models.py` → add test in `test_api.py` |
| **Update Game Logic** | Modify `game_logic.py` → update `test_game_logic.py` → run `uv run pytest` |

---

## API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/` | Home page |
| `POST` | `/api/game/start` | Initialize game |
| `POST` | `/api/game/move` | Mark cell (row, col) |
| `GET` | `/api/game/state` | Get game state (JSON) |
| `GET` | `/docs` | Swagger UI |

**Response**: `{ "board": [...], "marked": [...], "winner": bool, "winning_pattern": null }`

---

## Testing

```bash
uv run pytest -v                                    # Verbose
uv run pytest -x                                    # Stop on first failure
uv run pytest tests/test_game_logic.py::test_name  # Run specific test
uv run pytest --cov=app                            # With coverage
```

25+ tests cover game logic (unit) and API flow (integration). All must pass.

---

## Design Principles

1. **Separation of Concerns**: game_logic (pure) → game_service (state) → main.py (HTTP) → templates (UI)
2. **Type Safety**: Type hints everywhere, Pydantic validation on inputs
3. **UX**: HTMX = instant feedback; CSS utilities = consistent responsive design
4. **Quality**: ruff linting, pytest coverage, all tests must pass before commit

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Port 8000 in use | `lsof -i :8000` → `kill -9 <PID>` |
| Tests fail | `uv sync --force` → `uv run pytest -v` |
| HTMX not working | Use full browser (not Simple Browser) → check console for JS errors |
| CSS not applied | Verify class names in `app.css`, hard refresh (Cmd+Shift+R) |

---

## Related Instructions

- [CSS Utilities](css-utilities.instructions.md) — Custom class system
- [Frontend Design](frontend-design.instructions.md) — UI/UX practices
- [General](general.instructions.md) — Cross-project guidelines

---

## Deployment

Auto-deploys to GitHub Pages on push to `main`. Verify before commit:
- Tests pass: `uv run pytest`
- Code formatted: `uv run ruff format .`
- No lint errors: `uv run ruff check .`

