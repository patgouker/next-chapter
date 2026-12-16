# Next Chapter

Next Chapter is a free, independent website I built to help Soldiers
prepare for life after the U.S. Army.

It brings transition deadlines, career preparation, VA benefits,
education, financial planning, health care, and relocation resources
together in one place.

**Status:** Active development

## Why I Built It

I started building Next Chapter while preparing to leave the Army
after five years of service and learning software development
through SkillBridge.

I was applying for jobs, scheduling VA exams, researching education
benefits, and trying to figure out how much I needed to earn once
my military paycheck stopped. I had plenty of information available
to me. Keeping track of it was another story.

I wanted one place where I could find what I needed, understand
what applied to me, and know which deadlines were coming up.

That's why I built Next Chapter. If you're preparing to leave
the Army, I hope this makes your transition a little easier
than mine.

## Current Features

### Transition Timeline

Soldiers can review upcoming deadlines, expand individual milestones,
and follow links to official Army and VA guidance.

| Milestone          | Guidance                                                 |
| ------------------ | -------------------------------------------------------- |
| 365 days out       | Initial Transition Assistance Program (TAP) requirements |
| 180 to 90 days out | VA Benefits Delivery at Discharge (BDD) filing window    |
| 90 days out        | TAP Capstone requirements and final verification         |

The timeline currently uses deadlines relative to a Soldier's
separation date. Individual requirements should be confirmed
with a TAP counselor.

### Resource Directory

The homepage connects Soldiers directly to official resources
across six transition topics.

| Topic         | Resources                                                  |
| ------------- | ---------------------------------------------------------- |
| Career        | Employment assistance, job training, and career counseling |
| VA disability | Disability compensation and claims                         |
| Education     | GI Bill benefits and training programs                     |
| Finances      | Budgeting and financial preparation                        |
| Health care   | VA health care eligibility and enrollment                  |
| Relocation    | Moving and housing assistance                              |

### Navigation and Appearance

- Light and dark themes
- Sticky navigation for access to resources while scrolling
- Expandable timeline entries
- Responsive layouts for desktop, tablet, and mobile devices
- Keyboard navigation and reduced-motion support

## Technical Implementation

I built the current version of Next Chapter using HTML, CSS, and SVG.

I chose these technologies to apply what I learned during the first
part of my full-stack development training. The current version
requires no JavaScript, frameworks, or build tools.

### Development Decisions

| Technology                         | How I used it                                                 |
| ---------------------------------- | ------------------------------------------------------------- |
| Semantic HTML                      | Organize content and support keyboard navigation              |
| CSS Grid                           | Arrange the homepage, resource directory, and About section   |
| Flexbox                            | Align navigation links, buttons, and other interface elements |
| CSS custom properties              | Manage colors, typography, spacing, and animations            |
| CSS `:has()`                       | Switch between light and dark themes                          |
| Native `<details>` and `<summary>` | Create expandable timeline entries                            |
| CSS `@supports`                    | Enable dropdown animations in compatible browsers             |
| Inline SVG                         | Create scalable branding and interface icons                  |
| WebP                               | Reduce image file sizes while preserving image quality        |

### Design

I wanted Next Chapter to feel welcoming to someone preparing
for civilian life. I chose midnight blue, copper, and slate for
the site's color palette and developed coordinated light and
dark themes.

I use Manrope throughout the interface and reserve Bad Script
for my signature in the About section.

Shared CSS variables allow me to update the appearance of the
website as I develop additional pages.

## Accessibility and Performance

I built the following features into the homepage.

- Skip-to-content navigation
- Visible keyboard focus indicators
- Descriptive image alternative text
- Reduced-motion support
- Responsive typography and layouts
- Responsive image selection using `srcset` and `sizes`
- Lazy loading and asynchronous image decoding
- Scroll positioning that accounts for the sticky header

### Manual Testing

I tested the homepage in Chrome and used Chrome DevTools to
review layouts at viewport widths ranging from 320px to 1440px.

Testing helped me identify and correct several issues during
development.

| Issue                                                                 | Resolution                                                       |
| --------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Navigation became crowded on smaller screens                          | Adjusted the breakpoint for compact navigation                   |
| Resource descriptions had limited space on mobile                     | Introduced a single-column layout                                |
| Keyboard focus outlines were clipped inside expanded timeline entries | Adjusted overflow behavior when an entry contains keyboard focus |
| The sticky header partially covered content during navigation         | Adjusted scroll padding for desktop and mobile layouts           |

I also tested keyboard navigation, theme switching, expandable
timeline entries, and reduced-motion preferences.

Additional browser and accessibility testing is planned before
the first public release.

### Lighthouse Results

I recorded the following results using Chrome Lighthouse on the
local development version of the homepage in December 2026.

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

These results establish a baseline from before the homepage
redesign. I plan to repeat both audits once the redesign is
complete.

## Running Locally

Clone the repository.

```bash
git clone https://github.com/patgouker/next-chapter.git
```

Navigate to the project directory.

```bash
cd next-chapter
```

Open `index.html` in a modern browser or use Live Preview
in Visual Studio Code.

No package installations or build steps are required.
An internet connection is needed to load Google Fonts
and access external resources.

## Development Roadmap

### Next Chapter 1.0

I'm developing Next Chapter 1.0 as a multi-page website using
HTML and CSS. The homepage introduces the main transition topics,
with dedicated pages planned for more detailed guidance.

| Page     | Purpose                                                   | Status      |
| -------- | --------------------------------------------------------- | ----------- |
| Home     | Transition overview and resource directory                | In progress |
| Timeline | Expanded milestones, deadlines, and preparation guidance  | Planned     |
| Career   | SkillBridge, résumés, interviews, and civilian employment | Planned     |
| Benefits | VA disability, education, health care, and other benefits | Planned     |
| About    | Project background, purpose, and future development       | Planned     |

Before releasing version 1.0, I plan to complete the remaining
pages, review official resources, test across multiple browsers,
and repeat the desktop and mobile Lighthouse audits.

### Future Development

As I learn JavaScript, React, MySQL, and Python through SkillBridge,
I'll use Next Chapter to apply what I've learned to problems
I experienced during my own transition.

Features I'm interested in developing include:

- Personalized timelines based on separation dates
- Automatic deadline calculations
- Interactive checklists and progress tracking
- Saved transition plans and theme preferences
- Searchable resources
- A military and civilian compensation comparison tool
- Transition guidance for additional service branches

## Feedback

I welcome feedback from service members, veterans, military
families, and developers.

If you find outdated information, encounter an accessibility
issue, or have a suggestion, please
[open an issue](https://github.com/patgouker/next-chapter/issues).

Please keep sensitive personal information, medical records,
military documents, and classified information out of public
submissions.

## Author

**Patrick J. Gouker II**

U.S. Army Sergeant transitioning into software development
through SkillBridge.

[LinkedIn](https://www.linkedin.com/in/patrick-gouker) |
[GitHub](https://github.com/patgouker)

## Disclaimer

Next Chapter is an independent educational project and is not
affiliated with or endorsed by the Department of Defense,
the Department of Veterans Affairs, the U.S. Army, or any other
government agency.

Requirements, deadlines, and eligibility criteria can change.
Confirm individual circumstances with the appropriate government
agency or qualified professional.

---

© 2026 Patrick J. Gouker II
