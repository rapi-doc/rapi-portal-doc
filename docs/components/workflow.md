# Workflow

> Draw an Arazzo workflow as a diagram the reader can run, in Markdoc.

A workflow shows how several API calls work together. The diagram comes from an Arazzo document in [`workflows:`](/docs/configuration/workflows/), and **Run workflow** makes the calls from the browser.

This tag works in [Markdoc](/docs/writing/markdoc/) pages, so the file must end in `.mdoc`.

```markdoc
{% workflow arazzo-id="bookstore" workflow-id="findBook" title="Find a book" /%}
```

The diagram is made at build time, so it shows while the page loads and without JavaScript.

## Attributes

The names are those of [`<rapi-flow>`](https://flow.rapidocui.com/docs/), the web component that draws the workflow. Only `arazzo-id` differs: the component takes the address of a file, `arazzo-url`, and the tag the `id` from your config.

**workflow**

- **arazzo-id** (string, required): The `id` of the Arazzo document in [`workflows:`](/docs/configuration/workflows/). Without one there, its file name: `bookstore` for `bookstore.arazzo.yaml`.
- **workflow-id** (string): The `workflowId` in the document. Without it, its first workflow.
- **title** (string): A caption above the workflow.
- **show-info** (boolean, default true): `false` hides the workflow's own title and description, for a page that already says the same.
- **view** (string, default expanded): How much each step shows. A long workflow fits on the screen with `minimal`. ALLOWED: expanded, compact, minimal.
- **show-view-picker** (boolean, default false): `true` lets the reader switch between the three views.
- **animate** (string): Plays the workflow through its diagram: see [Animate a workflow](#animate-a-workflow).

## Animate a workflow

`animate` plays the workflow through its diagram when it scrolls into view, without sending a request:

```markdoc
{% workflow arazzo-id="bookstore" workflow-id="findBook" view="minimal" show-view-picker=true animate="tour" /%}
```

| `animate` value | Plays |
| :--- | :--- |
| `happy` | The path the workflow takes when every call succeeds |
| `tour` | The same, then each branch once: retries, ways back and early ends |
| A scenario, such as `pay:503,200` | One story: the step `pay` gets `503`, then `200` when it is tried again |

Without `animate`, the diagram stands still. Play, replay and speed buttons are above it, and **Run workflow** stops the animation and makes the real calls. See [Animating workflows](https://flow.rapidocui.com/docs/animation/).
