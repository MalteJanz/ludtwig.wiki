Just some documentation to myself for creating new releases:

## GitHub
1. Increment the version field in `config.toml` and update the `CHANGELOG.md` file. Then make a release commit.
2. Create a git tag with that version `git tag v0.7.0`
3. Push that tag to github `git push origin v0.7.0`
4. This should trigger the release pipeline and create a draft release with the executables
5. Edit that draft release and publish it

Note to self: The steps below should be integrated into the release pipeline in the future

## Crates.io
1. `cargo publish`

## Docker (WIP)
To build and publish a docker image version use (WIP):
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