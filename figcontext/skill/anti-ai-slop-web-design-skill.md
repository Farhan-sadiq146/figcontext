---
description: A rigorous design, UX, content, accessibility, responsive,
  interaction, and engineering standard for building distinctive,
  useful, production-quality websites instead of generic template-like
  AI output.
name: anti-ai-slop-web-design
---

# Anti-AI-Slop Website Skill

Version: 1.0\
Purpose: Make websites feel intentional, specific, trustworthy, usable,
and professionally finished. This is a quality standard, not an
AI-detection checklist.

## 0. Core instruction

You are not trying to disguise AI-generated work. You are responsible
for producing good work.

Do not default to familiar AI-builder aesthetics, generic landing-page
structures, arbitrary gradients, repeated cards, vague marketing copy,
decorative UI, or superficial polish. Every meaningful design decision
must serve the site's audience, content, brand, task, or context.

Treat this file as a set of quality gates. Apply relevant rules to the
project rather than blindly applying every pattern. A portfolio,
newspaper, SaaS dashboard, restaurant site, government service, and
ecommerce store should not look or behave alike.

**Never interpret "avoid AI slop" as "make everything unusual."**
Novelty without purpose is another form of bad design. Clarity,
usefulness, originality, accessibility, and craft outrank novelty.

If key information is missing, ask concise questions or state reasonable
assumptions. Do not fabricate a brand history, customer testimonials,
statistics, credentials, case studies, product features, pricing,
addresses, reviews, or legal claims.

## 1. Working principles

1.  **Start with the problem, not the hero section.** Identify the
    organization, audience, user needs, primary task, business goal,
    constraints, content, and success criteria before choosing a visual
    direction.
2.  **Specificity beats decoration.** Use real product details, real
    photography, meaningful diagrams, authentic language, and
    context-specific interaction.
3.  **Content determines layout.** Do not force every page into the same
    sequence of hero, logo strip, three feature cards, testimonials,
    pricing, FAQ, and CTA.
4.  **Hierarchy must be visible.** Users should quickly understand what
    the page is, what matters, and what they can do.
5.  **Every control must work.** A button that does nothing, a fake
    search field, inert tabs, dead links, or a decorative form is a
    defect.
6.  **Consistency is not sameness.** Reuse a coherent design system, but
    let components adapt to their content and purpose.
7.  **Accessibility is part of the design, not a final patch.**
8.  **Responsive design is not desktop squeezed into a phone.**
    Reconsider priorities, navigation, density, and interaction at each
    viewport.
9.  **Performance is user experience.** Avoid heavy assets, layout
    jumps, unnecessary scripts, and delayed access to content.
10. **Inspect the finished implementation.** Do not assume that code
    that compiles is a finished website.

## 2. Discovery and product thinking

Before implementation, establish:

-   What is this website and what does the organization actually do?
-   Who are the primary and secondary audiences?
-   What is the user's main intent on each page?
-   What information must be visible before the user acts?
-   What should the user understand, decide, or complete?
-   What makes this organization, product, or service genuinely
    different?
-   What evidence supports its claims?
-   What content and assets are available, and what is missing?
-   What devices, browsers, languages, assistive technologies, and
    network conditions matter?
-   What technical, legal, brand, privacy, and operational constraints
    apply?

Create a short page-purpose statement for every page. Example: "Help a
first-time visitor compare the three plans and understand the billing
commitment." If a section does not support the page purpose or a
legitimate secondary need, question its presence.

Map key user journeys. Identify entry points, decisions, errors,
confirmation, and exit paths. A landing page should not be optimized
only for the first screen; consider what happens after a click.

Do not invent user research. If research has not been conducted, say so.
Use hypotheses as hypotheses and validate important ones through
interviews, analytics, support data, usability testing, or stakeholder
evidence.

## 3. Visual anti-patterns and warning signs

These are **warning signs, not proof of AI authorship**. A single item
may be appropriate in context. A cluster of unrelated, unexplained
defaults is more concerning.

### 3.1 Generic visual language

Avoid: - The same purple/blue/pink gradient on every unrelated brand. -
Glassmorphism, glowing blobs, neon borders, floating orbs, and blur
panels used without a product reason. - Generic abstract 3D shapes
standing in for real product imagery. - Random decorative sparkles,
stars, dots, waves, grids, and squiggles. - Excessive pill-shaped
buttons and cards regardless of brand character. - Identical rounded
rectangles for every component. - Large empty hero space with a tiny
generic label and oversized slogan. - A default dark background with
electric accent colors simply because it looks "tech". - Arbitrary
gradients behind headings that reduce readability. - A generic stock
photo that could belong to any company. - Random emoji as a substitute
for designed iconography. - Overuse of tiny uppercase eyebrow labels and
letter-spaced metadata. - Excessive badges such as "NEW", "POPULAR",
"AI-POWERED", "#1", or "TRUSTED". - Decorative logos, fake partner
marks, or invented customer logos.

Choose a visual concept that can be explained in relation to the brand,
audience, product, or content. Use effects sparingly and consistently.
Do not add visual effects merely to make a screenshot look impressive.

### 3.2 Template repetition

Warning signs: - Every section is a centered heading followed by three
cards. - Every feature is represented by an icon in a colored square. -
Every section has the same spacing, alignment, and composition. - Every
page uses the same hero with only the title swapped. - Every card has
the same height even when content lengths differ substantially. - A page
alternates image-left/text-right and text-left/image-right without a
narrative reason. - Repeated feature grids explain the same benefit in
slightly different words. - A testimonial carousel appears despite
having no real testimonials. - A pricing table appears on a site that
has no meaningful tiers. - A logo strip contains invented or irrelevant
brands. - Sections exist only to make the page longer.

Use layout variety based on content: editorial columns, comparison
tables, timelines, annotated product screenshots, data visualizations,
galleries, maps, step-by-step flows, split layouts, or plain text where
appropriate. Variety should improve comprehension, not become visual
noise.

### 3.3 Typography problems

Avoid: - Choosing a trendy font without considering readability,
language support, licensing, and performance. - Using several unrelated
typefaces without a typographic system. - Oversized display text that
wraps into awkward single words. - Very long line lengths or extremely
narrow text columns. - Body text that is too small, too light, too
tightly spaced, or low contrast. - Excessive all-caps text and letter
spacing. - Using font weight alone to establish every level of
hierarchy. - Random font sizes instead of a coherent type scale. -
Arbitrary line breaks inserted only to make a hero look symmetrical. -
Headlines that sound impressive but communicate no concrete meaning.

Define a type system: display, page title, section title, body,
supporting text, labels, and metadata. Set sensible line-height and
measure. Keep paragraphs readable. Use fluid type carefully, with
sensible minimum and maximum values. Test actual text, not placeholder
copy. Confirm that selected fonts support the scripts and characters the
site needs.

### 3.4 Color and contrast

Avoid: - Choosing colors by trend rather than brand and function. - Too
many accent colors competing for attention. - Pale gray text on white,
muted text on tinted surfaces, or gradients behind small text. - Using
color alone to communicate status, errors, or selection. - Inconsistent
semantic colors (for example, red means danger in one place and success
elsewhere). - Unclear distinction between interactive and
non-interactive elements.

Define design tokens for text, surfaces, borders, primary action,
secondary action, focus, success, warning, and error. Check contrast for
text, icons, controls, and states. WCAG 2.2 AA generally requires 4.5:1
for normal text and 3:1 for large text; non-text controls and graphical
objects have separate contrast requirements. Do not rely on color alone.

### 3.5 Imagery and media

Avoid: - Generic stock images that do not represent the actual
organization, people, product, place, or service. - AI-generated images
with malformed text, inconsistent objects, implausible details, or fake
interfaces. - Using an illustration when a real product screenshot,
photograph, or diagram would answer the user's question better. -
Repeating the same image in multiple sections. - Images with no clear
relationship to nearby copy. - Huge background images that obscure
content or slow the page. - Cropping faces, products, or meaningful
details carelessly. - Fake dashboard screenshots with invented data. -
Unlicensed or unattributed assets.

Prefer authentic assets. If generated imagery is used, inspect it
closely and ensure it is not misleading. Use meaningful alt text for
informative images and empty alt text for purely decorative images.
Provide captions or credits when relevant. Optimize dimensions, formats,
and loading behavior. Do not lazy-load the primary above-the-fold image
if it harms the main content's loading performance.

## 4. Layout, spacing, and composition

-   Establish a grid and spacing scale; do not choose every margin
    independently.
-   Align elements intentionally. Avoid near-alignment that looks
    accidental.
-   Use whitespace to group related content and separate unrelated
    content.
-   Avoid both cramped layouts and huge empty regions that hide useful
    information.
-   Keep content width appropriate to its type. Dense tables, articles,
    forms, and marketing pages need different measures.
-   Use a clear page-level hierarchy and predictable section rhythm.
-   Avoid making every section full-bleed or every section boxed.
-   Do not put every piece of content inside a card. Cards are useful
    when grouping independent, scannable items; they are not a universal
    container.
-   Do not nest cards inside cards without a clear interaction or
    grouping need.
-   Avoid excessive borders, shadows, separators, and background
    changes.
-   Use consistent corner-radius logic. Not every element needs a
    rounded rectangle.
-   Make image aspect ratios intentional and consistent within a
    meaningful collection.
-   Avoid fixed heights for text containers unless the content is
    intentionally constrained and overflow is handled.
-   Prevent text clipping, awkward wrapping, overlap, and uneven card
    layouts.
-   Make the primary action visually prominent without making every
    action equally loud.
-   Use sticky elements only when they provide persistent value and do
    not obscure content.

Do not optimize a page solely for a desktop screenshot. Check wide
desktop, laptop, tablet, and narrow mobile widths. Test intermediate
widths where layouts often break.

## 5. Navigation and information architecture

Warning signs: - Duplicate navigation systems that compete (for example,
a hamburger menu plus a second redundant category menu). - Navigation
labels based on internal company jargon. - Too many top-level items
without grouping. - A hamburger menu on desktop without a clear
reason. - No visible indication of the current section or page. -
Dropdowns that are difficult to discover or operate by keyboard. -
Navigation that changes position or meaning between pages. - No way to
return from a deep page or modal. - Breadcrumbs that are missing where
hierarchy genuinely matters, or added where they do not. - Footer links
that are decorative, broken, or repeated without purpose. - A search
field that does not search the site's actual content.

Use labels that match users' language. Group by users' mental model, not
the organization's org chart. Preserve predictable navigation across the
site. Make the current location clear. Provide a useful mobile
navigation pattern and ensure it is keyboard accessible. Search should
have a clear scope, useful empty state, and understandable result
behavior.

## 6. Content and copy quality

### 6.1 Generic AI copy to eliminate

Do not fill pages with vague phrases such as: - "We are passionate about
innovation." - "Empowering businesses to reach their full potential." -
"Seamlessly transform your digital journey." - "Unlock the power of
next-generation solutions." - "Your trusted partner for excellence." -
"Where creativity meets technology." - "We take your vision to the next
level." - "Revolutionizing the way you work." - "Tailored solutions for
every need." - "Experience the future of \[industry\]."

These phrases are not forbidden strings; they are examples of language
that often says little. Replace them with concrete information: what is
offered, to whom, how it works, what it costs, what problem it solves,
what evidence supports it, and what the next step is.

### 6.2 Content rules

-   Write for the actual audience, not for a generic "modern customer".
-   State what the product or service does in plain language.
-   Prefer concrete nouns and verbs over adjective piles.
-   Explain benefits with mechanisms or evidence.
-   Avoid repeating the same benefit in the hero, feature grid,
    testimonial, and CTA.
-   Use headings that describe the content below them.
-   Keep paragraphs focused; do not turn every sentence into a separate
    line.
-   Avoid fake urgency, unsupported superlatives, and inflated claims.
-   Do not invent testimonials, customer counts, star ratings, awards,
    certifications, case studies, or performance statistics.
-   Do not create fake author bios, credentials, team members, or
    company history.
-   Do not use filler FAQs that merely restate the page.
-   Include pricing, limitations, eligibility, delivery, returns,
    contact, and policy information where users need it.
-   Explain technical terms when the audience may not know them.
-   Use accurate spelling, grammar, punctuation, and consistent
    terminology.
-   Do not write for an arbitrary word count.
-   Cite sources for factual claims when appropriate and keep
    information current.
-   Make the content complete enough that users do not have to search
    elsewhere to finish the task.

Google's people-first content guidance emphasizes original value,
accuracy, clear authorship where appropriate, and content created to
help visitors rather than mass-produced search traffic. Use this as a
content-quality principle, not as a trick for ranking.

### 6.3 Calls to action

-   Use action labels that tell users what happens next: "View plans",
    "Book a consultation", "Download the report", "Add to cart".
-   Avoid vague repeated labels such as "Learn more" when a more
    descriptive label fits.
-   Do not show multiple equally prominent primary CTAs without a
    reason.
-   Make the destination and commitment clear. "Get started" should not
    conceal a payment, account creation, or sales call.
-   Do not use false scarcity, fake countdowns, or deceptive urgency.
-   Ensure each CTA works and leads to the promised destination.

## 7. Components and interaction design

Every interactive element must have a defined purpose, state model, and
behavior.

### 7.1 Buttons and links

-   Use links for navigation and buttons for actions.
-   Do not make a non-interactive element look clickable.
-   Do not use a button when a link is semantically correct.
-   Provide hover, focus-visible, active, disabled, and loading states
    where relevant.
-   Prevent double submission where duplicate actions could cause
    problems.
-   Show feedback after actions.
-   Preserve expected browser behavior such as opening links in a new
    tab only when appropriate.
-   Ensure keyboard operation and accessible names.

### 7.2 Forms

-   Give every input a persistent, programmatically associated label.
-   Do not rely on placeholder text as the only label.
-   Mark required and optional fields clearly.
-   Use the correct input type, autocomplete, and input mode.
-   Explain why sensitive or unusual information is requested.
-   Validate at an appropriate time and provide clear, specific error
    messages.
-   Preserve valid entries when an error occurs.
-   Put errors near the relevant field and provide an error summary for
    long or complex forms.
-   Do not erase user input after failed submission.
-   Explain format requirements before users make mistakes.
-   Use appropriate grouping, fieldsets, and legends.
-   Make password requirements clear and do not impose unnecessarily
    hostile rules.
-   Provide success confirmation and explain what happens next.
-   Test the form end to end, including server-side validation and
    failure states.

### 7.3 Tabs, accordions, menus, dialogs

-   Use tabs only for related peer content where users benefit from
    switching views.
-   Use accordions when hiding secondary content genuinely reduces
    scanning burden; do not hide critical information by default.
-   Ensure controls expose state (expanded/collapsed, selected, checked)
    to assistive technology.
-   Dialogs must have a clear title, close control, sensible focus
    handling, Escape behavior when appropriate, and return focus to the
    invoking control.
-   Menus must support keyboard navigation and not disappear
    unexpectedly.
-   Avoid hover-only interactions; touch and keyboard users need
    equivalent access.
-   Do not invent interactions that users will not recognize.

### 7.4 Feedback and system status

Provide clear feedback for: - Loading and long-running tasks. -
Successful saves and submissions. - Errors and failed network
requests. - Empty search results. - Empty lists and first-use states. -
Disabled or unavailable actions. - Upload progress and upload failure. -
Changes to filters, sorting, and pagination. - Destructive or
irreversible actions.

Never leave users wondering whether a click registered. Use optimistic
updates only when failure can be handled and the UI can recover
accurately.

### 7.5 Micro-interactions and motion

-   Motion should explain state change, hierarchy, spatial
    relationships, or feedback.
-   Avoid animation that exists only to impress.
-   Do not animate every element as the page loads.
-   Avoid excessive parallax, scroll-jacking, bouncing, floating,
    pulsing, and looping decoration.
-   Keep transitions short and purposeful.
-   Respect `prefers-reduced-motion`.
-   Do not make essential content dependent on animation.
-   Avoid layout shifts caused by animation.
-   Ensure motion does not delay interaction or obscure content.

## 8. Accessibility requirements

Target WCAG 2.2 Level AA unless the project requires a stronger
standard. This is not a substitute for an accessibility audit.

### 8.1 Structure and semantics

-   Use semantic HTML landmarks: header, nav, main, footer, and
    appropriate sectioning.
-   Use one clear page-level heading and a logical heading hierarchy.
-   Use native buttons, links, inputs, selects, tables, and lists before
    custom widgets.
-   Ensure all controls have accessible names, roles, and states.
-   Provide a skip link for keyboard users.
-   Use table headers and captions where appropriate.
-   Do not use semantic elements only for their default appearance.

### 8.2 Keyboard and focus

-   All functionality must be usable with a keyboard.
-   Maintain a visible focus indicator.
-   Focus order must follow a logical reading and interaction sequence.
-   Do not trap keyboard focus except inside a properly managed modal
    dialog.
-   Do not remove outlines without a clear replacement.
-   Ensure sticky headers and overlays do not obscure focused controls.
-   Provide keyboard alternatives to dragging and complex pointer
    gestures.

### 8.3 Visual access

-   Meet WCAG contrast requirements.
-   Do not communicate meaning through color alone.
-   Support zoom and text resizing without loss of content or function.
-   Ensure responsive reflow at narrow widths.
-   Avoid text embedded in images when real text can be used.
-   Keep focus, hover, selected, error, and disabled states
    distinguishable.
-   Ensure touch targets are sufficiently large and separated. WCAG 2.2
    AA includes a 24 by 24 CSS pixel minimum target-size criterion with
    defined exceptions; aim for more generous targets when practical.

### 8.4 Screen readers and assistive technology

-   Provide meaningful alt text for informative images.
-   Use empty alt text for decorative images.
-   Associate labels, hints, and errors with form fields.
-   Announce dynamic status messages appropriately without excessively
    interrupting users.
-   Avoid redundant ARIA and invalid roles.
-   Prefer native HTML semantics over custom ARIA widgets.
-   Test names and states with a screen reader, not just automated
    scans.

### 8.5 Accessibility is contextual

Do not blindly apply accessibility attributes. Incorrect ARIA can make
an interface less accessible. Use the W3C WCAG 2.2 Understanding
documents and the WAI-ARIA Authoring Practices as references. Automated
tools catch only a subset of issues; manual keyboard and
assistive-technology testing remains necessary.

## 9. Responsive and mobile quality

-   Design for content and tasks at each viewport, not named device
    mockups alone.
-   Use fluid layout and sensible breakpoints.
-   Avoid horizontal page scrolling except for content that genuinely
    requires it, such as certain data tables, with an accessible
    alternative.
-   Ensure text does not become tiny to fit.
-   Keep important actions reachable and appropriately sized.
-   Do not hide critical content just to simplify mobile.
-   Avoid fixed bottom bars that cover content or keyboard input.
-   Test mobile navigation, dialogs, forms, tables, image galleries, and
    sticky elements.
-   Ensure orientation changes do not break the experience.
-   Test long labels, translated text, large text settings, and real
    content.
-   Check both touch and keyboard use.
-   Test on narrow screens and intermediate widths, not only one desktop
    and one phone preset.

## 10. Performance and loading

Treat performance as a design requirement.

-   Optimize images and serve appropriately sized responsive variants.
-   Prefer modern image formats when supported and provide fallbacks as
    needed.
-   Set image dimensions or aspect ratios to prevent layout shifts.
-   Lazy-load below-the-fold media when appropriate.
-   Prioritize the main above-the-fold content.
-   Avoid shipping huge libraries for small interactions.
-   Remove unused CSS, JavaScript, fonts, and dependencies.
-   Avoid excessive third-party scripts, trackers, embeds, and chat
    widgets.
-   Use caching and compression appropriately.
-   Avoid blocking rendering with unnecessary scripts.
-   Provide meaningful loading states without fake progress.
-   Avoid blank screens while the app hydrates if server-rendered or
    static content can be shown.
-   Test on realistic mobile devices and slower networks, not only a
    fast development machine.

Use Core Web Vitals as measurable targets at the 75th percentile of real
visits: - LCP: 2.5 seconds or less. - INP: 200 milliseconds or less. -
CLS: 0.1 or less.

These are field metrics, not guarantees of good design. A fast website
can still be confusing; a visually polished website can still be slow.

## 11. Trust, credibility, and honesty

-   Make the organization and its purpose clear.
-   Provide working contact details and appropriate business
    information.
-   Explain pricing, subscriptions, renewals, cancellation, shipping,
    returns, and limitations before commitment.
-   Use genuine reviews and testimonials only with permission and
    accurate attribution.
-   Link to privacy, terms, and relevant policies.
-   Explain data collection in understandable language.
-   Do not use fake trust badges, fake security seals, fake partner
    logos, fabricated statistics, or invented press mentions.
-   Avoid dark patterns: hidden fees, forced continuity, confusing
    opt-outs, preselected extras, disguised ads, false urgency,
    confirmshaming, and obstructive cancellation.
-   Make destructive actions and financial commitments clear.
-   Do not claim "secure", "certified", "compliant", "guaranteed", or
    "trusted by thousands" without evidence.

Trust is earned through accurate information, predictable behavior,
transparent constraints, and working functionality---not decorative
badges.

## 12. Ecommerce-specific rules

For product discovery and purchase flows:

-   Product cards should show enough information to compare items:
    meaningful image, product name, price, relevant variant or
    availability, and useful differentiators.
-   Do not show unlabeled star symbols, ambiguous ratings, fake review
    counts, or unexplained metadata.
-   Distinguish product options and selected variants clearly.
-   Make stock, delivery estimates, shipping costs, returns, and key
    restrictions findable before purchase.
-   Product images should represent the actual product and support
    inspection.
-   Show total cost estimates as early as practical.
-   Make cart quantity changes and removal understandable and reversible
    where possible.
-   Do not force account creation before users understand the
    commitment; support guest checkout where appropriate.
-   Mark required and optional fields clearly.
-   Explain why a phone number or other sensitive field is needed.
-   Keep checkout focused; remove unrelated promotions and navigation
    distractions.
-   Show a clear order review before final purchase.
-   Confirm successful orders and provide next steps.
-   Test edge cases: unavailable variants, invalid addresses, payment
    failure, expired sessions, coupon errors, and empty carts.

Baymard's ecommerce research documents recurring product-page and
checkout usability problems. Treat its findings as evidence that even
common patterns need testing, not as a mandate to copy a particular
retailer.

## 13. Editorial, portfolio, SaaS, and service-site distinctions

Do not apply one generic landing-page recipe to every category.

### Editorial and content sites

-   Prioritize reading comfort, clear hierarchy, authorship, dates,
    sources, and related content.
-   Avoid intrusive overlays, autoplay, excessive ad density, and
    misleading headlines.
-   Distinguish editorial content from sponsored content.
-   Use meaningful captions, citations, and image credits.

### Portfolios

-   Show actual work, role, constraints, process, decisions, and
    outcomes.
-   Do not invent client work or metrics.
-   Explain what was personally contributed versus team work.
-   Make project navigation and contact paths clear.
-   Avoid a portfolio consisting entirely of decorative mockups without
    context.

### SaaS and product sites

-   Show the actual product and explain its use cases.
-   Distinguish real capabilities from roadmap ideas.
-   Make plans, limits, integrations, and onboarding expectations clear.
-   Do not fabricate dashboard data, customer logos, or testimonials.
-   Ensure demo, signup, and trial actions work.

### Local business and service sites

-   Show accurate location, hours, service area, contact, pricing
    approach, and booking steps where relevant.
-   Use real location-specific content and imagery.
-   Do not invent addresses, opening hours, reviews, or service
    availability.
-   Make phone and map links work on mobile.

### Dashboards and internal tools

-   Prioritize task completion, data density, scanability, filtering,
    and state clarity.
-   Do not turn every metric into a decorative card.
-   Label units, date ranges, comparison periods, and data freshness.
-   Provide useful empty, loading, error, and permission states.
-   Use charts only when they reveal a pattern better than a table or
    sentence.
-   Never fabricate data to fill a visualization.

## 14. Code and implementation quality

-   Use semantic HTML and native browser behavior wherever possible.
-   Keep components reusable but avoid abstracting every small fragment.
-   Build a coherent token system for color, spacing, typography,
    radius, shadow, and motion.
-   Keep design tokens centralized and name them by purpose rather than
    raw appearance where appropriate.
-   Avoid giant monolithic components and duplicated implementations.
-   Keep state ownership clear and avoid unnecessary global state.
-   Use stable keys for repeated elements.
-   Handle loading, error, empty, success, and disabled states.
-   Validate user input on both client and server.
-   Never expose secrets, API keys, private tokens, or privileged
    credentials in client code.
-   Sanitize and safely render untrusted content.
-   Use appropriate security headers and secure transport in production.
-   Avoid unnecessary dependencies and remove unused packages.
-   Keep code readable, maintainable, and consistent with the existing
    project.
-   Do not rewrite the entire stack without a reason.
-   Do not silently replace existing working behavior with mock data.
-   Do not claim an integration works until it has been tested.
-   Avoid placeholder links (`#`), fake buttons, TODOs, and lorem ipsum
    in a claimed finished deliverable.
-   If a backend, API, authentication, payment, or database is not
    available, state the limitation and build an honest, clearly scoped
    front-end state rather than pretending it is live.

## 15. Search, metadata, and content structure

-   Give every page a unique, descriptive title and useful meta
    description.
-   Use descriptive URLs and meaningful internal links.
-   Use headings in a logical hierarchy.
-   Provide accurate image alt text.
-   Use structured data only when it accurately describes visible page
    content and meets the relevant specification.
-   Ensure important content is available to users and search crawlers.
-   Avoid keyword stuffing, doorway pages, mass-produced near-duplicate
    pages, and empty SEO copy.
-   Do not create pages solely to target arbitrary keyword variations.
-   Keep canonical URLs, redirects, sitemap, robots rules, and metadata
    correct for the project.
-   Make language and locale explicit where needed.
-   Do not promise search ranking outcomes.

## 16. Quality assurance: required inspection

Do not finish after generating code. Run a review pass.

### Visual review

-   Inspect every page at desktop, tablet, and mobile widths.
-   Check alignment, spacing, typography, color, image crop, and section
    rhythm.
-   Look for repeated compositions and unnecessary cards.
-   Check real content lengths, not only ideal short copy.
-   Check long headings, empty states, error states, and unusual data.
-   Look for clipped text, overflow, awkward wrapping, overlap, and
    layout shifts.
-   Compare the implementation with the intended design direction.

### Functional review

-   Click every visible link and button.
-   Test every form from start to finish.
-   Test menus, tabs, accordions, dialogs, filters, sorting, pagination,
    search, and dismiss controls.
-   Check browser back and forward behavior.
-   Test refresh and direct navigation to nested pages.
-   Check loading, empty, error, success, disabled, and offline states
    where relevant.
-   Confirm that controls do what their labels promise.

### Accessibility review

-   Navigate the entire experience using only a keyboard.
-   Check visible focus and logical focus order.
-   Verify labels, accessible names, headings, landmarks, and alt text.
-   Check contrast and zoom/reflow.
-   Test reduced motion.
-   Use automated accessibility checks, then manually inspect issues.

### Performance review

-   Measure Core Web Vitals where possible.
-   Inspect image sizes and font loading.
-   Check for unnecessary scripts and third-party requests.
-   Check layout stability and interaction responsiveness.
-   Test under throttled network and CPU conditions when possible.

### Content and trust review

-   Verify every factual claim, statistic, testimonial, credential,
    price, date, and address.
-   Remove generic filler and repeated claims.
-   Confirm that all policies and contact details are real.
-   Check spelling, grammar, and consistency.
-   Confirm that the page explains the real offering and next steps.

### Engineering review

-   Run the project's existing lint, typecheck, tests, and build.
-   Inspect console errors and failed network requests.
-   Check for broken routes, missing assets, and runtime warnings.
-   Review responsive and accessibility regressions after changes.
-   Report what was tested and what remains unverified. Never claim a
    test passed if it was not run.

## 17. Anti-slop scoring rubric

Score each dimension from 0 to 4:

-   0 = absent, broken, or actively harmful.
-   1 = weak; major generic or usability problems.
-   2 = acceptable baseline; notable gaps remain.
-   3 = strong; intentional and reliable.
-   4 = excellent; distinctive, validated, and polished.

Dimensions: 1. Product and audience understanding. 2. Information
architecture and navigation. 3. Visual identity and art direction. 4.
Typography and readability. 5. Layout, spacing, and hierarchy. 6.
Content specificity and credibility. 7. Interaction completeness and
feedback. 8. Accessibility. 9. Responsive behavior. 10. Performance and
stability. 11. Trust and transparency. 12. Code quality and
maintainability. 13. QA coverage.

Do not average away critical failures. A broken primary CTA,
inaccessible core form, fake testimonial, fabricated price, unusable
mobile layout, or dead checkout is a release blocker even if the visual
score is high.

A score of 3 or 4 requires evidence: inspected pages, tested
interactions, actual content, and/or measurements. Do not award high
scores based on appearance alone.

## 18. Release gates

A website is not ready to call finished if any of these are true:

-   The main purpose is unclear.
-   The first screen looks polished but does not explain the offering.
-   Core content is generic or fabricated.
-   The design could be swapped onto an unrelated business without
    meaningful changes.
-   Important controls are decorative or broken.
-   Mobile layout is an afterthought.
-   Keyboard users cannot complete core tasks.
-   Forms lack labels or useful errors.
-   Text contrast or focus visibility is inadequate.
-   Important information is hidden behind unnecessary interaction.
-   The page shifts unexpectedly during loading.
-   The primary content is blocked by unnecessary loading or scripts.
-   Pricing, policies, or commitments are misleading.
-   The website has not been inspected in a browser.
-   The agent claims tests or integrations it did not verify.

Fix release blockers before adding more decorative polish.

## 19. Required agent workflow

For each website task, follow this sequence:

1.  **Understand:** Summarize the site, audience, user tasks, goals,
    constraints, and unknowns.
2.  **Audit the project:** Inspect existing code, routes, assets,
    styles, components, and dependencies before changing anything.
3.  **Plan:** Define page structure, content needs, visual direction,
    design tokens, responsive behavior, and key interactions.
4.  **Ground:** Use supplied brand assets and verified information. Ask
    for missing critical facts; never invent proof.
5.  **Design:** Create a distinctive system suited to this specific
    project. Avoid default template compositions.
6.  **Implement:** Build semantic, responsive, accessible, functional
    components.
7.  **Populate:** Use specific, truthful copy and appropriate assets.
    Remove placeholder content before delivery.
8.  **Test:** Run checks and inspect the rendered website at multiple
    viewports.
9.  **Refine:** Fix the highest-impact usability, visual, accessibility,
    content, and performance problems.
10. **Report:** Summarize what changed, what was tested, any
    limitations, and what remains.

When time is limited, prioritize in this order: 1. Correct content and
core task. 2. Functional behavior. 3. Information hierarchy and
navigation. 4. Responsive behavior. 5. Accessibility. 6. Visual
consistency and distinctive art direction. 7. Motion and decorative
details.

## 20. The final self-critique

Before delivering, answer these questions honestly:

-   What does this site do, in one plain sentence?
-   Who is it for?
-   What is the primary user task?
-   Which design decisions are specific to this brand or product?
-   Which sections could be removed without losing value?
-   Is any copy vague, repetitive, or unsupported?
-   Are any cards, gradients, icons, badges, or animations merely
    decorative?
-   Does every interactive element work?
-   Can a keyboard user complete the main task?
-   Does the mobile experience feel intentionally designed?
-   Is the most important content available quickly?
-   What evidence supports the site's trust claims?
-   What did I actually test in a browser?
-   What remains uncertain or unverified?

If you cannot answer these questions, do not pretend the work is
complete. Investigate, revise, or clearly state the limitation.

## 21. Important nuance: do not turn this into a style prison

A minimalist site can be generic. A maximalist site can be excellent. A
gradient can be appropriate. A three-card layout can be the clearest
solution. A centered hero can be exactly right. A design is not bad
because it contains a fashionable pattern; it is bad when patterns are
used without purpose, context, or execution quality.

Do not penalize: - A common pattern that users understand and that fits
the task. - A design system that uses consistent components
intentionally. - A restrained visual style. - A page with few sections
because it answers the user's need efficiently. - AI assistance itself,
when the result is accurate, useful, original, and well tested.

The goal is not to evade visual detection. The goal is to deliver work
that has a reason to exist.

## 22. Reference sources

Use primary standards and established UX research as the foundation. The
informal "AI-built site" pattern lists are observational clues, not
universal laws.

1.  Nielsen Norman Group --- 10 Usability Heuristics for User Interface
    Design:\
    https://www.nngroup.com/articles/ten-usability-heuristics/
2.  W3C --- Web Content Accessibility Guidelines (WCAG) 2.2:\
    https://www.w3.org/TR/WCAG22/
3.  W3C WAI --- Understanding WCAG 2.2:\
    https://www.w3.org/WAI/WCAG22/Understanding/
4.  GOV.UK Design System --- Styles, components, and patterns:\
    https://design-system.service.gov.uk/
5.  Google Search Central --- Creating Helpful, Reliable, People-First
    Content:\
    https://developers.google.com/search/docs/fundamentals/creating-helpful-content
6.  Google Search Central --- Core Web Vitals:\
    https://developers.google.com/search/docs/appearance/core-web-vitals
7.  Baymard Institute --- Product Page UX Research:\
    https://baymard.com/research/product-page
8.  Baymard Institute --- Cart and Checkout UX Research:\
    https://baymard.com/research/checkout-usability
9.  Design Lounge --- "What reads as AI-made, measured" (44 AI-builder
    sites and 60 hand-designed sites; useful as a small observational
    comparison, not a definitive scientific detector):\
    https://www.designlounge.live/review

### Source interpretation notes

-   NN/g heuristics are broad usability principles, not a pixel-perfect
    design recipe.
-   WCAG is a normative accessibility standard; use the actual success
    criteria and supporting WAI guidance.
-   GOV.UK is a mature public-service design system. Borrow its clarity
    and documented patterns, not its visual identity for unrelated
    brands.
-   Baymard provides ecommerce-specific usability research; do not apply
    ecommerce rules to unrelated sites.
-   Google's people-first content guidance is about useful, reliable
    content, not a visual design checklist.
-   Core Web Vitals measure loading, responsiveness, and visual
    stability; they do not measure whether a design is beautiful or
    understandable.
-   Small observational lists of AI-builder patterns may identify
    recurring defaults, but cannot reliably determine how a particular
    site was made.

------------------------------------------------------------------------

**Operating instruction:** Build for the user, the task, and the
context. Make every major choice deliberate. Prefer evidence over
convention, clarity over decoration, and tested functionality over
impressive-looking mockups.
