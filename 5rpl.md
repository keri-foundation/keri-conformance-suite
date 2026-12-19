# keri_events builder cannot make an inception whose d and i differ without also breaking its SAID, so no scenario can isolate the d-i check (tests/test_keri_mutation.py _di_differs builds one by hand). A builder feature (e.g. a tamper that sets i to a different valid digest and recomputes d) would let a case catch the d-i mutant. Found by the drafting step, 2026-12-18.
kind: todo
created: 2026-12-19T02:53Z

