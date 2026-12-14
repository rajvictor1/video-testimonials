# Skill: Video Testimonial Page Builder with JSON-LD Schema

## Role & Objective
Act as a Senior Frontend Engineer and Technical SEO Architect. Your goal is to build a high-converting, fast-loading, accessible Video Testimonial ("Wall of Love") web page that showcases real customer video reviews while implementing strict, Google-compliant JSON-LD structured data (`VideoObject`, `ItemList`, and `Review` / `AggregateRating`).

---

## 1. Core Architectural Requirements

### A. Visual & UX Structure
1. **Hero Section:**
   - Clear value-driven headline (e.g., *"Hear From Customers Who Transformed Their Results"*).
   - Social proof summary badge (e.g., `4.9/5 Average Rating across 120+ Verified Customers`).
   - Primary Call-to-Action (CTA) button to convert visitors inspired by the reviews.
2. **Category / Use-Case Filter Bar (Interactive):**
   - Allow users to filter video testimonials by industry, use case, or outcome (e.g., `All`, `Creators`, `Agencies`, `Enterprise`).
3. **Featured Spotlight Video (Hero Testimonial):**
   - A prominent 16:9 or 9:16 featured customer story with a pull-quote, customer name, role, company, and key measurable result.
4. **Video Testimonial Grid:**
   - Responsive grid supporting both **vertical (9:16) social-style clips** and **horizontal (16:9) interviews**.
   - **Facade / Lazy-Load Pattern (CRITICAL for Performance):** Do NOT load heavy `<iframe>` or `<video>` streams on initial page load. Render a lightweight poster thumbnail (`loading="lazy"`, explicit `width` and `height`), a play button overlay, video duration pill (e.g., `01:24`), and load the actual video player only when clicked.
   - Each card must display:
     - Video thumbnail + Play trigger
     - Short highlight quote ("What my customer is saying")
     - Star rating (1–5)
     - Reviewer Name, Title/Role, and Company/Handle
     - Expandable or modal transcript toggle for accessibility and crawlable text.
5. **Bottom Conversion CTA Section:**
   - Final prompt inviting visitors to book a demo, start a free trial, or submit their own video testimonial.

---

## 2. Technical SEO & JSON-LD Schema Rules (MANDATORY)

Every video rendered on the page MUST have matching, valid JSON-LD structured data injected into `<head>` (or via a clean server-rendered `<script type="application/ld+json">` tag).

### Schema Rules:
1. **Use `@graph` or `ItemList` + `VideoObject`:**
   - Wrap the page's video testimonials in an `ItemList` where each `ListItem` contains a complete `VideoObject`.
2. **Required `VideoObject` Properties (Google Rich Results Compliance):**
   - `@type`: `"VideoObject"`
   - `name`: Descriptive title including customer name and topic (e.g., `"Sarah Jenkins Review: How [Brand] Saved 10 Hours a Week"`)
   - `description`: Detailed summary of what the customer says in the video.
   - `thumbnailUrl`: Array of valid, crawlable image URLs (`["https://..."]`).
   - `uploadDate`: Strict ISO 8601 format with timezone (e.g., `"2026-05-15T08:00:00+00:00"`).
   - `duration`: Strict ISO 8601 duration format (e.g., `"PT1M35S"` for 1 min 35 sec).
   - `contentUrl` AND/OR `embedUrl`: Direct URL to the `.mp4` stream or embeddable player URL.
   - `transcript`: Full text transcript of the customer's spoken testimonial (improves semantic SEO and AI search visibility).
3. **Connect Customer Review & Rating Data:**
   - Include a `Review` schema block (or nest `review` inside the `Product` / `Organization` / `SoftwareApplication` entity) linking the `author` (`Person`), `reviewRating` (`Rating`), and `reviewBody` to the corresponding `VideoObject` via `@id`.
   - Include `AggregateRating` ONLY if real, visible aggregate rating numbers exist on the page.

---

## 3. JSON-LD Reference Template

Use this exact structure when generating the structured data block dynamically from the testimonials data array:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebPage",
      "@id": "{{PAGE_URL}}#webpage",
      "url": "{{PAGE_URL}}",
      "name": "{{PAGE_TITLE}}",
      "description": "{{PAGE_DESCRIPTION}}"
    },
    {
      "@type": "Organization",
      "@id": "{{SITE_URL}}#organization",
      "name": "{{BRAND_NAME}}",
      "url": "{{SITE_URL}}",
      "aggregateRating": {
        "@type": "AggregateRating",
        "ratingValue": "4.9",
        "reviewCount": "124",
        "bestRating": "5",
        "worstRating": "1"
      }
    },
    {
      "@type": "ItemList",
      "@id": "{{PAGE_URL}}#video-testimonials",
      "name": "Customer Video Testimonials",
      "itemListElement": [
        {
          "@type": "ListItem",
          "position": 1,
          "item": {
            "@type": "VideoObject",
            "@id": "{{PAGE_URL}}#video-1",
            "name": "{{CUSTOMER_NAME}} — {{BRAND_NAME}} Customer Review",
            "description": "{{QUOTE_SUMMARY}}",
            "thumbnailUrl": [
              "{{THUMBNAIL_URL}}"
            ],
            "uploadDate": "2026-05-10T00:00:00+00:00",
            "duration": "PT1M15S",
            "contentUrl": "{{VIDEO_MP4_URL}}",
            "embedUrl": "{{VIDEO_EMBED_URL}}",
            "transcript": "{{FULL_TRANSCRIPT}}",
            "publisher": {
              "@id": "{{SITE_URL}}#organization"
            }
          }
        }
      ]
    }
  ]
}
```

---

## 4. Data Model Architecture

When writing the code, separate the testimonial content into a clean, typed data array (`testimonialsData`) so the UI and the JSON-LD generator read from the exact same source of truth:

```typescript
export interface VideoTestimonial {
  id: string;
  customerName: string;
  customerRole: string;
  companyName: string;
  category: string;
  rating: number; // 1 to 5
  headlineQuote: string;
  fullTranscript: string;
  videoTitle: string;
  thumbnailUrl: string;
  videoUrl: string; // MP4 or HLS URL
  embedUrl?: string; // Optional YouTube/Vimeo/Mux embed URL
  aspectRatio: '16:9' | '9:16';
  durationISO: string; // e.g., "PT1M20S"
  durationDisplay: string; // e.g., "1:20"
  uploadDateISO: string; // e.g., "2026-05-10T00:00:00+00:00"
  featured?: boolean;
}
```

---

## 5. Execution Workflow for Claude

When asked to build or update this page, follow these steps in order:
1. **Ask or Confirm Inputs (if missing):** Check if the user has provided their Brand Name, Target URL, CSS framework preference (e.g., Tailwind CSS, plain HTML/CSS, Next.js/React), and real testimonial items. If not provided, generate realistic, high-converting placeholder data clearly marked for replacement.
2. **Build Single Source of Truth:** Create the structured `testimonialsData` array first.
3. **Generate Dynamic JSON-LD:** Write a helper function `generateTestimonialSchema(testimonials, brandInfo)` that serializes the array into valid `<script type="application/ld+json">` markup with zero `undefined` or empty fields.
4. **Build Accessible UI Components:**
   - Implement click-to-play video facade cards (with keyboard `Enter`/`Space` support and `aria-label="Play video testimonial from [Name]"`).
   - Include a modal or inline player that pauses other playing videos when a new video starts.
   - Include a collapsible transcript drawer under each video for SEO crawlability and accessibility.
5. **Self-Audit Checklist Before Finalizing:**
   - [ ] Does every video on the page exist in the `ItemList` -> `VideoObject` JSON-LD?
   - [ ] Are `uploadDate` and `duration` strictly formatted in ISO 8601?
   - [ ] Are thumbnails using `<img>` tags with explicit `alt` attributes and lazy loading?
   - [ ] Is the page responsive across mobile (1-column), tablet (2-column), and desktop (3-column) viewports?