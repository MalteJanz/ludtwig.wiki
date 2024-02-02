Just some documentation to myself for creating new releases:

## GitHub
1. Increment the version field in `Cargo.toml` and update the `CHANGELOG.md` file. Then make a release commit
2. Create a git tag with that version, for example `git tag v0.7.0`
3. Push that tag to github with `git push origin v0.7.0`
4. This should trigger the release pipeline and do the following automatically:
  - create a draft release with the executables
  - publish the crates `ludtwig` and `ludtwig-parser` with their respective `Cargo.toml` versions to crates.io
  - build and push docker images with the tag `latest`, semantic versioning and the concrete version
5. Edit that draft release and publish it
6. Wait for the bot or do a manual PR for the [nix pkgs](https://github.com/NixOS/nixpkgs)
7. Start using the new version elsewhere, keep in mind to manually update the `ludtwig-config.toml` there if it has changed


## Manual release flow (is replaced by release pipeline above)

### Crates.io
1. `cargo publish`

### Docker
To build and publish a docker image version use:
```bash
docker build --platform linux/amd64 -t maltejanz/ludtwig:0.7.0 .
```
followed by
```bash
docker push maltejanz/ludtwig:0.7.0
```
and it can be tested locally like:
```bash
docker run --rm -v $(pwd):/ludtwig maltejanz/ludtwig:0.7.0 ludtwig --version
```