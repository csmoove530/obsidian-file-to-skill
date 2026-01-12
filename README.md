# Obsidian File to Claude Code Skill Converter

Transform your Obsidian notes into powerful Claude Code skills with a single command. This skill automates the entire conversion process using intelligent content processing and Claude's understanding of your documentation.

## Overview

The Obsidian to Skill converter is a meta-skill that generates other Claude Code skills from your Obsidian markdown files. It analyzes your content, generates appropriate metadata, removes duplication, and creates professionally formatted skills that enhance your Claude Code workflow.

**Built with this tool:**
- [evm-smart-contract-auditor](https://github.com/csmoove530/evm-smart-contract-auditor) - Comprehensive smart contract security auditing skill
- [x402](https://github.com/cuylersheffield/claude-code-x402-skill) - x402 protocol development skill

## Features

- **Fully Automatic** - Analyzes content and generates metadata with minimal user input
- **Intelligent Processing** - Uses Claude's intelligence to:
  - Remove duplicate content
  - Clean formatting and whitespace
  - Generate natural trigger phrases
  - Add role definitions and guidance sections
  - Reorganize content for clarity
- **One-Click Conversion** - Single confirmation to create a complete skill
- **Professional Output** - Generates skills following Claude Code best practices
- **Smart Metadata Generation** - Automatically creates:
  - Skill names in kebab-case
  - Comprehensive trigger phrases
  - Version numbers
  - Role definitions

## Installation

### Prerequisites

- [Claude Code CLI](https://github.com/anthropics/claude-code) installed and configured
- Obsidian vault with markdown files (optional but recommended)

### Install the Skill

1. Clone this repository:
```bash
git clone https://github.com/csmoove530/obsidian-file-to-skill.git
```

2. Copy the skill to your Claude Code skills directory:
```bash
mkdir -p ~/.claude/skills/obsidian-file-to-skill
cp obsidian-file-to-skill/SKILL.md ~/.claude/skills/obsidian-file-to-skill/
```

3. Verify installation:
```bash
ls ~/.claude/skills/obsidian-file-to-skill/SKILL.md
```

## Usage

### Quick Start

**Step 1: Activate the skill**
```
/obsidian-file-to-skill
```

**Step 2: Provide your Obsidian file path**
```
~/Documents/ObsidianVault/API Testing Guide.md
```

**Step 3: Review and confirm**
- Claude analyzes the file
- Shows you the generated metadata and structure
- Creates the skill after confirmation

**Done!** Your new skill is ready to use.

### Activation Methods

Use any of these to activate the converter:

**Method 1: Slash Command**
```
/obsidian-file-to-skill
```

**Method 2: Natural Language**
```
"convert this obsidian file to a skill"
"create a skill from my notes"
"make a claude code skill from this markdown"
"turn my obsidian notes into a skill"
```

**Method 3: Topic Mention**
- "I want to make a skill from..."
- "Generate a skill from..."
- "Convert to claude code skill"

## Example Workflow

### Converting Security Documentation

```
You: /obsidian-file-to-skill

Claude: Please provide the path to the Obsidian markdown file you'd like
        to convert into a Claude Code skill.

You: ~/Documents/Vault/Smart Contract Security Resources.md

Claude: Generated Skill Metadata:
        - Name: smart-contract-security
        - Version: 1.0.0
        - Trigger phrases: "audit smart contract", "review solidity",
          mentions "security", or discusses contract auditing

        Content structure:
        - Security best practices (7 sections)
        - Vulnerability categories
        - Audit checklists
        - Real-world examples

        Removed 200+ lines of duplication, cleaned formatting,
        added role definition and implementation guidance.

        Would you like me to create this skill?

You: Yes

Claude: Skill created successfully at ~/.claude/skills/smart-contract-security/

        How to use:
        1. Activate with: /smart-contract-security
        2. Or say: "audit this contract"
        3. Or mention: "smart contract security"
```

## What It Does

### 1. Analyzes Your Content

- Identifies main topic and purpose
- Detects content structure and organization
- Finds duplicate sections
- Understands content type (guide, reference, resources)

### 2. Generates Metadata Automatically

**Skill Name:**
- Derives from filename or content topic
- Converts to kebab-case
- Keeps concise (2-4 words)

**Trigger Phrases:**
- Generates 5-8 natural activation phrases
- Includes direct commands ("audit contract")
- Adds keyword mentions ("mentions reentrancy")
- Covers topic discussions ("discusses security")

**Version:**
- Defaults to 1.0.0 for new skills

### 3. Processes Content Intelligently

**Deduplication:**
- Identifies repeated sections
- Keeps first occurrence
- Removes redundant content
- Reports amount removed

**Formatting Cleanup:**
- Removes excessive blank lines (max 2)
- Fixes inconsistent spacing
- Preserves code blocks and links
- Ensures consistent markdown

**Structure Enhancement:**
- Adds "Your Role" section
- Adds implementation guidance (when relevant)
- Reorganizes for logical flow
- Improves section clarity

### 4. Creates Professional Skill

**Output structure:**
```
~/.claude/skills/{skill-name}/
└── SKILL.md
```

**SKILL.md contains:**
- YAML frontmatter (name, description, version)
- Role definition explaining Claude's responsibilities
- Processed and cleaned content
- Implementation approach (for technical skills)
- All original links and resources

## Transformation Example

**Before (Obsidian):**
```markdown
# x402 Resources

Links to docs...
[More links...]
[Duplicate section...]
[Same links again...]
[Duplicate section...]
```
- 878 lines
- Significant duplication
- Inconsistent formatting
- No metadata

**After (Claude Code Skill):**
```yaml
---
name: x402
description: This skill should be used when...
version: 1.0.0
---

# x402 Development Skill

## Your Role
When this skill is active, you should:
- Help build x402 servers...

## Core Protocol & Specification
[Clean, deduplicated resources]

## Implementation Approach
[Practical guidance]
```
- 263 lines (70% reduction)
- Zero duplication
- Professional formatting
- Complete metadata

## Use Cases

### 1. Technical Documentation → Skills
Convert programming guides, API docs, or framework references into skills that help with specific technologies.

**Example:** React best practices → react-patterns skill

### 2. Resource Collections → Expert Guides
Transform curated link collections into skills that recommend the right resources.

**Example:** Security resources → security-auditor skill

### 3. Process Documentation → Workflow Assistants
Convert procedural docs into skills that guide you through processes.

**Example:** Deployment checklist → deployment-assistant skill

### 4. Learning Notes → Teaching Assistants
Turn your study notes into skills that help you learn and review.

**Example:** Algorithm notes → algorithm-tutor skill

### 5. Project Templates → Scaffolding Skills
Convert project boilerplates into skills that generate starter code.

**Example:** API structure → api-generator skill

## Features in Detail

### Fully Automatic Processing

- **No manual metadata entry** - Everything is generated from content
- **One confirmation** - Single yes/no to create the skill
- **Smart defaults** - Sensible choices for version, structure, and naming
- **Preview before creation** - See exactly what will be created

### Intelligent Content Analysis

Uses Claude's full capabilities to:
- Understand domain and purpose
- Extract key concepts for triggers
- Identify structural patterns
- Detect redundancy and noise
- Recognize content type

### Quality Output

Generated skills are:
- **Immediately useful** - Ready to activate and use
- **Well-structured** - Logical organization and flow
- **Professional** - Follows Claude Code best practices
- **Complete** - All necessary sections included
- **Tested** - Generated using the same process that created this skill

## Edge Cases Handled

### File Doesn't Exist
- Shows clear error message
- Asks for valid path

### Not a Markdown File
- Warns but offers to proceed
- Can process any text file

### Empty File
- Asks for content or context
- Creates minimal skill structure

### Very Large Files (>5000 lines)
- Processes successfully
- Notifies about processing time

### Skill Name Conflicts
- Detects existing skill
- Offers options:
  - Choose different name
  - Overwrite (with confirmation)
  - Cancel

### Skills Directory Missing
- Creates `~/.claude/skills/` automatically
- Sets proper permissions

## Technical Details

- **File Size:** 11KB
- **Format:** Markdown with YAML frontmatter
- **Processing:** Client-side (no external APIs)
- **Output:** Standard Claude Code skill format
- **Dependencies:** None - pure documentation skill

## Contributing

Contributions welcome! Areas for improvement:

- Additional content processing patterns
- More trigger phrase templates
- Better handling of specific content types
- Enhanced deduplication algorithms
- Batch conversion support

### How to Contribute

1. Fork this repository
2. Make your changes to `SKILL.md`
3. Test the skill works correctly
4. Submit a pull request

## Version History

- **v1.0.0** (2025-01-12) - Initial release
  - Fully automatic conversion process
  - Intelligent content processing
  - Smart metadata generation
  - Professional output formatting
  - Comprehensive documentation

## Real-World Results

**Skills created with this tool:**

1. **evm-smart-contract-auditor** (18KB)
   - Source: 868 lines with duplication
   - Output: 471 lines, clean and organized
   - Time: <2 minutes from Obsidian file to published GitHub skill

2. **x402** (9.7KB)
   - Source: 878 lines, significant redundancy
   - Output: 263 lines, professional structure
   - Includes role definition and implementation approach

## Comparison with Manual Skill Creation

### Manual Process:
1. ⏱️ Copy content from Obsidian (5 minutes)
2. ⏱️ Remove duplication manually (15 minutes)
3. ⏱️ Write YAML frontmatter (10 minutes)
4. ⏱️ Format and organize content (20 minutes)
5. ⏱️ Add role definition and guidance (15 minutes)
6. ⏱️ Test and debug (10 minutes)

**Total:** ~75 minutes per skill

### With This Tool:
1. ⏱️ Activate skill (5 seconds)
2. ⏱️ Provide file path (5 seconds)
3. ⏱️ Review and confirm (30 seconds)

**Total:** ~40 seconds per skill

**Time savings:** 99% faster ⚡

## Related Projects

- **[evm-smart-contract-auditor](https://github.com/csmoove530/evm-smart-contract-auditor)** - Created with this tool
- **[x402](https://github.com/cuylersheffield/claude-code-x402-skill)** - x402 protocol skill
- **[vibe-codebase-audit](https://github.com/csmoove530/vibe-codebase-audit)** - Security auditing for vibe-coded projects

## Credits

**Created by:** [Cuy Sheffield](https://github.com/csmoove530)

**Inspiration:** The need to quickly convert domain expertise from Obsidian into reusable Claude Code skills

**Special Thanks:** This skill was used to create itself (meta-programming at its finest)

## License

MIT License - See [LICENSE](LICENSE) file for details

## Support

- **Issues:** [GitHub Issues](https://github.com/csmoove530/obsidian-file-to-skill/issues)
- **Discussions:** [GitHub Discussions](https://github.com/csmoove530/obsidian-file-to-skill/discussions)

## FAQ

**Q: Does this work with any markdown file?**
A: Yes! While designed for Obsidian, it works with any markdown file.

**Q: Can I customize the generated metadata?**
A: Yes, the skill shows a preview and you can request changes before creation.

**Q: What if my file has tables, code blocks, or images?**
A: All markdown features are preserved exactly as-is.

**Q: Can I convert multiple files at once?**
A: Currently one at a time, but batch support is planned.

**Q: Will this overwrite existing skills?**
A: Only with explicit confirmation. It warns about conflicts.

**Q: Does it require internet?**
A: No, all processing is done locally by Claude Code.

---

**⭐ If this tool saves you time, please star the repository!**

**Built with Claude Code** - Turning documentation into superpowers
