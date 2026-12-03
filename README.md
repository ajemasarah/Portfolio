# My Digital Portfolio – Web Technology 1 (CAT 2)

## Purpose

This portfolio is an introductory multi-page website for presenting a student's background, learning goals, skills, projects, interests, and contact options. It demonstrates core HTML5 and CSS concepts and can be opened locally without installing software.

## Technologies

- HTML5 for page structure, content, links, tables, and forms.
- CSS3 for the shared design, layout, and responsive behavior.
- Local SVG files for replaceable illustrations.
- No JavaScript, frameworks, backend, or database are required.

## Folder structure

```text
portfolio/
├── index.html
├── about.html
├── projects.html
├── contact.html
├── interests-preview.html
├── css/
│   └── style.css
├── assets/
│   ├── profile-placeholder.svg
│   ├── project-one.svg
│   ├── project-two.svg
│   └── project-three.svg
└── README.md
```

## Pages

- **index.html** introduces the student, previews skills, and links to other pages.
- **about.html** contains the biography prompts, education table, skills, goals, and interests.
- **projects.html** presents project cards and learning areas. Replace sample cards with your real work.
- **contact.html** contains contact links, a native HTML form, and an embedded preview page.
- **interests-preview.html** is the small page loaded inside the contact page's iframe.

## HTML elements demonstrated

- Document structure: `<!DOCTYPE html>`, `html`, `head`, `meta`, `title`, `body`.
- Semantic elements: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `figcaption`.
- Text: `h1`–`h3`, `p`, `strong`, `em`, `mark`, `small`.
- Lists: `ul`, `ol`, `li`, and `dl`/`dt`/`dd` on the homepage.
- Table: `table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td` on the About page.
- Form: `form`, `label`, `input`, `textarea`, `select`, `option`, `button`, `fieldset`, `legend` on the Contact page.
- Media and links: `img`, `iframe`, internal and external `a` links, `mailto:`, `tel:`, and in-page anchors.

## Run the website

Open `index.html` in a current web browser. The site uses relative paths, so keep the folders together. Use the navigation menu to visit each page. Resize the browser window to see the responsive layout.

## Personalize it

Search the HTML files for square-bracket prompts such as `[Your Name]`, `[Your Course]`, `[YOUR-EMAIL]`, and replace them with information you are comfortable publishing. Update the page titles and descriptions if desired. Edit education rows, interests, project descriptions, social destinations, and phone number to match your details. Remove unused rows or placeholders.

To replace the profile artwork, save your image as `assets/profile-placeholder.svg` only if it is an SVG. For a photo, put a suitable image such as `my-photo.jpg` in `assets/`, update the `src` on the homepage and About page, and write descriptive `alt` text. Keep the image proportions natural; CSS makes it responsive.

Project illustrations are in `assets/project-one.svg`, `project-two.svg`, and `project-three.svg`. Replace these files or update each project card's image `src` and `alt` text. Use images you have permission to publish.

## Contact form limitation

The form demonstrates labels, native required-field and email validation, and a reset button. It uses a `mailto:` action, which asks the visitor's device to open an email application and may not work if one is not configured. This static site has no server, so it cannot receive or store submissions. Replace `[YOUR-EMAIL]` with a real address if you choose to use the mail link.

## How the iframe works

The Contact page's HTML5 `iframe` loads `interests-preview.html` as a separate document within a titled, sized frame. The preview file has its own document structure and stylesheet link. Keep it beside `contact.html` so the relative `src` path works.

## CSS and responsive design

Every page links to `css/style.css`. The stylesheet defines shared color variables, typography, navigation, buttons, cards, form controls, and page layouts. Flexbox and CSS Grid arrange content. Media queries at narrower viewport widths rearrange columns, resize spacing, and keep navigation and forms usable on phones. A reduced-motion rule respects the visitor's motion preference.

## Presentation guide

1. Open `index.html` and introduce the purpose of the portfolio and its navigation.
2. Show the hero, then point out the homepage sections and reusable skill cards.
3. Open **About Me**. Explain semantic sections, the education table's caption and header cells, the unordered skills list, and the ordered goals list.
4. Open **Projects**. Describe how each article groups a project image, description, tags, and expandable learning reflection.
5. Open **Contact**. Show the labeled inputs, email type, required validation, select options, textarea, and reset button. Explain that `mailto:` depends on a local email application.
6. Point to the interests preview and explain that the iframe embeds a separate HTML document.
7. Resize the browser to demonstrate the CSS media queries stacking columns for smaller screens.

## Quick checks

- Open each HTML file and check that the shared stylesheet and SVGs load.
- Follow each navigation link, the About skills anchor, and the preview link.
- Submit the contact form empty to see native validation, then try the reset button.
- Check the iframe displays the preview document and resize to a phone-width viewport.
