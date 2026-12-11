# 5. Design requirements

## Visual direction

The owner's direction so far:
- **Warm, like an old library, but modern**
- **Glass panels and a modern software-product look**

Beyond that, the visual direction is open. Please show one or two options before designing many screens.

Things to keep in mind:
- **Glass panels can hurt readability.** Text on glass must still meet the contrast rules below. Provide solid versions for "reduce transparency" settings and low-end phones.
- **The reading screen is the most important screen.** Readers spend most of their time there, so it should be calm, with menus out of the way.
- **Each audience works differently.** Readers browse and relax; librarians work fast at a busy desk; authors check sales and publish; staff work through queues. Their apps can share a design system but needn't share a layout.

## Accessibility (decided: WCAG 2.2 AA)

Disability is one of the four barriers the product exists to remove, so this is required, not optional:

- Text contrast at least 4.5:1, or 3:1 for large text and for controls
- Touch targets at least 44 by 44 px on mobile
- Visible keyboard focus on every control
- Status is never shown by colour alone
- Works at 200% text size
- Reading screen: light, dark and sepia pages, adjustable text size and spacing, a dyslexia-friendly font option, and read-aloud
- Captions for video books, calls and live events

## Themes

Light and dark themes for every app.

## States for every screen

Design each screen's:
- **Loading**: shaped like the content that's coming, not just a spinner
- **Empty**: says why it's empty and offers the next step
- **Error**: says what happened and how to fix it, with a retry
- **Offline**: says what still works; for example, downloaded books and notes work offline, but lending at the desk is paused

## Content

- Plain, friendly sentences in sentence case
- Buttons say what they do ("Renew loan", "Publish book"), never "Submit"
- No currency symbol until the launch country is chosen
- Several languages will be needed later, so allow for longer text

## Technical limits

| App | Built with |
|---|---|
| Website and web apps | Next.js (React) |
| Mobile apps | Kotlin, for Android and iOS (Compose Multiplatform proposed) |
| Desktop apps | Rust (Tauri proposed, which displays web pages, so desktop could share the web designs) |

One set of design tokens (colours, type, spacing, radius, shadows) will be turned into code for every platform. Please name tokens by their role, such as "surface" or "text muted", rather than by colour.

## What to deliver

1. **Visual direction**: one or two options for the overall look
2. **Design system**: tokens, type scale, icons, and components (buttons, fields, lists, tables, cards, tabs, menus, dialogs, notifications, status labels, book covers, progress), in light and dark
3. **12 key screens**, on phone and desktop:
   - Website home
   - Book page
   - Reader home
   - E-book reading screen
   - Notes on a tablet or open folding phone
   - Libraries near me (map)
   - Checkout
   - Library front desk (lend and return)
   - Library dashboard
   - Author overview
   - Author: publish a book
   - Staff: review a library application
4. **Clickable prototypes** of three journeys: a reader joins a library, a reader borrows a printed book, and an author publishes
5. **Every other screen** in file 3, after the first three items are agreed

Please deliver in Figma, with components and variants set up so developers can inspect them.

## Not decided yet

- Final product name and logo
- Launch country, currency and languages
- How buying works inside the mobile apps
- Pricing for library subscriptions
