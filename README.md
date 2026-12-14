# Next Chapter

A free, independent resource helping Soldiers prepare for life
after the U.S. Army.

Next Chapter brings career preparation, education, VA benefits,
financial planning, healthcare, and relocation resources together
in one place.

## Why I Built This

I started building Next Chapter while preparing to leave the Army
after five years of service and learning software development
through SkillBridge.

Between applying for jobs, scheduling VA exams, researching
education benefits, and figuring out how much I needed to earn
once my military paycheck stopped, I had plenty of information
available to me. Keeping track of it was another story.

I wanted a single place where I could find reliable resources,
understand which ones applied to me, and know what deadlines
were coming up.

I built Next Chapter with the hope that someone preparing to
leave the Army would have an easier time finding answers than
I did.

## Features

- Responsive layouts for desktop, tablet, and mobile devices
- Light and dark mode
- Custom SVG icons and branding
- Keyboard-accessible navigation
- Reduced-motion support
- Responsive image loading
- Direct links to official government resources

## Transition Resources

The following resources are planned for the initial release.

| Resource            | Purpose                                                                       |
| ------------------- | ----------------------------------------------------------------------------- |
| Transition Timeline | Organize important milestones and deadlines leading up to separation.         |
| Career              | Translate military experience, build a résumé, and prepare for interviews.    |
| VA Benefits         | Understand the disability claims process and explore available benefits.      |
| Education           | Research the GI Bill, certifications, and career training opportunities.      |
| Finances            | Prepare a civilian budget, compare compensation, and plan for income changes. |
| Healthcare          | Explore healthcare coverage options before and after separation.              |
| Relocation          | Prepare for moving, finding housing, and settling into a new community.       |

## Built With

- HTML5 for semantic page structure
- CSS3 for responsive layouts, typography, and theming
- SVG for custom icons and branding
- WebP for optimized photography
- Google Fonts for typography

The current version uses HTML and CSS without JavaScript,
frameworks, or external UI component libraries.

## Design

Next Chapter uses a civilian-focused visual identity with warm
colors, readable typography, and straightforward navigation.

The design gives visitors a clear starting point and allows
them to explore individual topics based on their circumstances.

### Typography

| Typeface         | Usage                               |
| ---------------- | ----------------------------------- |
| Manrope          | Navigation, headings, and body text |
| Instrument Serif | Branding and About section heading  |
| Lora             | Hero heading emphasis               |
| Bad Script       | Author signature                    |

## Accessibility

Accessibility considerations include:

- Semantic HTML and logical heading structure
- Keyboard navigation
- Visible keyboard focus indicators
- Skip-to-content navigation
- Support for reduced-motion preferences
- Descriptive image alternative text
- Decorative SVGs hidden from screen readers
- Scalable typography and responsive layouts

Accessibility testing is ongoing as new features are introduced.

## Performance

Performance optimizations include:

- Responsive images using srcset and sizes
- WebP image compression
- Lazy loading for below-the-fold photography
- Asynchronous image decoding
- Consolidated Google Fonts requests
- Preconnected font origins
- Lightweight inline SVG graphics

### Lighthouse Results

The following scores were recorded using Chrome Lighthouse
against the local development version of the homepage in
December 2026.

| Category       | Desktop | Mobile |
| -------------- | ------: | -----: |
| Performance    |     100 |     99 |
| Accessibility  |     100 |    100 |
| Best Practices |     100 |    100 |
| SEO            |     100 |    100 |

### Loading Metrics

| Metric                   | Desktop | Mobile |
| ------------------------ | ------: | -----: |
| First Contentful Paint   |    0.4s |   1.4s |
| Largest Contentful Paint |    0.4s |   1.4s |

Results may vary depending on hosting, network conditions,
device capabilities, and testing environment. Automated audits
are supplemented by manual testing as development continues.

## Project Structure

```text
next-chapter/
├── css/
│   └── styles.css
├── images/
│   ├── favicon.svg
│   ├── patrick-gouker-480.webp
│   └── patrick-gouker-720.webp
├── pages/
├── index.html
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser
- A code editor such as Visual Studio Code

### Running Locally

1. Download or clone the repository.
2. Open the project folder in your preferred code editor.
3. Open `index.html` in your browser or use Live Preview
   in Visual Studio Code.

No package installations or build tools are required.

An internet connection is required to load Google Fonts and
access external resources.

## Roadmap

### Phase 1 — Foundation

- [x] Homepage structure and layout
- [x] Responsive desktop, tablet, and mobile design
- [x] Custom SVG logo and favicon
- [x] Resource navigation cards
- [x] Light and dark mode
- [x] Accessibility improvements
- [x] Responsive image optimization
- [x] Initial Lighthouse audits
- [ ] Public deployment

### Phase 2 — Transition Resources

- [ ] Transition timeline
- [ ] Career preparation guide
- [ ] VA benefits guide
- [ ] Education resources
- [ ] Financial planning guide
- [ ] Healthcare resources
- [ ] Relocation guide
- [ ] Official source verification and review dates

### Phase 3 — Interactive Features

- [ ] Persistent theme preferences
- [ ] Personalized transition timeline
- [ ] Separation date calculator
- [ ] Interactive transition checklist
- [ ] Progress tracking
- [ ] Resource search and filtering
- [ ] Civilian compensation comparison tool

### Phase 4 — Expansion

- [ ] Resources for additional military service branches
- [ ] Resources for veterans who have already separated
- [ ] Community feedback and suggested resources
- [ ] Expanded career and education tools

## Project Status

**Active development**

The homepage has been implemented. Individual transition
guides and interactive tools are planned for future releases.

Some internal navigation links currently point to pages that
are still in development.

## Information and Accuracy

Military transition requirements, benefits, eligibility criteria,
and application procedures can change.

Next Chapter aims to provide clear explanations supported by
official sources. Visitors should confirm requirements and
eligibility with the appropriate government agency or qualified
professional before making decisions.

## Feedback

Feedback is welcome, particularly from service members,
veterans, and military families with firsthand transition
experience.

Suggestions for improving accessibility, identifying outdated
information, and adding useful resources can be submitted
through GitHub Issues.

Please do not include sensitive personal information, medical
records, military documents, or classified information in
public submissions.

## Author

**Patrick J. Gouker II**

U.S. Army Sergeant transitioning into software development
through SkillBridge.

[Connect with me on LinkedIn](https://www.linkedin.com/in/patrick-gouker)

## Disclaimer

Next Chapter is an independent educational resource and is not
affiliated with or endorsed by the Department of Defense, the
Department of Veterans Affairs, the U.S. Army, or any other
government agency.

The information provided is intended for general educational
purposes and does not constitute legal, financial, medical,
or individualized benefits advice.

---

© 2026 Patrick J. Gouker II
