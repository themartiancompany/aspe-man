[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# Ur application store `aspe` retrieval program manuals

The [`aspe` Ur application store retrieval program](
  https://aspe.humaninstrumentalityproject.org)
manuals.

Manuals are published in HTML format on
[`aspe.man.humaninstrumentalityproject.org`](
  https://aspe.man.humaninstrumentalityproject.org);
a mirror is available on the
[Github Pages](
  https://themartiancompany.github.io/aspe-man)
of The Martian Company's manuals' source code
Github mirror on
[`themartiancompany/aspe-man`].

## Installation

The manuals in this source repo
can be installed from source using GNU Make.

```bash
make \
  install
```

The `aspe` program is part of the uncensorable
and undeletable
[Ur](
  https://ur.humaninstrumentalityproject.org)
user repository and application store as
`aspe`.
The source code is published on the
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
so it can't possibly be taken down.

To upgrade `aspe` from `ur` just type

```bash
ur \
  aspe
```

A censorable HTTP Github mirror of the recipe published there,
containing a full list of the software dependencies needed to run the
tools is hosted on
[aspe-ur](
  https://github.com/themartiancompany/aspe-ur).
Be aware the mirror could go offline any time as Github and more
in general all HTTP resources are inherently unstable and censorable.

A package stub has also been released on NPM as `asp-extended` which
is published on
[`aspe.js`](
  https://github.com/themartiancompany/aspe.js)
which can be installed with

```bash
npm \
  install \
    asp-extended
```

## License

These manuals are released by Pellegrino Prevete under the terms of the
[GNU Affero General Public License version 3](
  COPYING).
