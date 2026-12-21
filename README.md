# .github

Shared files for every penguincam repository: the contributing guide, the
security policy, the pull request template, the organization profile and the
git hooks. The hooks and their tests run today. There is nothing to build.

## Start

Copy the hooks into a repository and install them:

```sh
mkdir -p .githooks && cp githooks/* .githooks/
git config core.hooksPath .githooks
```

## Tasks

| Task | Command |
|---|---|
| Test the hooks | `just hooks-test` |
| Prove each refusal is tested | `just mutation-test` |
| Check every README here | `just readme-check` |
| Lint the shell scripts | `just lint` |

## Related

- [Organization profile](profile/README.md): what PenguinCam is and its repositories.
- [template](https://github.com/penguincam/template): the start for a new repository.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Sign off each commit with `git commit -s`.
A change to `githooks/` needs a test. Report a security issue as
[SECURITY.md](SECURITY.md) says, never in a public issue.

## License

Prose is under CC-BY-4.0. The hooks, scripts and justfile are under MIT.
`REUSE.toml` maps each path, and `LICENSES/` holds the texts.
