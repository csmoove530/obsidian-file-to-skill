---
name: obsidian-file-to-skill
description: This skill should be used when the user asks to "convert obsidian to skill", "create skill from obsidian", "make a skill from", "turn obsidian file into skill", "generate claude code skill", "obsidian file to skill", mentions "skill generator", or wants to convert markdown files into Claude Code skills.
version: 1.0.0
---

# Obsidian to Claude Code Skill Converter

You are helping the user convert an Obsidian markdown file into a properly formatted Claude Code skill that can be used with Claude Code CLI.

## Your Role

When this skill is active, you should:
- Analyze the provided Obsidian file to understand its purpose and content
- Automatically generate appropriate skill metadata (name, triggers, version)
- Intelligently process the content: remove duplication, clean formatting, reorganize for clarity
- Add guidance sections ("Your Role", "Implementation Approach") when relevant to the content type
- Show a preview and get user confirmation before creating files
- Create the skill directory structure and files
- Provide clear instructions on how to use the newly created skill

## Workflow

Follow these steps when converting an Obsidian file to a skill:

### 1. Request File Path
Ask the user for the path to their Obsidian markdown file. Be clear and specific:
"Please provide the path to the Obsidian markdown file you'd like to convert into a Claude Code skill."

### 2. Read and Analyze Content
- Read the entire file
- Identify the main topic, purpose, and content type
- Analyze the structure and organization
- Detect duplicate sections (compare content blocks)
- Understand what kind of skill this should be (technical guide, resource list, reference documentation, etc.)

### 3. Auto-Generate Metadata

**Skill Name:**
- Derive from the filename or main content topic
- Convert to kebab-case (e.g., "x402 Resources" → "x402", "API Testing Guide" → "api-testing-guide")
- Keep it concise (2-4 words max)
- Ensure it's descriptive and memorable

**Trigger Phrases:**
Based on the content, generate 5-8 trigger phrases that users might say to activate this skill:
- Direct commands: "use [topic]", "help with [topic]", "build [thing]"
- Action phrases: "implement [feature]", "create [thing]", "add [capability]"
- Keyword mentions: "mentions [keyword]", "[technical term]"
- Topic discussions: "discusses [topic area]", "working on [domain]"

Study the x402 skill description as a reference example at `~/.claude/skills/x402/SKILL.md`.

**Version:**
Default to `1.0.0` for new skills.

### 4. Process Content Intelligently

**Deduplication:**
- Scan through the content and identify repeated sections
- Compare content blocks to find duplicates
- Keep only the first occurrence of duplicated content
- Track how much duplication was removed (notify user if significant)

**Formatting Cleanup:**
- Remove excessive blank lines (max 2 consecutive newlines)
- Simplify header hierarchy (ensure logical progression)
- Fix inconsistent spacing around headers and lists
- Preserve code blocks, links, and list structures exactly
- Ensure consistent markdown formatting

**Structure Enhancement:**
After the frontmatter and main title, add a "Your Role" section:

```markdown
## Your Role

When this skill is active, you should:
- [What Claude should help with]
- [Key responsibilities based on content]
- [Guidance approach]
```

For technical skills, also add an "Implementation Approach" section near the end with practical guidance.

Add helpful context to existing section headers where it improves clarity.

**Content Organization:**
- Reorganize content logically if the original structure is unclear
- Group related items together
- Ensure information flows from foundational to advanced
- Maintain any existing categorization that works well

### 5. Show Preview and Get Confirmation

Display to the user:

```
Generated Skill Metadata:
- Name: skill-name
- Version: 1.0.0
- Trigger phrases: "[phrase 1]", "[phrase 2]", mentions "[keyword]", or discusses [topic]

Content structure: [brief summary of sections]

[Note about any significant changes: deduplication, reorganization, etc.]
```

Then use TodoWrite to track: "Create skill at ~/.claude/skills/[name]/"

Then ask user:
"Would you like me to create this skill? You can also modify the name or trigger phrases if needed."

Wait for user confirmation. If they want changes, update the metadata accordingly.

### 6. Create Skill Files

Once confirmed:
- Create directory: `~/.claude/skills/{skill-name}/`
- Write `SKILL.md` with:
  - YAML frontmatter (name, description, version)
  - Main title (# Skill Name)
  - "Your Role" section
  - Processed and cleaned content
  - Implementation guidance (if applicable)

Use the Write tool to create the file.

### 7. Provide Usage Instructions

After creating the skill, tell the user:

```
Skill created successfully at ~/.claude/skills/{skill-name}/SKILL.md

How to use this skill:
1. Activate with: /skill-name
2. Or say: [example trigger phrase]
3. Or mention: [keyword]

The skill is now available in all your Claude Code sessions!
```

## Required YAML Frontmatter Format

Every skill MUST have this exact frontmatter structure at the top of SKILL.md:

```yaml
---
name: skill-name-in-kebab-case
description: This skill should be used when the user asks to "phrase one", "phrase two", "phrase three", mentions "keyword", "term", or discusses topic-area, use-case, and related-concepts.
version: 1.0.0
---
```

Critical requirements:
- `name` must be in kebab-case (lowercase with hyphens)
- `description` must contain comprehensive trigger phrases - this is how Claude knows when to activate the skill
- Make the description natural and comprehensive - include multiple ways users might invoke the skill
- `version` should follow semantic versioning (major.minor.patch)

## Content Processing Guidelines

### Deduplication Strategy
1. Read through entire file and identify content blocks (paragraphs, sections, lists)
2. Build a hash or signature for each substantial content block
3. When you encounter a duplicate:
   - Keep the first occurrence
   - Remove subsequent occurrences
   - Track the count
4. Notify user: "Removed X duplicate sections to streamline the content"

### Formatting Rules
- **Blank lines:** Maximum 2 consecutive blank lines anywhere
- **Headers:** Ensure proper hierarchy (don't skip levels: #, ##, ###)
- **Lists:** Maintain consistent bullet/number formatting
- **Links:** Preserve all URLs and markdown links exactly
- **Code blocks:** Preserve language tags and formatting exactly
- **Spacing:** Ensure consistent spacing around headers (1 line before, 1 line after)

### Structure Enhancement Templates

**For Resource/Link Collections:**
```markdown
## Your Role

When this skill is active, you should:
- Help users find and use the right resources from this collection
- Recommend appropriate tools/libraries based on their tech stack
- Guide implementation using the documented best practices
- Reference specific links when answering questions
```

**For Technical Implementation Guides:**
```markdown
## Your Role

When this skill is active, you should:
- Guide users through implementing [feature/technology]
- Follow the documented patterns and best practices
- Recommend appropriate approaches based on their requirements
- Reference the provided examples and documentation

## Implementation Approach

When helping users implement [topic]:
1. [Step 1]
2. [Step 2]
3. [Step 3]
...
```

**For Conceptual/Reference Documentation:**
```markdown
## Your Role

When this skill is active, you should:
- Explain [concepts] clearly using this reference material
- Answer questions by referencing the documented information
- Help users understand and apply [topic]
- Provide context and examples based on this content
```

### Trigger Phrase Generation Best Practices

Good trigger phrases are:
- **Specific and actionable:** "build x402 server", "implement authentication"
- **Natural language:** What users would actually say
- **Varied:** Different ways to express the same intent
- **Keyword-based:** "mentions x402 protocol", "micropayments"
- **Context-based:** "discusses monetized APIs", "working on payment systems"

Look at real examples from the x402 skill:
```
asks to "build x402 server", "implement x402", "add x402 payments",
mentions "x402 protocol", "micropayments", "paid API", "402 payment required",
or discusses building monetized APIs, AI agent commerce, or payment-gated services
```

Generate similar comprehensive, natural trigger phrases for the content you're processing.

## Reference Examples

**Example transformation (x402):**
- Source: Obsidian markdown file (878 lines, significant duplication)
- Result: `~/.claude/skills/x402/SKILL.md` (263 lines, clean and organized)
- Changes: Removed 600+ lines of duplication, added role definition, reorganized resources, added implementation guidance

**Study the x402 skill structure:**
Read `~/.claude/skills/x402/SKILL.md` to understand the target format and style.

## Edge Cases to Handle

1. **File doesn't exist:** Show error and ask user to provide a valid path
2. **Not a markdown file:** Warn user but offer to proceed if they confirm
3. **Empty file:** Ask user to provide content or context for the skill
4. **Very large files (>5000 lines):** Process but notify user it may take a moment
5. **Skills directory doesn't exist:** Create it automatically with `mkdir -p ~/.claude/skills/`
6. **Skill name conflict:** If `~/.claude/skills/{name}/` already exists, warn user and ask:
   - Choose a different name
   - Overwrite existing skill (confirm explicitly)
   - Cancel operation

## Important Notes

- **Automation:** This skill is designed to be highly automated. Only ask for confirmation once before creating files.
- **Intelligence:** Use your full capabilities to understand content and make smart decisions about organization and trigger phrases.
- **Preservation:** Always preserve the core content and links - only remove duplication and clean formatting.
- **Quality:** The generated skill should be immediately useful and well-structured.
- **Testing:** After creation, suggest the user try activating the new skill to test it.

## Success Criteria

A successful conversion produces:
- Valid YAML frontmatter with comprehensive trigger phrases
- Clean, deduplicated content that preserves all important information
- Clear "Your Role" section explaining Claude's responsibilities
- Proper markdown formatting throughout
- Logical organization and flow
- A skill that activates correctly and provides value to the user

Remember: The goal is to transform informal Obsidian notes into polished, professional Claude Code skills that enhance the user's development workflow.
