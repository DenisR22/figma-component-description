---
name: figma-component-description
description: Writes the English description of a Figma component or component set from its property schema (variants, booleans, instance swaps, slots, text), applies it to the node and reads it back. Use it whenever the user wants to document a Figma component, write, rewrite, update or standardize component descriptions, or prepare components for library publication, including French requests such as "documente ce composant", "écris la description du composant" or "mets à jour les descriptions", even when they only paste a Figma link or select a component. Works in the Figma agent and through the Figma MCP server (use_figma). Not for documentation sites, Code Connect or anatomy annotations.
---

# Figma component description

Generates a component description from its property schema, writes it to the node and reads it back. The description is always in English. Talk to the user in their own language.

Two readers use this text. A designer reads it in the assets panel and the properties panel, in passing, right before placing or configuring an instance. An agent that builds screens with the library reads it to learn what the component is for, how to use it, what it is built from (variants, properties, slots) and which combinations exist. Every rule below follows from these readers: say what the component is for and how to configure it, in under 1000 characters, never what it looks like. Exact property names and options serve both: the designer searches for them, and the agent uses them to set an instance's properties.

## Tools

Reading and writing are Figma Plugin API JavaScript, run by whichever tool executes Plugin API code where you are:

- In the Figma agent, its own code execution on the open file.
- Through the Figma MCP server, use_figma. Call create_session with the file key before the first file tool, and read the figma-use guidance before the first use_figma call: the figma-use skill if your client has it, otherwise the skill://figma/figma-use/SKILL.md resource.

The scripts below use top-level await and return, the shape use_figma expects. If your tool expects another shape, change the wrapper, not the logic. Nothing persists between two calls, so the write script fetches the node again from the ID the read returned.

## 1. Resolve the target

Resolve the node by ID, never by name: names describe, IDs designate. In a Figma URL, node-id=12-345 is the ID 12:345. Without a URL, use the current selection.

- INSTANCE: move to its main component.
- COMPONENT inside a COMPONENT_SET: move to the set and tell the user. The set is the node the library publishes, and its property definitions cannot be read from a variant.
- COMPONENT_SET, or COMPONENT outside a set: this is the target.
- remote is true: stop. A library component is read-only in a consumer file, so the description has to be written in the library's source file. The read script returns error: 'remote' in that case; tell the user and write nothing.
- Any other node type: stop and say what was selected.

## 2. Read

One call reads everything the description needs. Set ID:

```js
const ID = '12:345'; // from the URL; null to use the current selection
const node = ID ? await figma.getNodeByIdAsync(ID) : figma.currentPage.selection[0];
if (!node) return { error: 'not found', message: 'No node for this ID, or nothing selected.' };

// use_figma starts every call on the first page: move to the node's page.
let page = node; while (page && page.type !== 'PAGE') page = page.parent;
if (page && page.id !== figma.currentPage.id) await figma.setCurrentPageAsync(page);

let target = node.type === 'INSTANCE' ? await node.getMainComponentAsync() : node;
if (target?.type === 'COMPONENT' && target.parent?.type === 'COMPONENT_SET') target = target.parent;
if (!target || !['COMPONENT', 'COMPONENT_SET'].includes(target.type)) {
  return { error: 'not a component', type: node.type, name: node.name };
}
if (target.remote) {
  return {
    error: 'remote', name: target.name,
    message: 'Library component: read-only in this file. Edit its description in the library source file.',
  };
}

// BOOLEAN, TEXT and INSTANCE_SWAP keys carry a suffix (Show icon#51405:15). VARIANT keys do not.
// Never match keys with startsWith: "Show item 1" also matches "Show item 10".
const clean = (key, def) =>
  def.type !== 'VARIANT' && key.includes('#') ? key.slice(0, key.lastIndexOf('#')) : key;

const props = [];
for (const [key, def] of Object.entries(target.componentPropertyDefinitions)) {
  const p = { name: clean(key, def), type: def.type, defaultValue: def.defaultValue };
  if (def.variantOptions) p.options = def.variantOptions;
  if (def.description) p.slotDescription = def.description;
  if (def.type === 'INSTANCE_SWAP') {
    const d = await figma.getNodeByIdAsync(def.defaultValue);
    p.defaultComponent = d ? (d.parent?.type === 'COMPONENT_SET' ? d.parent.name : d.name) : null;
  }
  props.push(p);
}

const neighbours = (target.parent?.children ?? [])
  .filter(n => n.id !== target.id && (n.type === 'COMPONENT' || n.type === 'COMPONENT_SET'))
  .map(n => n.name);

return {
  id: target.id, type: target.type, name: target.name, remote: target.remote,
  description: target.description,
  descriptionMarkdown: target.descriptionMarkdown,
  documentationLinks: target.documentationLinks,
  props,
  combinations: target.type === 'COMPONENT_SET' ? target.children.map(c => c.variantProperties) : [],
  neighbours,
  // Libraries with one component per page have no sibling components: page names stand in.
  pages: neighbours.length ? undefined : figma.root.children.map(p => p.name),
};
```

## 3. Use the existing description

An existing description is prior art, not a template. It holds what the schema cannot give:

- the product intent, and the condition of use that separates this component from its neighbours;
- constraints the property definitions do not enforce;
- the vocabulary the library already uses. If it says "media item", do not write "thumbnail".

Drop what the schema now contradicts (renamed or removed properties and options) and what breaks the writing rules (marketing tone, appearance, internal IDs).

Rewrite rather than copy: a description that keeps its old shape has been patched, not regenerated. An assertion about behaviour the file can show (long text overflows, an item stays hidden) gets checked on one variant before you keep it. An assertion you cannot check stays only if it reads as product knowledge the author had and you lack. List it in the report.

Figma documents a bug where the description field reads as missing or out of date until the component is republished. If the read returns an empty or stale description while the user sees a different one in Figma, say so instead of treating the component as undocumented.

## 4. Write the description

Three parts, in this order: opening statement, Variants, Usage.

### Opening statement

One or two sentences, before any heading. It is the only part most designers read.

- Say what the component is for and when to use it.
- Say what separates it from its nearest neighbour. The neighbours in the read are the other components in the same section or frame, or the page names when the library keeps one component per page. If a Grid card sits next to a List row, say what makes it a Grid card.
- Do not define the component by its name. "The Grid card is a card used in grids" carries nothing.
- Do not describe appearance. Appearance changes, intent does not.

Good: Displays a media item and its title in a grid, for browsing where the image identifies the item. For text-first scanning, use List row.

Bad: A card component with size and state variants.

When neither the schema, the neighbours nor the existing description give the distinguishing condition, leave it out rather than invent it, and ask in the report.

### Variants

VARIANT properties only, one line each: the property, then its options.

- Names and options exactly as in the schema, casing included: size, not Size; xs, not XS.
- Explain an option only when its name does not carry its meaning. size: xs, sm, md, lg needs nothing. emphasis: high, medium, low may need a few words.
- Coupled properties: compare combinations from the read with every combination the options allow. A missing combination is one a designer or an agent cannot get. When the gaps follow a rule (no iconOnly: true at size: xs), state that rule in one line. Invalid combinations are the most common source of misuse.
- Inconsistent casing across properties or options (size next to State) is a schema problem. Mirror the schema and report it; do not normalize it.

No VARIANT property: leave the section out. Do not write "None".

### Usage

Rules for the other properties, one per line. Leave the section out if no rule is worth writing.

- BOOLEAN visibility group (Show item 1 to Show item 8): one rule for the whole group, with the real count. State the mechanism, not each toggle: "Show item 1 to Show item 8 set the number of visible rows."
- BOOLEAN on its own: what it adds and when to use it. "Show icon adds an icon that reinforces the label. Do not use it for decoration."
- INSTANCE_SWAP: the property is a slot; say what goes in it. The family of the default component (defaultComponent in the read) is more useful than the mechanism: "Icon takes a component from Icons 24." Its preferredValues are component keys, not names, so do not quote them.
- SLOT: say what content is expected. If the definition has a description (slotDescription in the read), it is the author's statement of intent: start from it.
- TEXT: only when there is a real constraint, such as a maximum length, a register, or a value that must not be empty.

A rule needs a source: the schema, the existing description or the user. A rule that only sounds plausible is invented, even when other libraries follow it. For example, hidden layers in an auto layout collapse, so "hiding a middle item breaks the layout" is false in most files.

### Accessibility

Part of Usage, not a separate section. Add a rule whenever a property has an accessibility consequence. Write the obligation, not the WCAG reference: the criterion belongs on the documentation site.

- Icon-only variant: it needs an accessible name. Say where the name comes from.
- Disabled variant: say how the reason for the disabled state reaches the user. State focus behaviour only if the library's convention is known: native disabled leaves the focus order, aria-disabled stays in it.
- Error or required variant: it carries a semantic obligation, not only a visual one.
- TEXT property that is the element's only identifier: it must not be left empty.
- Contrast: flag a variant that only works on one kind of background (an onDark or inverse option) and name that background. Do not compute contrast from fills: a value read in one mode says nothing about the others.

### Format

Write the description as descriptionMarkdown. Figma renders it as rich text: # gives a heading, backticks give code style, dashes give a list. No manual formatting is needed afterwards. The description field then holds the same text without markup.

```
<Opening statement.>

# Variants

- `size`: xs, sm, md, lg
- `emphasis`: high, medium, low. Sets the rank of the action within its group.

# Usage

- <rule>
- <rule>
```

Property names go in backticks wherever they appear, including inside sentences. Option values stay plain.

### Writing rules

- English. Sober, factual, present tense, imperative for rules. No marketing tone, no em dashes, no emojis.
- Property names stay identifiers inside sentences: isFocused stays isFocused, never "the focused state". Searching the library depends on it.
- No Figma IDs, token names or auto layout settings.
- 500 to 1000 characters of visible text, measured on the description field after the write. Anything longer belongs on the documentation page. If documentationLinks is empty and the user gives a URL, set it (node.documentationLinks = [{ uri }], one link only). Never put a URL in the text, and never invent one.

## 5. Write and read back

Documenting a component means writing its description: the request is the authorization. Write without asking first. The description is overwritten in place at no cost, and a draft in Figma is easier to discuss than a draft in chat. The only thing the write erases is the previous text, and the report keeps a copy of it. Questions, if any, come after the write.

```js
const target = await figma.getNodeByIdAsync('12:345'); // the id returned by the read
if (!target || target.remote || !['COMPONENT', 'COMPONENT_SET'].includes(target.type)) {
  return { error: 'not writable', type: target?.type, remote: target?.remote };
}

// An array of strings, not a template literal: the backticks of the markdown would close it.
const md = [
  "<Opening statement.>",
  "",
  "# Variants",
  "",
  "- `size`: xs, sm, md, lg",
].join("\n");

target.descriptionMarkdown = figma.util.normalizeMarkdown(md); // keeps only what Figma renders
return {
  mutatedNodeIds: [target.id],
  descriptionMarkdown: target.descriptionMarkdown,
  description: target.description,
  visibleChars: target.description.length,
};
```

Report what Figma returns, not what you sent. If descriptionMarkdown differs from md, normalization dropped some markup: say what changed.

## 6. Report

In the user's language:

1. Target: name and type, and whether you moved from a variant or an instance.
2. Applied description: the read-back value, verbatim.
3. Previous description: verbatim, or "none". The write erased it; this is the only copy.
4. Flags, one line each, only when there are some: casing inconsistencies in the schema, unverified assertions kept from the old text, old assertions dropped because the file contradicts them, a missing distinguishing condition, questions for the user.

Several components: run steps 1 to 5 for each, one write per component, then one report covering all of them.
