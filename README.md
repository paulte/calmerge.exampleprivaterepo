This is a template private repo to use with `calmerge`

Please follow main instructions here: https://github.com/paulte/calmerge/blob/main/README.md

The public template checks for `calendars.yaml` every Monday at 00:00 UTC. It ships only `calendars.example.yaml`, so the calendar build is skipped and the weekly check does not fetch or publish a feed.

For a live clone, copy `calendars.example.yaml` to `calendars.yaml`, replace the placeholder feeds with your own, and set the schedule in [the Build Calendar workflow](.github/workflows/build.yaml) to `0 */6 * * *` for six-hourly rebuilds (UTC). You can also run the workflow manually once configured.
