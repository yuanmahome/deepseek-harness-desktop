# v1.1.4

- Remove the commit model dropdown and model-list retry button from the commit action bar.
- AI draft follows the application's current default model and keeps UI-language-aware commit messages.
- The commit panel no longer fetches model catalogs.

## Previous: v1.1.3

- Generate both the commit subject description and body in the current UI language, taking precedence over English code comments and repository history.
- Add a provider-grouped model selector next to AI draft. Default follows the application's current default model; explicit selection only affects commit message generation.
- Reuse the official model catalog and credentials, validate selected models before generation, and show unavailable-model feedback without silently falling back.
- Verify Chinese/English switching, current default settings, explicit model routing, invalid selections and real Electron model selection.

## Previous: v1.1.2

- Save Unified / Side-by-Side diff mode in the local dsh profile, shared by Changes, Log and turn review.
- Restore the choice after desktop restart even when the local server port changes; migrate the previous browser preference when available.
- Serialize rapid switches and preserve new clicks while the stored choice is loading.
- Capture each actual agent turn before execution and freeze its result when it ends; select previous rounds from Review, with local history that survives restart.
- Show one file header when a diff expands, retaining view controls, collapse and revert actions without repeating the path.
- Verified profile persistence across host restart and port changes, validation, migration and initialization races.
- Verified independent rounds, exclusion of pre-existing edits, frozen historical results, read-only history and snapshot retention across Git GC.

## Previous: v1.1.1

- Fix the composer layout regression: the turn-review chip no longer stretches across the page.
- Review alone has a composer-sized row; with gitbar, both controls share the same row.
- Optional composition follows slot declaration/disposal and supports either plugin load order.
- All standalone Git and review capabilities from v1.1.0 remain available.
