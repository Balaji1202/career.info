Problems that often show up, and their fixes:

| In the extracted text | Cause | Fix |
|---|---|---|
| Skills appear between two experience bullets | A two-column layout read straight across | Single column |
| Your email or links are missing | They're in the page header or footer, or in an image | Put contact details in the body |
| `Ja va` or `Postgre SQL` | Letter spacing or a decorative font | A common font, normal spacing |
| Bullets run together into one line | Bullets drawn as shapes, not characters | Use real list bullets or a plain `-` |
| Dates far from their jobs | Dates right-aligned with tabs or a table | A plain line: `Senior Frontend Engineer, Shopwell, 2022 - present` |
| Nothing at all | The PDF is an image (exported from a design tool as a picture) | Export with selectable text |

If `-layout` output looks fine, also try without it (`pdftotext resume.pdf -`). Some parsers don't preserve layout at all, and the plain output is closer to what they see.
