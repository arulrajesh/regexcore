# regexcore

**Turns human-friendly phrase searches into regular expressions.**

Contact-centre analysts search call transcripts and chat logs with a simple query language: `servic%`, `"speak supervisor"`, `[cancel account]`. `regexcore` compiles those queries into standard regular expressions, so the same searches run anywhere Python, SQL or a BI tool can run a regex.

It is the compiler core of **TextIntent**, a phrase-search language I designed after the Eureka search syntax used in speech analytics. The full language spec is in [`TextIntent query Language Search Syntax Quick Reference Guide rev 2021-02.pdf`](TextIntent%20query%20Language%20Search%20Syntax%20Quick%20Reference%20Guide%20rev%202021-02.pdf).

## What it supports

| You write | Meaning | Compiles to |
| --- | --- | --- |
| `servic%` | wildcard: service, servicing, serviced… | `\bservic\w*\b` |
| `speak\|supervisor` or `speak OR supervisor` | either word | `(?:\bspeak\b\|\bsupervisor\b)` |
| `"speak supervisor"` | both words, **in this order**, close together | `\bspeak\b.{,30}\bsupervisor\b` |
| `[speak supervisor]` | both words, **in any order**, close together | `(?:(?:\bspeak\b.{,30}?)()\|(?:\bsupervisor\b.{,30}?)()){2}\1\2` |

"Close together" is the `limit` argument: the most characters allowed between words (30 above).

### The interesting part: any-order matching

Regular expressions have no "these words in any order" operator. Writing out every permutation explodes quickly (5 words = 120 orders). `[a b c]` is compiled differently:

- each word sits in an alternation, tagged with **empty capture groups** `()`;
- the alternation repeats once per word, `{3}`;
- the pattern ends with **backreferences** `\1\2\3`, which only succeed if every word's empty group was captured, so every word matched.

One pattern, no permutations, any order. Nested brackets are compiled innermost-first.

## Usage

```python
from regex_core import RegexCore
import re

rc = RegexCore()
pattern = rc.compose('[speak supervisor]', limit=30)

re.search(pattern, "do you have a supervisor I can speak to")  # match
re.search(pattern, "speak to someone")                         # no match
```

`getregex.py` prints the compiled regex for a few sample queries. Paste any output into [regex101.com](https://regex101.com) (Python flavour) to see how it matches.

## Status

Written in 2020–21 as the matching core behind TextIntent. Not yet compiled here: whole-text AND (two words anywhere in the text), and time-based `NEAR:` / `BEFORE:` / `AFTER:` operators from the older Insight syntax guide (also in this repo).

## Files

| File | What it is |
| --- | --- |
| `regex_core.py` | the compiler (`RegexCore.compose`) |
| `getregex.py` | small example script |
| `TextIntent … rev 2021-02.pdf` | TextIntent language spec |
| `Insight_Search Syntax … rev 2019-09.pdf` | earlier syntax guide, the source of the planned operators |
