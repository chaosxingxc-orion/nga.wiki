# NGA current conclusions

Use [Current Conclusions](Current-Conclusions) as the current collaboration entry. Historical
process notes, dated experiment pages, intermediate reviews and raw receipts are intentionally
not published here. They remain in the local three-day archive in the main repository for bounded
lookup.

## Current-Conclusions maintenance contract

- Organize results by experiment/dataset and evaluation protocol; put model and variant in
  separate columns. Expand models as rows within that group instead of embedding model names
  into unrelated experiment headings. Independently reportable models each get their own row,
  including engineering validation; keep genuinely paired comparisons together without
  attributing their joint metric to either model individually.
- Keep only current conclusions, metrics, limitations that affect interpretation, and current
  status. Link to a focused conclusion page for settings and evidence.
- Put comparable metrics in dedicated columns. For repeated engineering checks, use a
  model-by-capability matrix with one current conclusion per cell; retain links to scope and
  evidence. Keep paired controls and incompatible evaluation protocols separate.
- Keep runtime placement, heartbeats, completed step counts, service activation and review
  receipts out of Current-Conclusions. Use concise result states such as running, queued,
  awaiting acceptance and accepted; execution details belong in the linked evidence.
- Update each existing experiment × protocol × model/variant row in place. Add a row only for
  a new experimental unit; never append dated milestones, correction narratives, receipts,
  hashes, process logs, or repeated status summaries to the current page.
- Keep the last verified timestamp explicit. Preserve published metric values and distinguish
  TEST, DEV, model-size comparisons, training gains, and different statistical protocols.
- When a result needs correction, replace the current claim and document the reason in the
  commit and the relevant evidence page. Git history retains earlier versions; local/Ceph
  archives retain process artifacts. Historical status is not current fact.
