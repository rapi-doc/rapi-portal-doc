# Badges

> Add a small label, such as Beta or Deprecated, in Markdoc and MDX.

A badge is a small label in the text, such as the state of a feature.

**Markdoc**

```markdoc
Webhooks {% badge text="Beta" variant="caution" /%}
```

**MDX**

```mdx
Webhooks <Badge text="Beta" variant="caution" />
```

Webhooks Beta

## Variants

info tip success caution warning danger default

`default` is your portal's accent color.

## Attributes

**badge**

- **text** (string, required): The label. In MDX, the text inside the tag works too.
- **variant** (string, default info): The color. In MDX, a badge starts as `default`. ALLOWED: default, info, tip, success, caution, warning, danger.
- **size** (string, default small): The size. ALLOWED: small, medium, large.
- **class** (string): A class for your own CSS. MDX only.
