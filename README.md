# Next Chapter

A free, independent transition guide for Soldiers preparing to
leave the U.S. Army.

Next Chapter brings together separation deadlines, employment
resources, VA benefits, education, financial planning, health care
and relocation information.

**Current version:** 1.0 (in development)  
**Built with:** HTML, CSS and SVG

## Why I Built It

I started building Next Chapter while preparing to leave the Army
after five years of service.

Between applying for jobs, researching benefits and figuring out
how much I needed to earn as a civilian, I found myself going
back and forth between several different websites.

I had plenty of resources available to me. Keeping track of them
was another story.

I wanted one place where I could see which deadlines were coming
up, understand what applied to me and find the official guidance
I needed.

## Current Features

### Transition Timeline

Soldiers can expand individual milestones and follow links to
official Army and VA guidance.

| Milestone | Guidance |
| --- | --- |
| 365 days out | Initial Transition Assistance Program (TAP) requirements |
| 180 to 90 days out | VA Benefits Delivery at Discharge (BDD) filing window |
| 90 days out | TAP Capstone requirements and final verification |

The timeline currently displays milestones relative to a Soldier's
separation date. Soldiers should confirm their individual
requirements with a TAP counselor.

### Resource Directory

The homepage organizes official resources into six categories.

| Topic | Resources |
| --- | --- |
| Career | Employment assistance, job training and career counseling |
| VA disability | Disability compensation and claims |
| Education | GI Bill benefits and training programs |
| Finances | Budgeting and financial preparation |
| Health care | VA health care eligibility and enrollment |
| Relocation | Moving and housing assistance |

### Navigation and Appearance

- Light and dark themes
- Expandable timeline entries
- Sticky navigation
- Responsive layouts for desktop, tablet and mobile devices
- Keyboard navigation and reduced-motion support

## Technical Implementation

I'm developing version 1.0 using HTML and CSS to apply what I
learned during the first part of my full-stack development
training through VetBoss.

The homepage requires no JavaScript, external frameworks or
build tools.

### Development Decisions

| Technology | Implementation |
| --- | --- |
| Semantic HTML | Organizes page content and navigation |
| CSS Grid | Controls the homepage, resource directory and About layouts |
| Flexbox | Aligns navigation links, buttons and interface elements |
| CSS custom properties | Manages shared colors, typography, spacing and animations |
| CSS `:has()` | Switches between light and dark themes |
| Native `<details>` and `<summary>` | Allows users to expand timeline entries without JavaScript |
| CSS `@supports` | Enables additional animations in compatible browsers |
| Inline SVG | Displays scalable branding and interface icons |
| WebP | Reduces image file sizes |
| `srcset` and `sizes` | Allows browsers to select an appropriate image size |

### Design

I wanted the website to feel welcoming to someone preparing for
civilian life. I chose midnight blue, copper and slate and
developed light and dark themes around those colors.

I use Manrope throughout the interface and reserve Bad Script
for my signature in the About section.

Shared CSS custom properties let me adjust colors, spacing and
typography across the website as I develop additional pages.

## Accessibility

The current homepage includes the following features.

- Skip-to-content navigation
- Visible keyboard focus indicators
- Descriptive image alternative text
- Reduced-motion preferences
- Responsive typography
- Keyboard-accessible timeline entries
- Scroll positioning that accounts for the sticky header

## Testing and Troubleshooting

I tested the homepage in Chrome and used Chrome DevTools to
review layouts at viewport widths ranging from 320px to 1440px.

During testing, I identified and corrected several issues.

| Issue | Resolution |
| --- | --- |
| Navigation became crowded on smaller screens | Adjusted the breakpoint for compact navigation |
| Resource descriptions had limited space on mobile | Changed the resource directory to a single-column layout |
| Keyboard focus outlines were clipped inside expanded timeline entries | Adjusted overflow behavior using `:focus-within` |
| The sticky header covered content during navigation | Adjusted scroll padding for desktop and mobile layouts |

I also tested keyboard navigation, theme switching, expandable
timeline entries and reduced-motion preferences.

Additional browser and accessibility testing is planned before
the first public release.

### Lighthouse Results

I recorded these results using Chrome Lighthouse on a local
development version of the homepage in December 2026, before
the latest homepage redesign.

| Category | Desktop | Mobile |
| --- | ---: | ---: |
| Performance | 100 | 99 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |

| Loading Metric | Desktop | Mobile |
| --- | ---: | ---: |
| First Contentful Paint | 0.4s | 1.4s |
| Largest Contentful Paint | 0.4s | 1.4s |

These results provide a performance baseline for comparison.
I plan to repeat both audits before releasing version 1.0.

## Running Locally

Clone the repository and navigate to the project directory.

```bash
git clone https://github.com/patgouker/next-chapter.git
cd next-chapter
```

Open `index.html` in a modern browser or use Live Preview in
Visual Studio Code.

No package installations or build steps are required.

An internet connection is needed to load Google Fonts and
access external resources.

## Development Roadmap

### Version 1.0 — HTML and CSS

The first release will include five pages.

| Page | Purpose | Status |
| --- | --- | --- |
| Home | Transition overview and resource directory | In progress |
| Timeline | Separation milestones, deadlines and preparation guidance | Planned |
| Career | SkillBridge, résumés, interviews and civilian employment | Planned |
| Benefits | VA disability, education, health care and other benefits | Planned |
| About | Project background and purpose | Planned |

Before releasing version 1.0, I plan to finish the remaining
pages, verify official resources, test across multiple browsers
and repeat the desktop and mobile Lighthouse audits.

### Future Releases

As I progress through my full-stack development training, I plan
to expand Next Chapter using the technologies I learn.

| Version | Technology | Proposed Features |
| --- | --- | --- |
| 2.0 | JavaScript | Personalized timelines, deadline calculations and interactive checklists |
| 3.0 | React | Reusable components, resource filtering and more complex user interactions |
| 4.0 | MySQL | Database-backed resource management through a server-side application |
| 5.0 | Python | Backend services, database integration and personalized transition planning |

These milestones may change as I develop and test new features.

I'm also interested in developing a military and civilian
compensation comparison tool and expanding the guide to support
additional service branches.

## Feedback

If you find outdated information, encounter an accessibility
issue or have a suggestion, please
[open an issue](https://github.com/patgouker/next-chapter/issues).

Please keep personal information, medical records, military
documents and sensitive government information out of public
submissions.

## Author

**Patrick J. Gouker II**

U.S. Army intelligence analyst studying full-stack development
through the DoD SkillBridge program.

[LinkedIn](https://www.linkedin.com/in/patrick-gouker) |
[GitHub](https://github.com/patgouker)

## Disclaimer

Next Chapter is an independent educational project and is not
affiliated with or endorsed by the Department of Defense,
the Department of Veterans Affairs, the U.S. Army or any other
government agency.

Requirements, deadlines and eligibility criteria can change.
Confirm individual circumstances with the appropriate government
agency or qualified professional.

---

© 2026 Patrick J. Gouker II
