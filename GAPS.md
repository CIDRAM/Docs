# GAPS.md

The purpose of this file is to document gaps within the documentation, providing a guide for tasks which need doing, whether that be by outside contributors, by users simply wanting to lend a helping hand, by the maintainer/author themself, by AI assistance or whatever else.

When a task has been completed, its corresponding entry here (if it has one) should be removed. When a new gap or potential task has been identified without being worked upon (e.g., the one which identifies the task doesn't want to, doesn't know how to, or doesn't have time to do the task themselves), a corresponding entry (if one doesn't yet exist) should be added.

## 1. Unblocking yourself / recovery guidance:

[CIDRAM/Docs#3](https://github.com/CIDRAM/Docs/issues/3) remains open and suggests a FAQ entry. This is a user-support gap rather than an undocumented feature.

## 2. Auxiliary-rule tutorials more broadly:

[#265](https://github.com/CIDRAM/CIDRAM/issues/265) is still a useful umbrella item.

## 3. Syncing translations

Since v4.2.3 of the docs, a number of `GAPS.md` tasks have been completed, introducing new sections to the authoritative (English) version of the readme.

*See: https://github.com/CIDRAM/Docs/compare/v4.2.3...master#diff-160d694c3c905699fd22a996f3e5e9e3adf92c73072d7b80568b1a73c424915e*

These new sections will need to be translated into the other language versions of the readme to sync up all the translations.

*Progress (checked when sections are done; line removed when ALL sections are done):*

File | 6.1.5 | 6.3.1.1 | 6.3.1.2 | 6.3.1.3 | 6.3.1.4 | 6.3.1.5 | 6.7 | 6.7.0 | 6.7.1 | 6.7.2 | 6.8 | FAQ `SIGNATURE_LIMIT_AND_MARKED`
---|---|---|---|---|---|---|---|---|---|---|---|---
readme.ar.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.id.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.ja.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.ko.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.ru.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.ur.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.vi.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.zh-Hans.md | - | - | - | - | - | - | - | - | - | - | - | -
readme.zh-Hant.md | - | - | - | - | - | - | - | - | - | - | - | -

## 4. Tone audit

The intended tone of the documentation should be polite (avoid any potentially rude, impolite, or obnoxious phrasing), formal (the audience is public and we don't know who'll be reading the documentation, so relevant formality should be applied wherever applicable), concise (avoid excessive, needless verbosity wherever possible; when simple words/phrasing and complex words/phrasing are equally capable of conveying the exact same intended meaning, the simpler option is generally preferred to maximise intelligibility for all potential readers; more complex words/phrasing can sometimes be useful to provide greater emphasis, clarification, nuance, or contrast to a point being conveyed, and in those cases, using the more complex words/phrasing could sometimes be justified and preferred, but in cases where the added complexity provides zero benefit, the simpler option would be preferred and the more complex option should be avoided; very highly localised idioms which are difficult to translate should likewise be avoided wherever possible in order to assist future translators, e.g., instead of "on-the-fly", writing "simultaneously", "at the same time", or "on demand" depending on context, because "on-the-fly" doesn't really translate well into any language outside English), instructional (people tend to read documentation when they want to understand or learn about something), and I.T.-oriented (given the purpose of the package which the documentation documents, we can assume that most people reading will have at least some experience in I.T. and in running their own websites, so terminology and phrasing geared toward an I.T. audience would be appropriate).

Because the documentation has been written slowly over numerous years, the tastes and writing style of the author might've changed or diverged over that time, or there may be multiple writers involved with differing tastes and styles, so an audit could be worthwhile, against both the authoritative source (the English version) as well as the various other language versions.

*Progress (line removed when done):*
- readme.ar.md
- readme.es.md
- readme.fr.md
- readme.id.md
- readme.it.md
- readme.ja.md
- readme.ko.md
- readme.pt.md
- readme.ru.md
- readme.ur.md
- readme.vi.md
- readme.zh-Hans.md
- readme.zh-Hant.md

## 5. Basic spellchecking and grammar checking

The English version of the documentation is the original, authoritative source. The other language versions are translations. Many parts of those translations were machine translated and are anticipated to contain numerous spelling and grammar errors, so checking for and correcting those errors remains an ongoing task. The documentation is lengthy and there are multiple supported languages, so this task would be performed in small, well-targeted stages.

*Progress (line removed when done):*
- readme.ar.md
- readme.id.md
- readme.ja.md
- readme.ko.md
- readme.ru.md
- readme.ur.md
- readme.vi.md
- readme.zh-Hans.md
- readme.zh-Hant.md

## 6. Extend and/or improve intelligibility for the installation and usage instructions

Based on [#455](https://github.com/CIDRAM/CIDRAM/issues/455), it's possible that the current level of intelligibility for the installation and usage instructions might be insufficient for less-experienced users to fully comprehend, or that the phrasing currently used might feel somewhat cryptic. Working to extend the instructions or to otherwise improve on intelligibility to help such users could be beneficial.

## 7. Check UI label references against the l10n data

In the translated readmes, instructions that tell users to click a particular button or select a particular option (e.g., "Click Update to save the configuration") quote the label by name. Those quoted labels should match the labels actually shown by the corresponding l10n data (`vault/l10n/frontend/<language>.yml` and `vault/l10n/core/<language>.yml`), but spelling and grammar corrections, tone changes, and original machine translations might have caused mismatches. Once all the spelling and grammar checks (section 5) and tone audits (section 4) are complete, all the translated readmes (and the English one) should be checked for such mismatches, correcting either the readme or the l10n data, whichever is most correct.
