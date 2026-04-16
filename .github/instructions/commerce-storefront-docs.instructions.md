---
applyTo: "**/*"
---

# Adobe Commerce Storefront - Edge Delivery Services

## Web Technologies Stack

### Core Technologies
- **HTML5** - Semantic markup for content structure
- **CSS3** - Vanilla CSS, to be updated
- **JavaScript ES6+** - Modern JavaScript with modules and async/await
- **Node.js** - Runtime environment for build tools and development

### Frontend Framework & Architecture
- **Edge Delivery Services (EDS)** - High-performance content delivery and block-based architecture
- **Adobe Commerce Drop-ins** - Pre-built commerce UI components (@dropins/storefront-*)
- **Event-Driven Architecture** - Event bus for component communication (@dropins/tools/event-bus)
- **Web Components** - Custom elements and shadow DOM

### Commerce & Data
- **Adobe Commerce GraphQL API** - Commerce backend integration
- **Adobe Data Layer** - Event tracking and analytics
- **Adobe Experience Platform** - Customer data and analytics
- **Commerce Services API** - Catalog and product data

### Build Tools & Development
- **ESLint** - JavaScript linting (Airbnb style guide)
- **Stylelint** - CSS linting
- **AEM CLI** - Local development server (@adobe/aem-cli)
- **npm** - Package management

### Testing & Quality
- **Cypress** - End-to-end testing framework
- **Lighthouse** - Performance and accessibility auditing

### APIs & Integration
- **Fetch API** - HTTP requests and GraphQL queries
- **Service Workers** - Offline support and caching
- **Intersection Observer API** - Lazy loading and scroll detection
- **Web Storage API** - LocalStorage and SessionStorage for state

### External Libraries
- **Adobe Commerce Event Collector** - Event tracking SDK
- **Adobe Commerce Events SDK** - Eventing framework

## Key Technologies

- **Edge Delivery Services**: High-performance content delivery platform
- **Commerce Drop-in Components**: Reusable commerce functionality modules
- **Content Blocks**: Flexible content building blocks
- **GraphQL APIs**: Modern API architecture for commerce backend integration

## Main Resources

### For Storefront Developers

Learn how to setup and configure Commerce Storefronts powered by Edge Delivery Services.

[Storefront Developers Guide](https://experienceleague.adobe.com/developer/commerce/storefront/get-started/)

---

### For Storefront Authors

Learn how to create content and campaigns in Commerce Storefronts powered by Edge Delivery Services.

[Storefront Builder Guide](https://experienceleague.adobe.com/developer/commerce/storefront/merchants/storefront-builder/)
[Document Authoring Developer Documentation](https://da.live/docs)
[Developing apps and plugins for Document Authoring](https://docs.da.live/developers/guides/developing-apps-and-plugins)

---

## Developer Documentation

Reference the official Adobe Commerce EDS documentation for best practices and implementation guidelines:

## Edge Delivery Services for Adobe Commerce

### Boilerplate
- [Boilerplate Overview](https://experienceleague.adobe.com/developer/commerce/storefront/boilerplate/)
- [Blocks Reference](https://experienceleague.adobe.com/developer/commerce/storefront/boilerplate/blocks-reference/)
- [Configuration](https://experienceleague.adobe.com/developer/commerce/storefront/boilerplate/configuration/)
- [Customizing Blocks](https://experienceleague.adobe.com/developer/commerce/storefront/boilerplate/customizing-blocks/)
- [Getting Started](https://experienceleague.adobe.com/developer/commerce/storefront/boilerplate/getting-started/)
- [Updates](https://experienceleague.adobe.com/developer/commerce/storefront/boilerplate/updates/)

### Drop-ins B2B
- [B2B Drop-ins Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins-b2b/)
- [Company Management](https://experienceleague.adobe.com/developer/commerce/storefront/dropins-b2b/company-management/)
- [Company Switcher](https://experienceleague.adobe.com/developer/commerce/storefront/dropins-b2b/company-switcher/)
- [Purchase Order](https://experienceleague.adobe.com/developer/commerce/storefront/dropins-b2b/purchase-order/)
- [Quote Management](https://experienceleague.adobe.com/developer/commerce/storefront/dropins-b2b/quote-management/)
- [Requisition List](https://experienceleague.adobe.com/developer/commerce/storefront/dropins-b2b/requisition-list/)

### Drop-ins
- [Drop-ins Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/)
- [Introduction](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/introduction/)
- [Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/quick-start/)
- [Branding](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/branding/)
- [Commerce Blocks](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/commerce-blocks/)
- [Common Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/common-events/)
- [Creating Drop-ins](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/creating/)
- [Dictionaries](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/dictionaries/)
- [Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/events/)
- [Extend or Create](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/extend-or-create/)
- [Extending](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/extending/)
- [Labeling](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/labeling/)
- [Layouts](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/layouts/)
- [Linking](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/linking/)
- [Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/slots/)
- [Styling](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/all/styling/)

### Cart Drop-in
- [Cart Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/)
- [Cart Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/quick-start/)
- [Cart Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/containers/)
- [Cart Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/dictionary/)
- [Cart Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/events/)
- [Cart Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/functions/)
- [Cart Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/initialization/)
- [Cart Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/slots/)
- [Cart Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/cart/styles/)

### Checkout Drop-in
- [Checkout Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/)
- [Checkout Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/quick-start/)
- [Checkout Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/containers/)
- [Checkout Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/dictionary/)
- [Checkout Error Handling](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/error-handling/)
- [Checkout Event Handling](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/event-handling/)
- [Checkout Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/events/)
- [Checkout Extending](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/extending/)
- [Checkout Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/functions/)
- [Checkout Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/initialization/)
- [Checkout Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/slots/)
- [Checkout Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/styles/)
- [Checkout Utilities](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/checkout/utilities/)

### Order Drop-in
- [Order Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/)
- [Order Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/quick-start/)
- [Order Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/containers/)
- [Order Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/dictionary/)
- [Order Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/events/)
- [Order Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/functions/)
- [Order Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/initialization/)
- [Order Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/slots/)
- [Order Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/order/styles/)

### Payment Services Drop-in
- [Payment Services Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/)
- [Payment Services Installation](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/installation/)
- [Payment Services Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/containers/)
- [Payment Services Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/dictionary/)
- [Payment Services Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/events/)
- [Payment Services Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/functions/)
- [Payment Services Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/initialization/)
- [Payment Services Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/slots/)
- [Payment Services Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/payment-services/styles/)

### Personalization Drop-in
- [Personalization Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/)
- [Personalization Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/quick-start/)
- [Personalization Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/containers/)
- [Personalization Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/dictionary/)
- [Personalization Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/events/)
- [Personalization Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/functions/)
- [Personalization Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/initialization/)
- [Personalization Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/slots/)
- [Personalization Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/personalization/styles/)

### Product Details Drop-in
- [Product Details Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/)
- [Product Details Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/quick-start/)
- [Product Details Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/containers/)
- [Product Details Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/dictionary/)
- [Product Details Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/events/)
- [Product Details Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/functions/)
- [Product Details Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/initialization/)
- [Product Details Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/slots/)
- [Product Details Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-details/styles/)

### Product Discovery Drop-in
- [Product Discovery Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/)
- [Product Discovery Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/quick-start/)
- [Product Discovery Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/containers/)
- [Product Discovery Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/dictionary/)
- [Product Discovery Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/events/)
- [Product Discovery Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/functions/)
- [Product Discovery Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/initialization/)
- [Product Discovery Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/slots/)
- [Product Discovery Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/product-discovery/styles/)

### Recommendations Drop-in
- [Recommendations Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/)
- [Recommendations Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/quick-start/)
- [Recommendations Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/containers/)
- [Recommendations Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/dictionary/)
- [Recommendations Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/events/)
- [Recommendations Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/functions/)
- [Recommendations Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/initialization/)
- [Recommendations Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/slots/)
- [Recommendations Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/recommendations/styles/)

### User Account Drop-in
- [User Account Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/)
- [User Account Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/quick-start/)
- [User Account Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/containers/)
- [User Account Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/dictionary/)
- [User Account Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/events/)
- [User Account Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/functions/)
- [User Account Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/initialization/)
- [User Account Sidebar](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/sidebar/)
- [User Account Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/slots/)
- [User Account Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-account/styles/)

### User Auth Drop-in
- [User Auth Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/)
- [User Auth Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/quick-start/)
- [User Auth Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/containers/)
- [User Auth Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/dictionary/)
- [User Auth Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/events/)
- [User Auth Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/functions/)
- [User Auth Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/initialization/)
- [User Auth reCAPTCHA](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/recaptcha/)
- [User Auth Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/slots/)
- [User Auth Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/user-auth/styles/)

### Wishlist Drop-in
- [Wishlist Overview](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/)
- [Wishlist Quick Start](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/quick-start/)
- [Wishlist Containers](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/containers/)
- [Wishlist Dictionary](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/dictionary/)
- [Wishlist Events](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/events/)
- [Wishlist Functions](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/functions/)
- [Wishlist Initialization](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/initialization/)
- [Wishlist Slots](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/slots/)
- [Wishlist Styles](https://experienceleague.adobe.com/developer/commerce/storefront/dropins/wishlist/styles/)

### Getting Started
- [Getting Started Guide](https://experienceleague.adobe.com/developer/commerce/storefront/get-started/)
- [Architecture](https://experienceleague.adobe.com/developer/commerce/storefront/get-started/architecture/)
- [Browser Compatibility](https://experienceleague.adobe.com/developer/commerce/storefront/get-started/browser-compatibility/)
- [Create Storefront](https://experienceleague.adobe.com/developer/commerce/storefront/get-started/create-storefront/)
- [Run Lighthouse](https://experienceleague.adobe.com/developer/commerce/storefront/get-started/run-lighthouse/)

### How-Tos
- [Federated Search](https://experienceleague.adobe.com/developer/commerce/storefront/how-tos/federated-search/)

### Licensing
- [Licensing Overview](https://experienceleague.adobe.com/developer/commerce/storefront/licensing/)
- [License Agreement](https://experienceleague.adobe.com/developer/commerce/storefront/licensing/license-agreement/)

### Merchants
- [Merchants Blocks](https://experienceleague.adobe.com/developer/commerce/storefront/merchants/blocks/)
- [Commerce Blocks Overview](https://experienceleague.adobe.com/developer/commerce/storefront/merchants/commerce-blocks/)
- [Content Customizations](https://experienceleague.adobe.com/developer/commerce/storefront/merchants/content-customizations/)
- [Quick Start for Merchants](https://experienceleague.adobe.com/developer/commerce/storefront/merchants/quick-start/)
- [Commerce Picker](https://experienceleague.adobe.com/developer/commerce/storefront/merchants/storefront-builder/commerce-picker/)

### Playgrounds
- [Playgrounds Overview](https://experienceleague.adobe.com/developer/commerce/storefront/playgrounds/)
- [Commerce Optimizer](https://experienceleague.adobe.com/developer/commerce/storefront/playgrounds/commerce-optimizer/)
- [Commerce Services](https://experienceleague.adobe.com/developer/commerce/storefront/playgrounds/commerce-services/)

### Releases
- [Releases Overview](https://experienceleague.adobe.com/developer/commerce/storefront/releases/)
- [Changelog](https://experienceleague.adobe.com/developer/commerce/storefront/releases/changelog/)
- [Hotfixes](https://experienceleague.adobe.com/developer/commerce/storefront/releases/hotfixes/centralized-fetchgraphql/)

### Resources
- [Resources Overview](https://experienceleague.adobe.com/developer/commerce/storefront/resources/)
- [Placeholders](https://experienceleague.adobe.com/developer/commerce/storefront/resources/placeholders/)

### SDK Components
- [SDK Components Overview](https://experienceleague.adobe.com/developer/commerce/storefront/sdk/components/overview/)
- [Design System](https://experienceleague.adobe.com/developer/commerce/storefront/sdk/design/)
- [CLI Tools](https://experienceleague.adobe.com/developer/commerce/storefront/sdk/get-started/cli/)
- [SDK Reference](https://experienceleague.adobe.com/developer/commerce/storefront/sdk/reference/)
- [SDK Utilities](https://experienceleague.adobe.com/developer/commerce/storefront/sdk/utilities/)

### Setup & Configuration
- [Setup Overview](https://experienceleague.adobe.com/developer/commerce/storefront/setup/)
- [Analytics - Adobe Experience Platform](https://experienceleague.adobe.com/developer/commerce/storefront/setup/analytics/adobe-experience-platform/)
- [Analytics Instrumentation](https://experienceleague.adobe.com/developer/commerce/storefront/setup/analytics/instrumentation/)
- [Configuration Guide](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/)
- [AEM Assets Configuration](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/aem-assets-configuration/)
- [AEM Prerender](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/aem-prerender/)
- [Commerce Configuration](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/commerce-configuration/)
- [Content Delivery Network](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/content-delivery-network/)
- [CORS Setup](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/cors-setup/)
- [CORS Troubleshooting](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/cors-troubleshooting/)
- [Gated Content](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/gated-content/)
- [Multistore Setup](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/multistore-setup/)
- [Price Book Setup](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/price-book-setup/)
- [Storefront Compatibility B2B](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/storefront-compatibility-b2b/)
- [Storefront Compatibility Install](https://experienceleague.adobe.com/developer/commerce/storefront/setup/configuration/storefront-compatibility/install/)
- [Discovery - Data Export Validation](https://experienceleague.adobe.com/developer/commerce/storefront/setup/discovery/data-export-validation/)
- [Discovery - Luma Bridge](https://experienceleague.adobe.com/developer/commerce/storefront/setup/discovery/luma-bridge/)
- [Launch Guide](https://experienceleague.adobe.com/developer/commerce/storefront/setup/launch/)
- [SEO - Indexing](https://experienceleague.adobe.com/developer/commerce/storefront/setup/seo/indexing/)
- [SEO - Metadata](https://experienceleague.adobe.com/developer/commerce/storefront/setup/seo/metadata/)

### Troubleshooting
- [FAQ](https://experienceleague.adobe.com/developer/commerce/storefront/troubleshooting/faq/)
- [PageSpeed Issues](https://experienceleague.adobe.com/developer/commerce/storefront/troubleshooting/pagespeed-issues/)

---

Adobe maintains different repositories for EDS for AEM sites and EDS for Commerce.

[EDS for AEM Sites](https://github.com/hlxsites/aem-boilerplate-commerce)
[EDS for Commerce](https://github.com/adobe/aem-boilerplate)

---

EDS for Commerce is a fork of EDS for AEM Sites with additional Commerce-specific features and drop-ins. You can refer to both documentations as needed.

## Edge Delivery Services for Adobe Experience Manager Sites

- [Getting Started - Developer Tutorial](https://www.aem.live/developer/tutorial.md)
- [Anatomy of a Project](https://www.aem.live/developer/anatomy-of-a-project.md)
- [Block Collection](https://www.aem.live/developer/block-collection.md)
- [Spreadsheets](https://www.aem.live/developer/spreadsheets.md)
- [Indexing](https://www.aem.live/developer/indexing.md)
- [Web Performance](https://www.aem.live/developer/keeping-it-100.md)
- [Markup - Sections](https://www.aem.live/developer/markup-sections-blocks.md)
- [Favicon](https://www.aem.live/developer/favicon.md)
- [Custom Headers](https://www.aem.live/docs/custom-headers.md)
- [Best Practices for Developers](https://www.aem.live/docs/dev-collab-and-good-practices.md)
- [Where to Author](https://www.aem.live/docs/authoring-guide.md)
- [Authoring](https://www.aem.live/docs/authoring.md)
- [Authoring with AEM](https://www.aem.live/docs/aem-authoring.md)
- [Bulk Metadata](https://www.aem.live/docs/bulk-metadata.md)
- [Placeholders](https://www.aem.live/docs/placeholders.md)
- [Sitemap](https://www.aem.live/developer/sitemap.md)
- [SharePoint Setup](https://www.aem.live/docs/setup-customer-sharepoint.md)
- [Go Live Checklist](https://www.aem.live/docs/go-live-checklist.md)
- [Push Invalidation](https://www.aem.live/docs/setup-byo-cdn-push-invalidation.md)
- [Cloudflare Worker Setup](https://www.aem.live/docs/byo-cdn-cloudflare-worker-setup.md)
- [Akamai Setup](https://www.aem.live/docs/byo-cdn-akamai-setup.md)
- [Fastly Setup](https://www.aem.live/docs/byo-cdn-fastly-setup.md)
- [Redirects](https://www.aem.live/docs/redirects.md)
- [Audit Log](https://www.aem.live/docs/auditlog.md)
- [Using Sidekick](https://www.aem.live/docs/sidekick.md)
- [Sidekick Security](https://www.aem.live/docs/sidekick-security.md)
- [Sidekick for Developers](https://www.aem.live/developer/sidekick-development.md)
- [Sidekick Library](https://www.aem.live/docs/sidekick-library.md)
- [FAQ](https://www.aem.live/docs/faq.md)

## API

- [Admin API](https://www.aem.live/docs/admin.html)
- [aem CLI Reference](https://www.aem.live/developer/cli-reference.md)

## Additional Tools

- [Sidekick Chrome Extension](https://chromewebstore.google.com/detail/aem-sidekick/igkmdomcgoebiipaifhmpfjhbjccggml)
- [Github Bot](https://github.com/apps/aem-code-sync)
- [AEM Tools](https://tools.aem.live/)
- [AEM Labs](https://labs.aem.live/)
- [AEM Status](https://status.adobe.com/products/503489)
