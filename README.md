# Dental Care Landing Page
 
A responsive dental clinic landing page designed for desktop, tablet, and mobile devices. The project is built with HTML5, CSS3, and vanilla JavaScript ES modules, using Vite for development and production builds.
 
The implementation follows dedicated design references and uses a modular project structure to keep markup, styles, and JavaScript behaviors organized and maintainable.
 
## 🎨 Design
 
🔗 [Figma Design](https://www.figma.com/design/NNURGt7xNbwzdQDLIwqdaw/Free-Dental-Care-Responsive-Landing-Page--Community-?node-id=0-1&p=f&t=si70hbOdpTDccsEJ-0)
 
## Preview
 
### Desktop
 
![Dental Care Desktop Preview](./docs/design/homepage-desktop-preview.png)
 
### Tablet
 
![Dental Care Tablet Preview](./docs/design/homepage-tablet-preview.png)
 
### Mobile
 
![Dental Care Mobile Preview](./docs/design/homepage-mobile-preview.png)
 
> The three reference screenshots are stored in `docs/design/`.
 
## Technology Stack
 
- HTML5
- CSS3
- Vanilla JavaScript (ES modules)
- Vite
- npm
- ESLint
- Git and GitHub
 
**React is not part of the current application or its dependencies.**
 
## Project Structure
 
```text
.
├── index.html
├── package.json
├── README.md
├── .gitignore
├── vite.config.js
├── eslint.config.js
├── docs/
│   └── design/
│       ├── homepage-desktop-preview.png
│       ├── homepage-tablet-preview.png
│       └── homepage-mobile-preview.png
├── public/
│   └── dental-care-favicon.svg
└── src/
    ├── assets/
    │   ├── icons/
    │   └── images/
    ├── scripts/
    │   ├── main.js
    │   ├── modules/
    │   │   ├── navigation.js
    │   │   ├── slider.js
    │   │   └── form-validation.js
    │   └── utils/
    └── styles/
        ├── main.css
        ├── base/
        │   ├── reset.css
        │   ├── variables.css
        │   ├── typography.css
        │   └── global.css
        ├── layout/
        │   ├── header.css
        │   └── footer.css
        ├── sections/
        │   ├── hero.css
        │   ├── services.css
        │   ├── about.css
        │   ├── testimonials.css
        │   └── contact.css
        └── responsive.css
```
 
## Project Organization
 
- **`index.html`** — Main page markup.
- **`docs/design/`** — Desktop, tablet, and mobile design reference screenshots.
- **`public/`** — Resources served as-is from the site root (such as the favicon).
- **`src/assets/images/`** — Reusable images.
- **`src/assets/icons/`** — Icon assets.
- **`src/scripts/main.js`** — JavaScript entry point. It imports `styles/main.css` and the JavaScript modules.
- **`src/scripts/modules/`** — Independent browser behaviors and interactions.
- **`src/scripts/utils/`** — Shared JavaScript helper functions.
- **`src/styles/main.css`** — Single CSS entry point that imports every stylesheet below.
- **`src/styles/base/`** — CSS reset, design tokens, typography, and global styles.
- **`src/styles/layout/`** — Shared layout styles, including the header and footer.
- **`src/styles/sections/`** — Styles for individual landing page sections.
- **`src/styles/responsive.css`** — Responsive rules for different viewport sizes.
 
## Getting Started
 
### Prerequisites
 
- Node.js
- npm
- Git
 
### Installation
 
Clone the repository:
 
```bash
git clone https://github.com/00mohammad/Dental-care-landing-page.git
```
 
Navigate to the project directory:
 
```bash
cd Dental-care-landing-page
```
 
Install dependencies:
 
```bash
npm install
```
 
Start the development server:
 
```bash
npm run dev
```
 
Open the local URL displayed in your terminal.
 
## Available Scripts
 
| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the Vite development server    |
| `npm run build`   | Create a production build            |
| `npm run preview` | Preview the production build locally |
| `npm run lint`    | Run ESLint                           |
 
## Responsive Design
 
The page is planned around three design references:
 
- **Desktop:** Spacious layouts, full navigation, and multi-column sections.
- **Tablet:** Adapted grids, component sizes, and spacing.
- **Mobile:** Compact layouts, vertically stacked content, and mobile-friendly navigation.
 
Responsive styles are maintained separately to keep layout adjustments organized and easier to maintain.
 
## Development Workflow
 
The project uses Git branches to organize feature development and isolate changes.
 
Example feature branches:
 
- `feature/navigation`
- `feature/hero`
- `feature/services`
- `feature/about-testimonials`
- `feature/contact-footer`
- `feature/responsive`
- `feature/javascript`
 
Create a branch when starting a feature, test changes locally, and use clear commit messages to describe completed work.
 
## Future React Migration
 
A React version may be added later. When the migration begins, React dependencies and the Vite configuration should be changed as part of a deliberate migration, on a separate branch, while keeping shared images and design tokens in their existing locations.
 
Until then, the vanilla JavaScript application is the only active implementation.
 
## Project Status
 
**In Development**
 
The landing page is being developed section by section using the desktop, tablet, and mobile screenshots as visual references.
 
## Author
 
**Mohammad Honarmande**
 
- GitHub: [@00mohammad](https://github.com/00mohammad)
- LinkedIn: [Mohammad Honarmande](https://www.linkedin.com/in/mohammad-honarmande/)
 