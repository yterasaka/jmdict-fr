# jmdict-fr

French translations of the English glosses of [JMdict](https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project), the Japanese–multilingual dictionary, for its common words.

> **Machine translation.** The glosses were translated from English by a language model (DeepSeek V4.1 Flash) and have **not been reviewed by a person**. Expect mistakes, especially for senses whose English gloss is ambiguous. Corrections are welcome (see below).

*Traductions françaises des gloses anglaises de JMdict (mots courants). Traduction automatique, non relue : des erreurs sont possibles. Les corrections sont les bienvenues.*

## Contents

`fr.jsonl`: one JSON object per line, one line per sense.

- Covers every sense of the common-word edition of JMdict (`jmdict-eng-common` from [jmdict-simplified](https://github.com/scriptin/jmdict-simplified)): 22,671 entries, 37,557 senses.
- Made from jmdict-simplified release `3.6.2+20261201004531`.

| Field | Meaning |
|---|---|
| `entryId` | JMdict entry ID (`ent_seq`), as a string, as in jmdict-simplified |
| `senseIndex` | Position of the sense in the entry, from 0 |
| `sourceHash` | First 16 hex digits of the SHA-256 of `JSON.stringify(englishGlosses)`, the entry's English gloss texts for this sense as a JSON array |
| `glosses` | French glosses |
| `status` | `ai`: machine translation; `ai_reviewed`: machine translation checked by a second model |
| `model` | Model that made the translation |
| `updatedAt` | When the line was written (ISO 8601) |

```json
{"entryId":"1001970","senseIndex":0,"sourceHash":"9a2a21ab60809e31","glosses":["fin","clôture","être perdu"],"status":"ai","model":"openrouter:deepseek/deepseek-v4.1-flash-1017","updatedAt":"2026-12-07T15:05:46.998Z"}
```

### Using the file

- Join with JMdict on `entryId` and `senseIndex`.
- Use a translation only while its `sourceHash` matches the current English glosses. When JMdict changes a sense, the hash no longer matches and the translation is out of date.
- If the same sense appears on several lines, the last line wins.

### Conventions

- Nouns without an article, verbs in the infinitive, adjectives in the masculine singular.
- English glosses that would be the same in French are merged into one French gloss, so the number of glosses can differ from the English.
- Usage notes (honorific, colloquial, archaic…) are not repeated in the glosses; they are in JMdict.

## Corrections

Open an issue or a pull request that changes the line of the sense. Please give the entry ID and the sense number.

## Licence

`fr.jsonl` is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (see `LICENSE`), as is JMdict, from which it is derived.

This publication has included material from the JMdict dictionary files in accordance with the licence provisions of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/) (EDRDG). See the [EDRDG licence statement](https://www.edrdg.org/edrdg/licence.html). The JMdict data was used in the JSON form published by [jmdict-simplified](https://github.com/scriptin/jmdict-simplified).
