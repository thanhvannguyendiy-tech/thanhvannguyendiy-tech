# Thanh Van Nguyen

*Surveying Engineer & Open-Source Tooling Developer — Bridging Autodesk Civil 3D & Geomatics with AI & MCP*

> *Tiếng Việt:* Kỹ sư Trắc địa & phát triển công cụ mã nguồn mở tự động hóa **Autodesk Civil 3D / Trắc địa** kết hợp **AI & Model Context Protocol (MCP)**.

[![Civil 3D MCP Server](https://raw.githubusercontent.com/thanhvannguyendiy-tech/civil3d-mcp-server/main/docs/social-preview.png)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server)

---

## Featured Open-Source Project: [`civil3d-mcp-server`](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server)

[![Release](https://img.shields.io/badge/Release-v1.1.1-0ea5e9)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/releases/tag/v1.1.1)
[![CI](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/actions/workflows/ci.yml)
[![Glama MCP Server](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/civil3d-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/civil3d-mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/blob/main/LICENSE)

A local-first **Model Context Protocol (MCP)** server and in-process **.NET Framework 4.8** bridge connecting **Claude Code**, **Claude Desktop**, and **Cursor** directly to **Autodesk Civil 3D**.

- **36 native tools & 2 live resources** across COGO points, point groups, TIN/volume surfaces, alignments, EG/FG profiles, corridors, pipe networks, feature lines, AutoLISP execution, and viewport PNG capture.
- **Local-first & thread-safe:** Strictly bound to `127.0.0.1` loopback with UI-thread `DocumentLock` + `Transaction` execution — supports **Civil 3D 2022–2024 (`.NET Framework 4.8`)**, tested live on 2022 Metric (`.NET 8` port for Civil 3D 2025+ on the `v1.2` roadmap).
- **Ready to test:** Includes standalone AutoLISP geodesic helper `PickToaDo.lsp` (`PKTD`), synthetic `PENZD` survey sample CSV, and **8/8 passing** offline protocol tests on Ubuntu & Windows.

**Quick links:** [Workflow Examples](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/blob/main/docs/EXAMPLES.md) · [Glama Directory](https://glama.ai/mcp/servers/thanhvannguyendiy-tech/civil3d-mcp-server) · [Discussions](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/discussions)

---

## Core Focus & Stack

| Surveying / Civil 3D / CAD | AI / Systems Tooling |
|---|---|
| Engineering & Topographic Surveying (COGO / Geodesy) | Model Context Protocol (MCP) |
| Autodesk Civil 3D .NET API (`AeccDbMgd`) | Node.js (ESM) & `zod` |
| AutoCAD (`accoremgd`, `acdbmgd`, `acmgd`) | C# / .NET Framework 4.8 (`.NET 8` planned) |
| AutoLISP / Visual LISP & Earthwork Workflows | PowerShell & GitHub Actions CI |

---

## Collaborate & Feedback

Using **Civil 3D 2023–2024** for surveying or civil design with Claude Code, Claude Desktop, or Cursor? Feel free to open an issue or join [GitHub Discussions](https://github.com/thanhvannguyendiy-tech/civil3d-mcp-server/discussions) to share compatibility feedback, AutoLISP helpers, or workflow ideas.