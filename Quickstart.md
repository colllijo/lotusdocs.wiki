A guide to getting up and running with Lotus Docs.

## Requirements

- git
- Go 󰥮 v1.20
- Hugo 󰥮 v0.121.0 (**Extended version**)

## Install Hugo

Install the [Hugo CLI](https://github.com/gohugoio/hugo/releases/latest), using the specific instructions for your operating
system below:

### GNU/Linux

Your Linux distro’s package manager may include Hugo. If this is the case,
install it directly using your distro’s package manager – for instance, in
Ubuntu, run the following command. This will install the extended edition of
Hugo:

```bash
sudo apt install hugo
```


### Windows (Chocolatey)

If you use the package manager [Chocolatey](https://chocolatey.org/), run the choco install command in your
terminal to install Hugo:

```bash
choco install hugo --confirm
```

### Windows (Scoop)

If you use the package manager [Scoop](https://scoop.sh/), run the scoop install command in your
terminal to install Hugo:

```bash
scoop install hugo
```

### Homebrew (macOS)

If you use the package manager [Homebrew](https://brew.sh/), run the brew install command in your
terminal to install Hugo:

```bash
brew install hugo
```

### Manual Installation

The Hugo GitHub repository contains pre-built versions of the Hugo command-line
tool for various operating systems, which can be found on the [Releases page](https://github.com/gohugoio/hugo/releases/latest)

For more instruction on installing these releases, refer to [Hugo’s documentation](https://gohugo.io/getting-started/installing/)

## Create a new Lotus Docs Site

With Hugo installed, create a new Hugo project using the `hugo new` command:

```bash
hugo new site my-docs-site && cd my-docs-site
```

Now initialize your project as a Hugo Module using the `hugo mod init` command:

```bash
hugo mod init my-docs-site
```

> **Note:** If your site already has a git repository, you can initialize your
> site using the path of your repository. For example, `hugo mod init
> github.com/<username>/<my-docs-site>`.

You can now choose your preffered method for adding the Lotus Docs theme to your
new site from the options below, it is recommended to use the Hugo Module
method:

### Install as a Hugo Module (recommended)

Edit the `hugo.toml` configuration file to include the [Lotus Docs theme](https://github.com/colllijo/lotusdocs) and the [Hugo Bootstrap Module](https://github.com/gohugoio/hugo-mod-bootstrap-scss) as modules:

```toml
baseURL = 'http://example.com/'
languageCode = 'en-us'
title = 'My New Hugo Site'

[module]
    [[module.imports]]
        path = "github.com/colllijo/lotusdocs"
        disable = false
    [[module.imports]]
        path = "https://github.com/gohugoio/hugo-mod-bootstrap-scss/v5"
        disable = false
```

### Install as a Git Submodule

From the root of your project run the following git commands:

```bash
git init
git submodule add https://github.com/colllijo/lotusdocs themes/lotusdocs
```

Edit the hugo.toml config file:

```toml
baseURL = 'http://example.org/'
languageCode = 'en-us'
title = 'My New Hugo Site'

[module]
    # uncomment line below for temporary local development of module
    # or when using a 'theme' as a git submodule
    replacements = "github.com/colllijo/lotusdocs -> lotusdocs"
    [[module.imports]]
        path = "github.com/colllijo/lotusdocs"
        disable = false
    [[module.imports]]
        path = "github.com/gohugoio/hugo-mod-bootstrap-scss/v5"
        disable = false
```

### Install Locally

There may be cases where you prefer to customize and maintain the Lotus Docs theme yourself. In such cases, use git to clone the theme into the themes/lotusdocs directory:

```bash
git clone https://github.com/colllijo/lotusdocs themes/lotusdocs
```

Edit the hugo.toml config file:

```toml
baseURL = 'http://example.org/'
languageCode = 'en-us'
title = 'My New Hugo Site'

[module]
    # uncomment line below for temporary local development of module,
    # when using a 'theme' as a git submodule or git cloned files
    replacements = "github.com/colllijo/lotusdocs -> lotusdocs"
    [[module.imports]]
        path = "github.com/colllijo/lotusdocs"
        disable = false
    [[module.imports]]
        path = "github.com/gohugoio/hugo-mod-bootstrap-scss/v5"
        disable = false
```

## Create New Content

Navigate to the root of your Hugo project and use the `hugo new` command to
create a file in the `content/docs` directory:

```bash
hugo new docs/example-page.md
```

This will create a markdown file named `example-page.md` with the following
default front matter:

```markdown
+++
title = "Example Page"
description = ""
icon = "article"
date = "2024-10-25 15:09:46+02:00"
lastmod = "2024-10-25 15:09:46+02:00"
draft = false
toc = true
weight = 999
+++
```

Modify the options to suit your needs.

The code below shows the front matter code used to create an example page, along
with a portion of markdown from the body:

```markdown
+++
weight = 100
date = "2023-05-03T22:37:22+01:00"
draft = true
author = "Colin Wilson"
title = "Quickstart"
icon = "rocket_launch"
toc = true
description = "A quickstart guide to creating new content in Lotus Docs"
publishdate = "2023-05-03T22:37:22+01:00"
tags = ["Beginners"]
+++

## Create New Content

Navigate to the root of your Hugo project and use the `hugo new` command to
create a file in the `content/docs` directory:

\`\`\`bash
hugo new docs/examplepage.md
\`\`\`
...
```


## Preview your Site

Now that you've created some sample content you can preview your new Lotus Docs
site using the `huge server` command:

```bash
hugo server -D
```


Navigate to `localhost:1313/docs/` and you should see a card link to the
**Example Page** created earlier:

![New Lotus Docs Site - Example Content](imgs/example-page.png)

## Ordering Content

Lotus Docs uses a simple weighting method for ordering content and creating menus.

The front matter `weight` variable is used to order all content and
auto-generate the menu structure (including the sidebar menu and page navigation
buttons). Lower weight values take higher precedence. So content with lower
weights come first and are so ordered in the menu.

## Auto-Generated Menu

As mentioned, Lotus Docs auto-generates menus and navigation links using the
[front matter](https://gohugo.io/content-management/front-matter/#predefined)
weight variable. For example, Navigate to the `content/docs` directory and
create two content files, `doc-one.md` and `doc-two.md`, then edit the weight
values to `100` and `200` respectively:

Your directory structure should now look like this:

```treeview
content/
└── docs/
    ├── doc-one.md
    └── doc-two.md
```

Links to both posts are now visible in the sidebar menu where `doc-one.md` will
come before and be placed above `doc-two.md`:

![sidebar menu items example](https://res.cloudinary.com/lotuslabs/image/upload/v1684719173/Lotus%20Docs/images/sidebar_menu_example_01-modified_qkb2si.webp)

## Second Level Menu Items

Second level menu items can be generated by first creating a **'parent'**
directory containing an `_index.md` file, e.g.:

```shell
hugo new docs/parent-directory/_index.md
```

The above command creates an `_index.md` file inside a directory named
`parent-directory` under `content/docs`:

```treeview
content/
└── docs/
    ├── parent-directory/
    │   └── _index.md
    ├── doc-one.md
    ├── doc-two.md
    └── _index.md
```

You can now create second level items inside the `parent-directory` as normal.
Run the `hugo new` command again to create a post inside the newly created
`parent-directory`:

```shell
hugo new docs/parent-directory/doc-three.md
```

Your directory/file structure should now look like this:

```treeview
content/
└── docs/
    ├── parent-directory/
    │   ├── _index.md
    │   └── doc-three.md
    ├── doc-one.md
    ├── doc-two.md
    └── _index.md
```

This is reflected in the sidebar menu with `parent-directory` functioning as a
dropdown menu containing a link to the **Doc Three** post:

![sidebar parent menu example](https://res.cloudinary.com/lotuslabs/image/upload/v1684802032/Lotus%20Docs/images/sidebar_menu_example_02_jsecye.webp)
