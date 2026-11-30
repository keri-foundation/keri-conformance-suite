# reproduce-results refresh deadlocks when a profile gains cases: _readmes() validates every committed result against the current case list before anything is replaced, so the stale result blocks its own refresh; workaround is to delete the stale result files first (sedi-1-verdicts, 2026-11-30)
kind: todo
created: 2026-11-30T18:06Z

