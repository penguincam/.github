PenguinCam is open source hardware for secure data provenance.
Towns and private owners can run it in place of a closed camera network, and they keep their own footage.
Murmur is the control software. The Penguin Receiver is the box at the site, and the Penguin Interpreter is the software in it.

Status: pilots use off-the-shelf cameras. The open hardware is not built yet.
The software is in development, and every release so far is a test build.

| Task | Where |
|---|---|
| Contribute a change | [Contributing guide](https://github.com/penguincam/.github/blob/main/CONTRIBUTING.md) |
| Report a security issue | [Security policy](https://github.com/penguincam/.github/blob/main/SECURITY.md), privately |
| Report a bug | The Issues tab of the repository |

## Related

| Repository | What it is | License |
|---|---|---|
| [murmur](https://github.com/penguincam/murmur) | Control software: accounts, roles, a web console, annotation and alerts | AGPL-3.0-or-later |
| [penguin-interpreter](https://github.com/penguincam/penguin-interpreter) | Software in the Penguin Receiver. It connects cameras to standard ONVIF recorders. | AGPL-3.0-or-later |
| [penguin-interpreter-releases](https://github.com/penguincam/penguin-interpreter-releases) | Test builds of the Interpreter, each with its complete source | AGPL-3.0-or-later |
| [neolink](https://github.com/penguincam/neolink) | A fork of Neolink, the camera bridge the Interpreter links | AGPL-3.0, upstream terms |
| [hardware-template](https://github.com/penguincam/hardware-template) | The start for an open hardware repository | CERN-OHL-W-2.0 for designs, GPL-3.0-or-later for tools |
| [template](https://github.com/penguincam/template) | The start for a software repository | None yet |
| [batctl](https://github.com/penguincam/batctl) and [batman-adv](https://github.com/penguincam/batman-adv) | Unchanged forks of a mesh routing module and its tool | GPL-2.0, upstream terms |
| [.github](https://github.com/penguincam/.github) | The contributing guide, the security policy and the git hooks | CC-BY-4.0 for prose, MIT for hooks |

## Contributing

Fork a repository, name the fork `<repo>-contrib` and send a pull request into `dev`.
Sign off each commit with `git commit -s`. The sign-off certifies the Developer Certificate of Origin.
The contributing guide has the steps.

## License

The table above names the license of each repository. Its README and license files give the details.
