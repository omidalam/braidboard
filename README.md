# Braidboard

String diagrams in a braided monoidal category, in the browser.

**Live:** https://omidalam.github.io/braidboard/

Braidboard stores a diagram as stacked layers of crossings (σ, σ⁻¹) and morphism boxes acting on typed strings. Edits that change the morphism (inserting, deleting, flipping) are kept separate from rewrites that don't. Rewrites are only allowed when they are valid in any braided monoidal category, so over/under information is never lost.

## Features

- **Typed strings.** Objects are coloured. Morphisms take any number of inputs and outputs, including states from *I* and effects to *I*. Insertions are type-checked against every layer above.
- **Legal moves:**
  - interchange
  - Reidemeister II and III (Yang–Baxter is refused when the three crossings form a cycle)
  - naturality: sliding a box through a strand, or passing a strand over or under a box
  - in symmetric mode, σ = σ⁻¹
- **Direct manipulation.**
  - Drag crossings and boxes; the attached strings stretch elastically and spring into place.
  - Drag a string sideways across as many strings as you like. Hold **S** (or Shift) while it passes a string to go under that one; let go of S to go over the next.
  - Drag a string back to pull it tight.
- **Relations.** Equate two diagrams with the same boundary, using your own morphisms (associativity, unit laws, commutativity, …). Each relation is matched wherever its pattern occurs, even with independent layers in between.
- **Simplify.** Cancels σσ⁻¹ pairs and applies relations that shorten the diagram, repeating until nothing changes.
- **LaTeX names** for objects, morphisms and relations, rendered with MathJax.
- **Live algebra.** A compact or layered expression, plus the type of the morphism.
- **Derivation log.** Undo and redo, jump to any step, and a count of moves that left the morphism unchanged.
- **Export:** TikZ, SVG, PNG and JSON. JSON can be loaded back in.

## Keyboard

| Key | Action |
| --- | --- |
| Arrow keys | Apply a legal move to the selected generator |
| S / Shift (held) | Go under instead of over |
| Delete, F | Delete or flip the selected generator (Build mode) |
| Ctrl/⌘ Z, Ctrl/⌘ Shift Z | Undo, redo |
| Esc | Stop inserting, clear selection |

## Default diagram

On first visit the page loads `defaults.json` if one sits next to `index.html`, and otherwise opens the built-in example. To ship your own setup as the default: Export → JSON → **Save as defaults.json**, put the file in this folder, then commit and push it. Your own work in progress is kept in your browser's local storage.

## Running locally

It is a single static page:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

MathJax and fonts load from CDNs. Without a network, names fall back to plain text.
