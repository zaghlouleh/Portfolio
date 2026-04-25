# Portfolio

A modern, responsive personal portfolio website built with **Vue.js 2** and **Vuetify 2**. Features a clean purple-themed design with smooth animations, mobile-responsive layout, and interactive components.

![Portfolio Preview](./src/assets/4412009.jpg)

## Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean purple (#8974d6) theme with Poppins typography
- **Smooth Animations** - Slide-up, float, and hover lift effects throughout
- **Interactive Components**:
  - Mobile drawer navigation
  - Portfolio filter by category
  - Gallery lightbox viewer
  - Contact form with validation
  - Social media links

## Sections

| Section | Description |
|---------|-------------|
| **Home** | Hero section with stats, floating cards, and call-to-action buttons |
| **About** | Personal info with skill cards and experience badge |
| **Projects** | Featured projects with tech tags and hover overlays |
| **Portfolio** | Filterable project gallery by category (Web, Mobile, Electronics) |
| **Gallery** | Image gallery with lightbox viewer |
| **Contact** | Contact form, info cards, map, and footer with social links |

## Tech Stack

- **Vue.js 2** - Progressive JavaScript framework
- **Vuetify 2** - Material Design component framework
- **Vue Router** - Client-side routing
- **CSS3** - Custom animations and responsive design

## Project Setup

### Prerequisites
- Node.js (v14+ recommended)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd portfolio-2

# Install dependencies
npm install
```

### Development

```bash
# Start development server
npm run serve
```

The app will be available at:
- Local: http://localhost:8080/
- Network: http://192.168.24.6:8080/

### Production Build

```bash
# Build for production
npm run build
```

### Linting

```bash
# Lint and fix files
npm run lint
```

## Project Structure

```
portfolio-2/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── assets/           # Images and static files
│   ├── components/       # Vue components
│   ├── plugins/          # Vuetify configuration
│   ├── router/           # Vue Router configuration
│   ├── views/            # Page components
│   │   ├── Home.vue
│   │   ├── About.vue
│   │   ├── Project.vue
│   │   ├── Portfolio.vue
│   │   ├── Gallery.vue
│   │   └── Contact.vue
│   ├── App.vue           # Root component
│   └── main.js           # Entry point
├── package.json
├── vue.config.js
└── README.md
```

## Design System

- **Primary Color:** `#8974d6` (Purple)
- **Font Family:** Poppins
- **Border Radius:** 16-20px for cards
- **Shadows:** Soft shadows with purple tint
- **Animations:** CSS keyframes (slideUp, slideLeft, float)

## Recent Updates

- Updated navbar with mobile-responsive drawer
- Added floating stat cards and animated badges to Home section
- Redesigned About section with skill cards and experience badge
- Added tech tags and hover overlays to Project cards
- Improved Portfolio with filter buttons and gradient overlays
- Added lightbox viewer to Gallery
- Redesigned Contact section with info cards and modern footer
- Fixed typos and improved text content

## Author

**Ghaith Zaghlouleh**
- Student at Faculty of Science, Department of Physics
- Studying Communications Technology and Mechanical Engineering
- Web Developer with skills in Electronics and Programming

## License

This project is open source and available under the [MIT License](LICENSE).

