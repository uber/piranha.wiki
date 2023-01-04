We believe, the easiest way to get started with Piranha is to build upon the demos.

To set up the demo:
```bash
git clone https://github.com/uber/piranha.git && cd piranha
python3 -m venv .env && source .env/bin/activate
cargo build --no-default-features && maturin develop
```

To run the demo :
```bash
python3 demo/stale_feature_flag_cleanup_demos.py
```

This will execute the scenarios the below scenario listed under [/demo/feature_flag_cleanup](https://github.com/uber/piranha/tree/master/demo/feature_flag_cleanup).

| Syntax      | Description |
| ----------- | ----------- |
|```java
|             |             |  
|             |             |
|             |             |
|             |             |
|             |             |
|```          | Title       |
| Paragraph   | Text        |


* In these demos the `configurations` contain :
   * `rules.toml` capture different feature flag APIs. The rules in our demo capture a API like `exp.isToggleEnabled(SAMPLE_STALE_FLAG)`)
   * `piranha_arguments.toml`: expresses the flag behavior, i.e. the flag name and whether it is treated or not. The configurations in our demo replace the occurrences of `exp.isToggleEnabled(SAMPLE_STALE_FLAG)` with `true`



