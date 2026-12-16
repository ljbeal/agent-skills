---
name: Create Release Notes
description: Write or restyle release notes for GitLab releases, in the standard template. Use when the user wants release notes written, published, migrated, or restyled for a set of releases or tags.
---

# Create Release Notes

Release notes live in the GitLab release descriptions, one release per tag.
This skill defines the note format and the procedure for writing or updating
descriptions with `glab`.

## Template

```markdown
# vX.Y.Z

## Summary

One or two sentences describing the update as a whole. Plain language,
no bullet lists here.

## Changes

### Features

- Full sentence, ending in a period.
- Full sentence, ending in a period.

### Fixes

- Full sentence, ending in a period.
```

## Rules

- Title is `# vX.Y.Z`, matching the release tag exactly.
- `## Summary` is required. One or two sentences, written from the content
  of the changes, never copied from a bullet.
- All change categories sit under a single `## Changes` wrapper, as `###`
  subsections.
- Standard subsection names, fixed case and plural, in this order:
  Features, Fixes, Refactors, Tests, CI, Docs, Cleanup, Performance.
- Topic subsections (for example Persistence, Templates) are allowed in
  place of a category when the release is large enough to warrant one, or
  alongside categories when a topic spans several.
- Omit empty categories. Never leave an empty heading.
- Bullets are full sentences ending in a period. Sub-bullets are allowed
  for detail.
- Code identifiers use single backticks: `Manager`. Never rst double
  backticks; they render literally on GitLab.
- Series-level context (for example "this series is a migration of...")
  stays as a blockquote directly below the Summary.
- Do not invent content. Notes are a transformation of the source: issue
  titles, merge requests, or an existing changelog page.

## Procedure

1. Collect the source material: existing notes, issues, or merged MRs.
   `glab api` reads releases; `glab mr list` and `glab issue view` read the
   tracker.
2. Draft the descriptions locally, one file per release, so they can be
   reviewed before publishing.
3. Publish with `glab api "projects/<group>%2F<repo>/releases/<tag>"
   --method PUT -f description=<text>`. Updating a description never
   touches the tag or its assets.
4. Verify by fetching a sample of the updated releases back and reading
   them. Check that headings, backticks, and bullets survived the API
   round trip.
5. Report what was updated and what was skipped, with reasons.

## Scope

- Restyling is all-or-nothing per project: once a style is decided, every
  release in the project adopts it, old archive releases included. Partial
  restyles leave two styles in circulation.
- Skip releases that already conform to the template.
- Releases with no source material get a one-line Summary and no Changes
  section, never invented detail.