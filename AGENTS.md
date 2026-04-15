# entra-21-studing-helper

## Project Purpose

A study helper website for students of the Entra21 programming course. Students can easily browse class content with examples, hands-on exercises, materials, and extras.

## Tech Stack

- **Runtime/Bundler**: Bun
- **Framework**: Vue 3 (Composition API)
- **Routing**: Vue Router 4
- **CSS**: Tailwind CSS v4
- **Icons**: Lucide Vue Next
- **Theme**: Dark mode only

## Design System

See `DESIGN_SYSTEM.md` for colors, typography, spacing, and component patterns.

Key tokens:
- Background: `#09090b` (background), `#18181b` (card), `#27272a` (muted)
- Primary: `#2563eb`, Accent: `#06b6d4`
- Text: `foreground` (#fafafa), `muted-foreground` (#a1a1aa)

## Development Commands

```bash
bun run dev      # Start dev server (http://localhost:5173)
bun run build    # Build for production
bun run preview  # Preview production build
```

## Project Structure

```
src/
├── router/         # Vue Router config
├── views/          # Page components
├── components/      # Reusable components (future)
├── assets/         # CSS, images
├── App.vue         # Root layout with header/footer
└── main.js         # App entry point
```

## Routing

Routes defined in `src/router/index.js`:
- `/` → HomeView (src/views/HomeView.vue)
- `/design-system` → DesignSystemView (src/views/DesignSystemView.vue)

## Development Principles

- Content pages must be easy to update
- Mobile-friendly (students will browse on phones)
- Simple navigation — students should find content in 1-2 clicks
- Include code examples with syntax highlighting
- Add interactive or hands-on sections where appropriate
- Do not commit without user confirmation on major decisions
