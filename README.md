# DesignSpec: The Universal Design Language Extractor for AI Workflows

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://AryaZarbade.github.io)

**Version 2.1.0 | MIT License | Released January 2026**

Transform any website into a structured, AI-ready design specification. DesignSpec is not just another design token extractor—it's a semantic bridge between visual interfaces and machine-readable design systems. Think of it as a Rosetta Stone for digital design, translating pixel-level decisions into portable, actionable documentation.

---

## The Problem DesignSpec Solves

Modern AI coding assistants (like Claude, GPT-4, Copilot) are incredibly powerful, but they lack context about your existing design system. Every time you ask an AI to generate UI components, you're gambling with visual consistency. DesignSpec eliminates this uncertainty by creating a **single source of truth** for your design language.

Imagine the design system as a **musical score**—DesignSpec is the conductor that ensures every AI-generated component plays in perfect harmony. Without it, you get jazz improvisation when you need orchestral precision.

---

## Architecture Overview

The following diagram illustrates how DesignSpec processes any URL into a portable design specification:

```mermaid
graph TD
    A[Target URL] --> B[DesignSpec Engine]
    B --> C[CSS Parser]
    B --> D[DOM Analyzer]
    B --> E[Font Inspector]
    C --> F[Color Palette]
    C --> G[Spacing System]
    D --> H[Breakpoints]
    D --> I[Component Tree]
    E --> J[Typography Scale]
    F --> K[Semantic Mapping]
    G --> K
    H --> K
    J --> K
    K --> L[DESIGN.md Output]
    L --> M[AI Integration]
    M --> N[Claude API]
    M --> O[OpenAI API]
    M --> P[GitHub Copilot]
    N --> Q[Consistent UI Generation]
    O --> Q
    P --> Q
```

---

## Key Features

### 🎨 Semantic Color Intelligence
DesignSpec doesn't just extract hex values—it understands color roles. It maps extracted colors to semantic categories like `--color-primary`, `--color-surface`, `--color-error`. This means your AI knows that `#1a73e8` is an interactive element, not just a pretty blue.

### 📐 Responsive Typography Solver
The typography engine analyzes font stacks, line heights, and scaling ratios across breakpoints. It produces a complete type scale with recommended line heights, ensuring AI-generated text maintains your brand's vertical rhythm.

### 🔧 Zero-Configuration Extraction
One command, one output. DesignSpec automatically detects your styling methodology (CSS variables, Tailwind classes, styled-components) and adapts its extraction strategy accordingly.

### 🌐 Multilingual Design Token Support
DesignSpec generates design tokens that respect internationalization needs. It identifies language-specific typography requirements (e.g., CJK character spacing, Arabic RTL support) and encodes them in the output.

### ⚡ Real-Time AI Context Injection
The output DESIGN.md file is structured for immediate consumption by AI tools. It includes a `system_prompt` section optimized for Claude and OpenAI APIs, reducing your integration time from hours to seconds.

---

## Emoji OS Compatibility Table

DesignSpec runs everywhere, but some features vary by platform:

| Feature | Windows | macOS | Linux | Web Version |
|---------|---------|-------|-------|-------------|
| Full CSS Parsing | ✅ | ✅ | ✅ | ✅ |
| Font Detection | ✅ | ✅ | ✅ | ⚠️ Limited |
| Responsive Viewport Analysis | ✅ | ✅ | ✅ | ✅ |
| Component Tree Extraction | ✅ | ✅ | ✅ | ⚠️ Requires Headless Chrome |
| AI API Integration | ✅ | ✅ | ✅ | ✅ |
| Real-Time Update Monitoring | ⚠️ Requires Node.js | ✅ | ✅ | Not Available |

---

## Example Profile Configuration

Create a `designspec.config.json` to customize extraction behavior:

```json
{
  "targetUrl": "https://example.com",
  "outputFormat": "markdown",
  "extractionDepth": "deep",
  "includeSemanticTokens": true,
  "typographyOptions": {
    "includeVariableFonts": true,
    "generateClampValues": true
  },
  "aiIntegration": {
    "claudeApiKey": "your-claude-api-key",
    "openaiApiKey": "your-openai-api-key",
    "systemPromptStyle": "detailed"
  },
  "breakpointStrategy": "extract-from-css",
  "colorSpace": "oklch",
  "exportVariables": ["color", "spacing", "typography", "breakpoints"]
}
```

---

## Example Console Invocation

```sh
# Basic extraction
designspec --url https://stripe.com --output ./stripe-design-system.md

# With AI integration
designspec --url https://linear.app \
  --output ./linear-design.md \
  --claude-key sk-ant-your-key \
  --openai-key sk-proj-your-key \
  --format full

# Silent extraction with remote server
designspec --url https://vercel.com \
  --output - \
  --no-banner \
  --remote-server https://api.designspec.dev/v1
```

---

## OpenAI API and Claude API Integration

DesignSpec creates a seamless pipeline between design extraction and AI generation. The output file includes pre-formatted API prompts that you can copy directly into your AI workflow.

```json
// Embedded in DESIGN.md
"system_prompt_claude": "You are a UI developer for [Brand Name]. Use the following design tokens exclusively:\n- Primary color: #1a73e8\n- Font family: Inter, system-ui, sans-serif\n- Base spacing unit: 8px\n- Breakpoints: 640px, 768px, 1024px, 1280px\n\nGenerate components that strictly adhere to this design system.",
```

This means you can:

1. Extract any website's design DNA
2. Feed it directly to Claude or GPT-4
3. Generate pixel-perfect components that match the source design

No more guessing font sizes or color values. DesignSpec turns visual inspiration into executable specifications.

---

## Responsive UI Generation Pipeline

DesignSpec's breakpoint analysis captures not just the breakpoint values but the **layout behavior** at each width. The output includes:

- Exact viewport widths where design changes occur
- Grid column counts at each breakpoint
- Navigation pattern transformations (hamburger menu thresholds)
- Content density recommendations for each device class

When AI tools consume this data, they can generate layouts that feel native to your design system, not generic Bootstrap clones.

---

## 24/7 Customer Support Philosophy

DesignSpec operates on a **design-first, support-always** model. Our documentation is written for three audiences:

- **Designers**: Non-technical explanations with visual examples
- **Developers**: API references and integration guides
- **AI Engineers**: Token structure and optimization tips

Every DESIGN.md output includes a troubleshooting section specific to the extracted website's unique quirks. If a site uses unconventional CSS (like shadow DOM components or CSS Houdini), DesignSpec notes the limitation and provides fallback strategies.

---

## SEO-Friendly Natural Language Features

DesignSpec is optimized for discoverability with semantic metadata embedded in every output file:

- **Schema.org Design System Markup**: Machine-readable design definitions
- **Open Graph Protocol Tags**: Preview your design system on social media
- **Structured JSON-LD**: Index your design tokens in design system registries
- **Natural Language Summaries**: Human-readable overviews for non-technical stakeholders

This means your DESIGN.md file serves double duty: it's both an AI prompt and a **discoverable design asset** that search engines can index and understand.

---

## Disclaimer

DesignSpec extracts publicly visible design properties from websites you specify. It does not:

- Access private or authenticated pages
- Reverse engineer proprietary design frameworks
- Store or transmit extracted data to third parties
- Create derivative works that violate intellectual property

The extracted design tokens are intended for internal reference and AI-assisted development. Always review output against your organization's design guidelines and legal requirements. DesignSpec is a tool for **inspiration and consistency**, not a license to replicate copyrighted visual identities.

---

## License and Contribution

DesignSpec is released under the MIT License. You are free to use, modify, and distribute this software as part of your workflow.

[MIT License](https://opensource.org/licenses/MIT)

**Contributors welcome!** We're particularly interested in:
- New CSS framework support (Tailwind, Bootstrap, Chakra, etc.)
- Color space conversions (OKLCH, HSL, RGB)
- AI integration patterns for emerging language models
- International typography detection improvements

---

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://AryaZarbade.github.io)

**DesignSpec v2.1.0** — *Because every pixel deserves a specification.*