# HumanEmbryo2.0 — annotated images of human embryos, two-cell to blastocyst

A **verbatim mirror** of [`10.5281/zenodo.14253170`](https://doi.org/10.5281/zenodo.14253170), redistributed under the terms of the licence the depositors chose. No file has been modified.

## Attribution

> Presacan, Oriana; Dorobanțiu, Alexandru; Sharma, Akriti; Thambawita, Vajira; Stensen, Mette Haug; Iliceto, Mario; Riegler, Michael; Aldea, Alexandru.
>
> Presacan O, Dorobanțiu A, Sharma A, et al. HumanEmbryo2.0. Zenodo (2024), doi:10.5281/zenodo.14253170.
>
> DOI: [10.5281/zenodo.14253170](https://doi.org/10.5281/zenodo.14253170) — licensed **CC BY 4.0**

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [`LICENSE`](LICENSE). You may share and adapt this material for any purpose, including commercially, provided you give appropriate credit, link to the licence and indicate if changes were made. **This mirror makes no changes.**

## What this is

Still images of human embryos in culture, labelled by stage: two-cell, four-cell, eight-cell, morula and blastocyst. The smallest permissively licensed picture set of the first five days found; the large time-lapse series that covers the same span (Gomez et al., doi:10.5281/zenodo.7912264) is 63 GB and NonCommercial-ShareAlike.

## Provenance of the material

Embryos from fertility treatment, photographed in an incubator. The record states nothing about consent or ethical approval.

## Contents

1 file(s), 264.6 MB total.

**1 of these exceed GitHub's 100 MB per-file limit** and are published as assets on the [latest release](../../releases/latest) rather than committed to the tree. The repository holds the manifest and the licence; the release holds the bytes. Fetch them with:

```sh
gh release download --repo embryogenesis/presacan-2024-humanembryo2 --dir data
```

| File | Size | SHA-256 |
| --- | --- | --- |
| `data/HumanEmbryo2.0.zip` _(release asset)_ | 264.6 MB | `3563b3fdc80f2a4a…` |

Full checksums, original filenames and the source article id for every file are in [`MANIFEST.json`](MANIFEST.json).

## Notes for anyone using this

- IN A DISH. Every image is of an embryo in culture medium after in-vitro fertilisation. No picture of a human embryo of these days inside the tube exists.
- The record description is one sentence; what the annotations contain has to be read from the archive itself.
- One zip of 265 MB goes to release assets.

## Verifying the mirror

```sh
# every file, against the manifest
python3 -c "import json,hashlib,pathlib;m=json.load(open('MANIFEST.json'));[print(('ok  ' if hashlib.sha256(pathlib.Path(f['path']).read_bytes()).hexdigest()==f['sha256'] else 'BAD ')+f['path']) for f in m['files'] if pathlib.Path(f['path']).exists()]"
```

---

Mirrored 2026-11-29 by `tools/mirror.ts` from [embryogenesis](https://github.com/embryogenesis/embryogenesis). The licence of each source record was checked against the live Zenodo metadata (`metadata.license.id`) before download. A record stating no licence aborts the mirror rather than defaulting to one.
