# How this repository was made

An AI model, run as a an AI model agent.
It reads the files retrieved from Tasmanian Legislation on 2026-10-30 (see [SOURCES.md](SOURCES.md)); how they were
retrieved is not part of this record.

The code that builds this repository was written with AI tools. No model output is used as legal text.

## Steps

With the retrieved files in place:

```
python -X utf8 build.py --today 2026-10-29
python -X utf8 build.py --today 2026-10-29 --verify-rebuild   # hash-identical main
python -X utf8 check_repo.py --today 2026-10-29               # byte + independent word check
```

## Counts

- Acts in force (principal): 609; built 609; not built 0 (NOT-BUILT.md).
- Statutory rules in force (principal): 1365; built 1365; not built 0 (NOT-BUILT.md);
  1816 versions; 1786 commits on main, 289 on future.
- Point-in-time versions of Acts: 4521. Commits on main: 3974 law + 1 documentation; future: 300.
- Amending sources credited: 3198. Commits by kind: {'act': 3569, 'baseline': 276, 'no-act': 6, 'several': 61, 'unclear': 62}.
- Provision changes recorded: 78194 (changes.csv).

## Determinism

The commit stream is written with `git fast-import` from sorted inputs; author and committer dates are the in-force
day at noon in Hobart; the documentation commit is dated the data's retrieval day (2026-10-30). Two builds from
the same retrieved files give the same `main` hash.

## Current textual verification and corrections

Current source dates are confirmed by the official 5 November 2026 listing. All listed current text is compared with the official dated XML by the unchanged renderer and an independent regex word tokenizer. The corrections preserve earlier versions and use source-supplied amendment credits. The 2016 predecessor repeal is dated by the official version list. The future projection on `future-764` preserves the content, authors, dates and messages of the remaining earlier future events, and adds the 2026 replacement's source-confirmed future repeal. Existing published tags retain their original objects.
