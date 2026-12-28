# Thanh Van Nguyen

*Surveying Engineer & Open-Source Tooling Developer — Bridging Autodesk Civil 3D, AutoCAD & Geomatics with AI & MCP*

> *Tiếng Việt:* Kỹ sư Trắc địa & phát triển công cụ mã nguồn mở tự động hóa **Autodesk Civil 3D / AutoCAD / Trắc địa** kết hợp **AI & Model Context Protocol (MCP)**.

[![Civil 3D MCP Server](https://raw.githubusercontent.com/thanhvannguyendiy-tech/civil3d-mcp-server/main/docs/social-preview.png)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server)

---

## Featured Open-Source Projects

### 1. [`civil3d-mcp-server`](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server) — *Civil 3D & Surveying (36 Tools)*

[![Release](https://img.shields.io/badge/Release-v1.2.0-0ea5e9)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/releases/tag/v1.2.0)
[![CI](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/actions/workflows/ci.yml)
[![Glama MCP Server](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/civil3d-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/civil3d-mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/blob/main/LICENSE)

Local-first MCP server & in-process `.NET Framework 4.8` bridge for **Autodesk Civil 3D 2022–2024** (`127.0.0.1:18765`).
- **36 native tools & 2 live resources:** COGO points, point groups, TIN/volume surfaces, alignments, EG/FG profiles, corridors, pipe networks, feature lines, AutoLISP, CSV point import, geometry takeoff, and viewport PNG capture.
- **Production safety layers:** MCP `ToolAnnotations`, `CIVIL3D_MCP_READ_ONLY`, `dryRun` preview, live `INSUNITS`/`CoordinateSystemCode` checks, and `EN`/`NE` surveying axis auto-swap.

### 2. [`autocad-mcp-server`](https://github.com/thanhvannguyendiy-tech/autocad-mcp-server) — *Pure AutoCAD (20 Tools, Zero Civil 3D)*

[![Release](https://img.shields.io/badge/Release-v1.1.0-e11d48)](https://github.com/thanhvannguyendiy-tech/autocad-mcp-server/releases/tag/v1.1.0)
[![CI](https://github.com/thanhvannguyendiy-tech/autocad-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/thanhvannguyendiy-tech/autocad-mcp-server/actions/workflows/ci.yml)
[![Glama MCP Server](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/autocad-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/autocad-mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/thanhvannguyendiy-tech/autocad-mcp-server/blob/main/LICENSE)

Lightweight pure-AutoCAD MCP server & `.NET Framework 4.8` bridge referencing only **`accoremgd` / `acdbmgd` / `acmgd`** (`127.0.0.1:18766`).
- **20 native `acad_*` tools & 2 live resources:** Layers, named blocks & layouts (`acad_list_blocks`), entity query/draw/modify, selection, AutoLISP, commands, zoom, CSV point import, geometry takeoff, and viewport PNG capture.
- Runs on plain **AutoCAD, Map 3D, Architecture, Mechanical, and Civil 3D (2022–2024)** with the same read-only, `dryRun`, and `INSUNITS`/`EN↔NE` safety layers.

---

## Core Focus & Stack

| Surveying / Civil 3D / CAD | AI / Systems Tooling |
|---|---|
| Engineering & Topographic Surveying (COGO / Geodesy) | Model Context Protocol (MCP) |
| Autodesk Civil 3D .NET API (`AeccDbMgd`) | Node.js (ESM) & `zod` |
| Pure AutoCAD .NET API (`accoremgd`, `acdbmgd`, `acmgd`) | C# / .NET Framework 4.8 (`.NET 8` planned) |
| AutoLISP / Visual LISP & Earthwork Workflows | PowerShell & GitHub Actions CI |

---

## Collaborate & Feedback

Using **AutoCAD or Civil 3D 2023–2024** with Claude Code, Claude Desktop, or Cursor? Open an issue or join [GitHub Discussions](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/discussions) to share compatibility feedback, AutoLISP helpers, or workflow ideas.