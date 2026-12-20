# Roadmap

Changes to the specs that wait for something upstream.

- **delta, musl on arm64:** delta has no musl build for arm64, so `specs/delta.toml` lacks
  `musl_arm64`. When [dandavison/delta#2268](https://github.com/dandavison/delta/pull/2268) is
  merged and a release has the asset, add `musl_arm64` to `[assets]` (likely
  `delta-{{ tag }}-aarch64-unknown-linux-musl.tar.gz`, once the release shows its name), and
  remove the note on it in the first comment of the spec. Then, like `hyperfine`, the glibc
  entries could use the musl builds, if the min glibc of the gnu builds is a problem.
- **foffice, musl builds:** foffice (`f-hq/f-office`) has no musl builds, and its Linux builds
  need glibc 2.35 and OpenSSL 3, so `specs/foffice.toml` lacks `musl_x64` and `musl_arm64`.
  When a release has musl assets (likely `foffice-{{ tag }}-x86_64-unknown-linux-musl.tar.gz`
  and `foffice-{{ tag }}-aarch64-unknown-linux-musl.tar.gz`, once a release shows their names),
  add `musl_x64` and `musl_arm64` to `platforms` and `[assets]`, or drop `platforms` and
  `min_glibc` and use the musl builds for the glibc entries too (like `hyperfine`), and remove
  the note on it in the first comment of the spec.
- **t3-code-cli, musl builds:** t3-code-cli (`pingdotgg/t3code`) has no musl builds, and its
  Linux builds need glibc 2.28 and libatomic, so `specs/t3-code-cli.toml` lacks `musl_x64` and
  `musl_arm64`. When a release has musl assets, add `musl_x64` and `musl_arm64` to `platforms`
  and `[assets]` (or drop `platforms` and `min_glibc` and use the musl builds for glibc too),
  and remove the note on it in the first comment of the spec.
