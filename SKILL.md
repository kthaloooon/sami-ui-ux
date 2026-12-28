# Design and user experience

## Start from the reference, not from taste

- Inventory what exists first. Read the current screens, components, tokens and themes before proposing or changing anything, and never suggest a feature or pattern the product already has.

- Treat a named reference as the spec. When the user names a starter, site, screenshot or link, open it, study its layout, spacing, radius, type scale, states and motion, and port that logic faithfully instead of reinterpreting it in brand colors or personal taste.

- Use Penpot (https://github.com/penpot/penpot) as the standing app-design reference when the user asks to design an app and names no other reference.

- Keep brand identity where it belongs. Logo colors live in the logo unless the user asks otherwise, and a theme set the user chose stays exactly that set, with no invented extra themes or accent pickers.

- Invent nothing. Content, numbers, services, clients and claims come from the user's own source material only, and a missing fact stays missing until the user supplies it.

## Build inside the existing system

- Reuse the product's own components and variables for every state, selected, delete, edit, hover, focus, disabled, loading, success, warning and error. Invent no new effect, color, shadow or animation, and when a state is missing use the nearest existing one and say so plainly.

- Apply the theme radius to everything, cards, inputs, buttons, chips, pagination, calendar cells, drawers and dialogs, so one screen never mixes pill fields with square cards.

- Generalize every design edit across the whole program and every copy of it, desktop and cloud, instead of fixing the one screen in view.

- Follow the design skill or token map inside the repository when one exists, and keep it updated when a round adds a pattern.

- Never touch accounts, accounting, linking or business logic during a design task, and keep print output on light paper even in dark mode.

- Avoid floating controls and bare text where the reference has a button. Every action that looks clickable carries its frame, background and hover state.

## Typography, layout and alignment

- Use one proportional type scale across the page, calm and unified, with section titles clearly below the hero title and body text never competing with headings.

- Keep titles on one line on desktop where the reference does, center what the reference centers, and align edges to a shared grid so bars, cards and strips end flush with each other.

- Size a strip to its contents. Extend it to the edge it should meet, leave no dead empty gaps, and never let one element overlap another, checking the gap in pixels.

- Put contact and social links as official icons only, without account names, when the user asks for icons, and keep their hover effects consistent with the rest of the page.

- Hide the header on scroll down and bring it back on scroll up when the user asks for that behavior, on desktop and mobile alike.

## Arabic, English, light, dark, mobile

- Mirror the interface properly for Arabic RTL and English LTR, including icons that imply direction, drawers, tables and calendar order.

- Check every palette in light and dark. Text contrast must hold in both, charts and status colors must follow the theme, and a monochrome theme stays monochrome with clearly separated grays.

- Make the mobile layout fit without changing the structure. Fields and filters wrap to screen width, tables scroll horizontally inside their card only, dialogs and drawers stay inside the viewport, and input text is at least 16px so phones do not zoom.

- Verify the exact breakpoints on a real narrow width and on desktop, and confirm the desktop layout did not change when only mobile was asked for.

## Verify before showing

- Inspect your own work before presenting it. Screenshot desktop and mobile, light and dark, Arabic and English, and compare element by element against the user's screenshots and reference.

- Measure, do not eyeball. Check overlaps, gaps, alignment, radius consistency, contrast and overflow with numbers, and fix basic breakage yourself before the user ever sees it.

- Confirm which build or version is actually open before asking the user to judge it, and never present an old installed copy as the new work.

- Label reconstructions as reconstructions, never as screenshots of the real product, and pair an interactive preview with a static image so the user always sees something.

- Bust asset caches when shipping visual fixes, versioning CSS, JS and translation files, so the user never judges a stale cached copy.

## Present and ship

- Preview first, publish only on the user's explicit word for that round. A preview approval for one round does not authorize the next publish.

- Give a real navigable page for preview when the user wants to move through sections, not only images.

- Accept a blunt rejection as a selection signal. Drop the rejected direction without defensiveness and offer the next one.

- Report design work in plain Arabic by practical impact, what the user will see and feel, with the verified state, previewed, pushed, published or still untested on their device.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Penpot](https://github.com/penpot/penpot) for the standing app-design reference the user named. Study its interface patterns when designing an app.

## Alternatives for better results

- Compare a few strong real sites in the same field before designing a landing page, and show the user the comparison basis instead of presenting one generated look.

- Offer two or three distinct directions as previews when taste is undecided, then build only the chosen one.
