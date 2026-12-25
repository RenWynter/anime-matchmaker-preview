# Temporary Anime Matchmaker preview host

This separate repository hosts the supervised development preview. It contains no application source, catalogue research notes, or workbook. The static preview bundle is intentionally not staged yet; deployment remains gated until the owner separately approves publishing.

## Publishing after approval

1. In **Settings > Pages**, choose **GitHub Actions** as the source.
2. Stage the reviewed static bundle from the source repository's `npm run build:preview` output under `site/`.
3. Run **Actions > Publish supervised Anime Matchmaker preview** and check the public-preview confirmation input.

The workflow refuses to deploy until a bundle exists and checks for research-note fields, known catalogue source URLs, private-file extensions, and the expected base path and development label. The public website URL will be `https://renwynter.github.io/anime-matchmaker-preview/` after a successful approved run; no website is currently published.

To disable future runs, disable **Publish supervised Anime Matchmaker preview** in Actions. To remove an already published site, use **Settings > Pages > Unpublish site**.