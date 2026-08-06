# best-practices

## Domain-Based Engineering Standards

This repository contains enforceable engineering standards organized by domain and tool.

### Repository Layout

- `backend/` - backend-focused standards grouped by tool
  - `backend/dotnet-standards.md` - .NET backend standards
  - `backend/python-standards.md` - Python backend standards
- `qa/` - QA review standards, e.g. Playwright
- `database/` - database review standards, e.g. MSSQL

### Current Reference Documents

- [backend/dotnet-standards.md](backend/dotnet-standards.md)
- [backend/python-standards.md](backend/python-standards.md)
- [qa/playwright-standards.md](qa/playwright-standards.md)
- [database/mssql-standards.md](database/mssql-standards.md)

### Notes

- The old top-level `code-peer-review.md` file is kept only as a compatibility shim.
- New domain packs should use a simple, consistent naming convention: `<tool>-standards.md`.