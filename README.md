# A Philosophy of Software Design — Notes & Python Examples

These are my personal reading notes, key takeaways, red flags, and Python refactoring examples based on *A Philosophy of Software Design* (2nd Edition) by John Ousterhout.

## Reading Progress

- [x] [Chapter 1: Introduction](notes/01-introduction.md)
- [ ] Chapter 2: The Nature of Complexity
- [ ] Chapter 3: Working Code Isn't Enough
- [ ] Chapter 4: Modules Should Be Deep
- [ ] Chapter 5: Information Hiding (and Leakage)
- [ ] Chapter 6: General-Purpose Modules are Deeper
- [ ] Chapter 7: Different Layer, Different Abstraction
- [ ] Chapter 8: Pull Complexity Downwards
- [ ] Chapter 9: Better Together Or Better Apart?
- [ ] Chapter 10: Define Errors Out Of Existence
- [ ] Chapter 11: Design it Twice
- [ ] Chapter 12: Why Write Comments? The Four Excuses
- [ ] Chapter 13: Comments Should Describe Things that Aren't Obvious from the Code
- [ ] Chapter 14: Choosing Names
- [ ] Chapter 15: Write The Comments First
- [ ] Chapter 16: Modifying Existing Code
- [ ] Chapter 17: Consistency
- [ ] Chapter 18: Code Should be Obvious
- [ ] Chapter 19: Software Trends
- [ ] Chapter 20: Designing for Performance
- [ ] Chapter 21: Decide What Matters
- [ ] Chapter 22: Conclusion

## Quick References

- [Red Flags](summary/red-flags.md) — Cumulative list of design warning signs from the book.
- [Design Principles](summary/design-principles.md) — Core principles to keep in mind when designing and reviewing code.

## Repository Structure

```text
philosophy-of-software-design/
├── README.md                 # Reading tracker and repository index
├── notes/                    # Chapter-by-chapter summaries in my own words
│   ├── TEMPLATE.md           # Reusable template for new chapters
│   └── 01-introduction.md
├── examples/                 # Before/after Python refactoring examples
│   ├── README.md
│   └── _template/
│       ├── README.md
│       ├── before.py
│       └── after.py
├── summary/                  # Cross-chapter reference sheets
│   ├── red-flags.md
│   └── design-principles.md
└── reflections/              # Real-world applications and personal takeaways
    └── README.md
```

## Running the Python Examples

Requires Python 3.10+. No external dependencies are needed for standard examples.

```bash
python examples/_template/before.py
python examples/_template/after.py
```

## Workflow

1. Copy `notes/TEMPLATE.md` to `notes/XX-chapter-title.md` as each chapter is completed.
2. Add any new red flags to `summary/red-flags.md` and key principles to `summary/design-principles.md`.
3. When a concept lends itself to code, copy `examples/_template/` into `examples/XX-concept-name/` and implement `before.py` and `after.py`.
4. Check off the chapter in this `README.md` and commit the progress (e.g., `docs(ch01): add introduction notes`).
