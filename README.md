# Simple Omelette Recipe Page (Vanilla Web)

A clean, responsive recipe page built using vanilla HTML and CSS.

![Simple Omelette Recipe Preview](./images/desktop-design.jpg)

## Key Features & Benefits

- **Clean and Simple:** Built using only vanilla HTML and CSS for a lightweight, dependency-free recipe page.
- **Responsive Design:** Mobile-first approach with optimized layouts for both mobile and desktop viewports (desktop styles at `768px` and `992px`).
- **Polished Visuals:** Thoughtful use of CSS custom properties, shadows, and layout to create a modern recipe page.
- **Accessible & Semantic:** Uses semantic HTML structure to improve accessibility and SEO.
- **Easy to Integrate:** Drop the `index.html`, `style.css`, and the `images/` folder into any project—no build step required.
- **Customizable:** Clear class names and CSS variables make it simple to change colors, typography, spacing, and recipe content.

## Prerequisites & Dependencies

- A web browser (Chrome, Firefox, Safari, Edge) to view the recipe page.
- A text editor or IDE to edit `index.html` and `style.css` (e.g., VS Code).
- (Optional) A local server for consistent asset loading (VS Code Live Server).

## Installation & Setup Instructions

1. **Clone or download the repository** (or copy the project folder locally):

```bash
git clone https://github.com/yourusername/recipe-page-vanilla-13.git
```

```bash
cd recipe-page-vanilla-13
```

2. **Open the project** in your editor and open `index.html` in the browser:

- Double-click `index.html` or open it from your editor.
- Or serve the folder using a simple local server (recommended for consistent image loading)

## Usage Examples

The recipe page is a template for a Simple Omelette Recipe. To customize, edit `index.html`:

- Update the main title in the `.recipe-card__title` element.
- Change the description in `.recipe-card__intro-description`.
- Update the preparation time in `.recipe-card__prep-time` section.
- Edit the ingredients list in `.recipe-card__ingredients-list`.
- Modify the instructions in `.recipe-card__instructions-list`.
- Adjust the nutrition table in `.recipe-card__nutrition`.

Example: to update the main title, find the `.recipe-card__title` element and replace the text:

```html
<h1 class="recipe-card__title">Simple Omelette Recipe</h1> <!-- Update this text -->
```

## Configuration Options

Most visual settings live in `style.css` using CSS custom properties at the top of the file (`:root`). Common adjustments:

- **Colors & Palette:** Edit variables such as `--ROSE-800`, `--STONE-900`, `--STONE-600`, `--STONE-150`, `--STONE-100`, `--BROWN-800`, `--WHITE`, and other color variables.
- **Typography:** Change the `--FF1` and `--FF2` font-family or the `@import` Google Font entry to swap fonts (Outfit and Young Serif).
- **Layout & Spacing:** Modify `.recipe-card` flex properties, padding, and margins to alter layout proportions.
- **Responsive Breakpoints:** Desktop styles apply at `@media (min-width: 768px)` and `@media (min-width: 992px)` — change those values if needed.

## Contributing Guidelines

Contributions are welcome. Suggested flow:

1. Fork the repository.
2. Create a feature branch (e.g., `feature/add-new-recipe-section`).
3. Make focused commits and push to your fork.
4. Open a pull request describing your changes.

## License

License not specified.

## Acknowledgments

- Google Fonts for the `Outfit` and `Young Serif` fonts used in this project.