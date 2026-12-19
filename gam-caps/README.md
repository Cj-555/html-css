# GAM Headwear

**Own Your Style.**

GAM is a fictional streetwear cap storefront built for an HTML and CSS college project. It includes four cap categories, six bestsellers, two new arrivals and two editorial campaign images.

## Open the site

Open `gam-caps/index.html` in a web browser. The page works from the local filesystem and uses relative links for GitHub Pages. When the repository is already published from its root, open the `gam-caps/` directory under the site's address.

## How it works

- `index.html` contains the page sections, product cards and anchor links. Category cards jump to a matching product.
- `style.css` controls the visual design. CSS Grid lays out the catalogs and campaign, while Flexbox aligns navigation links and card details. Media queries reduce the number of columns and stack the campaign layouts on smaller screens.
- `images/` contains the original GAM product and campaign photography, saved as local JPEGs. The page also uses system fonts, so it can load offline.
- The product buttons are visual demos. The bag preview opens using HTML's native `<details>` element.

## Image credits and prompts

All ten images were generated for this project using OpenAI's built-in ImageGen tool and saved in `images/`. The models and caps are fictional.

<details>
<summary>Image generation prompts</summary>

**`hero.jpg`**

Photoreal premium streetwear homepage hero photo for GAM, landscape 3:2. Dark industrial concrete studio at night with cinematic directional diffused flash. Young adult Indian male fashion model in a heavyweight washed black jacket and a black structured baseball cap with a small wide italic uppercase embroidered “GAM” logo in off-white (G A M exactly). Portrait from chest up, model looking toward camera with a quiet confident expression, face in dramatic shadow but cap bright enough to read. The model occupies the RIGHT half, face at roughly 70% width and 43% height, whole crown visible, head neither touching top nor right. Left 44% is empty near-black concrete with faint texture for overlaid type. Cinematic grayscale with subtle natural warm skin undertone, charcoal blacks and bright rim light. High-end magazine photography, strong fabric texture, raw film grain, no collage, no typography except the embroidery. Composition should still work cropped to a wide banner.

**`campaign.jpg`**

A photoreal premium fashion campaign landscape photograph, 3:2 horizontal, for headwear brand GAM: close-up detail of a young adult South Asian woman in profile wearing a washed black curved-visor dad cap with small cream uppercase stitched “GAM” logo, partially visible face, dark jacket, silver ear stud. Cap bill points left. Crisp hard daylight and concrete urban architecture with diagonal shadows behind, grayscale editorial film, deep shadows, photographed from slightly below. Subject centered, cap fully visible, high end monochrome magazine photography. No overlay text.

**Product photography prompt**

Photoreal luxury fashion ecommerce studio product photo, square canvas. One [CAP DESCRIPTION]. Only a single cap, in a consistent three-quarter front view with the visor projecting toward lower left and right side panel visible. The cap is centered and occupies about 75 percent of width and 58 percent of height, ample background and cap fully visible with no crop. Pale neutral light warm gray seamless backdrop and floor, subtle soft shadow below, broad diffuse daylight from upper left. Crisp seams and tangible textile. Minimal professional catalog photography. Embroidered lettering exactly “GAM” (G A M), compact slightly italic block capitals. No text beyond the embroidery, no other item, no person, no props, no borders.

Each product photograph used the matching cap description below.

- `essential-black.jpg` — black structured cotton twill baseball cap with curved brim, bold cream-white embroidered GAM on front.
- `urban-olive.jpg` — muted olive-green washed cotton low-profile dad cap with curved brim and cream embroidered GAM on front.
- `classic-ivory.jpg` — warm ivory structured cotton-twill baseball cap with curved brim and small black embroidered GAM on front.
- `street-snapback.jpg` — jet-black tall structured six-panel flat-brim snapback with cream embroidered GAM on front, flat broad brim.
- `retro-trucker.jpg` — vintage off-white foam-front trucker cap with dark charcoal visor and visible black mesh side, flat black embroidered GAM on front.
- `signature-navy.jpg` — deep dark navy cotton twill curved-brim cap with small off-white embroidered GAM on front.
- `stone-wash.jpg` — mineral gray stonewashed low-profile twill dad cap, curved visor, charcoal embroidered GAM on front.
- `after-hours.jpg` — bold black flat-brim snapback with vivid electric lime embroidered GAM on front and subtle lime underside to visor.

</details>
