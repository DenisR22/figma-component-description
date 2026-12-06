# figma-component-description

An agent skill that writes the description of a Figma component or component set from its property schema, applies it to the node and reads it back.

A designer reads the description in the assets panel or the properties panel, right before placing or configuring an instance. An agent that builds screens with the library reads it too, to learn what the component is for, how to use it, what it is built from (its variants, properties and slots) and which combinations are possible. The description is in English and stays under 1000 characters.

## What it does

1. Resolves the node from a Figma link or the current selection. An instance leads to its main component and a variant to its component set. A component from another library is read-only in the file you are working in, so the skill stops and tells you to edit it in the library's source file.
2. Reads the property definitions, the existing variant combinations, the current description and the neighbouring components in one Plugin API call.
3. Writes an opening statement on what the component is for and what sets it apart from its neighbours, then a Variants section and a Usage section. Accessibility rules go into Usage when a property calls for one.
4. Sets the text through `descriptionMarkdown`, so headings, lists and code style on property names render in Figma with no manual formatting.
5. Reads the result back and reports it, along with the previous description, since the write erases it.

The existing description is treated as prior art. The skill keeps its product intent and vocabulary, checks what it claims against the file, and drops what the schema contradicts. It flags anything it kept without being able to verify.

## Example

Output for a hypothetical Button component set:

```
Triggers an action in the current view. Use Link when the target is another page.

# Variants

- `size`: sm, md, lg
- `emphasis`: high, medium, low. Sets the rank of the action within its group.

# Usage

- `Show icon` adds an icon that reinforces the label. Do not use it for decoration.
- `label` is the button's only accessible name. Do not leave it empty.
```

## Requirements

The skill needs a tool that runs Figma Plugin API JavaScript on the file, and edit access to the file that owns the component. It is written for two setups:

- the Figma agent;
- any LLM client connected to the Figma MCP server, through the `use_figma` tool.

## Install

### Figma

In Figma, open Agent, click the + icon, choose Skills, then Add Skill, and add `SKILL.md` from this repository.

### Claude Code

```bash
git clone https://github.com/DenisR22/figma-component-description ~/.claude/skills/figma-component-description
```

### Codex

```bash
git clone https://github.com/DenisR22/figma-component-description ~/.agents/skills/figma-component-description
```

You can also ask Codex's built-in skill installer (`$skill-installer`) to install it from this repository. Codex picks up new skills automatically; restart it if the skill does not appear.

### Other clients

Put `SKILL.md` in a folder named `figma-component-description` inside the client's skills directory.

## Use

Ask in any language, with a link or a selection:

- "Document this component: https://www.figma.com/design/…?node-id=12-345"
- "Rewrite the description of the selected component set"
- "Documente ce composant"

The skill writes without asking for confirmation. A description is cheap to overwrite, and the report keeps a copy of the old one.

## Writing rules

- English only, plain and factual, imperative for rules.
- 500 to 1000 visible characters.
- Property names and option values exactly as in the schema, casing included. Property names in code style.
- Nothing about appearance, tokens or internal layout.
- A constraint needs a source: the schema, the existing description or you.
- A documentation link goes in the component's documentation link field, never in the text.

## Known limits

- Figma does not document which markdown `descriptionMarkdown` accepts. The skill runs the text through `figma.util.normalizeMarkdown` and reports anything that was dropped.
- Figma documents a bug where a description can read as empty or out of date until the component is republished.
- Files that use the library see the new description after the next library publish.

## License

MIT. See [LICENSE](LICENSE).
