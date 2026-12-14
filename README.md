# Video Testimonials

A reusable skill specification for designing and implementing an accessible, conversion-focused customer video testimonial page with technical SEO and JSON-LD structured data.

This repository currently contains the implementation brief/skill document. It is **not a finished web application** and does not yet include a runnable frontend, package manifest, or installed dependencies.

## What this project helps you build

The skill guides an AI coding assistant or developer to create a customer testimonial page with:

- A conversion-focused hero section and primary call to action.
- Interactive category/use-case filters.
- A featured customer video.
- A responsive testimonial grid supporting both 16:9 and 9:16 videos.
- Click-to-play video facades so heavy players are loaded only after user interaction.
- Customer quotes, ratings, reviewer details, and accessible transcripts.
- A final conversion CTA.
- JSON-LD structured data connecting the page, testimonial list, videos, publisher, and eligible review/rating information.

## Repository contents

| File | Purpose |
| --- | --- |
| `video_testimonial_page_json_ld_skill.md` | Main skill and build specification, including UX requirements, schema guidance, JSON-LD example, TypeScript data model, and execution checklist. |
| `README.md` | Project overview, recommended implementation stack, and usage guidance. |
| `LICENSE` | MIT License. |

## Recommended tech stack

The skill document allows the implementation framework to be selected based on the project. The following is a recommended default stack, **not a claim that these tools are already implemented in this repository**.

| Layer | Recommended technology | Why |
| --- | --- | --- |
| Framework | Next.js (React) | Server rendering and routing for a fast, crawlable page. |
| Language | TypeScript | Typed testimonial data and safer schema generation. |
| Styling | Tailwind CSS | Responsive layouts and consistent UI styling. |
| Structured data | Schema.org JSON-LD | Machine-readable `WebPage`, `Organization`, `ItemList`, `VideoObject`, and review entities where applicable. |
| Video delivery | Direct MP4/HLS or an embed provider such as YouTube, Vimeo, or Mux | Supports the video source/embed options described in the skill. |
| Accessibility | Semantic HTML and accessible keyboard controls | Supports keyboard operation, labels, and readable transcripts. |
| Quality checks | Google Rich Results Test, Schema Markup Validator, Lighthouse | Helps validate structured data, discoverability, performance, and accessibility. |

Choose the actual video provider and framework based on the implementation requirements. Do not add ratings, review counts, transcripts, video metadata, or customer claims unless they are genuine and supplied by the site owner.

## How to use this skill

1. Open [`video_testimonial_page_json_ld_skill.md`](./video_testimonial_page_json_ld_skill.md).
2. Give the complete document to your AI coding assistant as the build instructions.
3. Provide the brand name, target page URL, preferred framework, real customer testimonials, video URLs, thumbnail URLs, upload dates, durations, and transcripts.
4. Ask the assistant to build the testimonial data source first, then generate the UI and JSON-LD from that same data.
5. Test the finished page on mobile and desktop. Validate the rendered structured data and confirm that every visible video has matching, accurate metadata.

### Important implementation notes

- Use real customer testimonials and accurate metadata. Clearly label any temporary placeholder content and replace it before launch.
- Only publish aggregate ratings when the displayed rating and review count are real and visible to visitors.
- Do not assume that adding JSON-LD guarantees a Google rich result; eligibility and display are determined by Google's systems and policies.
- Keep transcripts available in the page for accessibility and users who cannot play audio.
- Lazy-load or defer video players until a visitor chooses to play a video.

## Status

<badge>Specification / starter skill</badge>

The repository currently provides the build specification. A production-ready website still needs to be implemented, configured, tested, and deployed.

## License

This project is licensed under the [MIT License](./LICENSE). See the `LICENSE` file for the full terms.
