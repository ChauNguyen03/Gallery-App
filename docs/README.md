Gallery App Documentation

This folder contains all design system and implementation guides for Gallery App.

📋 What's Here
1. design.md — Design Guidelines

For: Designers, developers, PM/QA
Read when: Building a new screen, implementing a component, validating consistency

Start here if you:

Need to know which color to use in which context
Want to understand when to apply which typography size
Need component patterns (button states, input fields, validation messages)
Are implementing accessibility (contrast requirements)

Key sections:

Color usage with examples
Typography roles (page heading → inline hint)
Component specifications (buttons, inputs, checkboxes)
Spacing and radius scale
Common UI patterns
2. design-system.html — Visual Reference Sheet

For: Quick visual lookup
Open in: Browser (standalone HTML)

Visual reference of every token:

19 colors with hex codes
Typography scale (8 roles with samples)
Spacing and radius scale
All component states (default, hover, focus, disabled)
Buttons, tabs, messages, controls
Preview blocks and setting styles

Use case: "What's the exact color for a field hint?" → Open this, search for "field hint" → 
#616161

3. DESIGN_TOKENS.json (Coming Soon)

For: Developers syncing with Figma
Auto-generated from: Figma (figma-tokens export)

Will contain:

All token values in JSON format
Organized by category (color, spacing, typography)
Ready to import into codebase or design tools
🎯 Quick Start by Role
Designer (Building in Figma)
Read design.md sections:
Color Usage (section 3)
Typography (section 4)
Components (section 5)
Open design-system.html for visual confirmation
Apply tokens in Figma → Dev Mode will show code syntax
Developer (Implementing components)
Read design.md sections:
Components (section 5)
For Developers (section 10)
Copy CSS variables from section 10
Open design-system.html to visually verify states
Use DESIGN_TOKENS.json for automated sync (coming soon)
QA/PM (Validating)
Read design.md sections:
Design Principles (section 2)
Common Patterns (section 8)
Accessibility (section 7)
Use design-system.html as reference
Check screens against patterns in design.md
📐 Design System Overview
Colors (19 total)

Text hierarchy:

Primary 
#303030 (labels, headings)
Secondary 
#616161 (field hints)
Subtle 
#6D7175 (section descriptions)
Muted 
#8A8A8A (inline disclaimers)
Link/selected 
#005BD3 (interactive)

Backgrounds:

Page 
#F6F6F7
Selected 
#EBF4FF
Hover 
#F5F5F5
Disabled 
#F1F1F1

Borders:

Default 
#E3E3E3 (1px)
Focus 
#005BD3 (2px)
Subtle 
#ECECEC (dividers only)

Status:

Success 
#14881B
Warning 
#FFF6E0 (bg) + 
#5E4200 (text)
Error 
#FFF2F2 (bg) + 
#8E0B21 (text)
Typography
Role	Size	Weight	Color
Page heading	15px	600	Primary
Section heading	14px	600	Primary
Field label	13px	500	Primary
Body text	13px	400	Primary
Field hint	12px	400	Secondary
Inline hint	11px	400	Muted
Spacing Scale

Only: 4 / 6 / 8 / 12 / 16 / 20 / 24

Radius Scale

Only: 4px / 8px / 12px / 999px

🔗 Related Resources
Figma File: Gallery App Design System
Figma Collections: Primitives, Color, Typography
Code Syntax: WEB (visible in Figma Dev Mode)
📝 How to Update Docs
Adding a new token?
Update design.md (add to relevant section)
Update design-system.html (add visual swatch/example)
Commit: docs: add [token-name]
Clarifying a section?
Edit design.md
Commit: docs: clarify [section-name]
Major version update?
Update version number at top of design.md
Add entry to CHANGELOG (see below)
📋 CHANGELOG
v1.0 — August 2026
 Initial design system documentation
 19 core tokens (color, typography, spacing, radius)
 Component specifications (buttons, inputs, checkbox, toggle)
 Accessibility requirements (WCAG AA+)
 Developer implementation guide
 DESIGN_TOKENS.json export (in progress)
 Code examples in React/Vue (coming)
❓ Questions?
Design question? → Check design.md sections 3–8
Implementation help? → Check design.md section 10 + design-system.html
Token missing? → File issue: [docs] Request new token: [name]
Found error? → File issue: [docs] Fix: [description]

Last updated: August 10, 2026
Next review: November 2026
Maintained by: Gallery App Design System Team
