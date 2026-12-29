# Modern Standards

🚀 Production-readiness checklist for modern web applications.

---

If you're missing answers to questions like:

- What should be done before deploying a web application?
- Have I checked everything before showing the application to the world?
- What is important from the perspective of a commercial application?
- What should every application have?

---

## Table of Contents

<!-- To build TOC run: npx markdown-toc -i README.md -->

<!-- toc -->

- [What Every Modern Website Needs](#what-every-modern-website-needs)
- [Frontend (UI)](#frontend-ui)
  - [State Management](#state-management)
  - [Concurrent Requests](#concurrent-requests)
  - [HTTP Request Retry](#http-request-retry)
  - [Response Caching](#response-caching)
  - [Critical Path for Application Loading](#critical-path-for-application-loading)
  - [Images & Video](#images--video)
  - [Component Optimization](#component-optimization)
  - [Native HTML First](#native-html-first)
  - [Loader](#loader)
  - [Test Navigation: "Back" Button in the Browser for SPA Applications](#test-navigation-back-button-in-the-browser-for-spa-applications)
  - [Client-side Storage](#client-side-storage)
  - [Dark & Light Mode](#dark--light-mode)
  - [Mobile](#mobile)
  - [Search & Command Palette](#search--command-palette)
  - [Tools](#tools)
- [Forms](#forms)
  - [Markup](#markup)
  - [Labels & Help Text](#labels--help-text)
  - [Autofill & Mobile Keyboards](#autofill--mobile-keyboards)
  - [Validation](#validation)
  - [Sign-in & Payment Fields](#sign-in--payment-fields)
  - [Names & Addresses](#names--addresses)
  - [Delivery & Consent](#delivery--consent)
- [Feature Flags](#feature-flags)
- [Accessibility (a11y)](#accessibility-a11y)
  - [WCAG 2.1 Compliance](#wcag-21-compliance)
  - [Keyboard Navigation](#keyboard-navigation)
  - [Screen Readers](#screen-readers)
  - [Color Contrast](#color-contrast)
  - [Tools](#tools-1)
- [SEO](#seo)
  - [Meta Tags](#meta-tags)
  - [Indexability](#indexability)
  - [Favicons](#favicons)
  - [Structured Data](#structured-data)
  - [Sitemap & robots.txt](#sitemap--robotstxt)
  - [RSS Feed](#rss-feed)
  - [Core Web Vitals](#core-web-vitals)
  - [Tools](#tools-2)
- [Progressive Web App (PWA)](#progressive-web-app-pwa)
- [Internationalization (i18n)](#internationalization-i18n)
  - [Multi-language Support](#multi-language-support)
  - [RTL Layout Support](#rtl-layout-support)
  - [Date, Number & Currency Formatting](#date-number--currency-formatting)
  - [Translation Workflow](#translation-workflow)
- [Backend](#backend)
  - [Local Resources](#local-resources)
  - [Log Management](#log-management)
  - [SSR (Server-Side Rendering)](#ssr-server-side-rendering)
  - [API Design](#api-design)
    - [REST Conventions](#rest-conventions)
    - [API Documentation](#api-documentation)
    - [Rate Limiting](#rate-limiting)
    - [Request Validation](#request-validation)
  - [Database](#database)
    - [Migrations](#migrations)
    - [Connection Pooling](#connection-pooling)
    - [Backups & Restore](#backups--restore)
    - [ORM](#orm)
  - [Tools](#tools-3)
- [Error Handling](#error-handling)
  - [User Input Data](#user-input-data)
  - [Error Page](#error-page)
  - [HTTP Errors: Following the REST Convention](#http-errors-following-the-rest-convention)
  - [HTTP Errors: Defined by the Back-end](#http-errors-defined-by-the-back-end)
  - [HTTP Errors: Malformed Responses](#http-errors-malformed-responses)
- [Security](#security)
  - [OWASP Top 10](#owasp-top-10)
  - [Content Security Policy (CSP)](#content-security-policy-csp)
  - [Security Headers](#security-headers)
  - [Analytics & Consent](#analytics--consent)
  - [HTTPS](#https)
  - [Authentication & Authorization](#authentication--authorization)
  - [Cookies & Session](#cookies--session)
  - [Secrets Management](#secrets-management)
  - [Dependency Auditing](#dependency-auditing)
- [Privacy](#privacy)
  - [Data Minimization](#data-minimization)
  - [Permissions](#permissions)
  - [Notifications](#notifications)
  - [Third-party Embeds](#third-party-embeds)
  - [User Data Control](#user-data-control)
- [Tests](#tests)
  - [Offline Connection Tests](#offline-connection-tests)
  - [Performance Tests](#performance-tests)
  - [Tools](#tools-4)
- [Infrastructure](#infrastructure)
  - [Pipelines](#pipelines)
  - [Monitoring & Alerting](#monitoring--alerting)
    - [Error Tracking](#error-tracking)
    - [Real User Monitoring (RUM)](#real-user-monitoring-rum)
    - [Application Performance Monitoring (APM)](#application-performance-monitoring-apm)
    - [Uptime Monitoring](#uptime-monitoring)
    - [Alerting Rules](#alerting-rules)
  - [Test Application Rollback Deployment](#test-application-rollback-deployment)
  - [Release Process](#release-process)
  - [Deployment Verification](#deployment-verification)
- [Codebase (Technical)](#codebase-technical)
  - [Bootstrap Process](#bootstrap-process)
  - [Modules](#modules)
  - [One Place for All Custom Error Types](#one-place-for-all-custom-error-types)
  - [Configuration](#configuration)
  - [Component Events](#component-events)
- [Tools](#tools-5)
  - [Husky](#husky)
  - [Lint-staged](#lint-staged)
  - [Prettier](#prettier)
  - [TypeScript](#typescript)
  - [ESLint](#eslint)
  - [Utilities](#utilities)
  - [HTTP Request](#http-request)
  - [Changelog](#changelog)
  - [Modern Web Guidance](#modern-web-guidance)
- [Developer Experience (DX)](#developer-experience-dx)
  - [EditorConfig](#editorconfig)
  - [Monorepo](#monorepo)
  - [Dev Containers](#dev-containers)
  - [Documentation](#documentation)
  - [Screenshots & Banner](#screenshots--banner)
  - [Dependency Updates](#dependency-updates)
- [Services](#services)
  - [Sourcegraph](#sourcegraph)
  - [SonarQube](#sonarqube)
  - [GitHub](#github)

<!-- tocstop -->

---

## What Every Modern Website Needs

Beyond the technical stuff, there are a few things every site shown to users in Europe should have. In plain language:

- **Privacy Policy** — what data you collect, why, and how to delete it. One page, linked from the footer.
- **Cookie banner** — if you use analytics, ads, or any third-party tracking. Users must be able to **reject** as easily as accept. Don't load the tracking scripts until they click accept.
- **Contact info** — visible email/address. In Germany & Austria this is required ("Impressum") on every page.
- **Terms of Service** — if users sign up, pay, or upload content.
- **Accessibility** — keyboard navigation works, focus is visible, the HTML is semantic, contrast is readable, screen readers can parse the page. From mid-2025 it's legally required for most B2C sites in the EU.
- **HTTPS everywhere** — no exceptions.
- **A way to delete the account** — if users can register, they must be able to leave.

And the technical baseline. Each item links to its detailed checklist below:

- **Dark & light mode** - follows the system setting, with a manual switch. See [Dark & Light Mode](#dark--light-mode).
- **Favicon + a dedicated Apple icon** - a raster favicon for browsers and Google, and `apple-touch-icon.png` for Apple devices. See [Favicons](#favicons).
- **Its own app icon** - one mark used as the favicon, in the top bar before the app name, and in every notification the app shows. See [Favicons](#favicons) and [Notifications](#notifications).
- **Search under `Cmd+K` / `Ctrl+K`** - only if the site needs a search at all. See [Search & Command Palette](#search--command-palette).
- **Open Graph** - so a shared link shows a title, a description and an image. See [Meta Tags](#meta-tags).
- **JSON-LD** - tells search engines what the page is about. See [Structured Data](#structured-data).
- **`sitemap.xml` and `robots.txt`** - what to index and what to skip. See [Sitemap & robots.txt](#sitemap--robotstxt).
- **`rss.xml`** - only if you publish content over time. See [RSS Feed](#rss-feed).
- **RUM (Real User Monitoring)** - above all: performance data from real users, not just Lighthouse run on a developer's MacBook. See [Real User Monitoring (RUM)](#real-user-monitoring-rum).

💡 Tools that handle most of this for you:

- Cookie banners: [orestbida/cookieconsent](https://github.com/orestbida/cookieconsent) (free, open source), [Cookiebot](https://www.cookiebot.com/), [iubenda](https://www.iubenda.com/) (paid, also generate policies).
- Privacy-friendly analytics (no banner needed if configured right): [Plausible](https://plausible.io/), [Umami](https://umami.is/), [Fathom](https://usefathom.com/).
- Privacy policy generators: [iubenda](https://www.iubenda.com/), [TermsFeed](https://www.termsfeed.com/), [Termly](https://termly.io/).
- Payments with VAT handled for you: [Paddle](https://www.paddle.com/), [Lemon Squeezy](https://www.lemonsqueezy.com/), [Stripe Tax](https://stripe.com/tax).
- Accessibility checks: [axe DevTools](https://www.deque.com/axe/devtools/), [Lighthouse](https://developer.chrome.com/docs/lighthouse/), [Pa11y](https://pa11y.org/).

---

## Frontend (UI)

### State Management

- [Zustand](https://zustand.docs.pmnd.rs/) — lightweight, minimal boilerplate, no providers needed
- [Jotai](https://jotai.org/) — atomic state management, great for fine-grained reactivity
- **URL as state** — use search params (`useSearchParams`) for state that should be shareable or bookmarkable (filters, pagination, tabs)
- ~~[Redux](https://redux.js.org/)~~ ❌ — excessive boilerplate (actions, reducers, selectors, middleware) for most applications. Modern alternatives achieve the same result with a fraction of the code.

### Concurrent Requests

- Define the maximum number of simultaneous requests.
- Use request queuing or throttling to avoid overwhelming the server.
- Consider using `Promise.allSettled()` to handle multiple independent requests
  gracefully — it ensures all promises complete regardless of individual failures.

### HTTP Request Retry

Verify:

- Is there a retry mechanism for failed HTTP requests?
- Is the retry limited to idempotent requests (GET, PUT, DELETE) to avoid duplicating side effects?
- Is there a maximum number of retries to prevent infinite loops?
- Is exponential backoff used between retries to avoid server overload?
- Does every request have a **timeout**? `fetch` has none by default — a hung connection blocks the UI forever, and no retry policy saves you from a request that never settles.
  - `fetch(url, { signal: AbortSignal.timeout(10_000) })`

💡 TIP:

- TanStack Query has built-in retry support with configurable backoff
- For manual implementation, consider:
  - [npm/p-retry](https://www.npmjs.com/package/p-retry)
  - [npm/axios-retry](https://www.npmjs.com/package/axios-retry)

### Response Caching

Verify:

- Is there a caching strategy for HTTP responses?
- Is there a way for the user to clear the cache (e.g., a button in settings)?
- Is cache invalidation properly handled when data changes?
- Is the cache retention time (TTL) defined and appropriate for the data type?

💡 TIP:

- TanStack Query provides built-in caching with configurable `staleTime` and `gcTime`
- Consider using `Cache-Control` HTTP headers for browser-level caching
- For offline support, consider [npm/idb-keyval](https://www.npmjs.com/package/idb-keyval) for IndexedDB-based storage

### Critical Path for Application Loading

Verify:

- Are critical CSS styles inlined in the HTML `<head>` to avoid render-blocking?
- Are non-critical scripts loaded with `defer` or `async` attributes?
- Is code splitting implemented to load only the necessary code for the initial route?
- Are fonts preloaded using `<link rel="preload">`?
  - Only the one or two used above the fold, with `as="font"` and `crossorigin`. Preloading every font delays everything else.
- Is `<link rel="preconnect">` set for the few third-party origins needed early (API, font host)?
- Is the CSS free of `@import`? Each one is discovered only after the previous file downloads, so stylesheets load one after another instead of in parallel.
- Are third-party scripts loaded with `defer`, and self-hosted where the license allows it?

💡 TIP:

- Use Lighthouse to audit and measure the critical rendering path
- Lazy-load routes and heavy components with `React.lazy()` and `Suspense`
- Minimize the number of render-blocking resources

### Images & Video

Images are usually the heaviest thing on the page and the usual LCP element.

Verify:

- Is the LCP image (the hero) an `<img>` **in the HTML**, with `fetchpriority="high"`? An image mounted by JavaScript or set as a CSS background is discovered late.
  - If it must be a CSS background, preload it: `<link rel="preload" as="image" fetchpriority="high">`.
  - `fetchpriority="high"` on one image, not on ten - when everything is a priority, nothing is.
- Is the LCP image **not** lazy-loaded? `loading="lazy"` on the hero is the most common self-inflicted LCP regression.
- Do all images below the fold have `loading="lazy"`?
- Does every `<img>` and `<video>` have `width` and `height` attributes? The browser reserves the space before the file arrives - no layout shift (CLS).
- Are responsive images served with `srcset` **and** `sizes`? Without `sizes` the browser assumes the image is as wide as the viewport and downloads the biggest file.
- Are modern formats served (AVIF, WebP) through `<picture>` or the image CDN, with a JPEG/PNG fallback?
- Is every image resized and compressed before it ships? A 5 MB photo straight from a camera or an AI generator does not belong on a page - a hero image usually fits in 200 KB.
- Video: is there a `poster`, `preload="none"` when it is not the main content, and no autoplay of a large file without the user asking?

💡 TIP:

- Find the LCP element: DevTools → Performance → "LCP" marker, or the `web-vitals/attribution` build in production.
- Frameworks do most of this when you use their component: [`next/image`](https://nextjs.org/docs/app/api-reference/components/image), [Astro `<Image />`](https://docs.astro.build/en/guides/images/).
- Reference: [Modern Web Guidance - performance](https://github.com/GoogleChrome/modern-web-guidance), <https://web.dev/articles/optimize-lcp>

### Component Optimization

- Load only what is visible, e.g., images, lists.
  - [Tech] Intersection Observer API
- Cancel HTTP requests if they are no longer needed for the component.
  - [Tech] AbortController

### Native HTML First

Before reaching for a component library, check whether the browser already ships the widget - with focus handling, keyboard support and accessibility included.

Verify:

- Modal dialogs: native `<dialog>` opened with `showModal()`, closed with `<form method="dialog">`? See [Keyboard Navigation](#keyboard-navigation).
- Tooltips, menus and other non-modal overlays: the [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) (`popover` + `popovertarget`)? It gives light dismiss, `Esc` and the top layer with no JavaScript and no `z-index` fights.
- Expandable sections: `<details>` / `<summary>` instead of a hand-made accordion?
- Search and filter controls wrapped in `<search>` instead of `<div role="search">`?
- When a drawer or a custom overlay is open, is the rest of the page marked `inert`?
- Does the viewport meta tag allow zooming? `user-scalable=no` and `maximum-scale=1` lock out users who need to enlarge the page.
- Are event handlers attached with `addEventListener()`, not `onclick="..."` attributes? Inline handlers also force `'unsafe-inline'` into the CSP.
- Are runtime values passed to CSS through custom properties (`el.style.setProperty('--progress', value)`) instead of writing visual styles inline?

💡 TIP:

- Check support before relying on a newer feature: [Baseline](https://web.dev/baseline) "Widely available" means it has worked in all major browsers for 30 months.
- Reference: [Modern Web Guidance - html](https://github.com/GoogleChrome/modern-web-guidance)

### Loader

Verify:

- Is a loading indicator displayed during data fetching or page transitions?
- Is a skeleton screen used for content areas to improve perceived performance?
- Is there a minimum display time for loaders to prevent flickering?
- Are error and empty states handled when loading completes?

💡 TIP:

- Use skeleton screens instead of spinners for better perceived performance
- Consider [npm/react-content-loader](https://www.npmjs.com/package/react-content-loader) for SVG-based skeleton placeholders

### Test Navigation: "Back" Button in the Browser for SPA Applications

Verify:

- Does the "Back" button navigate to the previous route correctly?
- Is the scroll position restored when navigating back?
- Are form inputs preserved when navigating back (or intentionally cleared)?
- Does deep linking work — can users share or bookmark a URL and land on the correct view?

💡 TIP:

- Test navigation flows manually: navigate forward several pages, then use the "Back" button to verify correct behavior at each step
- Watch for unintended re-fetching or state loss on back navigation

### Client-side Storage

Verify:

- Is each storage key **namespaced with a prefix** (`myapp:token`, `myapp:settings`)? Several apps can share one origin on a hosting domain.
- Is everything read from storage **sanitized**? Treat it as untrusted input — the user, an old release, or another tab could have written anything there.
- Do you use the right store for the data?
  - `localStorage` — small strings, ~5 MB, synchronous. It **cannot hold blobs**.
  - `IndexedDB` — files, images, large structured data. Much bigger quota.
- Do writes survive a full quota? `localStorage.setItem` throws when the disk is full — an unhandled throw here can break the whole app.
- Have you asked for **persistent storage** (`navigator.storage.persist()`) if losing the data would ruin the session?
- Do you warn the user before the quota runs out (`navigator.storage.estimate()`), and offer a way to free space?
- If a "clear everything" action exists, does it clear **every** store — `localStorage`, `IndexedDB`, caches — and not just the visible list?

⚠️ WARNING: Restoring saved state on startup and writing new state can **race**. If a restore runs asynchronously while an import writes the same array, the write persists a half-restored snapshot and the rest is lost for good. Await the restore before any code path that saves.

💡 TIP:

- Orphaned records are the usual bug: metadata in `localStorage` and blobs in `IndexedDB` get out of sync when only one of them fails. Reconcile the two on startup.
- Fire-and-forget writes (`void save(...)`) can land _after_ a "clear all", repopulating a store the user just emptied. Track the pending promise and await it before clearing.

### Dark & Light Mode

Verify:

- Does the site follow the system setting (`prefers-color-scheme`) by default?
- Can the user override it - light / dark / system - and is the choice remembered?
- Is the theme applied **before the first paint**?
  - Reading the saved choice in a framework effect is too late: the page renders light, then flips to dark. A small inline script in `<head>` that sets an attribute on `<html>` avoids the flash.
- Is `color-scheme` declared - `<meta name="color-scheme" content="light dark">` or `color-scheme: light dark` in CSS?
  - Without it the browser's own UI stays light inside a dark page: form controls, scrollbars, the default canvas color.
- Are colors defined as tokens (CSS custom properties) instead of being hardcoded in components? A hardcoded `#fff` is the usual reason one widget ignores the theme.
- Is contrast verified in **both** themes? Dark themes typically fail on muted text, borders and disabled states.
- Do images, logos, charts, embeds and code highlighting adapt? A transparent PNG logo with dark lettering disappears on a dark background.
- Does `<meta name="theme-color">` have a value for each scheme (`media="(prefers-color-scheme: dark)"`), so the mobile browser bar matches the page?
- When "system" is selected, does the page react live to the OS switching at sunset, without a reload?
- If a section forces its own scheme (a dark footer on a light page, `color-scheme: dark`), are the `light-dark()` tokens **re-declared on that element**?
  - A custom property holding `light-dark()` is resolved where it is declared, and children inherit the already-computed color - so the dark section keeps the light values unless it assigns the tokens again.
- Do custom scrollbar colors (`scrollbar-color`) come from theme tokens, with `::-webkit-scrollbar` rules kept only inside `@supports not (scrollbar-color: auto)`?

💡 TIP:

- [`light-dark()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/light-dark) keeps both values in one declaration - `color: light-dark(#111, #eee)` - instead of duplicating every rule inside a media query.
  - It is Baseline since 2024. If older browsers matter, set the tokens in a `prefers-color-scheme` media query first and override them inside `@supports (color: light-dark(#000, #fff))`.
  - Do not register such tokens with `@property` - a registered custom property is computed at declaration and stops following the scheme.
- Test without touching the OS setting: DevTools → Rendering → "Emulate CSS media feature `prefers-color-scheme`", or Playwright's `colorScheme: 'dark'`.
- Run the automated accessibility checks once per theme - a contrast bug in the dark theme is invisible to a run that only loads the light one.

### Mobile

Verify:

- Has the site been opened on a **real phone**, not only in the DevTools device mode?
- Is every phone number a `<a href="tel:+48123456789">` link and every e-mail a `mailto:` link, so one tap starts the call or the message?
- Can the main buttons and links be hit with one thumb? WCAG 2.2 (AA) asks for targets of at least 24×24 CSS px or enough spacing around them; 44×44 is more comfortable.
- Does the page fit a 320 px wide screen without scrolling sideways?

### Search & Command Palette

Not every site needs a search. If yours does, users expect it under the same shortcut as everywhere else.

Verify:

- Does `Cmd+K` (macOS) / `Ctrl+K` (Windows, Linux) open the search from any page?
  - Handle both `event.metaKey` and `event.ctrlKey`, and call `preventDefault()` - browsers bind `Ctrl+K` to their own search field.
- Is the shortcut **discoverable** - a visible search button with a `⌘K` / `Ctrl K` hint? A shortcut nobody knows about does not exist, and touch users have no keyboard at all.
- Does the shortcut stay out of the way where `Cmd+K` already means something else - "insert link" in a rich text editor?
- Can the whole flow be done from the keyboard: arrows move through results, `Enter` opens one, `Esc` closes the palette and returns focus to where it was?
- Is it built on the combobox pattern (`role="combobox"`, `aria-expanded`, `aria-activedescendant`) inside a native `<dialog>`, with the number of results announced to screen readers?
- Are the empty, loading and "no results" states handled?
- Is the index built at deploy time when the content is static? A search that needs no backend cannot go down.

💡 TIP:

- Palette components: [npm/cmdk](https://www.npmjs.com/package/cmdk), [kbar](https://kbar.vercel.app/).
- Search engines: [Pagefind](https://pagefind.app/) (static index, no server), [Fuse.js](https://www.fusejs.io/) (fuzzy search over a small in-memory list), [Algolia DocSearch](https://docsearch.algolia.com/) (hosted, for documentation).
- Reference: <https://www.w3.org/WAI/ARIA/apg/patterns/combobox/>

---

### Tools

- [React](https://react.dev/)
- [Storybook](https://storybook.js.org/)
- [React Hook Form](https://react-hook-form.com/) — performant, flexible form library with minimal re-renders
- ~~[Formik](https://formik.org/)~~ ❌ — largely unmaintained, causes excessive re-renders on every keystroke, and has a larger bundle size compared to React Hook Form

---

## Forms

A form is where users give you their data and their money. Most of what follows is plain HTML attributes - no library needed.

### Markup

Verify:

- Is every form a real `<form>` with a `<button type="submit">`, so `Enter` submits it and password managers recognize it?
- Does every control have a `name` attribute? Without it the field is missing from the submitted data and from autofill.
- Does every `<button>` inside a form have an explicit `type`? The default is `submit`, so a forgotten "Cancel" button submits the form.
- Is the right control used for the number of options?
  - 2-5 exclusive options: radio buttons. 6 or more: `<select>`. A long or dynamic list: `<input list>` with `<datalist>`. Several at once: checkboxes.
- Are related controls grouped with `<fieldset>` and `<legend>`?
- Does the submit button say what it does ("Save changes", "Pay 49.00 EUR"), not "Submit" or "OK"?
- Does the form still submit when JavaScript fails to load?

### Labels & Help Text

Verify:

- Does every field have a **visible** `<label>` connected with `for` / `id`? A `placeholder` is not a label - it disappears on the first keystroke.
- Is the label placed above the field, closer to its own field than to the previous one?
- Is help text and the error message linked to the field with `aria-describedby`?
- Is it clear which fields are required - in text, not only by color or an asterisk nobody explained?
- Is the layout a single column? Two columns break the scanning order and hide fields on mobile.

### Autofill & Mobile Keyboards

Verify:

- Does every personal data field have an `autocomplete` token (`email`, `tel`, `name`, `street-address`, `postal-code`, `one-time-code`)?
  - Never `autocomplete="off"` on sign-in, contact or address fields - it only fights the password manager.
- Does `inputmode` bring up the right on-screen keyboard (`numeric` for a PIN, `decimal` for an amount, `email`, `tel`)?
- Does `enterkeyhint` label the Enter key (`search`, `send`, `next`, `done`)?
- Are `autocorrect="off"`, `autocapitalize="none"` and `spellcheck="false"` set on identifiers - usernames, e-mails, URLs, codes?
- Is the font size of inputs at least `1rem` (16 px)? Below that, iOS Safari zooms the page on focus.
- Are card numbers, phone numbers and postal codes **not** `type="number"`? That type drops leading zeros, adds spinner arrows and changes the value on scroll. Use `type="text"` with `inputmode="numeric"`.
- Is a long number one field, not four boxes? Split fields break paste and autofill.

### Validation

Verify:

- Are the native constraints used first - `required`, `minlength`, `maxlength`, `pattern`, `type="email"` - with `setCustomValidity()` for custom messages?
- Do errors appear when the user **leaves** the field (`blur`), not while they are still typing? An "invalid e-mail" shown after the first letter is noise.
  - CSS `:user-invalid` does this for free: unlike `:invalid`, it matches only after the user interacted with the field.
- Is the submit button **enabled** before submission? A disabled button gives no hint about what is wrong and cannot be focused by keyboard.
  - Disable it only after a valid submit, to block a double click.
- On a failed submit, does focus move to the error summary or the first invalid field, and is the error announced (`aria-live` or `role="alert"`)?
- Is every error shown with text or an icon, not only a red border?
- Is everything validated again on the server? Client-side validation is a convenience, not a protection.
- In a multi-step form: is progress visible, and can the user go back without losing data?

### Sign-in & Payment Fields

Verify:

- Does the sign-up form use `autocomplete="new-password"` and the sign-in form `autocomplete="current-password"` with `autocomplete="username"`? This is how password managers tell the two apart.
- Can the user **paste** into the password field? Blocking paste blocks password managers.
- Is there a "show password" toggle that exposes its state with `aria-pressed`?
- Do payment fields use `cc-name`, `cc-number`, `cc-exp`, `cc-csc`?
- Does the pay button show the exact amount?
- Is sensitive form data kept out of analytics events?

### Names & Addresses

Verify:

- Is the name a single field? "First name" / "Last name" does not fit many of the world's names.
- Are non-Latin characters, apostrophes, hyphens and spaces accepted in names?
- Is the postal code optional when the form accepts international addresses? Not every country has one.
- For multi-country addresses: is the street address a `<textarea>` with `autocomplete="street-address"`, instead of a rigid "street / number / flat" split?

### Delivery & Consent

Verify:

- Does a message sent through the **production** form really arrive? Send a test and open the inbox (and the spam folder) - a green "Sent!" only proves that the UI can show a green "Sent!".
- Does the success message appear only after the server confirmed the submission, and does a failed one show an error and keep what the user typed?
- Does the sending domain have SPF, DKIM and DMARC records? Without them the messages tend to land in spam.
- Does somebody find out when sending fails (a log, an alert, a copy saved in the database)?
- Is there a short privacy notice at the form: who receives the data, why, and a link to the privacy policy? [GDPR Art. 13](https://gdpr-info.eu/art-13-gdpr/) requires this information when the data is collected.
- Is there a consent checkbox where consent is the legal basis, e.g. for a newsletter or marketing?
  - It is unticked by default, separate for each purpose, and not required to send the message.
  - Answering an inquiry usually rests on another legal basis ([GDPR Art. 6](https://gdpr-info.eu/art-6-gdpr/)), so a plain contact form needs the notice, not necessarily a checkbox.

💡 TIP:

- [React Hook Form](https://react-hook-form.com/) keeps native validation attributes working, see [Tools](#tools).
- Test on a real phone: autofill, the on-screen keyboard and the zoom on focus do not show up in desktop DevTools.
- Reference: [Modern Web Guidance - forms](https://github.com/GoogleChrome/modern-web-guidance), <https://web.dev/learn/forms>

---

## Feature Flags

Verify:

- Can unfinished work ship to production **disabled**, instead of living on a long-running branch?
- Is there a single place that lists every flag and its default?
- Can a flag be toggled **without a rebuild** — a query parameter, cookie, or remote config — so it can be verified on the real deployment?
- Are unknown or stale flag names ignored gracefully? An old shared link must not break the app.
- Is flagged code **imported lazily** (dynamic `import()`), so a disabled feature ships no JavaScript to the browser at all?
- Is there a plan to **remove** the flag? Flags that outlive their feature become permanent dead branches.

💡 TIP:

- The cheapest useful setup: build-time defaults from env variables (`VITE_FF_*`, `NEXT_PUBLIC_FF_*`) plus a `?ff=name` / `?ff=-name` override for one visit.
- Verify the disabled path by inspecting the network tab — if the feature's chunk still downloads, the flag only hides the UI, it does not disable the feature.
- Hosted alternatives when flags need to change per user or without a deploy: [Unleash](https://www.getunleash.io/), [Flagsmith](https://flagsmith.com/), [PostHog](https://posthog.com/feature-flags), [LaunchDarkly](https://launchdarkly.com/).

---

## Accessibility (a11y)

### WCAG 2.1 Compliance

Verify:

- Does the application meet at least **WCAG 2.1 Level AA** compliance?
- Are all interactive elements (buttons, links, inputs) accessible?
- Are images and icons accompanied by meaningful `alt` text or `aria-label`?
- Are form fields associated with `<label>` elements?

💡 TIP:

- Reference: <https://www.w3.org/WAI/WCAG21/quickref/>
- Level A = minimum, Level AA = recommended for commercial apps, Level AAA = highest

### Keyboard Navigation

Verify:

- Can every interactive element be reached and operated using only the keyboard?
- Is the focus order logical and follows the visual layout?
- Is there a visible focus indicator (outline) on focused elements?
- Are keyboard traps avoided (user can always Tab away from an element)?
- Is a "Skip to main content" link provided for long navigation menus?
- Is the code free of positive `tabindex` values (`tabindex="1"` and up)? They pull the element out of the natural order and break it for everything else. Only `0` and `-1` are safe.
- Are click and touch targets at least **24×24 px** (WCAG 2.2, 2.5.8)? Aim for 48 px on controls that are used with a thumb.
- Is `touch-action: none` avoided on scrollable areas? Use `pan-x` / `pan-y` so the other axis still scrolls.
- Are custom controls built on hidden inputs still focusable?
  - A `<label for>` pointing at an `<input hidden>` is **unreachable by keyboard** — `hidden` removes the element from the tab order. Use a visually-hidden class (`.sr-only`) or a real `<button>` that forwards the click.
- Does every focusable control have a visible focus ring — including `<select>`, color inputs and buttons styled with `border: none`?
  - Grep for `:focus-visible` and compare the count against the number of interactive components.
- Do modal dialogs trap focus, return it to the opener on close, and mark the rest of the page as inert?
  - `role="dialog" aria-modal="true"` **promises** this behaviour but implements nothing. Native `<dialog>` + `showModal()` gives you all of it for free.

### Screen Readers

Verify:

- Is semantic HTML used (`<nav>`, `<main>`, `<article>`, `<aside>`, `<header>`, `<footer>`) instead of generic `<div>`s?
  - Is there one `<h1>` per page, with heading levels that do not skip (`h2` straight to `h4`)? Screen reader users navigate by jumping between headings.
  - Are actions real `<button>`s and navigation real `<a href>`s? A clickable `<div>` has no role, no focus and no keyboard support.
- Are ARIA roles and attributes used only when native HTML semantics are insufficient?
- Are dynamic content changes announced to screen readers (using `aria-live` regions)?
  - Counters, toasts, and loading states all qualify — a status that only changes visually is invisible to a screen reader (WCAG 4.1.3).
  - Keep live text meaningful: `"12 / 40"` is announced as "twelve slash forty". Say what it counts.
  - Beware of chatty regions: updating a `polite` region once per processed item queues hundreds of announcements.
- Are decorative elements hidden from screen readers (`aria-hidden="true"`)?
  - Check that `aria-hidden` is not left on an element you later reveal — it silences content that is visually shown.
- Do icon-only controls have an accessible name, not just a `title`?
  - `title` is ignored by most mobile screen readers and unreachable by keyboard. Pair it with `aria-label`.
- Is ARIA that only repeats the HTML removed? `<nav role="navigation">` and `<input required aria-required="true">` add noise, and a wrong role is worse than none.
- Is `aria-hidden="true"` kept off focusable elements and their ancestors? The user can still tab into something the screen reader says does not exist.
- When several controls look the same ("Edit", "Delete" in every row), does each have a distinct accessible name?
- Does every inline `<svg>` have either `aria-hidden="true"` (decorative) or `role="img"` with a `<title>` (informative)?
- Does every `<iframe>` have a `title` describing its content?
- Do data tables have a `<caption>` and `<th scope="col">` / `<th scope="row">`? And is `<table>` never used for layout?
- Do videos with speech have captions (`<track kind="captions">`)?
- Does the layout survive the user's settings: a larger default font size (sizes in `rem`, not `px`), `prefers-reduced-motion` and `forced-colors`?

### Color Contrast

Verify:

- Does text meet the minimum contrast ratio of **4.5:1** (normal text) or **3:1** (large text)?
- Do **UI boundaries** meet 3:1 against their background (input borders, toggles, focus rings)? WCAG 1.4.11 covers non-text contrast too.
- Is color not the only means of conveying information (e.g., error states also use icons or text)?
- If users can pick a theme or accent color, is the text color on top of it **computed**, not guessed?
- Is the resting state at least as readable as the hover state? It is easy to polish `:hover` and leave the default below AA.

⚠️ WARNING: Choosing black-or-white text by "perceived brightness" (`0.299R + 0.587G + 0.114B`) is a common shortcut that **fails badly**. Pure green scores 0.587 on that formula, so a naive threshold picks white text — a contrast of 1.29:1, effectively invisible. Use WCAG relative luminance (with sRGB gamma expansion) and pick whichever of the two candidates scores higher.

💡 TIP:

- Test contrast with <https://webaim.org/resources/contrastchecker/>
- Contrast math is pure logic — cover it with unit tests instead of eyeballing screenshots.

### Tools

- [axe-core](https://github.com/dequelabs/axe-core) — automated accessibility testing engine
- [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) — ESLint rules for accessibility in JSX
- [Lighthouse Accessibility Audit](https://developer.chrome.com/docs/lighthouse/accessibility/) — built into Chrome DevTools
- [NVDA](https://www.nvaccess.org/) (Windows) / VoiceOver (macOS) — screen readers for manual testing

---

## SEO

### Meta Tags

Verify:

- Does every page have a unique `<title>` and `<meta name="description">`?
  - Is the `<title>` long enough to fill the search result (aim for 50–60 characters)? A three-word title wastes the space.
- Are Open Graph tags set for social media sharing?
  - Required: `og:title`, `og:description`, `og:image`, `og:url`, `og:type`
  - Easy to forget, but visible to users: `og:site_name` (shown above the title on Facebook, LinkedIn and Discord — without it the card looks anonymous), `og:locale`, `og:image:alt` (read by screen readers instead of the image), `og:image:width` / `og:image:height` / `og:image:type`
- Are Twitter Card tags set?
  - `twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:image:alt`
- Is the `og:image` URL **absolute**, and does the file really have the dimensions you declared?
  - 1200×630 px is the safe size. Verify the actual file, not the tag — a mismatch means the crawler crops or drops it.
  - Keep the file at `public/og-image.png` (Next.js: `src/app/opengraph-image.png`), see [Screenshots & Banner](#screenshots--banner).
- Are the tags in the **server-rendered HTML**?
  - Social crawlers do not execute JavaScript. Tags injected by the client are invisible to them — check with `curl`, not DevTools.
- Is the `<html lang="...">` attribute set to the correct language?
- Is a canonical URL (`<link rel="canonical">`) defined to avoid duplicate content?
  - Does it point at the **production domain**, not at `localhost` or a preview address such as `*.vercel.app`? Check `og:url` and the sitemap too - they usually come from the same base URL variable.

💡 TIP:

- Official debuggers also force a **re-scrape** after you fix tags, which matters because both platforms cache previews for weeks: [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/), [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/).
  - X deprecated its Card Validator — there is no official equivalent any more.
- Third-party previewers show several platforms at once and need no login: [opengraph.to](https://www.opengraph.to/), [Open Graph Debugger](https://opengraphexamples.com/open-graph-debugger/), [opengraph.xyz](https://www.opengraph.xyz/).
- Check what a crawler actually receives: `curl -s -A "facebookexternalhit/1.1" https://example.com | grep 'og:'`

### Indexability

One forgotten line can keep the whole site out of search results, and nothing on the page looks broken.

Verify:

- Is the main content (headings, text, links) in the **HTML sent by the server** (SSR or static generation)?
  - Google renders JavaScript, but as a separate, later step. Many other crawlers, including those behind ChatGPT and Claude, do not run it at all and see an empty page.
- Is there no leftover `noindex` on production? Look in both places: `<meta name="robots">` in the HTML and the `X-Robots-Tag` response header.
- Does the page return status `200`, without a login wall or a bot challenge in front of it?

💡 TIP:

- Check the raw response, not DevTools: `curl -s https://example.com | grep -i 'noindex\|canonical'` and `curl -sI https://example.com | grep -i x-robots-tag`.
- See what Google sees: URL Inspection in [Google Search Console](https://search.google.com/search-console/).
- Reference: [JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics), [The rise of the AI crawler](https://vercel.com/blog/the-rise-of-the-ai-crawler)

### Favicons

Verify:

- Does the app have its **own** icon, never the framework's default (Vite, Next, Astro)?
  - Is that same icon the favicon **and** shown in the top bar right before the app name? One mark everywhere, so the tab, the header and the notifications are recognizably the same app.
- Is there a `.ico` or `.png` favicon — not only an SVG?
  - **Google Search does not display SVG favicons.** A site with only `favicon.svg` shows the default globe icon in search results.
- Does `/favicon.ico` exist at the site root? Browsers and crawlers request it even when you never declare it.
- Are the PNG sizes declared (`16x16`, `32x32`) and is `apple-touch-icon.png` (180×180) present for iOS home screens?
- Is the Apple icon a **dedicated** image, not the favicon scaled up? Apple devices use it for the home screen and for Safari's Favorites, where it is shown far larger than a tab icon.
  - Is the background **opaque**? iOS fills transparent pixels with black.
  - Are the corners square, with some padding around the mark? iOS applies its own rounded mask - pre-rounded corners end up doubled.
  - Is it declared (`<link rel="apple-touch-icon" href="/apple-touch-icon.png">`) **and** placed at the site root? Safari requests `/apple-touch-icon.png` even when the tag is missing.
  - Is the home screen label set with `<meta name="apple-mobile-web-app-title">`? Without it iOS truncates the full `<title>`.
- Does the icon stay legible at 16 px? Detail that looks good at 512 px turns to mush.
- Does the icon work on both a light and a dark tab bar? A dark mark on a transparent background disappears in dark mode.
  - An SVG favicon can switch colors itself with `@media (prefers-color-scheme: dark)` inside the file.
- Do the icon colors match the current brand palette? Icons are generated once and then silently drift when the palette changes.

💡 TIP:

- [RealFaviconGenerator](https://realfavicongenerator.net/) generates the whole set from one source image and checks an existing site for missing variants.

### Structured Data

Verify:

- Is JSON-LD structured data added for relevant content types (articles, products, events, FAQ)?
- Does the site describe itself, not only its content? `WebSite` plus `Organization` (or `Person`) on the home page applies to every site, even one with no articles.
- Is the JSON-LD in the **server-rendered HTML**, and does it match what the page visibly shows? Markup describing content the user cannot see is treated as spam.
- Does the structured data pass validation?

💡 TIP:

- Reference: <https://schema.org/>
- Validate at <https://validator.schema.org/>
- Test with [Google Rich Results Test](https://search.google.com/test/rich-results)

### Sitemap & robots.txt

Verify:

- Is a `sitemap.xml` generated and submitted to search engines (Google Search Console, Bing Webmaster Tools), and does the report there show it was read without errors?
  - Is it generated at build time from the real list of routes? A hand-written sitemap is out of date after the first new page.
  - Does it list only canonical, indexable, absolute URLs - no redirects, no `noindex` pages, no 404s?
- Is `robots.txt` configured to allow indexing of public pages and block private ones?
  - Does it point at the sitemap (`Sitemap: https://example.com/sitemap.xml`)?
  - Is there no leftover `Disallow: /` from the staging version?
  - Are AI bots handled on purpose? Search and training bots are separate: `OAI-SearchBot` decides whether the site appears in ChatGPT search answers, `GPTBot` collects training data. Blocking one does not block the other, see [OpenAI crawlers](https://developers.openai.com/api/docs/bots).
  - Does the CDN or firewall let those bots in as well? A "block AI bots" switch works regardless of `robots.txt`.
- Are non-production environments blocked from indexing (a login or `noindex`)?
  - Do not combine `noindex` with a `robots.txt` disallow: a crawler that may not open the page never sees the `noindex`, and the address can [still appear in results](https://developers.google.com/search/docs/crawling-indexing/block-indexing).

### RSS Feed

Only if the site publishes something over time - blog posts, a changelog, releases, podcast episodes.

Verify:

- Is there a feed at a stable URL (`/rss.xml` or `/feed.xml`)?
- Is it discoverable - `<link rel="alternate" type="application/rss+xml" title="..." href="/rss.xml">` in the `<head>` of every page?
- Are all URLs inside the feed **absolute** - links, images, enclosures? A feed is read outside your site, where relative paths point nowhere.
- Does each item have a stable `<guid>` and a valid `<pubDate>`? Changing a `guid` makes every reader show old posts as new.
- Does the feed carry the full content, or at least a meaningful summary - not just a title?
- Is it generated at build time from the same source as the pages, so the two cannot drift apart?
- Does the feed pass validation?

💡 TIP:

- Validate at <https://validator.w3.org/feed/>
- Use tools: [@astrojs/rss](https://docs.astro.build/en/recipes/rss/), [feed](https://github.com/jpmonette/feed) (RSS 2.0, Atom and JSON Feed from one definition)

### Core Web Vitals

Verify:

- **LCP (Largest Contentful Paint)** — is the main content visible within 2.5 seconds?
- **INP (Interaction to Next Paint)** — is the page responsive to user input within 200ms?
- **CLS (Cumulative Layout Shift)** — is the visual stability score below 0.1?

What usually fixes each one:

- **LCP** - see [Images & Video](#images--video) and [Critical Path for Application Loading](#critical-path-for-application-loading).
- **INP** - keep the main thread free:
  - Is any JavaScript task longer than 50 ms split up? Yield inside long loops with `await scheduler.yield()` (fall back to `setTimeout` where it is missing).
  - Does the UI respond first (show the spinner, close the menu) and compute afterwards?
  - Are `scroll`, `resize` and `input` handlers throttled or debounced?
  - Are DOM reads and writes batched? Reading `offsetHeight` right after changing a style, in a loop, forces a layout on every pass.
  - On long pages: do off-screen sections use `content-visibility: auto` together with `contain-intrinsic-size`? The browser skips rendering them until they scroll near. Not for above-the-fold content, and not worth it on a short page.
- **CLS** - `width` / `height` on media, space reserved for ads and embeds, and a font fallback with matching metrics (`size-adjust`).

💡 TIP:

- Measure with [PageSpeed Insights](https://pagespeed.web.dev/) or Lighthouse
- Monitor real-user data with [web-vitals](https://www.npmjs.com/package/web-vitals) library

⚠️ WARNING: The thresholds above are judged on **real users**, not on a lab run. A green Lighthouse score on your own machine does not mean the site passes - see [Real User Monitoring (RUM)](#real-user-monitoring-rum).

### Tools

- [Lighthouse](https://developer.chrome.com/docs/lighthouse/) — built-in Chrome audit tool
- [Google Search Console](https://search.google.com/search-console/) — monitor indexing and search performance
- [npm/next-seo](https://www.npmjs.com/package/next-seo) — SEO management for Next.js applications

---

## Progressive Web App (PWA)

Not every site needs to be installable — but if users would benefit from opening it like an app, it is a small amount of work for a large payoff.

Verify:

- Is there a `manifest.webmanifest` with `name`, `short_name`, `start_url`, `display`, `theme_color`, `background_color` and icons (192, 512, plus a `maskable` variant)?
- Does the app **start offline**? Precache the app shell so the first paint does not depend on the network.
- Is it clear to the user which features still need connectivity (maps, search, sync)?
- When a new version deploys, do existing users get it?
  - A service worker serves the **old** cached build until it updates. Either auto-update and reload, or show a "new version available" prompt. Silent staleness is the classic PWA bug.
- Does the icon set include a maskable icon, so Android does not letterbox it inside a white circle?
- If the app receives content from other apps, is `share_target` declared in the manifest and handled in the service worker?

⚠️ WARNING: A service worker makes **every deployment verification unreliable** — you may be looking at the previous build. When checking production, unregister the worker and clear caches first, or test in a fresh private window. More than one "the fix did not deploy" panic traces back to this.

💡 TIP:

- Generate the worker instead of hand-writing it: [Workbox](https://developer.chrome.com/docs/workbox/), [vite-plugin-pwa](https://vite-pwa-org.netlify.app/), [next-pwa](https://github.com/shadowwalker/next-pwa).
- Audit with Lighthouse's "Installable" checks.
- Reference: <https://web.dev/explore/progressive-web-apps>

---

## Internationalization (i18n)

### Multi-language Support

Verify:

- Are all user-facing strings externalized into translation files (not hardcoded)?
- Is there a fallback language when a translation key is missing?
- Are translations organized by feature/module for maintainability?
- Is the language preference persisted (URL, cookie, or user settings)?

💡 TIP:

- Use tools:
  - [i18next](https://www.i18next.com/) + [react-i18next](https://react.i18next.com/) — the most popular i18n framework
  - [next-intl](https://next-intl.dev/) — for Next.js applications
  - [FormatJS (react-intl)](https://formatjs.github.io/) — ICU message syntax support

### RTL Layout Support

Verify:

- Does the layout flip correctly for RTL languages (Arabic, Hebrew, Persian)?
- Are CSS logical properties used (`margin-inline-start` instead of `margin-left`)?
- Is the `dir="rtl"` attribute set on the `<html>` element when needed?

### Date, Number & Currency Formatting

Verify:

- Are dates formatted according to the user's locale (e.g., `MM/DD/YYYY` vs `DD.MM.YYYY`)?
- Are numbers formatted with the correct decimal and thousands separators?
- Are currencies displayed with the correct symbol and position?

💡 TIP:

- Use the built-in `Intl` API:
  - `Intl.DateTimeFormat` for dates
  - `Intl.NumberFormat` for numbers and currencies
  - `Intl.RelativeTimeFormat` for relative time ("3 days ago")

### Translation Workflow

Verify:

- Is there a defined process for adding new translations?
- Are missing translations detected automatically (in CI or at runtime)?
- Is there a review process for translations before they go live?

💡 TIP:

- Use translation management platforms: [Crowdin](https://crowdin.com/), [Lokalise](https://lokalise.com/), [Phrase](https://phrase.com/)

---

## Backend

### Local Resources

- Change addresses to local ones to avoid leaving the server room.
- Switch the protocol to HTTP to avoid encrypting local requests.

### Log Management

- Use structured logging with log levels (debug, info, warn, error)
- Include contextual information (request ID, user ID, timestamp) in log entries
- Use tools:
  - [npm/pino](https://www.npmjs.com/package/pino) — fast, low-overhead JSON logger
  - [npm/winston](https://www.npmjs.com/package/winston) — versatile logger with multiple transports
  - ~~[npm/debug](https://www.npmjs.com/package/debug)~~ ❌ — suitable only for development-time debugging, not for production logging. Lacks structured output, log levels, and transport support.

### SSR (Server-Side Rendering)

Verify:

- Does the application benefit from SSR? Consider it when:
  - SEO is important (public-facing content pages)
  - First Contentful Paint (FCP) performance is critical
  - Users on slow devices or networks need faster initial page loads
- Are you handling hydration mismatches between server and client?
- Is sensitive data (tokens, secrets) properly excluded from server-rendered HTML?

💡 TIP:

- Use frameworks with built-in SSR support:
  - [Next.js](https://nextjs.org/) — for React applications
  - [Nuxt](https://nuxt.com/) — for Vue applications
  - [Astro](https://astro.build/) — for content-heavy sites with minimal client-side JS

### API Design

#### REST Conventions

Verify:

- Are resource names plural and lowercase? (e.g., `/api/users`, not `/api/User`)
- Are HTTP methods used correctly? (`GET` for reading, `POST` for creating, `PUT`/`PATCH` for updating, `DELETE` for removing)
- Is API versioning in place? (e.g., `/api/v1/users`)
- Is pagination implemented for list endpoints? (using `page`/`limit` or cursor-based)
- Are consistent response envelopes used? (e.g., `{ data, meta, errors }`)

#### API Documentation

Verify:

- Is there an OpenAPI/Swagger specification for the API?
- Is the documentation auto-generated from code or kept in sync manually?
- Is there a live interactive playground (e.g., Swagger UI)?

💡 TIP:

- Use tools:
  - [Swagger UI](https://swagger.io/tools/swagger-ui/)
  - [Redoc](https://redocly.com/)

#### Rate Limiting

Verify:

- Are API endpoints protected against abuse with rate limiting?
- Are rate limit headers returned to clients? (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`)

💡 TIP:

- Use [npm/express-rate-limit](https://www.npmjs.com/package/express-rate-limit) for Express.js

#### Request Validation

Verify:

- Are all incoming request bodies, query params, and path params validated?
- Are validation errors returned with clear, actionable messages?

💡 TIP:

- Use tools:
  - [Zod](https://zod.dev/) — TypeScript-first schema validation with static type inference
  - ~~[Joi](https://joi.dev/)~~ ❌ — no native TypeScript type inference, heavier API surface, and less integration with modern TypeScript-first workflows

### Database

#### Migrations

Verify:

- Is database schema versioned through migration files?
- Can migrations be rolled back safely?
- Are migrations run automatically in the CI/CD pipeline?

#### Connection Pooling

Verify:

- Is a connection pool configured to avoid exhausting database connections?
- Are pool size limits set appropriately for the expected load?

#### Backups & Restore

Verify:

- Are automated backups configured and running?
- Has the restore procedure been tested at least once?
- Is the backup retention policy defined (daily, weekly, monthly)?

#### ORM

- [Prisma](https://www.prisma.io/) — type-safe database client with auto-generated types and migrations
- [Drizzle](https://orm.drizzle.team/) — lightweight, SQL-like TypeScript ORM with zero dependencies

### Tools

- [Node.js](https://nodejs.org/en)
  - [npm/express](https://www.npmjs.com/package/express)
  - [npm/cors](https://www.npmjs.com/package/cors)
  - [npm/helmet](https://www.npmjs.com/package/helmet)
  - [npm/morgan](https://www.npmjs.com/package/morgan)

---

## Error Handling

### User Input Data

Verify:

- Is everything that the user enters into any form field being sanitized?

💡 TIP:

- Use tools:
  - [npm/sanitize-html](https://www.npmjs.com/package/sanitize-html)
  - [npm/escape-html](https://www.npmjs.com/package/escape-html)

### Error Page

Verify:

- Is there a dedicated error page built for the application?
- Are we redirecting the user to an error page when they don't have access
  to the displayed resource? Examples:
  - the page no longer exists,
  - or the user wants to access a page for logged-in users while being logged out

### HTTP Errors: Following the REST Convention

Verify:

- Are we handling problems with obtaining a response due to an HTTP error?
  - e.g., when `HTTP Status 500 - Internal Server Error` occurs

### HTTP Errors: Defined by the Back-end

Verify:

- Are we handling custom errors defined on the server side?
  - e.g., when a resource is not found and we receive a JSON response
    with an `error` key and an error code

💡 TIP:

- Obtain all error codes defined on the server side of the client
  application you are developing

### HTTP Errors: Malformed Responses

Verify:

- Is the response in the correct format?

💡 TIP:

- Use an Output Schema or a Swagger contract where the expected response
  format is defined
- Use tools:
  - ajv — to build a schema for the expected response

---

## Security

### OWASP Top 10

Verify:

- Are you protected against **Cross-Site Scripting (XSS)**? Sanitize all user-generated content before rendering.
- Are you protected against **Cross-Site Request Forgery (CSRF)**? Use anti-CSRF tokens for state-changing operations.
- Are you protected against **SQL Injection**? Use parameterized queries or ORM — never concatenate user input into queries.
- Are you protected against **Broken Authentication**? Enforce strong password policies, implement account lockout, and use MFA where possible.
- Are you protected against **Sensitive Data Exposure**? Encrypt data at rest and in transit, never log sensitive information.

💡 TIP:

- Review the full list: <https://owasp.org/www-project-top-ten/>
- Run automated scans with [OWASP ZAP](https://www.zaproxy.org/)

### Content Security Policy (CSP)

Verify:

- Is a `Content-Security-Policy` header configured to restrict which resources (scripts, styles, images) can be loaded?
- Is `script-src 'unsafe-inline'` avoided? Use nonces or hashes instead.
- Is `script-src` based on a **nonce or a hash** plus `'strict-dynamic'`, not on a list of allowed domains?
  - A domain allowlist (`https://cdn.example.com`, or `https:` alone) is easy to bypass: any script hosted on an allowed domain can run. With `'strict-dynamic'`, a script you trusted with a nonce may load its own dependencies and the host list stops mattering.
- Are `object-src 'none'` and `base-uri 'none'` set? Without `base-uri`, an injected `<base>` tag redirects every relative script URL to the attacker's server.
- Is `frame-ancestors` set to prevent clickjacking?
  - Send `X-Frame-Options: DENY` (or `SAMEORIGIN`) next to it for older browsers.
- Are violations reported? `Reporting-Endpoints` header plus the `report-to` directive, with `'report-sample'` in `script-src` so the report includes the offending snippet.
- Is **Trusted Types** enforced (`require-trusted-types-for 'script'`)? It makes `innerHTML = userInput` throw instead of executing - DOM XSS becomes a runtime error.
- Is untrusted text rendered with safe APIs (`textContent`, `createElement`, `setHTML()`), never with `innerHTML`, `outerHTML`, `document.write` or `eval`?
- Does the allowlist cover **every** host the app talks to — analytics, error tracking, maps, fonts, auth popups — in the right directive?
  - Analytics usually needs two: `script-src` for the tag and `connect-src` for the beacons.
- Is the policy re-checked whenever a third-party script is added? A strict CSP silently kills the newcomer, and the failure looks like "the integration does not work".

⚠️ WARNING: A strict CSP forbids loading libraries from a CDN. Bundle third-party scripts (consent banners, widgets) with your app instead of copying the vendor's `<script src="https://cdn...">` snippet.

💡 TIP:

- Start with a report-only policy (`Content-Security-Policy-Report-Only`) to identify violations before enforcing
- Use [helmet](https://www.npmjs.com/package/helmet) in Node.js to set security headers easily
- Test your CSP at <https://csp-evaluator.withgoogle.com/>
- If a script really must come from another origin, pin it: a versioned URL with Subresource Integrity (`integrity="sha384-..."` and `crossorigin="anonymous"`). A changed file then fails to load instead of running.

### Security Headers

CSP is one header out of several. The rest are one line each and cost nothing at runtime.

Verify:

- `X-Content-Type-Options: nosniff` on every response, with a correct `Content-Type`? Without it the browser may guess that an uploaded text file is a script.
- `Referrer-Policy: strict-origin-when-cross-origin`? Full URLs - with tokens and search queries in them - should not leak to other sites.
- `Permissions-Policy` turning off what the app does not use (`camera=(), microphone=(), geolocation=()`)? An injected script or an embedded iframe cannot then ask for them.
- `Cross-Origin-Opener-Policy: same-origin` (or `same-origin-allow-popups` when you open OAuth popups)? It cuts the link between your window and a window opened by another site.
- `Cross-Origin-Resource-Policy: same-origin` (or `same-site`) on responses that only your app should load?
- Does the server check **Fetch Metadata** (`Sec-Fetch-Site`, `Sec-Fetch-Mode`, `Sec-Fetch-Dest`) and reject cross-site requests to endpoints that are never meant to be called from another site (403)?
  - Remember `Vary: Sec-Fetch-Dest, Sec-Fetch-Mode, Sec-Fetch-Site`, so a cache does not serve one answer to both kinds of request.
- CORS: does the server compare the `Origin` header against a list and return that exact origin? `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true` is rejected by browsers, and echoing back any origin is worse - it works.
- `postMessage`: does every `message` listener check `event.origin` against an allowlist, and does every `postMessage()` call name the target origin instead of `'*'`?

💡 TIP:

- Check the deployed site, not the config file: `curl -sI https://example.com`, [securityheaders.com](https://securityheaders.com/), [Mozilla HTTP Observatory](https://developer.mozilla.org/en-US/observatory).
- [helmet](https://www.npmjs.com/package/helmet) sets most of these in Node.js. On static hosting they go into the host's config (`_headers`, `vercel.json`, the web server).
- Reference: [Modern Web Guidance - security](https://github.com/GoogleChrome/modern-web-guidance), <https://web.dev/articles/fetch-metadata>

### Analytics & Consent

Verify:

- Do tracking scripts load **only after** the user accepts? Loading first and "respecting" the choice later already set the cookies.
- Is rejecting as easy as accepting — one click, same visual weight? A hidden "reject" is a GDPR violation, not a dark pattern worth risking.
- Can the user change their mind later? Link the preferences dialog from the privacy page or footer.
- When consent is withdrawn, are the cookies actually removed and reporting stopped?
  - A loaded script cannot be unloaded — set the vendor's opt-out flag (for GA4: `window['ga-disable-G-XXXX'] = true`) and clear its cookies.
- Is analytics disabled on `localhost`, so development traffic does not pollute the data?
- Does your **privacy copy still match reality** after adding a tracker? "We don't use analytics" quietly becomes a lie the moment you add one.

💡 TIP:

- Verify with the network tab, not with the code: before consent there must be **zero** requests to the analytics host.
- Cookie-less analytics ([Plausible](https://plausible.io/), [Umami](https://umami.is/), [Fathom](https://usefathom.com/), [GoatCounter](https://www.goatcounter.com/)) may not need a banner at all — the simplest way to pass this section is to not need it.

### HTTPS

Verify:

- Is HTTPS enforced in production (HTTP redirects to HTTPS)?
- Is HSTS (HTTP Strict Transport Security) enabled with a sufficient `max-age`?
- Are all external resources (APIs, CDNs, fonts) loaded over HTTPS?

### Authentication & Authorization

Verify:

- Are JWT tokens stored securely (prefer `httpOnly` cookies over `localStorage`)?
- Do tokens have a reasonable expiration time?
- Is there a token refresh mechanism?
- Are API endpoints protected with proper authorization checks (not just authentication)?
- Is role-based or attribute-based access control (RBAC/ABAC) implemented consistently?

💡 TIP:

- Consider using established providers: [Auth.js (NextAuth)](https://authjs.dev/), [Clerk](https://clerk.com/), [Auth0](https://auth0.com/)
- Never implement your own cryptography — use well-tested libraries

### Cookies & Session

Verify:

- Do session cookies have `Secure`, `HttpOnly` and `SameSite=Lax`?
- Does the session cookie name start with `__Host-` (with `Path=/` and no `Domain`)? The browser then refuses to let a subdomain or a plain-HTTP page overwrite it. Use `__Secure-` when the cookie must be shared across subdomains.
- Do cookies that must work inside a third-party iframe use `SameSite=None; Secure; Partitioned`? Without `Partitioned` browsers that block third-party cookies drop them.
- Does logging out send `Clear-Site-Data: "cookies", "storage", "cache"`? Deleting one cookie leaves cached pages and `localStorage` behind on a shared computer.
- Are tokens and personal data kept out of `localStorage` and `sessionStorage`? Any script on the page can read them.

### Secrets Management

Verify:

- Are secrets (API keys, database credentials, tokens) excluded from the repository?
- Is `.env` listed in `.gitignore`?
- Are production secrets managed through a dedicated service, not environment files?

💡 TIP:

- Use [npm/dotenv](https://www.npmjs.com/package/dotenv) for local development
- Use a secrets manager for production: AWS Secrets Manager, HashiCorp Vault, Doppler
- Run [git-secrets](https://github.com/awslabs/git-secrets) or [gitleaks](https://github.com/gitleaks/gitleaks) in CI to prevent accidental commits

### Dependency Auditing

Verify:

- Is `npm audit` (or equivalent) run regularly?
- Are known vulnerabilities in dependencies addressed promptly?
- Is there a policy for handling critical vs. low-severity vulnerabilities?

💡 TIP:

- Use tools:
  - `npm audit` — built-in, zero setup
  - [Snyk](https://snyk.io/) — continuous monitoring with PR fixes
  - [Socket](https://socket.dev/) — detects supply chain attacks (typosquatting, install scripts)

---

## Privacy

The legal minimum (policy, banner, account deletion) is in [What Every Modern Website Needs](#what-every-modern-website-needs), and tracking consent in [Analytics & Consent](#analytics--consent). This section is about the product itself: collect less, ask later, load fewer strangers.

### Data Minimization

Verify:

- Is every field you ask for actually used? Data you never collected cannot leak.
- Do you ask at the lowest precision that does the job - an age range instead of a date of birth, a city instead of a street address?
- Can the main flow be completed **without an account** (guest checkout, try before sign-up)?
- Is there a short explanation next to each optional or sensitive field saying why you ask (linked with `aria-describedby`)?
- Are e-mails, phone numbers and tokens masked before they reach logs, error tracking and analytics payloads?
  - Check the URLs too: a reset token in a query string ends up in every log line and in the `Referer` header.

### Permissions

Verify:

- Is the browser permission prompt (location, camera, notifications) shown only **after** the user clicked something that needs it, with a sentence explaining why?
  - A prompt on page load gets "Block", and a blocked permission cannot be asked for again.
- Does the feature still work, in a reduced form, when the user says no?
- Are browser features detected directly (`'share' in navigator`) or through User-Agent Client Hints, not by parsing the `navigator.userAgent` string?
- Is the app free of fingerprinting - reading canvas pixels, the WebGL renderer or the font list to recognize a returning visitor?

### Notifications

Applies to a plain web page in a browser tab, not to an installed PWA or a desktop app - those are a different kind of app with their own rules.

Verify:

- Does every notification the app triggers (`new Notification()`, `registration.showNotification()`) pass the app icon in `icon`, so the user sees the app's logo instead of only the browser's?
  - Is it a PNG (192×192 is enough), not an SVG? Notification icons are decoded outside the page and SVG support differs between browsers and systems.
  - Is the URL absolute or root-relative (`/notification-icon.png`) and served without auth? The browser fetches it on its own.
- Is `badge` set too, when the app also runs on Android? It is the small monochrome mark in the status bar; without it Android shows a generic bell.
- Is there **a bell in the top bar that links to the notifications page**, on every page?
  - An `<a href="/notifications">` styled as an icon button, with no visible text. It shows a bell when notifications are on and a crossed-out bell when they are off or blocked (`bell` / `bell-off` from lucide), so the state is visible at a glance.
  - `aria-label` and `title` name the page and the state: "Notifications (on)", "Notifications (off)", "Notifications (blocked in the browser settings)".
  - It sits with the other icon buttons, before the language, theme and repository buttons.
- Is there **one notifications page** (`/notifications`) that holds every kind of notification the app has, each with its own switch?
  - Browser notifications, sounds, muted sources, and whatever the server sends (phone, e-mail, webhooks), each as a row with a name, a one-line hint and a `<button aria-pressed>` switch.
  - The browser switch asks for the permission (`Notification.requestPermission()`) when it is turned on and was never asked; the click is the user gesture the browser requires.
  - When the browser blocks notifications (`Notification.permission === "denied"`) or has no Notification API, that switch is disabled and its hint says so; the page cannot ask again.
  - Defaults for server-side notifications are changed here, not in `.env`; the server keeps them in a file, so restarts keep them.
  - Choices kept in `localStorage` follow other tabs through the `storage` event, so the bell and the page never disagree.
- Are **`/notifications` and `/alerts` kept apart**, when the app also shows what it has sent?
  - `/notifications` is settings only: every switch, rule and setup step that decides **what** notifies and **how** (channels, sounds, quiet hours, thresholds, alert rules, the phone setup). It holds no history.
  - `/alerts` is the log only: every notification that fired or was sent, newest first, with its time, kind and outcome (sent, duplicate, switched off, error). It is read-only apart from filtering, marking as read and clearing, and it holds no switches.
  - Each page links to the other in its first lines ("the switches are on Notifications", "what was sent is on Alerts"), and neither repeats the other's content.
  - The bell in the top bar leads to `/notifications`; `/alerts` is a regular navigation link with a text label (and an unread count, if the app has one), never a second bell.
  - A switch that pauses notifications sits on `/notifications`, not in the top bar, a sidebar or the page the notification is about; those places only link there.
  - A new kind of notification gets its switch on `/notifications` and goes out through the one sending path that writes the log, so it shows up on `/alerts` without extra work.

```html
<a
  href="/notifications"
  class="icon-button"
  aria-label="Notifications (on)"
  title="Notifications (on)"
>
  <svg class="icon icon--bell" aria-hidden="true"><!-- lucide bell --></svg>
</a>
```

⚠️ NOTE: on macOS the large icon on the left of a banner always belongs to the sending application, so for a page in a tab it stays the Chrome (or Safari, Firefox) logo, and a web page cannot change it. The `icon` image shows as a thumbnail on the right side of the banner. On Windows and Linux it is the main image of the notification.

### Third-party Embeds

Verify:

- Are heavy embeds (video players, maps, chat widgets, social posts) loaded **only after a click**?
  - Render a static placeholder - a thumbnail with a play button - and mount the `<iframe>` on interaction. Before the click the third party gets no request, sets no cookie, and the page loads faster.
- Is the embed's privacy mode switched on where one exists (`youtube-nocookie.com`, Vimeo `dnt=1`)?
- Are share buttons and "follow us" links plain `<a href>` links instead of the vendor's SDK? The SDK tracks every visitor, the link only the one who clicks.
- Does federated sign-in ("Sign in with ...") use the [Federated Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/FedCM_API) where the provider supports it, instead of third-party cookies and redirects?

### User Data Control

Verify:

- Can the user **export** and **delete** their data on their own, from the settings, without writing to support?
- Does logging out really clear the device? See [Cookies & Session](#cookies--session).
- Does the privacy policy list every third party from this section?

💡 TIP:

- Verify with the network tab in a fresh private window: before any interaction there should be no request to a host you do not own.
- Facade components: [lite-youtube-embed](https://github.com/paulirish/lite-youtube-embed), [lite-vimeo-embed](https://github.com/luwes/lite-vimeo-embed).
- Reference: [Modern Web Guidance - privacy](https://github.com/GoogleChrome/modern-web-guidance), <https://web.dev/learn/privacy>

---

## Tests

### Offline Connection Tests

Steps:

- Disable the internet on the machine where the application is running.

Verify:

- Are we avoiding unnecessary HTTP requests?
- Are we displaying a message about the lack of internet connection?

💡 TIP:

- You can check the internet connection using `navigator.onLine`.

### Performance Tests

Verify:

- How long does it take to handle 100k users?
- How many users can we handle per second?

💡 TIP:

- Use tools like:
  - [k6](https://k6.io/) — modern, developer-friendly load testing tool
  - [Artillery](https://www.artillery.io/)
  - [Apache Benchmark](https://httpd.apache.org/docs/2.4/programs/ab.html)
  - [Locust](https://locust.io/)

### Tools

- Unit Tests
  - [Vitest](https://vitest.dev/) — fast, Vite-native test runner with Jest-compatible API
  - [Jest](https://jestjs.io/docs/testing-frameworks)
- Component Tests
  - [RTL (React Testing Library)](https://testing-library.com/docs/react-testing-library/intro/)
  - ~~[Enzyme](https://enzymejs.github.io/enzyme/)~~ ❌ — no longer maintained, does not support React 18+, and encourages testing implementation details rather than user behavior
- End to End Tests
  - [Playwright](https://playwright.dev/) — recommended, supports all major browsers with a single API
  - [Cucumber.js](https://cucumber.io/docs/)
  - [WebDriver.io](https://webdriver.io/)
  - ~~[Cypress](https://www.cypress.io/)~~ ❌ — limited to Chromium-based browsers for full support, lacks native multi-tab testing, and has a restrictive free-tier dashboard
- Code Coverage
  - [npm/c8](https://www.npmjs.com/package/c8) — uses V8's built-in code coverage, fast and accurate
  - [npm/nyc](https://www.npmjs.com/package/nyc)
  - ~~[istanbul](https://istanbul.js.org/)~~ ❌ — succeeded by nyc and c8, which provide better integration and performance

---

## Infrastructure

### Pipelines

Every CI/CD pipeline should include these steps:

1. **Install** — install dependencies (`npm ci` for deterministic installs)
2. **Lint** — run ESLint and Prettier checks
3. **Type Check** — run `tsc --noEmit`
4. **Test** — run unit, component, and integration tests
5. **Build** — create production build
6. **E2E Tests** — run end-to-end tests against the built application
7. **Deploy** — deploy to the target environment

Name the workflow that publishes GitHub Pages `.github/workflows/pages.yml` - always that name, whatever it builds (not `deploy.yml`, `static.yml`, `gh-pages.yml`), so every repository keeps its Pages deploy in the same file.

Additional checks:

- **UI Error Collector** of runtime errors
- **Observability**
  - Logs
  - Metrics
  - Traces

💡 TIP:

- Use [GitHub Actions](https://github.com/features/actions) for CI/CD
- Use [Docker](https://www.docker.com/) for reproducible builds and deployments
- Cache `node_modules` and build artifacts between pipeline runs to speed up CI

### Monitoring & Alerting

#### Error Tracking

Verify:

- Are runtime errors automatically captured and reported?
- Is source map upload configured so stack traces show original code?
- Are errors grouped and deduplicated to avoid noise?

💡 TIP:

- Use tools:
  - [Sentry](https://sentry.io/) — real-time error tracking with release tracking and performance monitoring
  - [Bugsnag](https://www.bugsnag.com/) — error monitoring with stability scores

#### Real User Monitoring (RUM)

The most important item in this section. Lighthouse loads one page, once, on one machine. A developer's MacBook on office Wi-Fi says nothing about a mid-range Android phone on a mobile network - and that is where the users are.

Verify:

- Are Core Web Vitals (LCP, INP, CLS) collected from **real users in production**, not only measured in the lab?
- Do you look at the **75th percentile**, not the average? Google assesses Core Web Vitals at p75, and an average hides the slow tail.
- Is the data split by page, device type and connection? One site-wide number hides the single slow route.
- Can you tell **why** a metric is bad - which element was the LCP, which interaction produced the slow INP?
- Is each data point tagged with the release version, so a regression can be pinned to a deploy?
- Is there an alert or a budget for when p75 gets worse?
- Is RUM covered by your consent setup and privacy copy? See [Analytics & Consent](#analytics--consent).

⚠️ WARNING: INP **cannot be measured in the lab** - it needs real interactions. Lighthouse reports Total Blocking Time as a stand-in, which is a different metric. A site can score 100 in Lighthouse and still fail INP for real users.

💡 TIP:

- [web-vitals](https://github.com/GoogleChrome/web-vitals) is the smallest possible setup: `onLCP`, `onINP`, `onCLS` report to your own endpoint via `navigator.sendBeacon`. Its `web-vitals/attribution` build adds the element and interaction responsible.
- Field data with no code at all: the [Chrome UX Report (CrUX)](https://developer.chrome.com/docs/crux), shown at the top of [PageSpeed Insights](https://pagespeed.web.dev/) and in Search Console. It only exists for sites with enough Chrome traffic and covers a rolling 28 days - too slow to catch a bad deploy.
- Hosted RUM: [Vercel Speed Insights](https://vercel.com/docs/speed-insights), [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/), [Sentry](https://sentry.io/), [Datadog RUM](https://www.datadoghq.com/product/real-user-monitoring/), [SpeedCurve](https://www.speedcurve.com/), [Grafana Faro](https://grafana.com/oss/faro/) (open source).
- Reference: <https://web.dev/articles/lab-and-field-data-differences>

#### Application Performance Monitoring (APM)

Verify:

- Are response times and throughput tracked for API endpoints?
- Are slow queries and bottlenecks identified?
- Are custom metrics defined for business-critical operations?

💡 TIP:

- Use tools:
  - [Datadog](https://www.datadoghq.com/)
  - [New Relic](https://newrelic.com/)
  - [Grafana](https://grafana.com/) + [Prometheus](https://prometheus.io/) — open-source alternative

#### Uptime Monitoring

Verify:

- Is the application's availability monitored from external locations?
- Are stakeholders alerted when downtime occurs?

💡 TIP:

- Use tools:
  - [Better Uptime](https://betteruptime.com/)
  - [Pingdom](https://www.pingdom.com/)
  - [UptimeRobot](https://uptimerobot.com/) — free tier available

#### Alerting Rules

Verify:

- Are alerting thresholds defined (error rate, response time, CPU/memory usage)?
- Is there a clear escalation path (who gets paged first, how to escalate)?
- Are alerts actionable — does each alert have a runbook or link to documentation?

### Test Application Rollback Deployment

Verify:

- Can the application be rolled back to a previous version quickly?
- Is there an automated rollback mechanism in case of a failed deployment?
- Have you tested the rollback procedure to ensure it works correctly?

💡 TIP:

- Practice rollback deployments regularly — not just when something goes wrong
- Ensure database migrations are backward-compatible so rollback doesn't break the data layer
- Use blue-green or canary deployment strategies to minimize rollback risk

### Release Process

- Follow [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH)
- Use [Conventional Commits](https://www.conventionalcommits.org/) for consistent commit messages (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`)
- Auto-generate changelogs from commit history
- Use tools for application deployment:
  - [npm/release-it](https://www.npmjs.com/package/release-it)
  - [npm/changesets](https://www.npmjs.com/package/@changesets/cli) — for monorepo versioning
  - [npm/semantic-release](https://www.npmjs.com/package/semantic-release) — fully automated version management and publishing

Verify:

- Is the running version **visible in the app** (footer, settings, `/health` response)? Without it, "did my fix deploy?" is unanswerable.
- Does the version come from a single source (`package.json`) rather than being typed in twice?
- Is the git tag pushed along with the release commit (`git push --follow-tags`)? A version bump with no tag is invisible in the repository.

### Deployment Verification

Deploying is not the same as shipping. Confirm on the real URL, not on localhost.

Verify:

- Did the deploy actually succeed? A failed build can leave the previous version live and everything looks fine.
- Are you looking at the **new** build? Service workers, CDN caches and browser caches all serve stale content — bypass them before drawing conclusions.
- Do the environment variables exist in the deploy environment? Values from `.env.local` do not travel with the code, and a missing variable usually degrades a feature silently rather than failing loudly.
- Do the things that only exist in production work — security headers, redirects, canonical URLs, the analytics beacon?
- Are there no leftovers from the template or the AI generator?
  - Text in the wrong language, "Lorem ipsum", made-up reviews, sample phone numbers and addresses, links to `#`.
  - Look where nobody looks: the footer, the browser tab title, form messages, the cookie banner, the 404 page, e-mails sent by the app.

💡 TIP:

- Automate the smoke check: `curl` the deployed URL and assert on a marker (the version string, a meta tag, a header) instead of trusting the deploy log.

---

## Codebase (Technical)

### Bootstrap Process

- Having one function that starts the application e.g. `main()`
- Implement **graceful shutdown** — handle `SIGTERM`/`SIGINT` signals to close database connections, finish pending requests, and clean up resources before the process exits
- Add a **health check** endpoint (`/health` or `/healthz`) that returns the application's status — used by load balancers, orchestrators (Kubernetes), and monitoring tools

### Modules

- ES Modules (ESM) — the standard module system for modern JavaScript
- Bundlers:
  - [Vite](https://vite.dev/) — fast dev server with HMR and optimized production builds
  - [esbuild](https://esbuild.github.io/) — extremely fast JavaScript bundler
  - ~~[webpack](https://webpack.js.org/)~~ ❌ — significantly slower build times compared to modern alternatives, complex configuration, and being gradually replaced in the ecosystem by Vite and Turbopack

### One Place for All Custom Error Types

- Define all errors in a single location to avoid scattering them across the application.
- Example: `src/errors/index.ts`

### Configuration

- <https://12factor.net/pl/config>
  - Having one place with configuration `config.js`
- Validate environment variables at startup — fail fast if required variables are missing

💡 TIP:

- Use [t3-env](https://env.t3.gg/) for type-safe environment variable validation with Zod
- Use [Zod](https://zod.dev/) schemas to validate and parse configuration at build/start time

### Component Events

- Communication between components [npm/super-event-emitter](https://www.npmjs.com/package/super-event-emitter)

---

## Tools

### Husky

- <https://typicode.github.io/husky/>

### Lint-staged

- <https://github.com/okonet/lint-staged>

### Prettier

- <https://prettier.io/>

### TypeScript

- Enable "Strict Mode" in `tsconfig.json`

  ```json
  {
    "compilerOptions": {
      "strict": true
    }
  }
  ```

### ESLint

🕹️ [Playground](https://eslint.org/play/)

```js
'no-unsafe-optional-chaining': 'error',
'prefer-arrow-callback': 'error',
'no-param-reassign': 'error',
'no-extra-boolean-cast': 'error',
```

Ban the `@flow` pragma in TypeScript files — Flow and TypeScript are different type
systems and mixing them leads to inconsistent type checking.

```js
// In ESLint config overrides for *.ts / *.tsx
'no-warning-comments': [
  'error',
  {
    terms: ['@flow'],
    location: 'anywhere',
  },
],
```

plugins:

- [eslint-plugin-import-helpers](https://github.com/willhoney7/eslint-plugin-import-helpers)
- [eslint-plugin-import](https://github.com/import-js/eslint-plugin-import)
  - [consistent-type-specifier-style](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/consistent-type-specifier-style.md)
    ```js
    'import/consistent-type-specifier-style': [
      'error',
      {
        mode: 'prefer-top-level',
      },
    ],
    ```
  - [enforce-node-protocol-usage](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/enforce-node-protocol-usage.md)
    ```js
    'import/enforce-node-protocol-usage': 'error',
    ```
  - [newline-after-import](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/newline-after-import.md)
    ```js
    'import/newline-after-import': ["error", { "count": 1 }],
    ```
  - [no-extraneous-dependencies](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/no-extraneous-dependencies.md)
    ```js
    'import/no-extraneous-dependencies': [
      'error',
      {
        devDependencies: false,
        optionalDependencies: false,
        peerDependencies: false,
      },
    ],
    ```
    - Demo: <https://github.com/piecioshka/demo-eslint-import-no-extraneous-dependencies>
  - [extensions](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/extensions.md) — remove file extensions from imports for consistency
    ```js
    'import/extensions': [
      'error',
      'never',
      {
        json: 'always',
      },
    ],
    ```
  - [no-relative-parent-imports](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/no-relative-parent-imports.md)
    ```js
    'import/no-relative-parent-imports': 'error',
    ```
  - [no-self-import](https://github.com/import-js/eslint-plugin-import)
    ```js
    'import/no-self-import': 'error',
    ```
  - [order](https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/order.md)
    ```js
    'import/order': [
      'error',
      {
        groups: [
          'builtin',
          'external',
          'internal',
          'unknown',
          'parent',
          'sibling',
          'index',
          'object',
          'type',
        ],
        'newlines-between': 'always',
      },
    ],
    ```
- [eslint-plugin-no-relative-import-paths](https://github.com/MelvinVermeer/eslint-plugin-no-relative-import-paths)
- [eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react)
- [eslint-plugin-regexp](https://github.com/ota-meshi/eslint-plugin-regexp)
- [eslint-plugin-smells](https://github.com/elijahmanor/eslint-plugin-smells)
- [eslint-plugin-unicorn](https://github.com/sindresorhus/eslint-plugin-unicorn)
- [eslint-plugin-unused-imports](https://github.com/sweepline/eslint-plugin-unused-imports)

TypeScript plugins:

- [@typescript-eslint/array-type](https://typescript-eslint.io/rules/array-type/)
- [@typescript-eslint/explicit-member-accessibility](https://typescript-eslint.io/rules/explicit-member-accessibility/)
- [@typescript-eslint/no-floating-promises](https://typescript-eslint.io/rules/no-floating-promises/)
- [@typescript-eslint/no-explicit-any](https://typescript-eslint.io/rules/no-explicit-any/)
- [@typescript-eslint/consistent-type-imports](https://typescript-eslint.io/rules/consistent-type-imports/)
  - <https://typescript-eslint.io/blog/consistent-type-imports-and-exports-why-and-how/#benefits-of-enforcing-type-only-importsexports>

### Utilities

Check the language first - most of what utility libraries were installed for is now built in:

| Instead of                                                 | Use                                                          |
| ---------------------------------------------------------- | ------------------------------------------------------------ |
| `JSON.parse(JSON.stringify(x))`, `_.cloneDeep`             | `structuredClone(x)`                                         |
| `[...arr].sort()`, `arr.slice().reverse()`                 | `arr.toSorted()`, `arr.toReversed()`, `arr.toSpliced()`      |
| copying an array to change one item                        | `arr.with(index, value)`                                     |
| reversing a copy to search from the end                    | `arr.findLast()`, `arr.findLastIndex()`                      |
| `_.groupBy`, a `reduce()` building buckets                 | `Object.groupBy()`, `Map.groupBy()`                          |
| `obj.hasOwnProperty(key)`                                  | `Object.hasOwn(obj, key)`                                    |
| `let resolve, reject` assigned inside `new Promise()`      | `Promise.withResolvers()`                                    |
| `AbortController` + `setTimeout(() => controller.abort())` | `AbortSignal.timeout(ms)`, combined with `AbortSignal.any()` |
| `new Error('Failed: ' + err.message)`                      | `new Error('Failed', { cause: err })`                        |
| splitting a query string on `&` and `=`                    | `URLSearchParams`                                            |
| `el.innerHTML = ''`                                        | `el.replaceChildren()`                                       |

- [Lodash](https://lodash.com/) - only for what is still missing natively (`debounce`, `throttle`, deep `merge`). Use "lodash-es", because it supports Tree Shaking, and import single functions.
- Reference: [Modern Web Guidance - js](https://github.com/GoogleChrome/modern-web-guidance)

### HTTP Request

- [TanStack Query (React Query)](https://tanstack.com/query/latest) - declarative data fetching with caching, refetching, and synchronization
- [Apollo GraphQL](https://www.apollographql.com/) - for GraphQL APIs
- ~~[Axios](https://axios-http.com/)~~ ❌ — the native `fetch` API is now well-supported across all modern browsers and Node.js 18+, making Axios largely unnecessary. `fetch` is lighter, has no dependencies, and supports streaming natively.

### Changelog

- [changelog-all-possibilities](https://github.com/piecioshka/changelog-all-possibilities)
- [🇵🇱 Blogpost: husky-commitlint-git-changelog](https://piecioshka.pl/blog/2019/03/23/husky-commitlint-git-changelog.html)

### Modern Web Guidance

[Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) is a set of guides for coding agents, maintained by the Chrome, Edge, Firefox and MDN teams. Agents tend to write the web of a few years ago, because that is what most of their training data looks like - the guides steer them to current platform features.

- Scan a codebase for legacy patterns: `npx modern-web-guidance@latest legacy-scan .`
- Find a guide for a task: `npx modern-web-guidance@latest search "animate a dialog backdrop"`
- Install it as a skill for your coding agent: `npx modern-web-guidance@latest install`

---

## Developer Experience (DX)

### EditorConfig

- Add an `.editorconfig` file to ensure consistent formatting across different editors and IDEs

```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = false
```

- Reference: <https://editorconfig.org/>

### Monorepo

Verify:

- Does the project benefit from a monorepo structure (shared code, multiple packages/apps)?
- Is a monorepo tool configured to manage dependencies and task orchestration?

💡 TIP:

- Use tools:
  - [Turborepo](https://turbo.build/) — fast, incremental builds with remote caching
  - [Nx](https://nx.dev/) — smart builds, code generation, and dependency graph visualization

### Dev Containers

- Define a `.devcontainer/` configuration for consistent development environments
- Ensures all team members have the same tools, extensions, and settings

💡 TIP:

- Reference: <https://containers.dev/>
- Supported by VS Code, GitHub Codespaces, and JetBrains IDEs

### Documentation

- **ADRs (Architecture Decision Records)** — document significant technical decisions with context, options considered, and rationale
  - Store in `docs/adr/` directory
  - Reference: <https://adr.github.io/>
- **Onboarding guide** — a README or wiki page that helps new developers set up the project and understand the architecture
- **API documentation** — keep API docs close to the code (OpenAPI/Swagger)

### Screenshots & Banner

Every project that people look at (web app, desktop app, CLI, library with a demo) keeps its promotional images in one place, `docs/`, with the same names in every repo:

| What                | Path                                                                                  | Format                                                     |
| ------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Screenshots         | `docs/screenshots/<view>.png`, themed variants `<view>-light.png` / `<view>-dark.png` | PNG, made-up data only                                     |
| Demo recording      | `docs/demo.gif` + `docs/demo-poster.png` (optionally `docs/demo.mp4`)                 | poster cut from the fullest frame, linking to the GIF      |
| Repository banner   | `docs/banner.png`                                                                     | 2560×1280 (2× of GitHub's 1280×640 social preview), < 1 MB |
| Website banner (OG) | `public/og-image.png` (Next.js: `src/app/opengraph-image.png`)                        | 1200×630, same artwork as `docs/banner.png`, recropped     |

Verify:

- Does the README show at least one screenshot (or the demo poster) near the top?
- Are the screenshots up to date with the current UI, with no real names, e-mails, paths or tokens?
- Is there no promotional image in `demo/` (reserved for a live demo page), `assets/` or `public/` (files the app itself loads), `.github/` or the repository root?
- Does the repository have `docs/banner.png`, and is it uploaded as the social preview (Settings > General > Social preview, public repos only)?
- Does the website have its own `og:image`? See [Meta Tags](#meta-tags).

### Dependency Updates

Verify:

- Is there an automated process for updating dependencies?
- Are major version updates reviewed manually before merging?
- Are dependency update PRs tested by CI before merging?

💡 TIP:

- Use tools:
  - [Renovate](https://www.mend.io/renovate/) — highly configurable, supports grouping and auto-merge for patch updates
  - [Dependabot](https://docs.github.com/en/code-security/dependabot) — built into GitHub, simple setup

---

## Services

### Sourcegraph

- <https://sourcegraph.com/search>

### SonarQube

- <https://www.sonarsource.com/products/sonarqube/>

### GitHub

- Template for PR - `.github/PULL_REQUEST_TEMPLATE.md`
  - <https://github.com/devspace/awesome-github-templates#rocket-templates-for-pull-requests>
- Template for issues - `.github/ISSUE_TEMPLATE.md`
  - <https://github.com/devspace/awesome-github-templates#bomb-templates-for-issues>
- Contributing rules - `.github/CONTRIBUTING.md`
- **CODEOWNERS** — define code ownership in `.github/CODEOWNERS` so the right reviewers are auto-assigned on PRs
  - Audit for unowned files with [codeowners](https://github.com/beaugunderson/codeowners): `codeowners audit -u`
  - Reference: <https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners>
