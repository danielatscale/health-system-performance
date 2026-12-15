# health_system_performance_live_demo_dec_15

An AtScale SML semantic model of the `HEALTH_SYSTEM_PERFORMANCE` schema in database `default`, through
the AtScale data connection `IRIS`.

- `catalog.yml` and `connections/` are the SML repository files.
- `context/` holds the inputs that the semantic model was built from;
  `context/manifest.yaml` says where they came from.
- `build.yaml` holds the project settings. `comodel` finds the project by this file.

Publish through git and AtScale Design Center.

To test the semantic model with Canary, start with `comodel canary info`: the steps,
the format of `canary-cases.yaml`, and what to do when a step fails.
