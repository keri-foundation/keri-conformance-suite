# KERI checks the mutation matrix shows shadowed by a later check, so the cases cannot tell an implementation that lacks them from one that has them: ilk, d-i, empty-keys, backer-threshold, unsigned, pre-rotation (the prior-next signature check also refuses every broken commitment), sn-max, receipt-unverified. Decide per check whether a case can isolate it (a body that passes the later check) or whether the matrix should list it as shadowed rather than uncaught.
kind: todo
created: 2026-12-16T16:37Z
closed: 2026-12-16T20:36Z

- 2026-12-16T20:15Z Settled by 37d513a: SHADOWED in keri_mutation.py declares ilk, empty-keys and receipt-unverified, each tested to leave the adapter-visible reading unchanged. d-i, unsigned, sn, sn-max, backer-threshold and pre-rotation were verified not shadowed (a crafted or reordered input changes the graded reading), so they are gaps and move to ~3eug.
