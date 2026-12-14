# aws-crt-python for Haiku (DeBeOS) on arm64

This fork holds the Haiku/arm64 build port of
[aws-crt-python](https://github.com/awslabs/aws-crt-python) (`awscrt`), the
Python binding of the AWS Common Runtime that the official AWS CLI v2 uses for
its CRT S3 transfer client. It runs on
[DeBeOS](https://github.com/felipedbene/Haiku-Graviton) (Haiku on AWS Graviton).
Same convention as the SSM agent fork (`felipedbene/amazon-ssm-agent`) and the
aws-c-io fork (`felipedbene/aws-c-io`).

- **Branch `haiku/build`**: the minimal set of changes that let `awscrt` compile
  and import on Haiku, one commit per concern, each linking
  [Haiku-Graviton](https://github.com/felipedbene/Haiku-Graviton) issue #1190.
- **`main`** tracks upstream, untouched.
- Branched off upstream `awslabs/aws-crt-python`
  **`df2820b67f21289c34461d7bfb85cd195f280bc9`** (the fork's `main` HEAD).

## What the port changes

1. **`setup.py`** — Haiku has no `librt`; the realtime functions live in
   `libroot` (the C library), so linking `-lrt` fails with `cannot find -lrt`.
   Guard the `rt` library the same way OpenBSD already is.

2. **`crt/aws-c-io` submodule** — repointed from `awslabs/aws-c-io` to
   `felipedbene/aws-c-io` and pinned to branch `haiku/event-loop`
   **`cfc028578616bed2280b62de0435f4b8a73bd8ed`**, which carries the Haiku
   socket + event-loop build fixes (a CMake `Haiku` platform branch selecting
   the kqueue backend, and skipping the per-socket `TCP_KEEPIDLE/INTVL/CNT`
   tuning Haiku does not define). That fork is pinned off upstream aws-c-io
   `250131216fd52930cee06f15d52463ca96d017cd`, the exact submodule sha upstream
   `main` vendored. Every other CRT submodule stays at its upstream pin.

Nothing else in this repository differs from upstream:
`git diff df2820b6..haiku/build`.

## Status (Haiku-Graviton #1190)

`awscrt 1.0.0.dev0` **builds and imports** on DeBeOS arm64 from this branch. The
CRT S3 transfer client does **not connect** on Haiku yet (awscrt's kqueue event
loop never surfaces socket write-readiness; diagnosed in the `aws-c-io` fork's
`HAIKU.md`). A `poll()`-based event-loop backend is the real fix and is tracked
there. Until it lands, the DeBeOS `aws_cli` package defaults to
`preferred_transfer_client=classic` (botocore/OS sockets), which uses none of
this event loop and passes the full verb list. This fork's job is only to make
`awscrt` **build**; the transfer-client fix is separate.

## Build (on a DeBeOS arm64 box)

The box needs a toolchain that is **not** in the canonical AMI:

```sh
pkgman install -y python3.14 gcc gcc_syslibs_devel binutils make cmake git \
    haiku_devel openssl3_devel
```

`binutils` is the easy miss: without it `gcc` dies with `cannot execute 'as'`.
Build `awscrt` against the **system** OpenSSL (`AWS_CRT_BUILD_USE_SYSTEM_LIBCRYPTO=1`)
to dodge aws-lc's `-Werror=sign-compare` at `crypto/bio/dgram.c:271`:

```sh
export HOME=/boot/home            # empty under SSM; must be set
export CC=gcc CXX=g++ AWS_CRT_BUILD_USE_SYSTEM_LIBCRYPTO=1
git clone --branch haiku/build --recurse-submodules \
    https://github.com/felipedbene/aws-crt-python
cd aws-crt-python
python3.14 -m venv venv && . venv/bin/activate
python -m ensurepip --upgrade && python -m pip install -U pip setuptools wheel
python -m pip wheel --no-build-isolation -v .   # -> awscrt-*.whl
```

## Test

```sh
python -c "import awscrt, awscrt.io; print('awscrt', awscrt.__version__)"
```

A full `aws s3` A/B (CRT vs classic transfer client) needs aws-cli v2 built on
the box against this `awscrt`; the classic path is the current working baseline.

## Runtime note: the CA trust store

Haiku's s2n has no default trust store
(`AWS_IO_TLS_ERROR_DEFAULT_TRUST_STORE_NOT_FOUND`); the system CA bundle is at
`/boot/system/data/ssl/CARootCertificates.pem`. This only matters for the CRT
TLS path. The classic (botocore/urllib3) path the DeBeOS package defaults to
ships its own CA bundle, so it is unaffected. The `aws_cli` hpkg's `launch-aws`
wrapper exports `AWS_CA_BUNDLE` to the Haiku system bundle as a belt-and-braces
default.

## Moving to a new upstream

1. `git fetch upstream && git checkout -b haiku/build-<new> <new main sha>`
   (upstream `https://github.com/awslabs/aws-crt-python`).
2. Cherry-pick the port commits: `git cherry-pick df2820b6..haiku/build`.
   Resolve the `setup.py` guard and the `crt/aws-c-io` pin per concern.
3. If upstream moved its `crt/aws-c-io` submodule sha, rebase the
   `felipedbene/aws-c-io` `haiku/event-loop` port onto the new upstream sha
   (see that fork's `HAIKU.md`) and update the pin here.
4. Rebuild on a DeBeOS box; `cmake` lists anything new.
