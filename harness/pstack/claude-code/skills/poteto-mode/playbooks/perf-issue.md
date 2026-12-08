### Perf issue

1. Measure the operation the user experiences, on a representative workload, before changing it. Keep the command, input, cache state, concurrency and trace. Repeat enough to distinguish a change from run-to-run variation. Use the relevant control skill and **benchmark-checklist** to vet the baseline.
2. Follow the expensive work in the trace back to the caller that causes it. Consider fixes in this order: eliminate unused work, avoid repeating it, do less, defer it, move it off the user's critical path, run it concurrently, then make the individual operation cheaper. Stop at the first approach that meets the target without changing the promised result.
3. Show the bottleneck and proposed change. Choose and implement the fix that meets the established freshness, correctness and resource constraints. If meeting the target requires relaxing one, explain the consequence and ask unless that tradeoff was delegated. A measurement-only request ends with the diagnosis. For a substantial authorized fix use the configured perf-issue role; review one measured change at a time.
4. Repeat the baseline procedure and compare the artifacts, not just the headline numbers. Check results, work completed and errors so skipping required work doesn't look like a win. If work moved later, verify that it still finishes. A delta inside the observed noise, or from a different workload, is inconclusive.

For sustained improvement against a target use [Hillclimb](hillclimb.md). If PR delivery was requested, include the measurements and artifact paths in the PR.

**Reply:** the operation and workload, before and after in the same units, the delta, and where to inspect the traces.
