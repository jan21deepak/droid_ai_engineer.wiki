# Background

This section explains why Droid Forge is built the way it is. It covers the design choices behind the code and the migration that moved the project off Cursor Cloud Agents onto Factory's Droid runtime.

The [overview](overview) and [architecture](overview--architecture) pages describe what the service does. These pages are about the reasons and the history, so they are worth reading before changing the dispatch, finalization, or review paths.

## Pages

- [Design decisions](background--design-decisions) walks through seven choices that shape `app/droid_client.py` and `app/worker.py`, each with the trade-off it buys.
- [Migration from Cursor](background--migration-from-cursor) is the dated record of the Cursor Forge to Droid Forge refactor: the old architecture, the API mapping, what was deleted, the schema rename, and the four bugs a real end-to-end run surfaced.

## Related pages

- [Overview](overview) for what the service is.
- [Architecture](overview--architecture) for the component map.
- [Glossary](overview--glossary) for shared vocabulary.
- [Configuration](reference--configuration) for the settings referenced here.
