# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Create virtual environment and install dependencies
uv venv
uv pip install -e .

# Run the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run a single test file
uv run pytest tests/test_document.py

# Run a single test by name
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_docx
```

## Architecture

This is an **MCP (Model Context Protocol) server** that exposes tools to AI assistants via the `FastMCP` framework.

### How tools are wired up

1. **Define** a tool as a plain Python function in `tools/`, using `pydantic.Field` for parameter descriptions and a detailed docstring.
2. **Register** it in `main.py` with `mcp.tool()(function_name)`.

The server is instantiated in `main.py` and runs over stdio by default (`mcp.run()`).

### Tool conventions

Parameter descriptions belong in `Field(description=...)`, not in the docstring:

```python
from pydantic import Field

def my_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does"),
) -> ReturnType:
    """One-line summary.

    Detailed explanation of functionality.
    When to use (and not use) this tool.
    Usage examples with expected input/output.
    """
```

Docstrings must include: one-line summary, detailed explanation, when to use / not use, and input/output examples.

Binary document data is handled via `BytesIO` + `StreamInfo(extension=file_type)` from the `markitdown` library — see `tools/document.py` for the pattern.

### Current tools

| Tool | File | Registered |
|------|------|-----------|
| `add` | `tools/math.py` | Yes |
| `binary_document_to_markdown` | `tools/document.py` | No — defined but not yet added to `main.py` |

### Tests

Tests live in `tests/` and use pytest. Binary fixture files (`.docx`, `.pdf`) are in `tests/fixtures/`. Tests are class-based (e.g., `TestBinaryDocumentToMarkdown`).
