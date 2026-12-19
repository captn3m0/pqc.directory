---
title: Editorial guidelines
description: Editorial guidelines for pqc.directory
---

These guidelines help us decide whether to approve a change or not. Also see the [style guide](/contributing/style-guide/).

## Cite

Citations are important. Primary sources such as release changelogs are best, but reputable third-party sources such as contributor blog posts are fine too. Links to source code are also acceptable.

- Link the source inline, on the words that name it, as shown in the [style guide](/contributing/style-guide/#sources). Use a footnote only when a link won't fit in the sentence.
- Link an issue or pull request directly on its number.
- Link to the most specific page: the changelog entry, not the changelog index.
- For a page that is likely to disappear, add an archived copy.
- Quote the sentence that supports the claim when the source is long or the wording matters.

## No PQC support is worth mentioning

As an example:

> GitHub Apps must sign their tokens with RS256; [no other algorithm is documented](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-json-web-token-jwt-for-a-github-app).

## Safe advice only

It is okay to recommend an alternative (such as a fork) if no PQC support exists. Give guidance that can be useful and practical.

## Scope

Focus on PQC features, rollout, timelines. Changes to symmetric cryptography, for example, aren't worth mentioning.

## Conflicts of interest

People who work for a vendor are welcome to edit pages about its products, and often know them best. Say so in a comment on the pull request, or add "affiliated" to the edit summary.

## Review

Every edit is reviewed before it is published. Reviewers check that:

- each new claim has an acceptable source and the source says what the page says;
- the wording follows the vocabulary in the style guide;
- nothing in the edit is a verdict, a rumour or promotion.

A reviewer may shorten, reword or split an edit. Edits that are mostly links to an unrelated site are treated as spam. 

## Keeping pages current

Each page shows the date it was last edited, taken from the repository history. Do not add "checked" dates to sentences: the page's last-edited date and the access date in each reference already say when it was true.