[All notes](README.md) / Live bilingual website

# Bernecki.dev · Detect stale translations

An English page can have every expected field and still describe an earlier version of the Polish offer. Checking for missing keys alone leaves that problem invisible.

**My role** · I built the bilingual Next.js site and its content checks using TypeScript, Node.js and Vercel.

## The decision

I added checks for missing content, incomplete sections and changed source fingerprints. The important distinction is between a translation that exists and one that was reviewed against the current source.

```mermaid
flowchart TD
  A[Source content] --> B[Compare with review baseline]
  C[Translation] --> B
  B --> D{Changes found?}
  D -->|Yes| E[Editorial review]
  D -->|No| F[Continue checks]
```

## Where this gets difficult

Changing one sentence can invalidate a translation without changing its key. Updating the baseline on every build would hide that change. A review baseline is useful only when it represents a known point in the editorial process.

## What I verified

The site serves Polish and English pages. I developed a separate JSON checker based on this problem. Its test suite covers stale text, missing keys and placeholder drift. The standalone tool is independent of the site's existing scripts.

[Polish site](https://bernecki.dev/) · [English site](https://bernecki.dev/en) · [Try locale-drift](https://github.com/ft4k696bk6-prog/locale-drift)

![English homepage of the bilingual portfolio](images/portfolio.jpg)

_English homepage of the bilingual portfolio._

[Back to the collection](README.md) · [Scope and evidence](ABOUT.md)
