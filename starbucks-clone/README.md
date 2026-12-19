# Starbucks Homepage Clone

An unofficial academic project based on the U.S. Starbucks homepage as viewed on December 19, 2026. It uses HTML and CSS and runs directly from a local file. The navigation includes links to official Starbucks pages. This local page contains no account forms, checkout, or ordering system.

## Preview

1. Open the `starbucks-clone` folder and double-click `index.html`.
2. To see the mobile and tablet layouts, resize the browser window or open Developer Tools and toggle the device toolbar.
3. The page and its images work offline. Links to official Starbucks pages require internet access.

## Project files

| Path | Purpose |
| --- | --- |
| `index.html` | Navigation, six holiday promotions, the educational notice, and footer links. |
| `style.css` | Colors, typography, spacing, layouts, and focus and hover styles. |
| `images/` | Six local WebP illustrations in a product photography style. |
| `README.md` | Preview instructions, concepts to explain, and image provenance. |

## Concepts to explain to your tutor

- **Semantic HTML** gives the page a meaningful structure. The `header` and `nav` introduce navigation, `main` contains the promotions, and `footer` holds grouped links. The first promotion has the page's `h1`.
- **Flexbox** arranges the header links in rows. `flex-wrap` lets them move onto another line when space runs out.
- **CSS Grid** places the copy and image side by side. The `image-right` class swaps their visual positions on wider screens. Grid also arranges the footer columns.
- **Media queries** change the layout as the viewport gets narrower. At roughly 960 pixels the header actions move to a second row. At roughly 672 pixels the promotional cards stack and the footer uses two columns.
- **Relative paths** such as `images/merry-berry.webp` resolve from the HTML file's folder. The images reserve space with dimensions, scale with their cards, and include descriptive alternative text.
- **Links and focus styles** support keyboard navigation. The first Tab press reveals a link to skip the header.

## Reference and imagery

The page follows the seasonal campaign order, navigation labels, and footer groups from the [U.S. Starbucks homepage](https://www.starbucks.com/). The [Starbucks color guide](https://creative.starbucks.com/color/) informed the green palette. Rounded cards, serif headings, and the CSS cup icon give this study its own visual treatment.

The generated images illustrate the featured products and campaigns. The original campaign photos and official Siren logo are omitted from the local assets. The header identifies the subject with plain text and a cup icon. [Starbucks website terms](https://www.starbucks.com/terms/starbucks-terms-of-use)

<details>
<summary>ImageGen prompts for the six local assets</summary>

These images were made with the built-in ImageGen tool and saved as 1200 by 800 pixel WebP files.

- `merry-berry.webp` — Generate a wide 3:2, full-bleed editorial product photograph for an unofficial educational coffee homepage. Center one tall clear footed glass of pastel strawberry-raspberry blended coffeehouse drink, visibly streaked with berry puree, topped with whipped cream and a tiny crimson bow-shaped vanilla cookie. Warm window light, deep cranberry seamless studio backdrop and matte pink-red plinth, small cluster of raspberries at the base, elegant realistic food styling. Entire glass and topping comfortably inside the central 75 percent of the frame. No type, logos, brand marks, watermarks, or borders.
- `holiday-rewards.webp` — Generate a wide 3:2 full-bleed holiday gift still-life photograph for an unofficial educational coffee homepage. Overhead shot of a deep emerald paper gift box tied with slim ivory satin ribbon and a blank gold star-shaped gift tag, on a matte mint green surface. Restrained scattered gold foil stars, beautiful real paper and satin textures, soft directional shadows, centered and spacious composition. No lettering, logos, brand marks, watermarks, or borders.
- `snowcap-drinks.webp` — Generate a wide 3:2 full-bleed editorial product photograph for an unofficial educational coffee homepage. Three distinct cafe drinks centered on a sunny warm cream counter: hot chocolate in an ivory ceramic mug, iced mocha in ribbed clear glass and iced matcha in clear glass. Each topped with fluffy marshmallow cold foam and fine dark cookie crumbs. Realistic ice, foam and condensation, subtle shadows, authentic cozy winter daylight, warm neutral backdrop, whole glasses comfortably inside the central 80 percent. No text, logos, brand marks, watermarks, or borders.
- `apple-refresher.webp` — Generate a wide 3:2 full-bleed editorial product photograph for an unofficial educational coffee homepage. One tall clear simple glass of scarlet iced apple-pomegranate refresher with transparent ice and visible pomegranate seeds on a pale sage tabletop, garnished with a thin apple wedge. Pale sage backdrop, a few apple slices and pomegranate seeds staged to the side, bright directional natural light. Entire glass comfortably inside the central 75 percent. No text, logos, brand marks, watermarks, or borders.
- `holiday-lattes.webp` — Generate a wide 3:2 full-bleed editorial product photograph for an unofficial educational coffee homepage. Three distinct winter drinks together on a muted warm terracotta studio set: peppermint mocha with crushed candy cane on whipped cream in a deep green ceramic mug; caramel brulee latte with golden caramel topping in an ivory ceramic mug; iced sugar cookie latte with colorful tiny sprinkles in a clear glass. Restrained styling and daylight shadows, all cups fully visible and centered, realistic handcrafted foam and glass. No lettering, logos, brand marks, watermarks, or borders.
- `holiday-bakery.webp` — Generate a wide 3:2 full-bleed editorial product photograph for an unofficial educational coffee homepage. Overhead still life of a flaky round plum and cream cheese danish, a white-iced snowman cookie, and a triangular cranberry dessert bar with thin white icing drizzle on a dark green oval ceramic platter. Soft winter daylight, pale cream tabletop, restrained festive styling, highly realistic pastry textures. Plate and all three pastries within the central 80 percent of the scene. No lettering, logos, brand marks, watermarks, or borders.

</details>

