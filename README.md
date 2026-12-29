# Next Chapter

A free, independent transition guide for Soldiers preparing to
leave the U.S. Army.

Next Chapter brings together separation deadlines, employment
resources, VA benefits, education, financial planning, health care
and relocation information.

**Current version:** 1.0 (in development)

**Built with:** HTML, CSS and SVG

Start with the [homepage](index.html) for three deadline reminders
and six resource categories. The main action opens the
[Timeline](pages/timeline.html), which has 13 expandable tasks across
five stages. Career, Benefits and About currently point to sections
on the homepage. The Benefits shortcut goes to VA disability.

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

The Timeline page helps Soldiers plan their transition through five
stages, from more than a year before separation to life after the Army.

Each stage includes expandable tasks, relevant deadlines and links
to official resources.

| Time remaining   | Guidance                                                   |
| ---------------- | ---------------------------------------------------------- |
| 12+ months       | TAP counseling and financial preparation                   |
| 6–12 months      | Career research, résumé development and training           |
| 180–90 days      | VA disability claims and TAP Capstone                      |
| Final 90 days    | Installation clearing, separation paperwork and relocation |
| After separation | Military records, health care and VA claim follow-up       |

I built a scroll-responsive navigation system using CSS to highlight
the current stage and preceding milestones. Browsers without native
scroll tracking support use the selected navigation link instead.

Soldiers should confirm their individual requirements and deadlines
with a Transition Assistance Program (TAP) counselor.

### Resource Directory

The homepage organizes official resources into six categories.

| Topic         | Resources                                                 |
| ------------- | --------------------------------------------------------- |
| Career        | Employment assistance, job training and career counseling |
| VA disability | Disability compensation and claims                        |
| Education     | GI Bill benefits and training programs                    |
| Finances      | Budgeting and financial preparation                       |
| Health care   | VA health care eligibility and enrollment                 |
| Relocation    | Moving and housing assistance                             |

### Navigation and Appearance

- Dark theme by default with a light option for the current page
- Navigation that stays in view when there is enough room
- Scroll-responsive milestone tracking
- Expandable tasks with visible deadlines
- Responsive layouts for desktop, tablet and mobile devices
- Keyboard navigation and reduced-motion support

## Technical Implementation

I'm developing version 1.0 using HTML and CSS to apply what I
learned during the first part of my full-stack development
training through VetBoss.

The current version requires no JavaScript, external frameworks
or build tools.

### Development Decisions

| Technology                         | How I used it                                                   |
| ---------------------------------- | --------------------------------------------------------------- |
| Semantic HTML                      | Organize page content and support keyboard navigation           |
| CSS Grid                           | Structure page layouts and position the timeline navigation     |
| Flexbox                            | Align navigation links, buttons and interface elements          |
| CSS custom properties              | Manage shared colors, typography, spacing and animations        |
| CSS `:has()`                       | Control theme switching and milestone progress                  |
| CSS `scroll-target-group`          | Track the current milestone as users scroll                     |
| CSS `:target-current`              | Highlight the active milestone                                  |
| CSS `:target`                      | Support milestone selection in browsers without scroll tracking |
| CSS `@supports`                    | Provide fallback behavior based on browser capabilities         |
| Native `<details>` and `<summary>` | Create expandable tasks without JavaScript                      |
| Inline SVG                         | Create scalable branding and interface icons                    |
| WebP                               | Reduce image file sizes                                         |
| `srcset` and `sizes`               | Allow browsers to select an appropriate image size              |

### Design

I wanted the website to feel welcoming to someone preparing for
civilian life. I chose midnight blue, copper and slate and
developed light and dark themes around those colors.

I use Manrope throughout the interface and reserve Bad Script
for my signature in the About section.

Shared CSS custom properties let me adjust colors, spacing and
typography across the website as I develop additional pages.

The Timeline page uses a connected series of milestones to help
Soldiers see where they are in the transition process. Important
deadlines remain visible when individual tasks are collapsed.

## Accessibility

The website includes the following accessibility features.

- Skip-to-content navigation
- Visible keyboard focus indicators
- Descriptive image alternative text
- Support for reduced-motion preferences
- Responsive typography
- Keyboard-accessible timeline entries
- Scroll positioning that accounts for the sticky header
- Visual indicators for the current navigation item

## Testing and Troubleshooting

I tested the homepage in Chrome and used Chrome DevTools to
review layouts at viewport widths ranging from 320px to 1440px.

During development, I identified and corrected several issues.

| Issue                                                                 | Resolution                                                   |
| --------------------------------------------------------------------- | ------------------------------------------------------------ |
| Navigation became crowded on smaller screens                          | Adjusted the breakpoint for compact navigation               |
| Resource descriptions had limited space on mobile                     | Changed the resource directory to a single-column layout     |
| Keyboard focus outlines were clipped inside expanded timeline entries | Adjusted overflow behavior using `:focus-within`             |
| The sticky header covered content during navigation                   | Adjusted scroll padding for desktop and mobile layouts       |
| Timeline progress only updated when a milestone was selected          | Added scroll-responsive tracking with a click-based fallback |
| Timeline tasks appeared outside the intended grid column              | Corrected the HTML nesting and content container             |
| Enlarged text pushed the logo, navigation and switch off the screen   | Let the logo and navigation wrap when space runs out         |
| The sticky header covered headings when text was enlarged             | Let the header scroll away when it needs too much space      |

I also tested keyboard navigation, theme switching, expandable
timeline entries and reduced-motion preferences on the homepage.

Desktop testing of the Timeline page confirmed that milestone
indicators advance as users scroll through the page in Chrome.

Claude Code helped find, fix and test the two enlarged-text problems.
Both pages were checked at 100% and 200% text size, from 320px to
1440px wide, in Chromium, Firefox and WebKit.

### Known limitations

[Pull request #9](https://github.com/patgouker/next-chapter/pull/9)
records the browser tests and two remaining cases.

- With custom text spacing, the header can cover up to 29px of a
  linked heading at widths of 320–345px and 701–740px.
- At 320px in WebKit, forcing the root font size to 200% in CSS can
  push part of the main heading below the viewport. The browser’s
  own text-size setting passed this check.

Physical phones, Safari on Apple devices and screen readers still
need testing. The [testing checklist](https://github.com/patgouker/next-chapter/issues/3)
tracks the remaining work. The [source review](https://github.com/patgouker/next-chapter/issues/5)
includes three Timeline links that currently lead to the same Army
TAP homepage.

### Lighthouse Results

I recorded these results using Chrome Lighthouse on a local
development version of the homepage in December 2026, before
the latest homepage redesign.

| Category       | Desktop | Mobile |
| -------------- | ------: | -----: |
| Performance    |     100 |     99 |
| Accessibility  |     100 |    100 |
| Best Practices |     100 |    100 |
| SEO            |     100 |    100 |

| Loading Metric           | Desktop | Mobile |
| ------------------------ | ------: | -----: |
| First Contentful Paint   |    0.4s |   1.4s |
| Largest Contentful Paint |    0.4s |   1.4s |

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

I'm developing Next Chapter 1.0 as a five-page website using
HTML and CSS. The homepage introduces the main transition topics,
and the Timeline page provides guidance based on the time
remaining before separation.

| Page     | Purpose                                                   | Status      |
| -------- | --------------------------------------------------------- | ----------- |
| Home     | Transition overview and resource directory                | In progress |
| Timeline | Separation milestones, deadlines and preparation guidance | In review   |
| Career   | SkillBridge, résumés, interviews and civilian employment  | Planned     |
| Benefits | VA disability, education, health care and other benefits  | Planned     |
| About    | Project background and purpose                            | Planned     |

Before releasing version 1.0, I plan to finish the remaining
pages, verify official resources, test across multiple browsers
and repeat the desktop and mobile Lighthouse audits.

### Future Releases

As I progress through my full-stack development training, I plan
to expand Next Chapter using the technologies I learn.

| Version | Technology | Proposed Features                                                           |
| ------- | ---------- | --------------------------------------------------------------------------- |
| 2.0     | JavaScript | Personalized timelines, deadline calculations and interactive checklists    |
| 3.0     | React      | Reusable components, interactive calendars and resource filtering           |
| 4.0     | MySQL      | Database-backed resource management through a server-side application       |
| 5.0     | Python     | Backend services, database integration and personalized transition planning |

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
