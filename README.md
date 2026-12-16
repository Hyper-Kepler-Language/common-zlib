# common-zlib

zlib for [hkl](https://github.com/Hyper-Kepler-Language/hkl): a safe layer over the C
library and the raw declarations of `zlib.h`. zlib 1.4 is built with the package from
its sources in `c/`, so nothing has to be installed.

```hkl
import std::list;
import zlib;

List<uint8>!ZlibError pack(ref uint8[] data) {
    return compress_bytes(ref data);
}
```

## Using it

In the `hkl.toml` of your program:

```toml
[dependencies]
zlib = { git = "https://github.com/Hyper-Kepler-Language/common-zlib", version = "0.1" }
```

or a directory: `zlib = "../common-zlib"`. It is also in the
[packages](https://github.com/Hyper-Kepler-Language/packages) repository.

`import zlib;` gives the safe layer (`lib.hkl`):

- `compress_bytes(data)` gives `data` compressed.
- `decompress_bytes(data, size)` gives it back, `size` bytes long.
- A failure is a `ZlibError` with zlib's code (`z_buf_error`, `z_data_error`, ...).

`import zlib::raw;` gives every declaration of `zlib.h`, called in `unsafe`.

## Systems

The raw layer is made for each system: `raw.windows-x64.hkl`, `raw.linux-x64.hkl` and
`raw.linux-arm64.hkl`; C's `unsigned long`, zlib's `uLong`, is 32 bits on Windows and
64 on Linux. hklc takes the one for the system it builds for. Each is made by
`hklc bind` on that system, in the repository's directory:

```
hklc bind c/zlib.h -o . --target x86_64-linux-gnu --check
```

with `x86_64-pc-windows-msvc`, `x86_64-linux-gnu` or `aarch64-linux-gnu`. CI makes
each one again on its system and fails when it differs from the one here.

## Example

```
cd examples/roundtrip
hklc run main.hkl
```

## License

The hkl code is MIT (see `LICENSE`). zlib, in `c/`, is under the zlib license
(`c/LICENSE`).
