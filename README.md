# Next Chapter

Next Chapter is a free, independent resource I built to help Soldiers
prepare for life after the U.S. Army.

The website brings transition deadlines, career preparation,
education, VA benefits, financial planning, health care, and
relocation resources together in one place.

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
I built Next Chapter in the hope that someone preparing to leave
the Army would have an easier time finding those answers than I did.

## Current Features

### Transition Timeline

Soldiers can review upcoming milestones, expand individual entries,
and access official guidance without leaving the timeline to search
for supporting information.

| Milestone | Guidance |
| --- | --- |
| 365 days out | Initial Transition Assistance Program requirements |
| 180 to 90 days out | VA Benefits Delivery at Discharge filing window |
| 90 days out | TAP Capstone requirements |

The timeline currently uses relative deadlines. Soldiers should
confirm their individual requirements with their TAP counselor.

### Resource Directory

The homepage connects visitors directly to official resources
across six transition topics.

| Topic | Resources |
| --- | --- |
| Career | Employment assistance, training, and career counseling |
| VA Benefits | Disability compensation and claims |
| Education | GI Bill benefits and education programs |
| Finances | Budgeting and financial preparation |
| Health Care | VA health care eligibility and enrollment |
| Relocation | Moving and housing assistance |

## Technical Implementation

I built the current version using HTML, CSS, and SVG without
JavaScript, frameworks, or external component libraries.

### Development Decisions

| Decision | Purpose |
| --- | --- |
| Semantic HTML | Provide meaningful page structure and native keyboard functionality |
| CSS Grid and Flexbox | Adapt layouts to different screen sizes |
| Native `<details>` and `<summary>` | Support expandable milestones without JavaScript |
| CSS custom properties | Maintain consistent colors, typography, and spacing |
| CSS `:has()` selector | Control light and dark themes across the website |
| Responsive WebP images | Deliver appropriately sized photography for different devices |
| Inline SVG | Keep interface graphics scalable and lightweight |

The timeline uses CSS height interpolation to animate expanding
and collapsing content in supporting browsers. Its underlying
functionality remains available without the animation.

## Accessibility and Performance

I incorporated accessibility and performance considerations
throughout development, including:

- Keyboard navigation and visible focus indicators
- Skip-to-content navigation
- Reduced-motion support
- Descriptive image alternative text
- Responsive typography and layouts
- Lazy loading and asynchronous image decoding
- Responsive image selection using `srcset` and `sizes`

### Lighthouse Results

I recorded the following results using Chrome Lighthouse against
the local development version of the homepage in December 2026.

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

These results establish a baseline from before the homepage
redesign. Updated desktop and mobile audits are planned once
the redesign is complete.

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

No dependencies, package installations, or build tools are
required. An internet connection is needed to load Google Fonts
and access external resources.

## Development Roadmap

### Completed

- [x] Responsive homepage introduction
- [x] Interactive transition timeline
- [x] Custom light and dark mode switch
- [x] Custom SVG branding and favicon
- [x] Official resource directory links
- [x] Responsive image optimization
- [x] Initial Lighthouse audits

### In Progress

- [ ] Resource directory redesign
- [ ] About section and footer refinements
- [ ] Mobile and tablet refinements
- [ ] Accessibility and cross-browser testing
- [ ] Updated Lighthouse audits
- [ ] Public website deployment

### Planned

- [ ] Individual transition guides
- [ ] Personalized transition timeline
- [ ] Separation date calculator
- [ ] Interactive checklist and progress tracking
- [ ] Persistent theme preferences
- [ ] Civilian compensation comparison tool
- [ ] Resources for additional military service branches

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
