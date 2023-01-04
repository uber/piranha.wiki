### Demo

We believe, the easiest way to get started with Piranha is to build upon the demos.

To set up the repository:
```bash
git clone https://github.com/uber/piranha.git && cd piranha
python3 -m venv .env && source .env/bin/activate
cargo build --no-default-features && maturin develop
```

To run the demo :
```bash
python3 demo/stale_feature_flag_cleanup_demos.py
```

This script will transform the scenarios the below scenario listed under [/demo/feature_flag_cleanup/java](https://github.com/uber/piranha/tree/master/demo/feature_flag_cleanup/java), based on `demo/feature_flag_cleanup/java/configurations`, as shown below.
Piranha replaces the expression `exp.isToggleEnabled(SAMPLE_STALE_FLAG)` with `true` and `exp.isToggleDisabled(SAMPLE_STALE_FLAG)` with `false`. It then follows it up by simplifying the `if-else` logic. 

<table caption="Foobar">
<tr>
<td align= "center"> SampleClass.java <i>(Before)</i> </td> <td align= "center"> SampleClass.java <i>After</i> </td>
</tr>
<tr>
<td>

```java
class SampleJava {

  public void sampleMethod(ExperimentInterface exp) {
    if (exp.isToggleEnabled(SAMPLE_STALE_FLAG)) {
      System.out.println("SAMPLE_STALE_FLAG is enabled");
    } else {
      System.out.println("SAMPLE_STALE_FLAG is disabled");
    }
  }

  public void sampleMethod1(ExperimentInterface exp) {
    if (exp.isToggleDisabled(ExpEnum.SAMPLE_STALE_FLAG)) {
      System.out.println("SAMPLE_STALE_FLAG is disabled");
    } else {
      System.out.println("SAMPLE_STALE_FLAG is enabled");
    }
  }
}
```

</td>

<td>

```java
class SampleJava {

  public void sampleMethod(ExperimentInterface exp) {
    System.out.println("SAMPLE_STALE_FLAG is enabled");
  }

  public void sampleMethod1(ExperimentInterface exp) {
    System.out.println("SAMPLE_STALE_FLAG is enabled");
  }
}
```

</td>
</table>


Inside the `configurations` :
* [`rules.toml`](../blob/master/demo/feature_flag_cleanup/java/configurations/rules.toml) declare Piranha Rules to 
    * replace the occurrences of expressions like `exp.isToggleEnabled(SAMPLE_STALE_FLAG)` with `true/false` 
    * delete the enum cases with a particular name
* [`piranha_arguments.toml`](../blob/master/demo/feature_flag_cleanup/java/configurations/piranha_arguments.toml) declares the flag behavior, i.e. the flag name and whether it is treated or not. 




