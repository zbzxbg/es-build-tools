# Third-party licenses

This repository redistributes third-party build tools. Neither the repository
nor its owner claims any rights over them, and **no repository-wide license is
applied** — see "Why there is no root-level LICENSE file" at the end.

## ipapatch

- Upstream: <https://github.com/asdfzxcvbn/ipapatch>
- Version redistributed: v2.1.3
- License: MIT

Redistributed here as the `ipapatch.macos-arm64` and `ipapatch.macos-amd64`
release assets. MIT requires the notice below to accompany copies, so it is
reproduced verbatim here and also attached to the release as `LICENSE-ipapatch`
(byte-identical to upstream).

```
MIT License

Copyright (c) 2025 zx

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## pyzule-rw (provides `cyan`)

- Upstream: <https://github.com/asdfzxcvbn/pyzule-rw>
- Version redistributed: v1.4.4
- License: The Unlicense

Redistributed here as the `pyzule-rw-1.4.4.tar.gz` release asset. The Unlicense
is a public-domain dedication: it waives copyright and places no conditions on
redistribution, so no notice is required. Full text:
<https://github.com/asdfzxcvbn/pyzule-rw/blob/main/LICENSE>

## Why there is no root-level LICENSE file

GitHub's license detection matches root-level `LICENSE*` files and then labels
the whole repository with whatever those files contain. Naming the ipapatch text
`LICENSE-ipapatch` at the repository root would therefore make this repository
show up as "MIT", which would misdescribe a mirror that holds third-party
artifacts under two different licenses — none of which this repository owns.
The notices live here instead, and the exact upstream text still ships with the
binaries as a release asset.
