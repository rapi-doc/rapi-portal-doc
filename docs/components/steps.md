# Steps

> Number the steps of a task, in Markdoc and MDX.

Steps are a numbered list with a line down its side, for a task the reader follows in order.

**Markdoc**

```markdoc
{% steps %}
{% step title="Get a key" %}
Create an API key in the dashboard.
{% /step %}
{% step title="Call the API" %}
Send it in the `Authorization` header.
{% /step %}
{% /steps %}
```

**MDX**

```mdx
<Steps>

1. **Get a key**

   Create an API key in the dashboard.

2. **Call the API**

   Send it in the `Authorization` header.

</Steps>
```

**Get a key**

Create an API key in the dashboard.

**Call the API**

Send it in the `Authorization` header.

In MDX, `Steps` draws the numbered list inside it. Indent what belongs to a step, such as a code block, by three spaces.

## Attributes

**step**

- **title** (string): The step's heading, in bold. Markdoc only.

`steps` has no attributes.
