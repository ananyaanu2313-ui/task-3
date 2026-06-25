# HTML and CSS Selectors Practice

A simple web page demonstrating CSS selector usage, text styling, and basic HTML structure.

## Files

- `index.html` - the main HTML page containing headings, paragraphs, spans, links, and lists.
- `style.css` - the stylesheet that applies colors, backgrounds, and font sizes using class, ID, and element selectors.
- `readme.md` - this project description.

## What this page shows

- Class selectors:
  - `.head` styles heading backgrounds.
  - `.small`, `.medium`, and `.large` control paragraph font sizes.
  - `.headingstyles` styles the inline `paragraph` word inside the last paragraph.
- ID selectors:
  - `#bglime` applies a lime background to the second heading.
  - `#para` applies green text to the third paragraph.
- Element selectors:
  - `p` applies white text to all paragraphs by default.
- Structural and pseudo selectors:
  - `ul:nth-of-type(1) li a span` and `ul:nth-of-type(2) li a span` style the link text without using IDs or classes.
  - `ol li:nth-child(...)` styles ordered list items without inline CSS.

## How to view

1. Open `index.html` in a web browser.
2. The page loads `style.css` automatically.
3. Inspect the HTML and CSS in developer tools to verify each selector works as intended.

## Notes

- The page background is pink (`#ffc0cb`).
- The second heading uses a green (`lime`) background and red text.
- The `paragraph` word inside the last paragraph is styled black and larger.
- Ordered list item colors are applied through CSS selectors, not inline styles.

