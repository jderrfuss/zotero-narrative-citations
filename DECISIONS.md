# Design decisions

Companion to `SPIKE-RESULTS.md`. Settles the two open questions in its §7, and
records the design choices made in the pre-release audit (§4–§6) and the second
audit (§5, shutdown).
All source references are to the shipped Zotero **10.0.2** build
(`/Applications/Zotero.app/Contents/Resources/app/omni.ja`), not to the repo
trunk and not to the brief. §1 was re-checked against that source in the audit;
line numbers were corrected where they had drifted.

---

## 1. Storage slot — where the narrative flag lives

**Decision: `citation.properties.mode = "composite"`.** Cluster-level, using
citeproc-js's own key and its own vocabulary. Not `citationItem["author-only"]`,
not a private key, not per-item at all.

SPIKE-RESULTS §7.1 framed this as a choice between `author-only` (a _citationItem_
key) and a new key. Reading the citation dialog and the processor-restore path
this session turned up a third option that is better than both, and it changes
the shape of the question: **narrative is a property of the cluster, not of an
item**, and citeproc already models it that way.

### Why cluster-level, and why this key specifically

Six code paths were identified as touching a citation between the document and
the processor. Storing citeproc's own cluster key means **one** of them needs a
patch instead of three. The audit found more; see "Paths not in the table"
below.

| #   | Path                              | Source                                                                                                                                                                   | With `properties.mode` | With a private key                  |
| --- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------- | ----------------------------------- |
| 1   | Load from field → live object     | `Citation` constructor, `integration.js:3274` — `this.properties = data.properties` wholesale                                                                            | works, no hook         | works, no hook                      |
| 2   | Live object → citeproc            | `_updateCitations()`, `integration.js:2291` — `citation = citation.toJSON()`                                                                                             | **one patch**          | one patch + a translation step      |
| 3   | Live object → field code          | `_updateDocument()`, `integration.js:1421` — `citation.serialize()`                                                                                                      | same patch             | same patch                          |
| 4   | Refresh / style change → citeproc | `restoreProcessorState()`, `integration.js:2361` → `rebuildProcessorState()` → `processCitationCluster()` — passes the **live Citation objects**, never calls `toJSON()` | works, no hook         | **needs a third patch**             |
| 5   | Citation dialog edit              | `CitationDataManager.updateCitationObject()`, `citationDialog.js:2286` — rebuilds `citationItems` only; **`properties` is never rebuilt**, only `.unsorted` is set       | works, no hook         | works, no hook — _if_ cluster-level |
| 6   | Live preview in the dialog        | `previewFn` in `Session.cite()`, `integration.js:1583` — passes the **live Citation object** to `previewCitationCluster()`                                               | works, no hook         | needs a hook                        |

Paths 4 and 6 are not in SPIKE-RESULTS' list of three strip points. Both hand the
_live_ `Zotero.Integration.Citation` object straight to citeproc, bypassing
`toJSON()` entirely. Any private key would have to be translated into
`properties.mode` at each of them; citeproc's own key is already in the right
shape everywhere.

Path 5 is the good news on the other flagged strip point. SPIKE-RESULTS §4.3
budgets a second monkey-patch for `BubbleItem.getCitationItem()`. That patch is
only needed for a **per-item** flag. `getCitationItem()` rebuilds citation
_items_; `updateCitationObject()` assigns the rebuilt array to
`io.citation.citationItems` and leaves `io.citation.properties` alone. A
cluster-level flag passes straight through the dialog untouched.

**Budget one monkey-patch for persistence, not two.** **Verified 2026-09-16**
(M4/D1 in `MILESTONE-RESULTS.md`): a citation flagged in the dialog arrived at
`io.accept` still carrying `properties.mode = "composite"`, after
`updateCitationObject(true)` had rebuilt the citation object. Persistence needs
one patch. (The plugin as a whole patches four internals: the other three serve
`<intext>` synthesis and the fallback for unsupported styles, §4.)

### Paths not in the table

The audit found four more. None changes the storage decision, but two needed
fixes.

- **The dialog's sort reads citeproc's output back from the citation.**
  `CitationDataManager.sort()` (`citationDialog.js:2324`) runs the live
  citation through `io.sort()` → the preview path, then reads
  `io.citation.sortedItems`. Anything that hands citeproc a _copy_ must write
  that back, or the dialog throws inside Accept and hangs. See §4.
- **Refresh merges adjacent citations.** `_processFields` (`integration.js:1216`)
  merges fields with nothing between them, keeping the _last_ field's
  properties (`mergeCitation`). That can produce a multi-item citation carrying
  the flag, which the dialog never sees. See §2.
- **Delayed citation updates.** `writeDelayedCitation()`
  (`integration.js:2386`) passes the live citation to `previewCitationCluster()`
  and writes `citation.serialize()`. Same shape as paths 6 and 3; needs no hook.
  Not tested.
- **Engine rebuilds outside a command.** `resetSessionStyles()`
  (`integration.js:225`) calls `setData` on every open session after any style
  install or update. Relevant to §4 and §5, not to storage.

### Why not `citationItem["author-only"]`

SPIKE-RESULTS §7.1 already argues this correctly and the argument stands: the key
is allowlisted, so on a machine _without_ the plugin it reaches citeproc anyway,
and `CSL.getCitationCluster` (`citeproc.js`) then sets `tmp.suppress_decorations`
and breaks after the first item — producing bare, unparenthesised, truncated text
in a co-author's document. A flag that degrades to _visibly broken output_ is
worse than one that degrades to an ordinary parenthetical citation.

### How `properties.mode` degrades without the plugin

Safely, and identically to any private key. `mode` is **not** in
`saveProperties`, so stock Zotero:

- drops it on the way into `processCitationCluster` in `_updateCitations` →
  renders parenthetical;
- omits it from `citation.serialize()` → scrubs it from the field on write-back.

One qualification: `restoreProcessorState()` (path 4) passes the live object,
flag included, so stock citeproc can hold a narrative citation and re-render it
as one when another citation's change affects it. That text can be written to
the document, but the flag is scrubbed from the field in the same write-back, so
the next time the citation is processed it renders as an ordinary citation. The
flag is lost either way.

That is exactly the known limitation in SPIKE-RESULTS §6 — no better, no worse.

### The one hazard, and the mitigation

`CSL.Engine.prototype.process_CitationCluster` (`citeproc.js:7829`) **mutates
`properties.mode` in place**:

```js
citation.properties.mode = "author-only"; // render firstChunk
citation.properties.mode = "suppress-author"; // render thirdChunk
citation.properties.mode = "composite"; // restore
```

On paths 2 and 3 this is harmless — `toJSON()` hands citeproc a fresh copy each
time. On paths 4 and 6 it mutates the **live** object, so a throw between the
first and last assignment could strand `"author-only"` or `"suppress-author"`.

How much that matters differs by path. On path 4 a throw aborts the whole
command before anything is written. On path 6, the dialog's preview and sort
catch rendering errors, so a stranded value can stay on the dialog's citation
until Accept.

Mitigation, in the patch itself: the `toJSON` wrapper is a **validating gate** —
only the literal string `"composite"` is ever written back. A stranded transient
value is dropped and the citation is saved as an ordinary one. That is a silent
loss of the flag, accepted because the trigger (citeproc throwing mid-render) has
not been observed. The dialog's checkbox (`isNarrative()`) counts only the value
the gate saves, so it shows such a citation unticked rather than contradicting
what Accept will save; ticking it restores the flag. See `modeToPersist()` in
`src/modules/narrative.ts`; results B2/B3 in `scripts/m2-join.js` check that the
value is dropped, not that it cannot occur.

### What would change this — answered, September 2026

Asked on the zotero-dev list. Zotero replied that they are working on it, in
draft PR [zotero/zotero#6041](https://github.com/zotero/zotero/pull/6041)
("In-text citations with author outside parentheses"). Reading that PR:

- **The slot is the same.** It adds `"mode"` to `saveProperties`, the
  citation-level allowlist this plugin patches, and `"is-narrative-head"` to the
  per-item one.
- **The structure is not.** A narrative citation there is **two adjacent
  fields**: a head with `mode: "author-only"` holding the single narrative item,
  and a remainder with `mode: "suppress-author"` holding the rest, the head's
  item tagged `is-narrative-head`. The two are paired by adjacency, so copying
  or deleting one behaves sensibly.
- **`"composite"` is not used at all**; the word does not appear in the PR.
- **They synthesize an `<intext>` element too**
  (`Zotero.Style.prototype._addInText`), but only for APA and for numeric
  styles, and only by cloning a macro named `author-intext` when the style has
  one.

**So the key was the right bet and the shape was not.** Citations written by
this plugin are one field carrying `properties.mode = "composite"`, which is not
what Zotero will write.

**No change for now.** Writing head/remainder pairs means reproducing the field
pairing, splitting and recoupling logic that is most of that PR, against a
format that is still a draft and can change. The plugin stays as it is while
the PR is unreleased; a converter for existing documents is the obvious move
once the format is final. README says so.

One thing worth sending back, from rendering their `_addInText` against the
`apa.csl` shipped with 10.0.2 (which has no `author-intext` macro, so it takes
the generic branch): a three-author work renders as
`Alvarez, Brown, and Chen (2023)` rather than APA's `Alvarez et al. (2023)`, and
a personal communication as `Novak` rather than `P. Novak`. The attributes they
copy onto `<intext>` do not reach the names — the same constraint this plugin
works around by writing them onto the `<name>` elements inside the cloned macro
(SPIKE-RESULTS §4.6).

---

## 2. Multi-item clusters

Narrative requires exactly one citation item (`canBeNarrative()`). citeproc's
composite mode on a multi-item cluster renders the first item's author and then
the whole cluster with authors suppressed — `Smith (2024; Jones, 2020)`. The
brief §4 already calls multi-item narrative ill-defined.

Enforced in two places, because a citation can gain items in two ways:

- **In the citation dialog**, live as items are added (so the preview never
  shows a multi-item narrative) and again at Accept.
- **In the `toJSON` gate**, for citations the dialog never sees. Refresh merges
  adjacent fields and keeps the last field's properties, so a parenthetical
  citation typed directly before a narrative one became a narrative citation of
  two works, and was saved that way. `toJSON` feeds both the processor and the
  field write-back, so one check there renders and saves it as an ordinary
  citation. (Verified in Word in the audit.)

One exception, found by reading Zotero's source in the second audit and not
tried in Word: if both citations cite the same work, the merge drops the
duplicate item. The result has one item, so it keeps the narrative flag.
`(Smith, 2020)` typed directly before a narrative `Smith (2020)` becomes a
single narrative citation, and the parenthetical disappears from the sentence.

Not handled: the reverse order. When a narrative citation is typed directly
before an ordinary one, the merge keeps the ordinary citation's properties, so
the narrative one is folded into it and its wording disappears from the
sentence. Preventing that would need a further core patch on field adjacency;
it only happens with no space between the citations, so it is documented
instead.

---

## 3. Version pinning

`strict_min_version: "10.0"`, `strict_max_version: "11.0.*"` in
`addon/manifest.json`.

Every source reference in this file was verified against Zotero 10.0.2. The
brief §6 asks for pinning so that a Zotero update disables the plugin rather
than corrupting a manuscript — with a monkey-patch on the serialiser that writes
Word field codes, that is the right trade. The pin needs bumping, with a re-read
of `integration.js`, on each Zotero major.

**Raised to 11 in November 2026**, after checking 11.0-beta.6: every internal
the plugin patches is unchanged (`scripts/regression.js` phase 1, and the same
anchors read from `zotero/zotero` main), citeproc is still 1.4.61, the Word
integration still starts before plugins, and a by-hand pass in Word covered the
checkbox, the numeric-style fallback, a second Zotero window and the engine
rebuild. Zotero's own guidance is not to raise `strict_max_version` past the
feature-frozen version you have tested, and they intend to block plugins that
do.

What the pin does **not** do: `11.0.*` admits every 11.0.x release, so a patch
update runs these patches unverified. At startup the plugin only checks that the
patched functions exist, not that they behave as they did when checked. A
tighter pin would trade that risk for the plugin being disabled by routine
updates; not done so far.

**Why `11.0.*` and not `11.*`.** Zotero later said on zotero-dev that `11.*` is
also allowed, and is the easier value, because they plan only patch releases
(11.0.y) and would give plenty of warning before any 11.1. `11.0.*` covers
every release they plan, so it was left alone rather than spending a release on
widening it.

That choice is worth revisiting if a Zotero minor release is ever announced,
and quickly. The reasoning above — better disabled than running unverified
patches — is only half right for this plugin: being disabled is destructive
too, because the next Refresh in a document that uses narrative citations
silently reverts them and erases the flags (README, Limitations). Neither
failure is free, so an 11.1 means test and ship a bump, not shrug.

---

## 4. Fallback for unsupported styles: copy the citation, write citeproc's output back

A flag outlives the style that supported it (write in APA, switch to IEEE for
submission). Under a style that cannot render narrative citations, the flag must
be ignored when rendering but kept in the document, so switching back restores
it. So it is removed at the processor boundary: each unsupported style's engine
gets a guard on `processCitationCluster`, the method every render route goes
through, including `previewCitationCluster` and `rebuildProcessorState`.

**The guard hands citeproc a copy without the flag, not the live citation.**
Removing the flag from the live object would delete it from the document on the
next write-back. Removing it and restoring it afterwards does not work either:
citeproc keeps the object it is given and later re-renders it directly, bypassing
the guard, and a restored flag then renders `[NO_PRINTED_FORM]`.

**Then it writes back the two fields citeproc sets on that object that callers
read**: `sortedItems`, and `citationID` if the caller had none. Callers read
them from the object they passed. citeproc writes three more things. It sets
`item` on each entry of `citationItems`, which reaches the caller anyway because
the copy shares that array. It sets `index` and `noteIndex` on the copy's
`properties`, which do not reach the caller, and nothing in Zotero reads them
from the citation it passed. (The second audit checked every write.)

Without the write-back, the citation dialog's sort found
`io.citation.sortedItems` undefined, threw inside Accept, and left the dialog
and Zotero's Word integration hung until restart. That happened when editing a
flagged citation under any unsupported style that sorts its citations, which
includes all five bundled numeric styles. (Found and fixed in the audit;
verified in Word.)

**Whether a style is supported is recorded per engine**, the value its guard was
installed with, and the citation dialog asks about the style of the document
whose command opened it. It used to be a single value for the whole plugin, so
with two documents open, the style built last decided the checkbox in both.

The guard stays on an engine after the plugin is disabled, until that engine is
rebuilt. That is deliberate: removing it would make flagged citations under
unsupported styles render `[NO_PRINTED_FORM]`. (Zotero 10.0.2 does not destroy
a plugin's code when it is disabled, so the guard keeps working.)

---

## 5. Startup: patch first, then rebuild existing engines

Zotero accepts Word commands before it starts plugins (the HTTP server starts in
`_initFull`, plugins after `initComplete`), and starts plugins one at a time,
waiting for each. In the audit a Refresh reached Zotero about 4 seconds before
this plugin's patches were installed, behind another plugin's startup. A command
in that window writes field codes without the flag, and leaves the document's
engine unpatched until Zotero restarts: `&` instead of "and", and no fallback
guard.

- **The patches are installed first in startup, without waiting for anything.**
  The plugin used to wait for Zotero's main window, which lengthened the window
  and held up every plugin loaded after it.
- **Then every open document's engine is rebuilt** through the patched path,
  after waiting for any running Word command to finish. This is the same call
  Zotero makes after a style update. It is meant to cover installing, enabling
  or upgrading the plugin while a document is open. Checked in Word after
  enabling the plugin, and after installing a new build over an older one with a
  document open. An update delivered by Zotero's own update check has not been
  tried.
- **Each rebuilt engine is then filled with the document's citations.** A new
  engine starts empty, and Zotero only refills it on a forced update such as
  Refresh: its flag for "rebuild the processor" is cleared at the start of the
  next command, before it is checked. Found in the second audit: after a
  rebuild, the next Add/Edit Citation failed with "Zotero experienced an error
  updating your document" until the user clicked Refresh. Zotero's own
  rebuild after a style update has the same gap.

The window cannot be closed from a plugin: whatever loads before it, and
Zotero's own startup, still come first. README tells users to let Zotero finish
starting.

### Shutdown: wait for a running Word command

The same gap exists at the other end. When the plugin is updated, disabled or
removed, its patches come off at once, and nothing in Zotero ties that to a Word
command already in progress. A Refresh yields between citations, so one that
spans the moment an update installs writes every citation after that point
without its narrative flag. Updates install in the background, at any time.
(Found in the second audit.)

Zotero awaits a plugin's shutdown before replacing its files, so **shutdown
first waits for a running command to finish**, up to two minutes. It does not
wait while a dialog is open, because that command is waiting for the user, and
holding an update or the Plugins pane for as long as a dialog stays open is
worse. During an update the new version is patched again long before anyone can
press Accept.

This has to be in the version being replaced: an update runs the _old_
version's shutdown. So it protects updates away from the first version that has
it, not updates to it.

---

## 6. `<intext>` synthesis: what is copied, and what is not handled

The synthesized `<intext>` is a clone of the style's first names-bearing macro
(`src/modules/intext.ts`). Two things were decided in the audit, from rendering
every supported style in the CSL styles repository offline with Zotero's own
citeproc.

**Wording that sits beside the names is dropped from the clone.** In composite
mode the part in parentheses already prints it, so keeping it printed it twice.
APA personal communications rendered as
`S. Lee, personal communication (personal communication, 2018)`. Only `term` and
`value` text in a `<group>` that also contains `<names>` is removed; wording that
_replaces_ the names (e.g. "Anonymous" for authorless items) stays, because
removing that broke eleven styles.

**Rules to skip synthesis for "risky" styles were measured and rejected.** A
style whose citation takes names from different macros by item type gets an
`<intext>` built from the wrong one for some items. And for authorless items, some
styles render `[NO_PRINTED_FORM]`. Measured options:

| Version                                       | `[NO_PRINTED_FORM]`/error renders | Year repeated |
| --------------------------------------------- | --------------------------------- | ------------- |
| Synthesize always (shipped)                   | 276                               | 5             |
| No `<intext>` at all                          | 71                                | 438           |
| Skip when names come from several macros      | 244                               | 11            |
| …and also skip when there is no `&` to change | 104                               | 332           |

(1,345 supported styles × 7 test items.) Skipping trades broken output for
repeated years and does nothing for the bundled styles, all of which render
correctly. So synthesis stays unconditional, and the remaining cases are
documented as limitations: authorless references in some less common styles,
and a few less common styles without a year in their in-text citations that
the capability check does not recognise.
