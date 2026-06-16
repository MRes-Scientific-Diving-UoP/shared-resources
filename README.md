<div align="center">

# 📊 Shared Resources

### Common datasets, scripts, and reference materials for MRes Scientific Diving projects

[![MRes Scientific Diving](https://img.shields.io/badge/MRes-Scientific%20Diving-4ecdc4?style=for-the-badge&labelColor=0c2340)](https://github.com/MRes-Scientific-Diving-UoP)

</div>

---

A shared place for things that are useful across **more than one** student project — so nobody re-invents the wheel each year.

## What's here

| Folder | Contents |
|--------|----------|
| [`datasets/`](datasets/) | Shared reference datasets (environmental layers, site coordinates, long-term monitoring extracts) |
| [`scripts/`](scripts/) | Reusable R / Python snippets — survey calculations, plotting helpers, data-import functions |
| [`species-id/`](species-id/) | Species ID references, trait tables, and lookup lists |

## How to use these

- **Browse on GitHub**, or clone the whole repo:
  ```bash
  git clone git@github.com:MRes-Scientific-Diving-UoP/shared-resources.git
  ```
- **Don't** copy large shared datasets into your own project repo — read them from here, or link to them in your README.
- Each folder has its own `README.md` explaining what's inside.

## Contributing

Found or made something others would reuse? Add it:

1. Put the file in the right folder.
2. Add a row to that folder's `README.md` describing it (what, source, units).
3. Commit with a clear message and push (or open a pull request).

> ⚠️ **Do not commit** large files (> ~50 MB), raw personal/sensitive data, or API keys. See the [tidy-R structure guide](https://github.com/MRes-Scientific-Diving-UoP/Getting-Started/blob/main/guides/03-tidy-r-project-structure.md#handling-large-files).

---

<div align="center">
<sub>MRes Scientific Diving · University of Plymouth · Coxside Marine Station</sub>
</div>
