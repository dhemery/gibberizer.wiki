# The Gibberizing Process #

Gibberizer translates your text into ['lexically-similar' gibs](Gib.md) in four steps:

**Step 1:** [Slice the input text](SlicingTextIntoStrings.md) into one or more strings.

**Step 2:** [Parse each string](ParsingNgrams.md) into a set of [N-grams](NGram.md), and make a list of all N-grams from all strings.  Notes which N-grams [start and end](StartingAndEndingNgrams.md) each string.

**Step 3:** [Create gibs](CombiningNgramsIntoGibs.md) from the list of N-grams.  Throw out any gibs that are [disallowed by the filters](FilteringGibs.md).  Continue until all of the gibs you wanted have been created, or until [too many failures occur](GivingUp.md).

**Step 4:** Display the list of created gibs, separating them with spaces, new lines, or blank lines as you directed.