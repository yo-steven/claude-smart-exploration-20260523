# claude-smart-exploration-20260523

This repo is a learning experiment by Steven Li based on [ReflexioAI/claude-smart](https://github.com/ReflexioAI/claude-smart).

It is not affiliated with the original project. It records one day's experiment with the codebase.

## What's different from upstream

Modified one file (`plugin/dashboard/hooks/use-stall-state.ts`, ~70 lines of changes):

- Added an `init` function that fetches `/api/config` and checks `REFLEXIO_URL`.
- Only start the 60-second polling interval if `REFLEXIO_URL` is present and non-empty.
- If the config fetch fails or returns an empty URL, skip polling entirely.
- Clean up interval and abort on unmount.

No new files added. Existing Python tests pass.

## Status

This repo is not maintained. Issues filed here will not be addressed. If you want the maintained version of the project, use [the upstream repo](https://github.com/ReflexioAI/claude-smart).

If something here is useful, port it upstream yourself or open an issue on the upstream repo with a link to this work.

The original project workflow files are stored in `UPSTREAM_WORKFLOWS_DISABLED/` for reference. They are not active in this snapshot.

## License

The original LICENSE file is preserved verbatim in this repository.

## Upstream attribution

Original project: ReflexioAI/claude-smart
Upstream commit at fork time: e10ee333feea9e3aab69030f89cdee195e01ef0d
