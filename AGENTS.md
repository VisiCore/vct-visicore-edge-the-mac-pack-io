# AGENTS.md

Cribl Edge pack `vct-visicore-edge-the-mac-pack-io` ("VisiCore - The Mac Pack").

Follow the [VisiCore pack rules][rules]. These rules are only for this pack.

## Labels

Use `__packsource` where the VisiCore rules say `datatype`: in Sources, Routes,
and the README. Set `datatype` only for data that has a real Splunk `sourcetype`,
such as `osquery:results`.

Set `sourcetype` only from `datatype`, never from `__packsource`.

## Apple Unified Logs

- Each Unified Logs Source reads the macOS log on its own, so every extra
  Source costs CPU. Add to an existing Source before you create one.
- `vct_in_macos_ul_all` holds the six other predicates joined with `OR`. When
  you change one predicate, make the same change there.
- The Source puts most fields beside `_raw`. End its Pipelines with a Serialize
  Function that writes every field into `_raw` as JSON.
- Set the OCSF class from the event, never from the Source name, so both options
  label events the same way.
- Keep the README warning not to use the combined Source with the others.

[rules]: https://github.com/VisiCore/vct-cribl-pack-validator/tree/main/skills/visicore-cribl-packs
