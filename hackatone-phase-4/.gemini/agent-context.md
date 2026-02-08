# hackatone-phase-2 Development Guidelines

Auto-generated from all feature plans. Last updated: 2026-02-08

## Active Technologies

- Next.js 16+ (App Router)
- TypeScript
- React 18+
- Tailwind CSS
- shadcn/ui
- Lucide React
- Better Auth (JWT-based)
- Jest (for unit testing)
- React Testing Library (for component testing)

## Project Structure

```text
frontend/
├── src/
│   ├── app/                # Next.js App Router pages, layouts, templates
│   │   ├── (auth)/         # Login and Signup pages group
│   │   ├── dashboard/      # Main todo dashboard page
│   │   └── layout.tsx
│   ├── components/         # Reusable UI components (TaskCard, Buttons, Forms, Header, Footer)
│   ├── lib/                # API client, utility functions (e.g., api.ts for API calls)
│   ├── styles/             # Global styles, Tailwind CSS configuration
│   └── types/              # TypeScript type definitions for API responses, entities
└── public/
└── .env                    # Environment variables
└── package.json            # Project dependencies
```

## Commands

- `npm install`: Install project dependencies.
- `npm run dev`: Start the Next.js development server.

## Code Style

- Code must be: Readable, Minimal, Spec-aligned.
- No over-engineering, no premature optimization.
- Clear naming conventions.

## Recent Changes

- **Frontend for Full-Stack Todo Web Application**: Initial frontend setup including authentication and todo management.
- **Frontend UI Specification**: Detailed UI design and component specification for the Todo application.

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
