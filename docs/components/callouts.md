# Callouts

> Notes, tips and warnings that look the same in Markdoc, MDX and Markdown.

A callout sets a note, tip or warning apart from the text.

**Markdoc**

```markdoc
{% callout type="tip" title="Good to know" %}
Sandbox keys start with `sk_test_`.
{% /callout %}
```

**MDX**

```mdx
<Callout type="tip" title="Good to know">
  Sandbox keys start with `sk_test_`.
</Callout>
```

**Markdown**

```markdown
:::tip[Good to know]
Sandbox keys start with `sk_test_`.
:::
```

> **Tip: Good to know**
> Sandbox keys start with `sk_test_`.

The Markdown block works in MDX pages too.

## Attributes

**callout**

- **type** (string, default note): The color and the icon: see [Types](#types). In Markdoc, `callout` starts as `info`. ALLOWED: note, info, tip, success, caution, warning, danger, sparkles, rocket, settings, zap, lock, megaphone.
- **title** (string): A heading in bold.
- **icon** (string): Shown in place of the type's own [icon](/docs/components/icons/).

A Markdown block has its type in its name. The title goes in square brackets, or in braces with the icon:

```markdown
:::info{title="Takes a few minutes" icon="clock"}
Label generation runs in the background.
:::
```

`aside` in Markdoc and `Aside` in MDX are other names for a callout, with `note` as the default type. `Aside` needs an import.

## Types

| | Type | For |
| :--- | :--- | :--- |
|  | `note`, `info` | Something worth knowing |
|  | `tip` | A better or quicker way |
|  | `success` | What the reader should see when it worked |
|  | `caution`, `warning` | Something that can go wrong |
|  | `danger` | Lost data or a security risk |
|  | `sparkles` | A highlight |
|  | `rocket` | A new version |
|  | `settings` | A setting |
|  | `zap` | Speed |
|  | `lock` | Access and secrets |
|  | `megaphone` | An announcement |

> **Note: New in v2**
> Webhooks can now be sent again from the dashboard.
