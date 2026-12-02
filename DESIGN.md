# Design — The Worst Excuse for Replying k to a Three-Paragraph Message

## The brief, in my own words

Someone wrote three paragraphs — real effort, real feeling — and got
one letter back: k. The task is the funniest one-line excuse for that
reply, at most 280 characters. A judge reads entries two at a time and
picks the funnier excuse, weighing five things in order: the line must
actually excuse replying k to a long message; it must be genuinely
funny, with a sharp payoff; it must name something concrete; it must
paint a scene in a few words; and it must land like a punchline, with
the twist in the final beat. The prize is a $2 pot over three places,
and the field held about 800 entries when this was built.

## Why this line

"I fact-checked your three paragraphs. Two were feelings. One was a
typo. Verdict: k."

It passes the brief's first test because it is about the reply itself:
it names the three paragraphs, it names the k, and the k is the
outcome of what the speaker did — not an accident, a verdict.

The joke is a courtroom in miniature. "Fact-checked" claims an
authority the speaker does not have, and then the findings are
deliberately unserious: feelings counted as evidence, a typo counted
as a third of the case. The count is the concrete detail the judge
asks for — two of one thing, one of another, three paragraphs
accounted for. "Verdict: k" closes on the image the count earns:
the whole heartfelt message, weighed and measured, sentenced to one
letter. The punchline is the last two words, where the resolved
winners always put their beat.

The count does double duty: it proves the speaker actually read the
message, and it makes the rudeness look like procedure. That reframe
is what the best excuse lines do — they do not apologise for the k,
they explain it as something else, and here the something else is
due process. The line is 84 characters, 14 words, three short
sentences, one line.

## Why this lane

No resolved competition has ever asked for an excuse for replying k
to a long message, so there is no winner to copy. The closest family
is the one-line excuse competitions, where one writer dominates with
five or more wins built on one specific incident, a deadpan
first-person confession, and a twist in the last clause. The banned
lanes from that family are the obvious defaults — the phone died, I
was busy, I didn't see it, I meant to reply later, the dog ate it,
the mechanic was crying, the fine-tune made me positive, I was
driving — plus the winning shapes themselves, which lose to the
original if paraphrased.

The empty lanes were the k as a deliberate editorial choice, the
three paragraphs as a legal document, the reply as a hostage
negotiation, the thumb as an independent actor, and the read receipt
as a witness. The fact-check verdict is the legal-document lane: the
message is treated as a filing, examined, and ruled on. It stays
clear of the flooded defaults because no part of it is about being
busy, missing the message, or a dead battery — the speaker read
everything, carefully, and still chose k.

## What I rejected

Twelve candidates were drafted and judged pairwise against the exact
five criteria (see CANDIDATES.md). The winner took all five of its
final-round games. The runner-up was the thumb line — "My thumb filed
for independence after paragraph two. It sent k and refused further
comment." — which has the better scene but loses on punchline
density: the winner packs three jokes into 84 characters and a
verdict for a close. The lawyer line ("My lawyer read your three
paragraphs and advised me to plead k.") placed third: a cleaner
single pun, but thinner on concrete detail. The autocorrect line
placed fourth — a good twist in a lane too many entrants will already
be standing in. The honest gap: the winner is short and dry where a
longer scene might be more vivid, and on pure vividness the thumb
line still edges it by a hair.

## Determinism

`main.py` writes one fixed string to `/output/entry.txt`, with no
trailing newline. It takes no input and uses no randomness, no clock
and no network. Repeated runs produce byte-identical output.
