# Fields

> List attributes, parameters or keys with their type and default, in Markdoc and MDX.

Fields list the attributes, parameters or keys of something. The attributes on these pages are shown with them.

**Markdoc**

```markdoc
{% fields title="Webhook payload" subtitle="Sent to your URL as JSON." %}
{% field name="event" type="string" required=true values="ALLOWED:paid,sent" %}
What happened.
{% /field %}
{% field name="orderId" type="string" values="EXAMPLE:ord_123" %}
The order it is about.
{% /field %}
{% field name="attempt" type="number" default="1" %}
Goes up each time the webhook is sent again.
{% /field %}
{% /fields %}
```

**MDX**

```mdx
import { Fields, Field } from '@rapidoc/portal/components';

<Fields title="Webhook payload" subtitle="Sent to your URL as JSON.">
  <Field name="event" type="string" required values="ALLOWED:paid,sent">What happened.</Field>
  <Field name="orderId" type="string" values="EXAMPLE:ord_123">The order it is about.</Field>
  <Field name="attempt" type="number" default={1}>Goes up each time the webhook is sent again.</Field>
</Fields>
```

**Webhook payload**

Sent to your URL as JSON.

- **event** (string, required): What happened. ALLOWED: paid, sent.
- **orderId** (string): The order it is about. EXAMPLE: ord_123.
- **attempt** (number, default 1): Goes up each time the webhook is sent again.

The description goes inside the tag. On a phone, each field is a block instead of a row.

## Attributes

**fields**

- **title** (string): A heading above the table.
- **subtitle** (string): A line under the heading.

**field**

- **name** (string, required): The name of the field.
- **type** (string): Any text, such as `string` or `string (date)`.
- **required** (boolean, default false): `true` marks the field as required.
- **default** (string, number or boolean): The value without the field.
- **values** (string): A list under the description, such as `ALLOWED:paid,sent`. The text before the first colon is the label, shown as you type it. The label is optional. Without one, start with a colon if a value has a colon: `:10:30,11:00`.
