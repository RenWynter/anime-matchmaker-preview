# Temporary Anime Matchmaker preview host

The supervised development preview is live over HTTPS at <https://renwynter.github.io/anime-matchmaker-preview/>. It is not the official Seneca Anime Club or Clubfest website. Recommendations use unapproved anime and incomplete content-warning research; do not use them as viewing guidance.

This repository contains only the generated static preview bundle and its manual deployment workflow. It does not contain application source, the original workbook, private research notes, warning source URLs, or student personal information. All 134 catalogue entries remain development-only and unapproved; selected content exclusions remain hard restrictions, including for unknown warning statuses.

## Publishing

The `Publish supervised Anime Matchmaker preview` workflow is manual-only and requires the public-preview confirmation input. Its artifact checks fail if research metadata, known source URLs, private-file extensions, or the expected development label are missing/present incorrectly. Do not configure automatic deployment or use this host for the official Clubfest release.

To disable future runs, disable **Publish supervised Anime Matchmaker preview** in Actions. To remove the published site, use **Settings > Pages > Unpublish site**.