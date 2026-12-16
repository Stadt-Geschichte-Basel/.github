# Accessibility

This statement covers the Stadt.Geschichte.Basel GitHub organisation and its archived software.
It applies to repositories that have no accessibility page of their own.

## Status

The project closed on 31 December 2026.
The repositories are archived and read-only.
After that date we do not plan maintenance, fixes or support.
The published release of each repository is the authoritative software version.

## Target

[WCAG 2.2 level AA](https://www.w3.org/TR/WCAG22/) is the assessment target for web interfaces.
We make no claim of full conformance for any repository.

## Public accessibility statements

- [Portal](https://stadtgeschichtebasel.ch/barrierefreiheitserklaerung)
- [Documentation](https://dokumentation.stadtgeschichtebasel.ch/products/interna/barrierefreiheit/)
- [Research data platform](https://forschung.stadtgeschichtebasel.ch/barrierefreiheitserklaerung.html)

These statements list the checks, known barriers and alternatives for each website.

## What the repositories contain

| Type | Examples | Accessibility |
| --- | --- | --- |
| Websites | Portal, documentation, research data platform | See the statements above. |
| Reusable theme | `sgb-theme` | The rendered output depends on the content and on the Quarto version. We did not audit the theme as a whole. |
| Generated HTML editions of books | `sgb-minimal-html` | The editions are plain HTML alternatives to the PDFs. We did not audit them. |
| Interactive tools | `frag-mich-was` | Browser tests cover keyboard use, accessible names, focus and reflow. They are not a full WCAG audit. |
| Command-line tools | `pdf-metadata-enhancer`, `sgb-data-validator`, `omeka2dsp` | They have no graphical interface. `pdf-metadata-enhancer` writes metadata only. Metadata alone does not make a PDF accessible. |
| Historical datasets | Research data on DaSCH and Zenodo | Data files are not web pages. Accessibility depends on the format. |

## Checks and limits

- An automated check (axe-core) ran on nine public pages of the three websites on 15 December 2026. We also checked page width at 320 CSS pixels.
- Automated checks find only part of all barriers. The results are no proof of conformance.
- `frag-mich-was` has its own browser tests for keyboard use, accessible names, focus and reflow.
- We did not run a full manual audit. We did not test all pages, all PDFs or all browsers. Screen reader tests are not part of the verified checks.

## Known limitations

- Historical software uses the dependencies of its release. We do not update them.
- Some PDFs, maps, charts and other visualisations have no full text alternative.
- External services (for example DaSCH, Zenodo, Hypotheses, ArcGIS and fonts or scripts from third parties) have their own accessibility. We do not control them.

## Alternatives

- Many publications have HTML or text versions. Use these where they exist.
- Research data are available in open formats on DaSCH and Zenodo.
- Write to us to ask for a different format. We cannot promise a reply (see below).

## Contact

Write to [info@stadtgeschichtebasel.ch](mailto:info@stadtgeschichtebasel.ch).
We expect this address to work until the end of 2031.
We give no commitment to reply, fix or support.
