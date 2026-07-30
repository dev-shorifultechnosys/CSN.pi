# Performance and Accessibility Checklist

## Already implemented

- Local image assets for core site imagery
- WebP for photographic and product imagery
- SVG for the technical diagram and favicon
- No external font request
- Lazy loading for below-the-fold images
- First hero image preloaded
- Semantic headings and landmarks
- Skip-to-content link
- Visible keyboard focus styles
- Minimum-size primary controls
- `prefers-reduced-motion` handling
- Featured carousel pause button
- Live announcement region for spotlight changes
- Responsive layouts without horizontal overflow in automated QA
- Form labels, required controls and success feedback

## Complete during deployment

- Run Lighthouse against the production host
- Compress server responses with Brotli or gzip
- Configure long-lived cache headers for versioned assets
- Convert additional photography to responsive AVIF/WebP `srcset`
- Add canonical, Open Graph, sitemap and robots metadata
- Connect official analytics and consent management
- Test screen readers on Windows, macOS, iOS and Android
- Confirm approved social links, legal text and technical downloads
- Run latest Chrome, Firefox, Safari and Edge test matrix
