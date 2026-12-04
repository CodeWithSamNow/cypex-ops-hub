# Cypex Ops Hub

`index.html` is the whole app: one claude.ai Artifact page (HTML, CSS, one script), capabilities `db` and `user`.

- Published at https://claude.ai/artifact/K6ddL9gRBZRc49PoYKkULq. To ship a change, publish `index.html` to that URL with the Artifact tool (pass the `url`; never create a new artifact). Keep the capability declaration.
- Content lives in the Cypex Operations Handbook (Claude Doc): https://claude.ai/artifact/1SFK4Sj7QA2BJf2p8NoKHg. The hub holds status only.
- Data model and routines: see README.md. Records live in the artifact db, never in the source. Seed or fix rows with ArtifactData, not by editing code.
- Before publishing: `node --check` the extracted script, and treat db values as text (textContent only).
- Style: professional and minimal. No explanatory text on the page; put help in the heading info tooltips. No em dashes.
- Log every shipped change in CHANGELOG.md, newest first.
