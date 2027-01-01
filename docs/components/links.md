# Link cards and buttons

> Draw a link as a card or a button, in Markdoc and MDX.

A link card or a button makes the next page easy to find.

**Markdoc**

```markdoc
{% linkcard title="Quickstart" href="/docs/getting-started/quickstart/" description="A portal in five minutes." /%}

{% linkbutton href="/apis/bookstore" icon="arrow-right" %}See the API{% /linkbutton %}
{% linkbutton href="/docs/deploy/static-hosting/" variant="secondary" %}Publish{% /linkbutton %}
```

**MDX**

```mdx
import { LinkCard, LinkButton } from '@rapidoc/portal/components';

<LinkCard title="Quickstart" href="/docs/getting-started/quickstart/" description="A portal in five minutes." />

<LinkButton href="/apis/bookstore" icon="arrow-right">See the API</LinkButton>
<LinkButton href="/docs/deploy/static-hosting/" variant="secondary">Publish</LinkButton>
```

[Quickstart](/docs/getting-started/quickstart/): A portal in five minutes.

[See the API](/apis/bookstore)
[Publish](/docs/deploy/static-hosting/)

## Attributes

**linkcard**

- **title** (string, required): The heading.
- **href** (string, required): Where it leads.
- **description** (string): A line under the heading.

**linkbutton**

- **href** (string, required): Where it leads.
- **variant** (string, default primary): The look. ALLOWED: primary, secondary, minimal.
- **icon** (string): An [icon](/docs/components/icons/) next to the text.
- **iconPlacement** (string, default end): The side of the text the icon is on. ALLOWED: start, end.

Both also take `target` and `rel`, as on an HTML link.

## More buttons in MDX

`Button` works as a link, or as a plain button for your own script. `OpenPlaygroundButton` opens the page of an API. Neither needs an import.

```mdx
<Button href="/docs/getting-started/quickstart/" variant="outline">Read the quickstart</Button>

<OpenPlaygroundButton url="/apis/bookstore" />
```

**Button attributes**

- **href** (string): Where it leads. Without it, a plain `<button>`.
- **variant** (string, default default): The look. ALLOWED: default, outline, secondary, ghost.
- **size** (string, default md): The size. ALLOWED: sm, md, lg.
- **class** (string): A class for your own CSS.

**OpenPlaygroundButton attributes**

- **url** (string, default /catalog): The page it opens.
- **method** (string, default GET): The HTTP method shown on the button.
