# UI/UX Design Critic for Claude

A UI/UX design critic that gives evidence-based reviews: usability, WCAG 2.2 accessibility and visual design, with prioritized fixes and working code.

You can use it in two ways:

| | **Web chat** | **Claude Code agent** |
|---|---|---|
| Setup | None, just open the link | Copy one file |
| Input | Text, pasted code, screenshots | Your project files, screenshots, Figma links |
| Can edit your code | No | Yes, in Build mode |
| Needs | A Claude.ai account | Claude Code |

<img width="1913" height="969" alt="{FC29F0E2-61A7-493D-8E2D-D1CADD2C8986}" src="https://github.com/user-attachments/assets/89a3944f-4ada-4c43-8f8e-bb602aa85cda" />


## Option 1: Web chat
**[Open the UI/UX Design Critic →](https://claude.ai/artifact/TGturn1dgnDyqeCKbdXiN1)**
1. Sign in with your own Claude.ai account.
2. When asked, allow the page to use Claude. Messages count against your own Claude usage.
3. Pick a product type, a stack and a mode (Review or Build).
4. Type a request, paste code, or drop in screenshots.

## Option 2: Claude Code agent

Download the agent file into your Claude Code agents folder.

**All your projects** (macOS / Linux / Git Bash):
```bash
mkdir -p ~/.claude/agents
curl -o ~/.claude/agents/ui-ux-designer.md \
  https://raw.githubusercontent.com/YOUR-USERNAME/ui-ux-design-critic/main/agents/ui-ux-designer.md
```

**All your projects** (Windows PowerShell):
```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null
Invoke-WebRequest -OutFile "$HOME\.claude\agents\ui-ux-designer.md" `
  https://raw.githubusercontent.com/YOUR-USERNAME/ui-ux-design-critic/main/agents/ui-ux-designer.md
```

**One project only:** put the file in `<your-project>/.claude/agents/` instead.

Restart Claude Code, then run `/agents` to check that it's listed.

### Example prompts
```
use ui-ux-designer to review src/components/Navbar.tsx
use ui-ux-designer to audit the checkout page for WCAG 2.2 AA
use ui-ux-designer to review this Figma frame: https://www.figma.com/design/...
use ui-ux-designer in build mode: create an accessible pricing section in Tailwind
```

## What it does

- **Evidence rules.** It never invents statistics, studies or links. It keeps research, WCAG requirements and opinion apart, and labels opinion as opinion.
- **Advice fits the product.** A landing page gets pushed toward a distinctive look. A dashboard is judged on readability and consistency.
- **Review and Build modes.** Review mode gives a critique. Build mode writes the code.
- **Works with your project.** It looks for your existing design tokens and framework first.
- **WCAG 2.2 AA checks.** Includes focus not obscured, dragging alternatives, redundant entry and accessible authentication.
- **Advice for AI chat interfaces.** Streaming, skeleton loaders, editing and refining answers, showing uncertainty.
- **Replies sized to the question.** Short answers for quick questions, a full structured report for full reviews.

## Limitations

- The web chat only sees what you paste or upload. For project files and Figma, use the Claude Code agent.
- Its reviews are a strong second opinion, not a replacement for testing with real users or a full accessibility audit.

## Credits

Based on the [ui-ux-designer agent](https://github.com/madinagbotoe/portfolio/tree/main/.claude/agents) by [Madina Gbotoe](https://madinagbotoe.com/), distributed through [claude-code-templates](https://github.com/davila7/claude-code-templates).
Changed: rules against invented evidence, advice that depends on product type, Review and Build modes, Figma tools, replies sized to the question, corrected heuristics, and a web chat interface.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this work if you give credit.
