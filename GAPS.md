# GAPS.md

The purpose of this file is to document gaps within the documentation, providing a guide for tasks which need doing, whether that be by outside contributors, by users simply wanting to lend a helping hand, by the maintainer/author themself, by AI assistance or whatever else.

When a task has been completed, its corresponding entry here (if it has one) should be removed. When a new gap or potential task has been identified without being worked upon (e.g., the one which identifies the task doesn't want to, know how to, or have time to do the task themselves), a corresponding entry (if one doesn't yet exist) should be added.

## 1. Document date bounds on individual signatures — clear omission

**Evidence:** [#276](https://github.com/CIDRAM/CIDRAM/issues/276) confirms `from` and `until` dates on individual signatures, and says the same feature works in auxiliary rules. The README already documents section-wide `Expires:` tags.

**Documentation task:** Add syntax and examples for `from`, `until`, and both together, including accepted date formats and how the boundaries behave. Cross-reference the auxiliary-rule use if appropriate.

## 2. Document email notifications from auxiliary rules and manual queue triggering

**Evidence:** [#231](https://github.com/CIDRAM/CIDRAM/issues/231) records the implemented email action, notification batching, and a manual trigger method for cron integration. The README lists the notification address, name, and timing configuration, but there's no explanation of the auxiliary-rule action or manual trigger API.

**Documentation task:** Explain how to configure and use the rule action, what controls when messages are sent, and how to trigger queued notifications manually or through cron. Verify the current safeguards and dependencies before documenting operational advice; the issue's early implementation notes warned about email flooding.

## 3. Document dynamic capture-group substitutions in auxiliary rules

**Evidence:** [#524](https://github.com/CIDRAM/CIDRAM/issues/524) describes an implemented feature: capture groups from a matching regular-expression condition can be inserted into a rule's name or block reason using backreferences such as `\1`. The discussion also clarifies which matching condition supplies the captures when a rule contains several conditions. There's no corresponding explanation in the English README.

**Documentation task:** Add a small worked example showing a regex condition, a backreference in the rule name or reason, and which condition's capture is used. Mention any relevant caveat discovered during current-version verification.

*Also related: [#570](https://github.com/CIDRAM/CIDRAM/issues/570).*

## 4. Document the reporting and integration APIs — important developer-facing gap

**Evidence:** [#165](https://github.com/CIDRAM/CIDRAM/issues/165) explicitly says the general reporting functionality was undocumented; its later discussion says documentation was the only remaining task. The issue describes report handlers, the reporting mechanism, and accessing IP-tracking data from other PHP code. The README documents writing modules, but there's no guide to these integration APIs.

**Documentation task:** Create a developer section or separate guide for:
- Registering a report handler and submitting a report.
- Report categories and the report data passed to handlers.
- What happens when no handler is registered.
- Reading IP-tracking data from an external PHP integration, with version requirements and a minimal example.

This could be a useful standalone task for AI-assisted drafting, but it will need maintainer review for API stability and supported-version details.

## 5. Unblocking yourself / recovery guidance:

[CIDRAM/Docs#3](https://github.com/CIDRAM/Docs/issues/3) remains open and suggests a FAQ entry. This is a user-support gap rather than an undocumented feature.

## 6. Auxiliary-rule tutorials more broadly:

[#265](https://github.com/CIDRAM/CIDRAM/issues/265) is still a useful umbrella item. The concrete topics above could become its checklist rather than duplicating that tracking issue.

## 7. Webhook behavior in auxiliary rules:

A comment on [#624](https://github.com/CIDRAM/CIDRAM/issues/624) asks for an explanation and example. The README does identify a `Webhooks` execution stage, but that alone doesn't establish what users can configure or how. Worth checking against the current UI and implementation.

## 8. Basic spellchecking and grammar checking

The English version of the documentation is the original, authoritative source. The other language versions are translations. Many parts of those translations were machine translated and are anticipated to contains numerous spelling and grammar errors, so checking for and correcting those errors remains an ongoing task. The documentation is lengthy and there are multiple supported languages, so this task would be performed in small, well-targeted stages.

## 9. Tone audit

The intended tone of the documentation should be polite (avoid any potentially rude, impolite, or obnoxious phrasing), formal (the audience is public and we don't know who'll be reading the documentation, so relevant formality should be applied wherever applicable), concise (avoid excessive, needless verbosity wherever possible; when simple words/phrasing and complex words/phrasing are equally capable of conveying the exact same intended meaning, the simpler option is generally preferred to maximise intelligibility for all potential readers; more complex words/phrasing can sometimes be useful to provide greater emphasis, clarification, nuance, or contrast to a point being conveyed, and in those cases, using the more complex words/phrasing could sometimes be justified and preferred, but in cases where the added complexity provides zero benefit, the simpler option would be preferred and the more complex option should be avoided; very highly localised idioms which are difficult to translate should likewise be avoided wherever possible in order to assist future translators, e.g., instead of "on-the-fly", writing "simultaneously", "at the same time", or "on demand" depending on context, because "on-the-fly" doesn't really translate well into any language outside English), instructional (people tend to read documentation when they want to understand or learn about something), and I.T.-oriented (given the purpose of the package which the documentation documents, we can assume that most people reading will have at least some experience in I.T. and in running their own websites, so terminology and phrasing geared toward an I.T. audience would be appropriate).

Because the documentation has been written slowly over numerous years, the tastes and writing style of the author might've changed or diverged over that time, or there may be multiple writers involves with differing tastes and styles, so an audit could be worthwhile, against both the authoritative source (the English version) as well as the various other language versions.

## 10. Possible improvement: Clarifying the intended meaning of "within signature limit", "specially marked for use", etc.

Based on [#657](https://github.com/CIDRAM/CIDRAM/issues/657), it's possible that the intended meaning of some terminology used by CIDRAM might be less intuitive or less easy to understand than desired. In such cases, clarification of that terminology to better reflect the intended meaning could be beneficial.

## 11. Extend and/or improve intelligibility for the installation and usage instructions

Based on [#455](https://github.com/CIDRAM/CIDRAM/issues/455), it's possible that the current level of intelligibility for the installation and usage instructions might be insufficient for less-experienced users to fully comprehend, or that the phrasing currently used might feel somewhat cryptic. Working to extend the instructions or to otherwise improve on intelligibility to help such users could be beneficial.
