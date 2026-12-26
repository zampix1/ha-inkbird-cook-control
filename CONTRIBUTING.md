# Cook Control development

Cook Control moved from [the INT repository](https://github.com/zampix1/ha-inkbird-int14/tree/cook-control-v1.5.0/examples/cook_control).
The **v1.5.0** tag here reproduces that release, including the original links inside its ZIP.
The thermometer driver is not part of this package. Publish Cook Control releases only in this repository.

Use Python 3.12+, Node 22 and `python -m pip install pytest ruff pyyaml jinja2`.
Set `INKBIRD_INT_SOURCE` to an INT checkout (see the pinned revision in the workflow)
or put the checkout in `.int-source` to run the cross-project tests. Without a checkout
the two cross-project suites are skipped; CI always includes them.

```sh
python -m pytest tests
node test_dashboard.mjs
node test_cooking_ui.mjs
node --test test_history.mjs
python build_bundle.py --output cook.zip
```

Only publish the allowlisted ZIP produced by the builder. Do not copy a live HA directory into a release.
