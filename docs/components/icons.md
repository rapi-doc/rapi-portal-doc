# Icons

> Put an icon in the text, in Markdoc and MDX. How to look up a name, and where else icons work.

An icon in the text helps the reader find a button or a menu.

**Markdoc**

```markdoc
Open {% icon name="gear" /%} **Settings** to create a key.
```

**MDX**

```mdx
import { Icon } from '@rapidoc/portal/components';

Open <Icon name="gear" size={16} /> **Settings** to create a key.
```

Open  **Settings** to create a key.

The portal uses [Phosphor](https://phosphoricons.com), a free set of more than 1,500 icons. They come with the portal, so there is nothing to install.

## Find a name

1. Search on [phosphoricons.com](https://phosphoricons.com), for example for "payment".
2. Use the name under the icon, in lower case with hyphens: `credit-card`.

Leave out the style (bold, fill, duotone): the portal picks the one that fits the place.

## Attributes

**icon**

- **name** (string, required): The name of a Phosphor icon.
- **size** (number, default 16): In pixels. In MDX, an icon starts at 24. ALLOWED: 16, 24.
- **color** (string): Any CSS color. Without it, the color of the text. Markdoc only.
- **label** (string): What screen readers say. Set it when there is no text next to the icon. Markdoc only.
- **duotone** (boolean, default false): `true` fills the icon with a light tint, at 24 pixels. MDX only.
- **class** (string): A class for your own CSS.

## Common icons

| | Name | | Name |
| :--- | :--- | :--- | :--- |
|  | `house` |  | `book-open` |
|  | `rocket-launch` |  | `code` |
|  | `terminal-window` |  | `key` |
|  | `lock` |  | `shield-check` |
|  | `user` |  | `users-three` |
|  | `credit-card` |  | `shopping-cart` |
|  | `package` |  | `truck` |
|  | `webhooks-logo` |  | `plugs-connected` |
|  | `database` |  | `cloud` |
|  | `chart-line` |  | `bell` |
|  | `envelope` |  | `calendar` |
|  | `globe` |  | `gear` |
|  | `lightning` |  | `warning` |
|  | `question` |  | `github-logo` |

## Other places for icons

| Place | Example |
| :--- | :--- |
| [Tabs and sidebar](/docs/configuration/navigation/#sidebar-items) | `icon: book-open` |
| [Header links and menus](/docs/configuration/header/) | `icon: github-logo` |
| [Cards](/docs/components/cards/), [callouts](/docs/components/callouts/#attributes) and [link buttons](/docs/components/links/) | `icon="rocket"` |

If a name doesn't exist, the page shows a question mark and the build prints a warning with the name.

## Exceptions

- **Social links in the footer** take a fixed list: `github`, `x`, `discord`, `linkedin` and `youtube`. See [Footer](/docs/configuration/footer/).
- **Buttons of a home page's `hero`**, and `icon` on a `<TabItem>`, take the names of [Starlight's icons](https://starlight.astro.build/reference/icons/), such as `right-arrow`.
