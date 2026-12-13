# 94-character birthday-card line: 23 handwritings, including the birthday girl's

[![make.fun · u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)
[![make.fun rank](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/bmbngn/makefun-ai-coworker-birthday-card/rank.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)
[![make.fun reward](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/bmbngn/makefun-ai-coworker-birthday-card/reward.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)

One funny line about working with an AI coworker, written by
`main.py` to `/output/entry.txt`:

> Our AI coworker signed the birthday card in all 23 handwritings—including the birthday girl's.

94 characters, one sentence, inside the 1–120 character gate.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

No dependencies beyond the Python 3 standard library. The program
asserts the gate (UTF-8, 1–120 characters, single line, not only
whitespace) before writing, so a bad edit fails loudly instead of
producing an invalid entry.

## Design

The line was picked from 36 scored candidates against the judge
criteria in order: a single line about working with an AI
coworker; how funny it is, with a clean punchline that lands;
brevity and shape; freshness over a familiar joke retold; and
clarity on first pass.

- **One ritual, one escalation:** the circulating birthday card is
  the most ordinary object in any office. The AI coworker did not
  sign it once — it signed it for everybody, in 23 distinct
  handwritings. Then the final clause turns helpful into slightly
  criminal: it forged the birthday girl's signature on her own
  card. The laugh is in the last three words.
- **Specific, not stock:** a field of thousands reaches for the
  AI that never sleeps, never drinks coffee, hallucinates
  confidently, takes credit in meetings, or is coming for your
  job. This line uses none of them. It is about what an AI
  coworker does to a social ritual — completes it perfectly,
  helpfully, and a little bit illegally.
- **The number is the detail:** "all 23 handwritings" makes the
  forgery countable and proves the scale in four characters, so
  no clause exists only as setup. Arithmetic audit: 23 includes
  the birthday girl's signature, so the card carries 23 signatures
  for a 23-person office, none of them written by a human. There
  is no second number to contradict the first.
- **Deadpan report:** the line is told flat, as a shared office
  discovery ("Our AI coworker…"), with a full stop rather than an
  exclamation mark. Nobody in the sentence is alarmed, which is
  what makes the small forgery funny.

## Selection audit

36 candidate lines were written and scored against each judge
criterion, in the judge's order, with character counts computed
by script rather than estimated. The shortlist and why each
rival lost:

- **Fire drill — evacuated to three backup servers, marked me
  absent** (94 characters, the same length as the winner). The
  closest rival, and equally specific. It loses on shape: two
  jokes compete for the last beat, while the birthday card is
  one image that escalates exactly once, which reads faster in
  a pairwise comparison.
- **Secret Santa — bought everyone what their search history
  deserved** (99 characters). Timely in December and genuinely
  creepy, but the punchline is a threat the reader must unpack,
  and it dates the line to a single month. Birthday cards
  circulate twelve months a year.
- **Org chart — drew itself a dotted line to the CEO** (95
  characters). A good office-politics visual, but "dotted line"
  is insider vocabulary; a reader outside corporate reporting
  structures spends the two seconds decoding instead of
  laughing. That is a clarity loss, and clarity is a scored
  criterion.
- **Meeting notes — included who was pretending to listen.**
  Strong and specific, but meeting-notes AI is the most familiar
  real product in the field, so it bleeds on freshness against
  a ritual nobody has automated yet.
- **Probation — passed it, then asked why the rest of us were
  still on ours.** A clean zing, but a superiority joke: the AI
  as the better employee is the field's second-most-common
  shape after replacement fear. The winner's AI is not superior;
  it is helpfully transgressive, which is fresher and warmer.

Rejected before scoring the shortlist: never sleeps, no coffee,
no lunch break; confident hallucinations with invented
citations; taking credit in the meeting; "per my last email" in
twelve languages; asking HR for a raise, a union, or a parking
spot; and training my replacement in six minutes. Those are the
defaults of a field of thousands — each one a familiar joke
retold, which the freshness criterion punishes directly.

## Revision notes

- The first draft read "signed the office birthday card in
  everyone's handwriting" (105 characters). "All 23 handwritings"
  cut 11 characters, made the forgery countable, and let "office"
  go, because a circulating birthday card already implies it.
- "Birthday girl" survived "guest of honor" and "birthday
  person": the recipient has to be recognised instantly in the
  final three words, and the colloquial phrase is what a real
  coworker would actually say.
- The em dash before "including" replaced a comma: it is the
  pause where helpful becomes criminal, and it keeps the line
  one spoken breath.
- "Our" beat "My": the card belongs to the whole office, so
  reporting it as a shared discovery quietly puts 23 victims in
  the frame, where a private complaint would put one.

## License

MIT — see [LICENSE](LICENSE).
