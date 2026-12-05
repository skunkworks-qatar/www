# Skunkworks Qatar

The corporate homepage for [skunkworksqatar.com](https://skunkworksqatar.com/) introduces the Qatar team, business solutions, services and ways to get in touch. Products, prices and purchases belong in the separate Qatar Shopify store. The homepage contains no product catalogue, order forms, quantity controls or price calculations.

Serve the repository root with `python3 -m http.server 8000`. Published pages need no server-side rendering, remote fonts or third-party scripts. The existing local photograph and approved inverse logo are preserved. The Qatar regional skin is applied in `assets/site.css` after the vendored brand resources.

## Arabic and English

The default home page, `index.html`, is professional Arabic for Qatar (`ar-QA`, right-to-left). English is at `en/index.html` (`en-QA`, left-to-right). Both contain complete company content and working contact, enquiry and language links without JavaScript. The language control uses the native labels **العربية** and **English**. Explicit language and theme choices are remembered when browser storage is available; a first visit follows Arabic and the operating system's colour preference.

Edit Qatar destinations and translations in `src/content.mjs`, and the common page structure in `src/render.mjs`. Run `npm run build` to regenerate both pages. Commit generated pages with source changes. `npm run build:check` verifies published HTML matches the source without rewriting it. Generation uses only Node built-ins.

## Qatar navigation and commerce

Header, drawer and footer use the same Qatar destinations: About, Solutions, Services, Contact and Qatar store; the footer also links to How we work. Academy is a first-class native disclosure in the main navigation and mobile drawer, with a dedicated footer group. Its six allowlisted canonical destinations are the Academy home, course catalogue, learning paths, training schedule, labs and learner portal. The public Academy links were checked on 5 December 2026; the portal performs its own sign-in. This is cross-site navigation, not shared authentication, learner-data transfer or a guarantee of local training availability. The disclosure works without JavaScript; desktop Escape and outside-click dismissal enhance it, while the mobile drawer retains native focus handling. The native mobile drawer supports keyboard operation, Escape, explicit close and focus return. Phone numbers, email addresses and Latin names retain left-to-right direction within Arabic content. The old `#products` anchor leads to the store section for incoming links.

The active store destination is **https://store.skunkworksqatar.com/**. `commerce.ready` is **true** following verification on 3 December 2026 at 20:32 SAST (18:32 UTC). Public DNS resolves the `store` CNAME to `shops.myshopify.com`; Shopify reports this exact host as the Qatar store's primary domain with SSL enabled. The storefront, `/collections/all` and `/policies/privacy-policy` return HTTPS 200 responses with the expected Qatar content and new-host canonical URLs. The previous `shop.skunkworksqatar.com` root and an existing product URL return HTTP 301 redirects to the corresponding paths on the new host, which return HTTPS 200.

Header, mobile menu, store call to action and footer now link directly to the active Qatar store. The footer also links to its catalogue and specifically labelled **Store privacy policy**. The previous `shop` host is not linked from either generated homepage. If domain readiness regresses, set `commerce.ready` to false and rebuild both pages: Store will open the local section with the pending message and Doha enquiry link.

Before enabling or re-enabling `commerce.ready`:

1. Connect the `store` subdomain to the existing Qatar Shopify account through its authorised DNS provider and Shopify Domains settings.
2. Verify working DNS and HTTPS, the Qatar store identity, product browsing and its published privacy policy at the new host.
3. Set the new host as Shopify primary, keep the previous host redirecting, and verify a representative product path redirects correctly.
4. Change the readiness flag, regenerate both pages and run the checks. The ready state enables the store, catalogue and specifically labelled **Store privacy policy** links; it does not assert a privacy policy for this separate corporate website.

No DNS, Shopify product, pricing, checkout or theme change is made by this codebase. WhatsApp links open a draft or conversation for the visitor to review and send; the website sends no message itself. The site adds no analytics, tracking scripts or remote fonts.

## Brand sources

- Local tokens, components, cards and the feature photograph: [Skunkworks Design System 1.0.0 at 2dfed7b](https://github.com/skunkworks-africa/brand/tree/2dfed7baeec8ff34a3585647a6189e3624606c5c). Load tokens first. Current brand release and navigation guidance were rechecked at `821efe77731e5bd8af88afbb2aa7f8269155ef4d`; the documented release remains 1.0.0.
- Navigation: [approved inverse master](https://github.com/skunkworks-africa/www/blob/9bd6ef6093472a6b3aa6b559731b64eb2f9c8018/assets/logo-white.svg) on the shared Ink Navy navigation surface, with original proportions and clear space from the [logo guidance](https://brand.skunkworks.africa/logos/).
- Responsive shell: [navigation guidance](https://brand.skunkworks.africa/navigation/) with Qatar destinations, language choice, theme control and native mobile drawer. The grouped footer adapts the brand structure for Qatar. Both languages and themes follow the [accessibility guidance](https://brand.skunkworks.africa/accessibility/).

- Qatar market accent: Qatar maroon (`#8A1538`) is confined to small decorative borders and rules. White content surfaces, Ink Navy shells, Skunk Blue actions and the neutral light/dark semantic roles remain the shared Skunkworks identity. The original hero photograph uses its intrinsic aspect ratio on desktop and mobile. The storefront's dedicated navigation menu mirrors the corporate site's five English destinations, while retaining native catalogue, account, cart and store-contact functionality.

## Checks

With Node 22+ and Python 3, run `npm ci`, `npx playwright install --with-deps chromium`, then `npm test`. The pretest hook verifies the generated pages.

The browser suite checks company content, absence of the old catalogue and prices, Qatar and explicitly allowlisted Academy destinations, pending and ready store rendering, language preferences, theme preferences, blocked storage, no-JavaScript operation, mobile keyboard navigation, four viewport sizes in both themes, automated accessibility and 200% text sizing. WhatsApp navigation is intercepted during tests; no messages are sent. Desktop/mobile previews are saved to `test-results/` and the GitHub workflow runs the same suite on pushes and pull requests.
