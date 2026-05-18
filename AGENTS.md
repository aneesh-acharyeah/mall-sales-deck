# AGENTS.md

## Project Context

This repository is for a screening assignment based on:

- `C:\mall-sales-deck\Mall - Screening Assignment.pdf`

The assignment is to build a premium, interactive, browser-based sales deck for one of the world's largest shopping malls. The output should behave like a self-contained presentation deck or DigiDeck-style sales tool, not like a generic marketing website.

The deck should help a mall commercial team pitch prospective:

- Retail tenants, including luxury, flagship, mid-tier, food and beverage, and pop-up operators
- Corporate sponsors and brand partners
- Event promoters, producers, and production companies
- Venue or activation partners for performing arts, expo, convention, or entertainment spaces

The core experience should make the viewer understand, within seconds, why the chosen mall is commercially different and why they should be part of it.

## Product Goal

Build the tool that replaces a fragmented sales process where a rep currently jumps between:

- YouTube videos
- Static PDF decks
- Demographic spreadsheets
- Verbal narration
- Separate venue, leasing, and sponsorship documents

The final product should let the experience tell the story by itself. It must work both when screen-shared by a salesperson and when sent as a standalone link to a prospect.

## Required Interpretation

Treat this as an interactive presentation deck, not a normal website.

Good direction:

- Non-linear sales deck
- Cinematic overview
- Modular content
- Strong media-first storytelling
- Premium, minimal interface
- Clear commercial CTAs
- Expandable leasing, sponsorship, and events modules

Avoid:

- Generic landing page structure
- Blog-like pages
- Long text-heavy sections
- Static HTML slide export
- Decoration-only video
- Overly busy dashboards
- Marketing fluff without business action

## Subject Selection

The assignment allows any of the world's largest shopping malls. The PDF recommends North American malls for familiarity and asset availability, but does not require that.

Good candidate malls include:

- Mall of America
- West Edmonton Mall
- American Dream
- Dubai Mall
- Aventura Mall
- King of Prussia Mall

Selection criteria:

- Strong public media assets
- Clear scale and destination value
- Entertainment, attractions, or venue components
- Retail and luxury story
- Sponsorship and event potential
- Enough credible public facts for a persuasive deck

If no subject has been chosen yet, recommend choosing one with the best balance of public assets and business story. Dubai Mall has especially strong relevance because the assignment itself references its website, but a North American mall may be easier if deployment and audience familiarity matter.

## Core Audience

The viewer is a commercial decision-maker at a brand, agency, retailer, hospitality group, sponsor, or production company.

They care about:

- Foot traffic and audience quality
- Brand adjacency
- Location and access
- Demographics and regional draw
- Event infrastructure
- Sponsorship inventory
- Premium/luxury positioning
- Operational credibility
- Clear next steps

Every section should move the viewer toward one or more actions:

- Submit a leasing inquiry
- Start a sponsorship conversation
- Book an event or venue
- Request a private walkthrough
- Download or open a tailored module

## Minimum Deliverable: Phase 1

Build a world-class interactive overview of the selected mall.

Suggested story beats from the PDF:

1. Opening
   - Cinematic intro with video or rich animation
   - Immediate impact: scale, energy, differentiation
   - Viewer should feel ambition within seconds

2. Why This Property
   - Location
   - Access
   - Scale
   - Visitor demographics
   - Regional reach
   - Data-driven but visually compelling

3. Retail
   - Retail environment
   - Key tenants
   - Category mix
   - Growth trajectory or future potential

4. Luxury
   - Premium positioning
   - Luxury wing or high-end tenant presence if applicable
   - Visual restraint and strong brand adjacency

5. Dining and Lifestyle
   - Food as a destination driver
   - Lifestyle, hospitality, and dwell-time story

6. Attractions and Entertainment
   - Attractions that make the mall a destination
   - Theme park, aquarium, rink, theater, experiential retail, or other major draws

7. Events and Platform
   - Concerts
   - Product launches
   - Celebrity appearances
   - Brand activations
   - Corporate events
   - Expo, convention, performing arts, or venue potential

Include event hosting, performing arts, and exposition/convention opportunities. If the chosen mall does not have these, it is acceptable to design them hypothetically as future modules.

## Expandable Architecture: Phase 2 Thinking

Phase 1 is the main deliverable, but the code and UX should clearly support deeper modules.

Possible working sub-sections:

- Events Module
  - Event hosting capabilities
  - Past highlights
  - Venue specs
  - Booking CTA

- Sponsorship Module
  - Partnership tiers
  - Audience data
  - Activation examples
  - Media inventory
  - CTA to discuss sponsorship

- Leasing Paths
  - Luxury leasing
  - Retail leasing
  - Food and beverage leasing
  - Pop-up activations
  - Tailored value propositions per segment

- Venue-Specific Modules
  - Performing arts center
  - Expo hall
  - Entertainment venue
  - Outdoor plaza
  - Convention or activation space

Architecture should make modules data-driven where possible, with content grouped in reusable structures rather than hardcoded across unrelated components.

## Experience Requirements

The deck must be:

- Interactive and non-linear
  - Viewer controls the journey.
  - Avoid forcing a simple next-slide-only path.

- Video-first
  - Video is the primary storytelling medium.
  - Use autoplay, background video, scroll-triggered video, or embedded video where appropriate.
  - Video must support the narrative, not sit as decoration.

- Premium and minimal
  - Inspired by Apple, Hermes, Tesla, high-end fashion, and modern venue sales tools.
  - Minimal chrome.
  - Maximum visual impact.

- High-energy
  - Should also capture the scale and energy of Disney, Universal, Sphere, SoFi Stadium, Madison Square Garden, and The O2.

- Responsive
  - Must work flawlessly on desktop and tablet.
  - Mobile-friendly is a bonus.

- Performant
  - Target 90+ Lighthouse performance.
  - Lazy load heavy media.
  - Optimize assets.
  - Avoid layout jank.

- Deployable
  - Must support a public live URL through Vercel, Netlify, GitHub Pages, or similar.

- Cleanly documented
  - README should include tech stack, setup instructions, design decisions, asset notes, AI tools used, and deployment instructions.

## Evaluation Criteria

The PDF weights submissions as follows:

- Visual and UX Design: 30%
  - Premium feel
  - Intuitive and delightful interaction design
  - Holds attention

- Technical Execution: 25%
  - Code quality
  - Architecture
  - Performance
  - Responsive behavior
  - Deployment readiness

- AI Integration: 15%
  - Effective use of AI-generated assets
  - AI-assisted design or production acceleration
  - Quality and appropriateness of generated visuals

- Storytelling and Strategy: 15%
  - Compelling commercial story
  - Clear business action
  - Tenant, sponsor, and event partner relevance

- Expandability: 10%
  - Modular codebase
  - Can grow into sub-modules without rewrite

- Attention to Detail: 5%
  - Typography
  - Spacing
  - Loading states
  - Edge cases
  - README quality

## Submission Requirements

Final submission should include:

- Live public URL
- Public GitHub repository
- Clean folder structure
- Meaningful commits if possible
- README with:
  - Tech stack
  - Setup instructions
  - Design decisions
  - AI tools used
  - Asset sources
  - Deployment instructions
- Optional 1 to 2 page write-up:
  - Design rationale
  - How AI was used
  - What would improve with more time

Submission email from PDF:

- `medi@liat.ai`

## Reference Links From The PDF

The embedded PDF links were inspected. Use these as inspiration, not as content sources unless the chosen mall is the source.

### Subject List

- `https://en.wikipedia.org/wiki/Shopping_mall`
  - Note: The PDF label says "Wikipedia - List of the World's Largest Shopping Malls", but the actual embedded link points to the general Shopping mall article.

### Interactive Deck / DigiDeck References

- `https://www.thedigideck.com/`
  - Useful for modular, personalized, governed sales presentations.

- `https://caruso.v5.platform.sportsdigita.com/w2o4x1u81how2ph1ok7r1r8g0j`
  - JS-heavy DigiDeck example. Treat as format inspiration if accessible in a browser.

- `https://celebrity-cruises.v5.platform.sportsdigita.com/ky0wu21rj92h5m3nqxgm13gr9j50`
  - JS-heavy DigiDeck example. Treat as format inspiration if accessible in a browser.

- `https://tdgarden.v5.platform.sportsdigita.com/boston-bruins`
  - JS-heavy DigiDeck example. Treat as venue sales inspiration if accessible in a browser.

- `https://spurs.v5.platform.sportsdigita.com/pymzu6qkygot1tzt0i30h67n`
  - JS-heavy DigiDeck example. Treat as sports and venue sales inspiration if accessible in a browser.

### Retail / Real Estate / Destination Storytelling

- `https://thedubaimall.com/`
  - Especially relevant for content structure.
  - Includes shop, dine, stay, entertain, Fashion Avenue, aquarium, events, exhibition center, tenant portal, and leasing paths.

### Experiential / Entertainment / Theme Park

- `https://disneyland.disney.go.com/`
  - Useful for destination energy, planning, attractions, and clear navigation.

- `https://www.universalorlando.com/web/en/us/theme-parks/universal-studios-florida`
  - Useful for immersive entertainment storytelling and attraction-led structure.

### Luxury UI / High-End Brand Inspiration

- `https://www.apple.com/`
  - Minimal product storytelling, sharp CTAs, large media, calm confidence.

- `https://www.tesla.com/`
  - Full-bleed product-led pages, minimal navigation, direct CTAs.

- `https://www.nike.com/`
  - Bold brand voice, campaign energy, lifestyle media.

- `https://www.louisvuitton.com/`
  - Luxury pacing, country gateway, high-end restraint.

- `https://www.hermes.com/`
  - Editorial luxury, sparse copy, refined product navigation.

- `https://www.gucci.com/`
  - Rich fashion navigation, appointment/service orientation, world-building.

- `https://www.ysl.com/`
  - Stark luxury tone, cinematic references, minimal interface.

### Venue Inspiration Mentioned In The PDF

These were named in the PDF as references, though not all were embedded as links:

- `https://www.thesphere.com/home`
  - Immersive shows, premium suites, group ticketing, partnership path.

- `https://www.msg.com/madison-square-garden`
  - Event categories, premium hospitality, tours, concessions, venue FAQs.

- `https://www.sofistadium.com/stadium/`
  - Host an event, suites, tours, partnerships, large-scale venue positioning.

- `https://www.theo2.co.uk/`
  - Events, premium seating, outlet shopping, dining, attractions, venue hire.

## Design Direction

The final product should feel:

- Modern
- Confident
- Cinematic
- Premium
- Commercially focused
- High-energy
- Easy to navigate
- Impossible to ignore

Preferred visual system:

- Strong first viewport with the mall name and actual mall/media signal
- Full-bleed video or imagery where possible
- Elegant typography
- Small, precise UI controls
- Sparse but high-impact copy
- Data moments that feel designed, not like spreadsheet screenshots
- Clear section navigation
- Reusable content modules
- Strong CTAs at natural decision points

Avoid:

- Generic SaaS dashboard styling
- Generic real estate brochure styling
- Excessive cards
- Text-heavy walls
- Decorative gradients without content purpose
- Stock-like imagery if real or generated destination-specific imagery is available
- A normal homepage/landing page as the main experience

## Interaction Ideas

Useful interaction patterns:

- Opening cinematic sequence with skip control
- Persistent but subtle section rail
- Non-linear chapter navigation
- Mode switcher for Tenant, Sponsor, and Event Partner perspectives
- Interactive metrics strip
- Scroll-triggered media transitions
- Hotspots on a map or property overview
- Expandable module previews
- CTA drawer or inquiry panel
- Short video reels per section
- Prospect-specific pathways

All interactions should serve storytelling or sales clarity. Do not add interaction just for novelty.

## Content Strategy

Write copy as if it is for a premium sales presentation.

Voice:

- Direct
- Confident
- Commercial
- Elegant
- Concrete

Avoid:

- Overexplaining
- Generic adjectives without proof
- Long paragraphs
- Internal implementation language
- Tutorial-style copy

Each section should answer:

- Why should this prospect care?
- What commercial opportunity does this create?
- What proof or signal supports it?
- What action should they take next?

## Asset Strategy

Use publicly available assets from the chosen property:

- Official videos
- Official website imagery
- Press materials
- Promotional content
- Social or YouTube embeds where legally and technically appropriate

Supplement with AI-generated visuals where real assets are unavailable or insufficient.

Asset quality matters. Avoid low-resolution, generic, or unrelated imagery.

For performance:

- Lazy load heavy assets.
- Use responsive image sizes.
- Prefer compressed formats.
- Avoid blocking video where possible.
- Provide poster images or fallbacks.

Document asset sources in README.

## Technical Guidance

Use the repo's existing stack once one exists. If starting from scratch, choose a modern, deployable frontend stack that supports performance and rich interactions.

Likely good options:

- Vite + React + TypeScript
- Next.js if routing/image optimization is useful
- Framer Motion or GSAP only if interaction complexity justifies it
- CSS modules, Tailwind, or standard CSS depending on chosen project style

Technical priorities:

- Fast first load
- Clean component structure
- Content modules separated from presentation components
- Responsive desktop/tablet design
- Accessible navigation and controls
- Graceful reduced-motion behavior
- Clear loading states for media
- No broken links or placeholder CTAs in final

Suggested structure if starting from scratch:

```text
src/
  assets/
  components/
    deck/
    navigation/
    media/
    metrics/
    modules/
  content/
    mall.ts
    references.ts
  pages/
  styles/
```

## Quality Bar

Before considering the work complete:

- The first 10 seconds feel impressive and specific to the chosen mall.
- Navigation is non-linear and obvious.
- Video or rich media drives the story.
- Desktop and tablet layouts are polished.
- Mobile is at least usable if possible.
- CTAs are visible and business-specific.
- There is at least one sign of expandable architecture.
- No obvious placeholder content remains.
- README explains setup, stack, design decisions, AI use, assets, and deployment.
- The app can be deployed to a public URL.
- Lighthouse performance should target 90+.

## Current Status

As of this file's creation:

- The assignment PDF has been read end to end.
- The embedded links have been extracted and visited.
- No application code exists yet in the repository.
- The mall subject has not yet been finalized.
- The next recommended step is to choose the mall, gather source assets/facts, then scaffold the interactive deck.

