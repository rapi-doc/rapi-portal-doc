# Tabs

> Show content in tabs, such as code in several languages, in Markdoc and MDX.

Tabs show one version of something at a time, such as a command for each package manager.

**Markdoc**

````markdoc
{% tabs %}
{% tab label="npm" %}
```bash
npm install @acme/sdk
```
{% /tab %}
{% tab label="pnpm" %}
```bash
pnpm add @acme/sdk
```
{% /tab %}
{% /tabs %}
````

**MDX**

````mdx
<Tabs>
<TabItem label="npm">

```bash
npm install @acme/sdk
```

</TabItem>
<TabItem label="pnpm">

```bash
pnpm add @acme/sdk
```

</TabItem>
</Tabs>
````

**npm**

```bash
npm install @acme/sdk
```

**pnpm**

```bash
pnpm add @acme/sdk
```

## Remember the reader's choice

Tabs with the same `syncKey` switch together, on every page. The Markdoc and MDX tabs of these pages do:

**Markdoc**

```markdoc
{% tabs syncKey="package-manager" %}
...
{% /tabs %}
```

**MDX**

```mdx
<Tabs syncKey="package-manager">
  ...
</Tabs>
```

## Attributes

**tabs**

- **syncKey** (string): Any name. Tabs that share it switch together when their labels match.

**tab**

- **label** (string, required): The tab's name.
- **icon** (string): A [Starlight icon](/docs/components/icons/#exceptions) before the name. MDX only.

In MDX, a tab is a `TabItem`.
