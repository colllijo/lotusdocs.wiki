Lotus Docs comes with a built-in landing page that's easy to customize and
manage.  
The landing page layout is comprised of individual sections, each with their own
template. These sections are configured via a [data file](https://gohugo.io/templates/data-templates/#data-files-in-themes) named `landing.yaml` in
your [`/data` directory](https://gohugo.io/templates/data-templates/#the-data-directory).

## Data file configuration

The data file is used to configure the landing page of the Hugo Site.
It is found at `data/landing.yaml` in the root of the Hugo project.
By default, the data file starts with the following configuration:

```yaml
# Hero
hero:
  enable: true
  weight: 10
  template: hero

  backgroundImage:
    path: "images/templates/hero"
    filename:
      desktop: "gradient-desktop.webp"
      mobile: "gradient-mobile.webp"

  badge:
    text: v0.1.0
    color: primary # primary, secondary, success, danger, warning, info, light, dark
    pill: false # boolean
    soft: true # boolean

  title: "Lotus Docs"
  subtitle: A lightweight, **modern documentation** theme for Hugo. Easily customised for building **fast**, **secure**, and **SEO-friendly** documentation sites.

  image:
    path: "images" # path to image under configured assets directory. default 'images'
    filename: "lotus_docs_screenshot.png" # filename of your hero image (including file extension)
    alt: "Lotus Docs Screenshot" # Optional but recommended
    boxShadow: true # default 'false' (excludes .svg images)
    rounded: true # round the image corners? default 'false' (excludes .svg images)

  ctaButton:
    icon: rocket_launch
    btnText: "Get Started"
    url: "/docs/quickstart/#create-a-new-lotus-docs-site"
  cta2Button:
    icon: construction
    btnText: "In Development"
    url: "https://github.com/colinwilson/lotusdocs"

  info: "**Open Source** MIT Licensed."
  ...
```

## Templates

The Lotus Docs theme currently has 4 templates for the landing page which all
can be customized via the `data/landing.yaml` file

| Name            | Type             | Description                                                                                                                                                                                                                                                          |
| --------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hero`          | hero             | A basic hero template with text and CTA buttons on the left and an image on the right. Traditionally the first section of a landing page.                                                                                                                            |
| `feature grid`  | grid             | A multi row, 3 column grid listing features. Each feature consists of an icon, title, and descriptive text.                                                                                                                                                          |
| `image text`    | image + text     | A 2 column section with an image on the left (or the right) with some descriptive text, lists and a call-to-action button adjacent.                                                                                                                                  |
| `image compare` | image comparison | Utilizes the [image-compare-viewer](https://github.com/kylewetton/image-compare-viewer) library by [Kyle Wetton](https://github.com/kylewetton) to compare multiple before and after images. Includes an auto-generated tab to switch between image comparison sets. |

### Required data file parameters

For each enabled section defined in your data file, the following parameters are
required:

- Choose a unique name for each section array defined in the data file. e.g.
  `myHero` for the `hero` template.
- `weight` - This key is nested under a section's array title. It's value defines
  where in the landing page the section should appear. Sections with lower values
  appear higher up on the rendered landing page.
- `template` - This key defines the template the section should use.

### Section anchors

Each section defined in the `landing.yaml` configuration has an `id` auto-generated
using the section name. So a section named `appImgCompare` can be linked using
the anchor `/#appImgCompare`. This is useful for linking from one section to
another on the landing page.

### Hero

The `hero` template has 8 configurable components. The illustration below demonstrates a rendered layout of these components.

![Lotus Docs Landing Page Hero Section Diagram](https://res.cloudinary.com/lotuslabs/image/upload/bo_1px_solid_rgb:c4c4c4,r_8/v1700247403/Lotus%20Docs/images/lotusdocs_hero_template_diag_v1.1_hydkjq.webp)

| Parameter | Default Value | Description |
|---------|--------|------|
| `title` | N/A | The main title of the hero section (**h4** sized font).  |
| `subtitle` | N/A | Subheading text. Supports Markdown. |
| `info` | N/A | Useful for any additional text you may wish to add under the call-to-action buttons.  |
| `backgroundImage.path` | N/A | Set the asset directory path where your background image(s) is/are located.  |
| `backgroundImage.filename.desktop` | N/A | Set the name of the image file to use for the desktop background. Support for `.jpg`, `.png`, `.webp`, and `.svg` image formats. |
| `backgroundImage.filename.mobile` | N/A | Set the name of the image file to use for the mobile background. Supports `.jpg`, `.png`, `.webp`, and `.svg` image formats.  |
| `image.path` | N/A | Set the asset directory path where your hero image is located.  |
| `image.filename` | N/A | Set the name of the hero image file to use. Support for `.jpg`, `.png`, `.webp`, and `.svg` image formats. |
| `image.alt` | N/A | Set the the `alt` text for the hero image (**optional**).  |
| `image.boxShadow` | `false` | Enable a subtle CSS [`box-shadow`](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) for the hero image? (does **not** support `.svg` image formats) |
| `image.rounded` | `false` | Enable rounded corners for the top of the image (utilizes Bootstrap's [`rounded-top-4`](https://getbootstrap.com/docs/5.3/utilities/borders/#radius)). (does **not** support `.svg` image formats)  |
| `ctaButton.icon`, `cta2Button.icon` | N/A | Define a [Material Symbol](https://fonts.google.com/icons?icon.style=Outlined) icon for the button. **e.g.** setting the value to `rocket_launch` will prefix the button text with a <span class="material-icons align-text-bottom">rocket_launch</span> icon. (**optional**)  |
| `ctaButton.btnText`, `cta2Button.btnText` | N/A | Set the text for the button. |
| `ctaButton.url`, `cta2Button.url` | N/A | Set URL for the button.  |
| `badge.text` | N/A | Set the text for the badge. (**optional**)  |
| `badge.color` | N/A | Set the color for the badge. Valid values: `primary`, `secondary`, `success`, `warning`, `danger`, `info`,  and `dark` |
| `badge.pill` | `false` | Switch badge style to a [pill](https://getbootstrap.com/docs/5.3/components/badge)?.  |
| `badge.soft` | `false` | Switch badge background color to a 'softer' version of the theme color defined by `color`.  |
| `titleLogo.path` | N/A | Set the asset directory path where your logo image is located. |
| `titleLogo.filename` | N/A | Set the name of the logo image file to use. Support for `.jpg`, `.png`, `.webp`, and `.svg` image formats. |
| `titleLogo.alt` | N/A | Set the the `alt` text for the logo image (**optional**).  |
| `titleLogo.height` | `70px` | Set the height (in `px`) for the logo image. (does not apply to `.svg` image formats).  |

### Feature Grid

The `feature grid` template has 5 configurable components. The illustration below demonstrates a rendered layout of these components.

![Lotus Docs Landing Page Feature Grid Section Diagram](https://res.cloudinary.com/lotuslabs/image/upload/bo_1px_solid_rgb:c4c4c4,r_8/v1700520249/Lotus%20Docs/images/lotusdocs_feature_grid_template_diag_v1.1_cz593r.webp)

| Parameter | Default Value | Description |
|---------|--------|------|
| `title` | N/A | The main title of the `feature grid` template (**h4** sized font).  |
| `subtitle` | N/A | Subheading text. Supports Markdown. |
| `items.title` | N/A | Set the title for the feature item.  |
| `items.icon` | N/A | Set the [Material Symbol](https://fonts.google.com/icons?icon.style=Outlined) icon for the feature item. **e.g.** setting the value to `trending_up` will prefix the item's `title` text with a <span class="material-icons align-text-bottom">trending_up</span> icon. (**optional**) |
| `items.description` | N/A | Set the description text for the feature item. |
| `items.ctaLink.text` | N/A | Set the text for the call-to-action link. |
| `items.ctaLink.url` | N/A | Set the URL for the call-to-action link. |

The feature grid template arranges `items` into rows of 3 columns. Each group of extra `items` will wrap onto a new line:

![Feature Grid Layout Wrap Behaviour Diagram](https://res.cloudinary.com/lotuslabs/image/upload/v1700273792/Lotus%20Docs/images/lotusdocs_landing_page_feature_grid_layout_diag_svg_export_wtdcbv.svg)

### Image Compare

The `image compare` template allows multiple image comparisons to be presented in a single section. Each pair or compared images are selected by tabs. The template has 5 configurable components. See the illustration below for a rendered layout of these components.

![Lotus Docs Landing Page Image Compare Section Diagram](https://res.cloudinary.com/lotuslabs/image/upload/bo_1px_solid_rgb:c4c4c4,r_8/v1700316794/Lotus%20Docs/images/lotusdocs_image_compare_template_diag_v1.0_efkkax.webp)


| `title` | N/A | The main title of the `image compare` template (**h4** sized font).  |
| `subtitle` | N/A | Subheading text. Supports Markdown. |
| `items.title` | N/A | The title for the compared images item.  |
| `items.imagePath` | N/A | Set the path to the directory containing the image assets you wish to compare.  |
| `items.imageBefore` | N/A | Set filename of the *before* image. |
| `items.imageAfter` | N/A | Set filename of the *after* image. |
| `items.config` | N/A | JSON config for the image compare see the section below. |

#### Configuration Options

Options for the each `image compare` are nested in the `config` array. Visit the [image compare viewer website](https://image-compare-viewer.netlify.app) to learn more about these options.

### Image Text

The `image text` template consists of a 2 columns. One with and image and the other with a combination of a title, descriptive text, a list, and a call-to-action link. The image can be position either on the left or the right of the section.

![Lotus Docs Landing Page Image Text Section Diagram](https://res.cloudinary.com/lotuslabs/image/upload/bo_1px_solid_rgb:c4c4c4,r_8/v1700490661/Lotus%20Docs/images/lotusdocs_image_text_template_diag_v1.0_sjor4e.webp)

| Parameter | Default Value | Description |
|---------|--------|------|
| `title` | N/A | The main title of the `image text` template (**h4** sized font).  |
| `subtitle` | N/A | Subheading text. Supports Markdown. |
| `list.text` | N/A | The title for the list item.  |
| `list.icon` | N/A | The [Material Symbol](https://fonts.google.com/icons?icon.style=Outlined) icon to use for the list item.  |
| `ctaButton.text` | N/A | Set the text for the call-to-action button/link.  |
| `ctaButton.url` | N/A | Set the URL for the call-to-action button/link. |
| `image.path` | N/A | Set the path to image asset.  |
| `image.filename` | N/A | Set the filename of the image. |
| `image.alt` | N/A | Set the alt text for the image. |
| `imgOrder.desktop` | N/A | Set the column order for the image on desktops. `1` will place the image before the text column. `2` will place it after. |
| `imgOrder.mobile` | N/A | Set the order for the image on mobiles. `1` will place the image above the text column. `2` will place it underneath.  |
