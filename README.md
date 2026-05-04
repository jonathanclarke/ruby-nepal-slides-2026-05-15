# Parallel Rails — Ruby Nepal slides

Marp deck for the "Parallel Rails: worktrees, beads, and AI agents" talk.

## Preview / render

```bash
# One-time
npm install -g @marp-team/marp-cli

# Live preview in browser (server mode expects a directory)
marp --server .

# Custom port (8080 is the default; set via env, not a flag)
PORT=5000 marp --server .

# Or watch a single file with auto-reload preview
marp --watch slides.md --preview

# Export to PDF
marp slides.md --pdf

# Export to HTML (single file, shareable)
marp slides.md --html
```

## Structure

- `slides.md` — the deck. Speaker notes are inline as HTML comments.
- Outline:
  1. Hook: three running apps on one laptop
  2. The branch-switching problem
  3. Worktrees
  4. Rails-specific isolation (DB + port)
  5. Beads task graph
  6. OpenSpec
  7. Agents in the loop
  8. Takeaways

## Images to capture

Drop static screenshots in `images/`:

- [ ] `images/three-worktrees.png` - three browser tabs side-by-side on `:3042`, `:3015`, `:3033`, each running a different feature
- [ ] `images/bd-ready.png` - terminal output of `bd ready` against the Neo repo
- [ ] `images/bv-screenshot.png` - `bv` (beads viewer) showing the graph with a ready task and a blocked one
