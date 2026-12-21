# Drafting target selection: exclude (and report as 'uncaught because its citing cases are disputed') a mutant whose citing cases are all disputed or draft, so the tool does not draft an active case that settles a dispute by the back door. Found 2026-12-21: trait-inception-only (KERI-0123..0126 disputed) and witness-transferable (KERI-0108 disputed) were both drafted; the trait draft passed all three gates.
kind: todo
created: 2026-12-21T15:33Z
closed: 2026-12-21T17:19Z

- 2026-12-21T17:19Z Done on branch draft-disputed (9861383): held_back() holds back any target whose registry keys a disputed case cites (draft cases do not hold back; this.i node under 9enl9tw7 says why).
