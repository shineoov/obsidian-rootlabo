# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an Obsidian vault named "Rootlabo" containing technical documentation for a photo kiosk system. The vault is written primarily in Korean and documents hardware configurations, software settings, and deployment procedures for a LifeLENS photo printing solution.

## Content Structure

### `/Dev` - Development Documentation
- **솔루션 배포.md**: Deployment documentation including icon image conversion tools (cloudconvert, convertio)
- **촬영 화면 녹화 기능.md**: Camera screen recording functionality using recordrtc library

### `/Settings` - Hardware & Software Configuration
- **Cameras/**: Logitech camera configuration and comparison
  - Detailed Logi Tune settings for Brio and MX Brio 705 cameras
  - Camera specifications: 100 x 25 x 30 mm
  - Recommended settings for Korean environment (PAL 50Hz, HDR ON, RightSight OFF)
- **Printers/**: DNP photo printer hot folder configuration
  - DNP 620 printer specifications: 275 × 365 × 170 mm
  - Hot folder naming conventions (e.g., `s4x6`, `s2x6`, `s6x2_2`)
  - Print sizes and split printing options
- **제품 사이즈.md**: Hardware dimensions (27" display, DNP 620 printer, cameras)

## Obsidian Configuration

The vault uses standard Obsidian plugins (enabled in `.obsidian/core-plugins.json`):
- File explorer, global search, graph view
- Tags, backlinks, and properties
- Daily notes and templates
- Sync enabled for collaboration

### Git Workflow
- Personal Obsidian workspace settings are excluded via `.gitignore`
- Shared settings (app.json, core-plugins.json) are committed
- Use Korean commit messages consistent with repository history

## Tag System

Documents use YAML frontmatter with tags:
- `#솔루션` - Solution/deployment related
- `#카메라` - Camera configuration
- `#키오스크` - Kiosk system
- `#프린터` - Printer configuration
- `#로지텍` - Logitech hardware
- `#DNP` - DNP printer
- `#소프트웨어` - Software settings

Aliases are used for alternative references (e.g., "Login Tune", "4k", "DNP 설정").

## Working with This Vault

### When Adding Documentation
- Use Korean for document content to match existing style
- Include appropriate YAML frontmatter with tags
- Reference related documents using Obsidian's wiki-link syntax `[[Document Name]]`
- For hardware specs, maintain the table format used in existing documents

### When Modifying Settings Documentation
- Camera settings in "Login Tune 설정.md" follow a structured format: 기능 (function), 설명 (description), 권장 (recommendation)
- DNP printer folder names follow the pattern: `s{size}` (e.g., `s4x6` for 4×6 inch)
- Keep measurement units consistent: mm for dimensions, inch for print sizes

### Note Structure
Technical notes typically include:
1. YAML frontmatter with tags and aliases
2. References section for external resources
3. Comparison tables for hardware options
4. Recommended settings or configurations specific to LifeLENS implementation
