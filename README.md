# GHGC Data Governance Framework Website

This is a Quarto website for the US Greenhouse Gas Center (GHGC) Data Governance Framework (mDGF v0.3.0).

## Structure

The website is organized by the mDGF framework structure:

- **Section 1: Data** - Planning, Generation, Sharing, Use/Reuse, Preservation, Monitoring
- **Section 2: Metadata** - Planning, Generation, and other lifecycle phases
- **Section 3: Digital Content** - Planning and other lifecycle phases
- **Section 4: Code** - Planning and other lifecycle phases
- **Section 5: Storage** - Planning and other lifecycle phases

## Building the Website

### Prerequisites

Install Quarto from https://quarto.org/docs/get-started/

### Build Commands

```bash
# Preview the website locally
quarto preview

# Render the website
quarto render

# Publish to GitHub Pages (if configured)
quarto publish gh-pages
```

## File Structure

```
.
├── _quarto.yml           # Main configuration file
├── index.qmd             # Home page
├── styles.css            # Custom styling
├── 1-1-data-planning.qmd # Data planning section
├── 1-2-data-generation.qmd
├── 1-3-data-sharing.qmd
├── 1-4-data-use.qmd
├── 1-5-data-preservation.qmd
├── 1-6-data-monitoring.qmd
├── 2-1-metadata-planning.qmd
├── 2-2-metadata-generation.qmd
├── 2-3-metadata-other.qmd
├── 3-1-content-planning.qmd
├── 3-2-content-other.qmd
├── 4-1-code-planning.qmd
├── 4-2-code-other.qmd
├── 5-1-storage-planning.qmd
└── 5-2-storage-other.qmd
```

## Customization

- Edit `_quarto.yml` to modify navigation, theme, or site settings
- Edit `styles.css` to customize the appearance
- Add new `.qmd` files for additional content pages

## Source Document

This website is based on the GHGC mDGF v0.3.0 PDF document, which uses the IMPACT modern Data Governance Framework for operation and planning pertaining to the integration of data into the GHGC web portal.
