# Adobe Commerce - Edge Delivery Services storefront application

## Project Overview

This is an Adobe Commerce storefront built with Edge Delivery Services (EDS), combining AEM's block-based architecture with Adobe Commerce drop-in components for e-commerce functionality.

The EDS app lives in the ./eds-commerce directory only.

## Architecture

### Three-Layer System

1. **Core EDS Layer** (`scripts/aem.js`): Standard AEM block lifecycle - decoration, loading, sections
2. **Commerce Integration Layer** (`scripts/commerce.js`): Adobe Commerce GraphQL integration, page type detection, Adobe Data Layer
3. **Drop-in Components** (`scripts/__dropins__/`): Pre-built commerce widgets from `@dropins/storefront-*` packages

### Critical Workflow: Drop-in Dependency Updates

Drop-ins are NOT served from `node_modules`. They're copied to `scripts/__dropins__/` via:

```bash
npm install @dropins/storefront-cart@latest  # Updates node_modules
npm run postinstall                          # REQUIRED: Copies to scripts/__dropins__/
```

**Why:** EDS serves static files; `postinstall.js` bridges npm packages to servable assets. Always run after updating any `@dropins/*` package.

## Block Development Patterns

### Standard Block Structure

```javascript
// blocks/my-block/my-block.js
export default async function decorate(block) {
  // 1. Read block content from DOM (authored in table format)
  const config = block.querySelector('div:first-child');

  // 2. Clear block and build UI
  block.innerHTML = '';

  // 3. Render (can use drop-in containers)
  // See commerce blocks for drop-in integration examples
}
```

### Commerce Block Pattern (Drop-in Integration)

```javascript
import { render as provider } from '@dropins/storefront-cart/render.js';
import CartSummaryList from '@dropins/storefront-cart/containers/CartSummaryList.js';

export default async function decorate(block) {
  block.innerHTML = '';

  // Provider renders drop-in containers
  return provider.render(CartSummaryList, {})(block);
}
```

**Key Files:**
- `blocks/commerce-cart/commerce-cart.js` - Full cart implementation
- `blocks/product-list-page/product-list-page.js` - PLP with facets
- `blocks/commerce-checkout/commerce-checkout.js` - Multi-step checkout with custom slots

## Commerce Integration

### Configuration Flow

1. **Site Config** (`config.json`): Commerce endpoints, headers, auth
2. **Drop-in Initialization** (`scripts/initializers/index.js`): Sets GraphQL endpoint, auth headers, event bus
3. **Page Type Detection** (`scripts/commerce.js:detectPageType()`): Auto-detects Product/Category/Cart/Checkout pages
4. **Drop-in Initializers** (`scripts/initializers/`): Page-specific logic (e.g., `pdp.js` for product pages)

### Authentication Pattern

- User token stored in `auth_dropin_user_token` cookie
- `setAuthHeaders()` in `scripts/initializers/index.js` manages Authorization header
- Listen to `authenticated` event from event bus to sync auth state

### Event Bus Usage

```javascript
import { events } from '@dropins/tools/event-bus.js';

events.on('cart/data', (data) => {
  // React to cart changes
});

events.emit('aem/load'); // Notify drop-ins of loading state
```

## Custom Extensions

### GraphQL Operation Overrides

Edit `build.mjs` to skip fragments or extend operations:

```javascript
overrideGQLOperations([
  {
    npm: '@dropins/storefront-cart',
    skipFragments: ['DOWNLOADABLE_CART_ITEMS_FRAGMENT'], // Adobe Commerce Cloud doesn't support downloadables
    operations: [],
  }
]);
```

Run `npm run install:dropins` after changes.

## Development Workflow

### Local Development

```bash
npm install                                     # Install deps + run postinstall
npm run start                                   # Starts dev server (aem up)
# or
aem up --url https://main--{repo}--{owner}.aem.page  # With live content
```

Access locally at `http://localhost:3000`

## Key Conventions

- **2-space indentation, single quotes, semicolons** (ESLint enforced)
- **Block names:** kebab-case matching directory (e.g., `commerce-mini-cart`)
- **Export pattern:** Blocks export `default async function decorate(block)`
- **Section structure:** AEM divides pages into sections (divs with `section` class)
- **Auto-blocking:** `buildHeroBlock()` in `scripts/scripts.js` shows programmatic block creation

### Custom Checkout Slots

`blocks/commerce-checkout/commerce-checkout.js` demonstrates slot API for injecting custom UI into drop-in containers.

## Common Pitfalls

1. **Forgetting `npm run postinstall`** after updating drop-ins → stale code served
2. **Editing files in `scripts/__dropins__/`** → changes lost on next postinstall
3. **Not checking page type** → commerce logic runs on CMS pages unnecessarily
4. **Importing from `node_modules/@dropins`** → use `scripts/__dropins__/` paths instead

## Development Workflow Rules

- When you get a request to implement new feature, always run text search using 'search' tool to find relevant instructions and links to implementation documentation in #file:./instructions/commerce-storefront-docs.instructions.md , follow any relevant links to documentation webpages using 'web/fetch' tool and read them fully, before starting to plan solution approaches and feature implementations.

- When working on bug fixing, planning a new feature implementation or extending existing functionality, always use context7 using 'upstash/context7/*' tool to retrieve relevant project context, code snippets, and related documentation to ensure your suggestions are accurate and offer the best solution.

- Before starting work, use #file:./skills/discover-skills to find relevant skills for feature implementations.

- Use 'chromeDevtools' tools to inspect, test and debug pages during local development or on staging/live environments. Always check for console errors, network requests, and component rendering to identify issues and verify fixes.
