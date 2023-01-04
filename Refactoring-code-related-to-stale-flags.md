We believe, the easiest way to get started with Piranha is to build upon the demos.

To set up the demo:
```bash
git clone https://github.com/uber/piranha.git && cd piranha && python3 -m venv .env && source .env/bin/activate
cargo build --no-default-features && maturin develop
```

To run the demo :
```bash
python3 demo/stale_feature_flag_cleanup_demos.py
```

This will execute the scenarios listed under [/demo/feature_flag_cleanup](https://github.com/uber/piranha/tree/master/demo/feature_flag_cleanup).
* In these demos the `configurations` contain :
   * `rules.toml` : expresses how to capture different feature flag APIs (e.g. `experiment.isTreated(SOME_FLAG)`)
   * `piranha_arguments.toml` : expresses the flag behavior, i.e. the flag name and whether it is treated or not.



