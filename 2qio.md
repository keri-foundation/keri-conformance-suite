# Witness case: a witness adds verified receipts from other witnesses to its log and serves them with the event (KERI spec L1858)
kind: todo
tags: witness
created: 2026-11-30T18:44Z

- 2026-11-30T18:44Z Spec: trustoverip/kswg-keri-specification@fbdd4a6155e48248873cccd5cf6f79b6b631a021:spec/spec-body.md L1858 ('Each witness also adds to its log any verified signatures from consistent receipts it receives from other witnesses'), with L1860 and L1868. Case: controller with witnesses W1, W2, toad 2. Submit the event to W1; deliver W2's receipt to W1 two ways, as an rct and as wigs attached to a resubmitted event; read the KEL from W1 and assert W2's wig is served with the event. Assert merge-and-serve only: keripy at f84dd768 drops an unverifiable wig on a duplicate silently (eventing.py L4382-4391, L4470-4481) rather than refusing it, so a refusal assertion would fail the reference. keripy promotes an rct couple to a wig at eventing.py L4560-4567, L4596. Expected: keripy passes; a witness that keeps only its own receipt fails.
- 2026-11-30T18:45Z Blocked on 57pv for the rct path: the keri.process adapter matches couples against db.rcts, but keripy stores a witness couple as a wig in db.wigs, so the adapter would read W2's receipt as rejected.
