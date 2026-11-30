# Writing Style

How Portfile and patch comments, `lat.md/` sections and commit messages in this port tree are written, adapted from Ruff's contributor guidance.

The rules apply to comments in Portfiles and port groups, patch descriptions, `long_description` and `notes` text, `lat.md/` sections and commit messages.

## Write for the Eventual Reader

Text is written for whoever reads it later, someone who never saw the conversation, branch or build log that produced it.

Work out privately what that reader knows, what they are trying to do and what they will ask, then answer it. Don't put an audience analysis into the text itself.

Base public-facing text on the final Portfiles and patches, the complete final diff and verified evidence. Explain the observable behavior or problem before the implementation. Use established terms, MacPorts' and git's own among them, and the actual names of ports, variants, options, phases and files.

Leave out discarded alternatives, intermediate edits, private instructions, tool usage, branch or draft status, local test commands and session history, unless the reader needs them to understand the result. Don't describe reverted changes as part of the final change.

## Comments

Comments explain invariants, and why something unusual is done the way it is. They do not narrate what the Portfile plainly does.

- Make each comment make sense to someone reading the Portfile for the first time. Prefer plain language, avoid jargon, and don't invent new terms where an established one exists. Be more verbose when that is what it takes to explain something well.
- Use concrete verbs and nouns instead of abstract catch-all words such as "state", "target" or "setup": say *the destroot*, *the vendored crate's manifest* or *the signing identity codex uses* as appropriate.
- Unpack stacked noun phrases. If a reader has to parse four adjectives in a row to guess what an object is, rewrite the sentence in active voice:
  - Avoid: `# Nested sandbox build toolchain override.`
  - Prefer: `# sandbox-exec cannot nest, so SwiftPM's own sandboxes are turned off; the MacPorts sandbox still confines the build.`
- Give an example of what the code handles where that helps, such as the build failure or upstream behavior a workaround exists for:
  - Example: `# Upstream denies every rustc warning, so new lints in a newer compiler would fail the build.`
- State behavior directly in the present tense: "post-extract relaxes the pin", not "post-extract must relax the pin".
- Keep useful human-written comments unless the change makes them inaccurate; then correct them rather than deleting them.
- Keep comments free of change history. "Previously…", "the old version", or "now also…" belongs in the commit message, if anywhere.

## Lat Sections

`lat.md/` describes the port tree as it is now: why each port exists, how it differs from the default MacPorts tree, and what a maintainer must know before changing it.

- Open with what the port is for, before how it is built.
- Describe what exists at this revision only. Plans, earlier versions and how the port got here don't belong.
- Name the actual Portfiles, patches, variants and files, and link them rather than paraphrasing their contents.
- Give the commands a maintainer runs, complete and runnable from a stated directory, with what success looks like.
- State limits and assumptions plainly, such as a test the port skips under the MacPorts sandbox.
- Keep it in step with the Portfiles: a change that makes a section inaccurate updates it in the same commit.

## Commit Messages

A commit message tells a reviewer, and later someone reading history, what changed and why, using only the final diff.

- Start the subject with the affected port as `port: `, or the area for changes outside ports, then a capitalized imperative summary, as in `kache: Update to 2.3.1`. Name the observable effect, not the mechanism.
- Open the body with the problem or the behavior a reader would notice, then explain how the change addresses it.
- Describe the commit's final state, not how it was reached: leave out review rounds, fixups, reverted attempts and rebases.
- Each commit stands alone. Describe what this commit does, not what neighbouring commits do or what comes later.
- Mention tests or measurements only where they show something the diff doesn't, such as a build that passes only outside the MacPorts sandbox or a failure reproduced before a fix.
- End with the body. Don't add trailers such as `Co-Authored-By` or tool attribution lines.

## Final Reread

Before finishing, reread every changed comment, document and commit message as a reader with no access to the session that produced it.

Remove or explain anything that would surprise or confuse that reader, such as references to tools, steps or alternatives they cannot see.
