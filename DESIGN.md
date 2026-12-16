# pahew design notes

These design notes explain why pahew keeps its mixed content report sorted, small and free of runtime dependencies.

Goal: mixed content for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
