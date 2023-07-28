1. Create a rust file in `crates/ludtwig/src/check/rules` with the rule name in snake_case
  - It should contain a Struct with the Rule name in PascalCase
  - That struct should implement the Rule Trait (see other Rules for examples)
    - The returned rule name string should be in kebab-case
  - It should contain tests (see other Rules for examples)
2. Include the file in `crates/ludtwig/src/check/rules.rs` with `mod my_rule_name;`
3. Add the rule struct to `crates/ludtwig/src/check/rules.rs` `RULE_DEFINITIONS` (requires use import)
4. Update the default config `crates/ludtwig/ludtwig-config.toml` to include the new rule
5. Some last checks
  - `cargo test` will run the tests, are they green / include your rule tests?
  - `cargo run -- ./some-twig-file.twig` will compile and run ludtwig, so you can manually test your changes
  - `cargo build --release` will build a release executable found in the target folder, which you may use to your own liking
6. Create a GitHub PR