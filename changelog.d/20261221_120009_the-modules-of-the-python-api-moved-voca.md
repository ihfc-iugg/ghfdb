### Changed

- The modules of the Python API moved. `Vocabularies`, `AllowedValue`, `MissingSchemeError`,
  `caching_session` and `local_name` are now in `ghfdb.vocabularies` and are no longer exported
  by `ghfdb.fields`. The generator of `ghfdb/fields/names.py` is the script
  `scripts/generate_field_names.py`, run with `uv run python scripts/generate_field_names.py`,
  and is no longer installed with the package. `ghfdb.qc.rules` declares the cross-field rules
  `CF_1` to `CF_4` and nothing else. The declarations of the quality scheme are in
  `ghfdb.qc.scheme` (the domains, the criteria of the probe-sensing and the borehole and mine
  scoring, and the grades), and how they are evaluated is in `ghfdb.qc.engine`, which is
  internal. The scoring classes are renamed so that "rule" means a cross-field rule only:
  `RuleSet` is `DomainScoring`, `RuleScores` is `DomainScores`, `ProbeRules` is `ProbeSensing`
  and `BoreholeRules` is `BoreholeAndMine`, and `Domain.rules` is `Domain.scoring`.
