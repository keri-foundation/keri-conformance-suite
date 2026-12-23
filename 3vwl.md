# keri_mutation: the sn mutant crashes with an uncoded TypeError ('NoneType' object is not iterable) on the drafting run's sn negative (.ignored/drafts/2026-12-18-claude-typed/sn.answer or report), instead of being refused as not modelled or graded. A mutant leading the model into an unmodelled path should end in ScenarioError; find where skipping the sn check lets a None reach iteration in keri_model.
kind: todo
created: 2026-12-19T03:01Z
closed: 2026-12-23T17:09Z

- 2026-12-23T17:08Z Fixed on branch shadowed (c9759b7): keri_model guards sn 0 before indexing trunk[p.sn - 1]; the sn mutant on the crashing input now ends in 4/prior-digest.
