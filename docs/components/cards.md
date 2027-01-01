# Cards

> Show cards side by side, with an icon and a heading, in Markdoc and MDX.

Cards suit a short list of topics, such as the start of a section.

**Markdoc**

```markdoc
{% card-grid columns=2 %}
{% card title="Quickstart" icon="rocket" %}
A portal in five minutes.
{% /card %}
{% card title="Example API" icon="code" %}
See a reference page.
{% /card %}
{% /card-grid %}
```

**MDX**

```mdx
import { CardGrid } from '@rapidoc/portal/components';

<CardGrid>
  <Card title="Quickstart" icon="rocket">A portal in five minutes.</Card>
  <Card title="Example API" icon="code">See a reference page.</Card>
</CardGrid>
```

**Quickstart**

A portal in five minutes.

**Example API**

See a reference page.

To make a card a link, add `href` in Markdoc. In MDX, use a [link card](/docs/components/links/).

## Attributes

**card**

- **title** (string, required): The heading. Optional in MDX.
- **icon** (string): An [icon](/docs/components/icons/) above the heading.
- **href** (string): Makes the whole card a link. Markdoc only.
- **class** (string): A class for your own CSS. MDX only.

**card-grid**

- **columns** (number, default 3): Cards side by side on a wide screen, 1 to 4. On a narrow screen they stack. Markdoc only: in MDX there are two.
- **stagger** (boolean, default false): `true` shifts every second card down. Meant for two columns.

## Your own layout

In MDX, you can build a card from its parts, which need no import: `CardHeader`, `CardTitle`, `CardDescription`, `CardContent` and `CardFooter`.

```mdx
<Card>
  <CardHeader>
    <CardTitle>Sandbox</CardTitle>
    <CardDescription>Free, with test data.</CardDescription>
  </CardHeader>
  <CardContent>Every endpoint works, and nothing is charged.</CardContent>
  <CardFooter>No card needed.</CardFooter>
</Card>
```
