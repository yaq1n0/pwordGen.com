# pwordgen.com Frontend

A minimal, fast, client-side website that generates secure passwords using the `pwordgen` npm package.

## Features

- **Secure Password Generation**: Uses cryptographically strong randomness via the `pwordgen` package
- **Client-Side Only**: No data is sent to any server - everything runs in your browser
- **Customizable Options**: Control length, character types, exclusions, and requirements
- **Entropy Display**: Shows password strength in bits
- **URL Persistence**: Options are saved in URL parameters for easy sharing
- **Responsive Design**: Works on desktop and mobile devices
- **Accessible**: Keyboard navigation and screen reader friendly

## Development

### Prerequisites

- Node.js 20+
- npm

### Setup

```bash
npm install
```

### Development Commands

```bash
# Start development server
npm run dev

# Run tests
npm run test

# Run tests in UI mode
npm run test:ui

# Type checking
npm run type-check

# Linting
npm run lint

# Code formatting
npm run prettier

# Build for production
npm run build

# Preview production build
npm run preview
```

### Tech Stack

- **Vue 3** - Progressive JavaScript framework
- **TypeScript** - Type safety and better developer experience
- **Vite** - Fast build tool and development server
- **Vitest** - Fast unit testing framework
- **ESLint** - Code linting
- **Prettier** - Code formatting

### Testing

The project includes comprehensive tests covering:

- Component rendering
- User interactions
- Password generation
- Option persistence
- Error handling
- Copy functionality

### Deployment

The site is served as static assets by a Cloudflare Worker (`pwordgen`), configured in `wrangler.jsonc`. The Worker serves the Vite build output in `dist/`.

- **CI** (`.github/workflows/ci.yml`) runs type checking, tests, ESLint and Prettier on every push and pull request to `main`.
- **Production**: Cloudflare Workers Builds builds and deploys the site on every push to `main`.
- **Previews**: pushes to other branches (including pull request branches) get a preview URL from Workers Builds.

`pwordgen.com` and `www.pwordgen.com` are attached to the Worker as custom domains; `www` redirects to the main domain.

**Manual fallback** (needs Cloudflare credentials, e.g. `npx wrangler login`):

```bash
npm run deploy
```

### Security

- Uses Web Crypto API for secure random number generation
- No external dependencies for password generation
- No telemetry or analytics
- No network requests during password generation
- All processing happens client-side

## License

MIT
