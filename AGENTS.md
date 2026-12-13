# Adobe Commerce - Edge Delivery Services Storefront application

## Project Overview

This is an Adobe Commerce storefront built with Edge Delivery Services (EDS), combining AEM's block-based architecture with Adobe Commerce drop-in components for e-commerce functionality.

The EDS Storefront app lives in the ./eds-commerce directory.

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

- When you get a request to implement a new feature, debug an issue, or make any code updates on the EDS Storefront app, always search for relevant information and read the official dev docs before planning and code changes: `<workspace-root>/.agents/wiki/commerce-storefront-docs.md`

- Before working with the codebase always use context7 to retrieve relevant project context technical documentation and best practice guidelines to ensure your suggestions are accurate and offer the best solution.

- Before starting work, use `<workspace-root>/.agents/skills/discover-skills` to find relevant skills for feature implementations and EDS app development.

- Use 'chromeDevtools' MCP server tools to inspect, test and debug pages during local development or on staging/live environments. Always check for console errors, network requests, and component rendering to identify issues and perform E2E browser testing.

- Document new features and significant code changes to maintain project knowledge and facilitate future development. Name the files descriptively and save them in a .dev-docs folder at workspace root. Include relevant context, code snippets, and explanations to make it easier for future developers to understand the changes. Don't use em dashes, use standard hyphens instead. Document key decisions and keep documentation up to date.
