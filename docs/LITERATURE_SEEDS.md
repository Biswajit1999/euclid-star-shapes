# Literature Seeds — Verify Before Public Release

The following are starting points, not a substitute for final citation verification.

- Euclid Q1 overview, arXiv:2503.15302
- Euclid Q1 VIS processing, arXiv:2503.15303
- Euclid Q1 MER processing, arXiv:2503.15305
- Euclid mission overview, arXiv:2405.13491
- Euclid mission design, arXiv:1610.05508

## Verification requirement

Before finalising `references.bib`, verify each title, author list, year, journal, DOI/arXiv identifier and archive URL against a primary source. If a citation cannot be verified, mark it `VERIFICATION_PENDING` rather than inventing metadata.

## Primary-source annotation — 2026-12-17

Euclid Collaboration: McCracken et al., *Euclid Quick Data Release (Q1): VIS processing and data products* (2025), [arXiv:2503.15303 v2](https://arxiv.org/abs/2503.15303). The official Q1 processing study reports image quality near 0.16 arcsec and Gaia-relative absolute astrometric accuracy of order 5 mas. These are survey-processing benchmarks, not acceptance thresholds for arbitrary cutouts or catalogue FWHM estimators. The repository's 15-object sample and zero Gaia matches do not measure astrometric accuracy. Future comparisons should distinguish coadded versus exposure-level PSFs, select unsaturated isolated stars using catalogue morphology and cross-identifiers, and propagate Gaia positions to the image epoch. Report match completeness before fitting transformations; retain empty matches as selection failures, not residuals. No new measurements here.

Primary-source records screened 2026-12-17; AI-assisted literature annotation. Not an exhaustive review.
