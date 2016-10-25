# Rust Installation Errors on Windows 10
#### Using Cygwin, tmux, vim

### The following steps were taken
- Installed invironment - fresh install of Cygwin, vim, tmux though the Cygwin installer
- Installed rust via: [link](https://rustup.rs/)

```
$ rustc --version
rustc 1.12.1 (d4f39402a 2016-10-19)

$ cargo --version
cargo 0.13.0-nightly (109cb7c 2016-08-19)

$ cargo new --bin installtest
     Created binary (application) `installtest` project

Revani@Revani-PC ~
$ cd installtest/

Revani@Revani-PC ~/installtest
$ ls
Cargo.toml  src

Revani@Revani-PC ~/installtest
$ cargo run
   Compiling installtest v0.1.0 (file:///C:/cygwin64/home/Revani/installtest)
    Finished debug [unoptimized + debuginfo] target(s) in 0.40 secs
     Running `target\debug\installtest.exe`
Hello, world!

```
- Added hyper = "0.9.10" to the Cargo.toml
```

Revani@Revani-PC ~/installtest
$ cargo run
    Updating registry `https://github.com/rust-lang/crates.io-index`
 Downloading hyper v0.9.10
 Downloading openssl v0.7.14
 Downloading log v0.3.6
 Downloading rustc-serialize v0.3.19
 Downloading num_cpus v0.2.13
 Downloading url v1.2.2
 Downloading httparse v1.1.2
 Downloading openssl-verify v0.1.0
 Downloading time v0.1.35
 Downloading cookie v0.2.5
 Downloading language-tags v0.2.2
 Downloading unicase v1.4.0
 Downloading traitobject v0.0.1
 Downloading mime v0.2.2
 Downloading typeable v0.1.2
 Downloading solicit v0.4.4
 Downloading bitflags v0.7.0
 Downloading lazy_static v0.2.1
 Downloading libc v0.2.17
 Downloading openssl-sys v0.7.17
 Downloading openssl-sys-extras v0.7.14
 Downloading pkg-config v0.3.8
 Downloading gcc v0.3.38
 Downloading idna v0.1.0
 Downloading matches v0.1.3
 Downloading unicode-bidi v0.2.3
 Downloading unicode-normalization v0.1.2
 Downloading winapi v0.2.8
 Downloading kernel32-sys v0.2.2
 Downloading winapi-build v0.1.1
 Downloading rustc_version v0.1.7
 Downloading semver v0.1.20
 Downloading hpack v0.2.0
 Downloading gdi32-sys v0.2.0
 Downloading user32-sys v0.2.0
   Compiling pkg-config v0.3.8
   Compiling traitobject v0.0.1
   Compiling rustc-serialize v0.3.19
   Compiling httparse v1.1.2
   Compiling lazy_static v0.2.1
   Compiling semver v0.1.20
   Compiling typeable v0.1.2
   Compiling libc v0.2.17
   Compiling log v0.3.6
   Compiling winapi-build v0.1.1
   Compiling language-tags v0.2.2
   Compiling gcc v0.3.38
   Compiling unicode-normalization v0.1.2
   Compiling kernel32-sys v0.2.2
   Compiling hpack v0.2.0
   Compiling openssl-sys v0.7.17
   Compiling mime v0.2.2
   Compiling gdi32-sys v0.2.0
   Compiling winapi v0.2.8
   Compiling matches v0.1.3
   Compiling user32-sys v0.2.0
   Compiling num_cpus v0.2.13
   Compiling unicode-bidi v0.2.3
   Compiling bitflags v0.7.0
   Compiling rustc_version v0.1.7
   Compiling solicit v0.4.4
   Compiling unicase v1.4.0
   Compiling idna v0.1.0
   Compiling openssl-sys-extras v0.7.14
   Compiling openssl v0.7.14
Build failed, waiting for other jobs to finish...
error: failed to run custom build command for `openssl v0.7.14`
process didn't exit successfully: `C:\cygwin64\home\Revani\installtest\target\debug\build\openssl-5464f8f6e728c35a\build-script-build` (exit code: 101)
--- stdout
TARGET = Some("x86_64-pc-windows-msvc")
OPT_LEVEL = Some("0")
PROFILE = Some("debug")
TARGET = Some("x86_64-pc-windows-msvc")
debug=true opt-level=0
HOST = Some("x86_64-pc-windows-msvc")
TARGET = Some("x86_64-pc-windows-msvc")
TARGET = Some("x86_64-pc-windows-msvc")
HOST = Some("x86_64-pc-windows-msvc")
CC_x86_64-pc-windows-msvc = None
CC_x86_64_pc_windows_msvc = None
HOST_CC = None
CC = None
TARGET = Some("x86_64-pc-windows-msvc")
HOST = Some("x86_64-pc-windows-msvc")
CFLAGS_x86_64-pc-windows-msvc = None
CFLAGS_x86_64_pc_windows_msvc = None
HOST_CFLAGS = None
CFLAGS = None
running: "C:\\Program Files (x86)\\Microsoft Visual Studio 14.0\\VC\\bin\\amd64\\cl.exe" "/nologo" "/MD" "/Z7" "/FoC:\\cygwin64\\home\\Revani\\installtest\\target\\debug\\build\\openssl-5464f8f6e728c35a\\out\\src\\c_helpers.o" "/c" "src/c_helpers.c"
c_helpers.c
src/c_helpers.c(1): fatal error C1083: Cannot open include file: 'openssl/ssl.h': No such file or directory
ExitStatus(ExitStatus(2))


command did not execute successfully, got: exit code: 2



--- stderr
thread 'main' panicked at 'explicit panic', C:\Users\Revani\.cargo\registry\src\github.com-1ecc6299db9ec823\gcc-0.3.38\src\lib.rs:958
note: Run with `RUST_BACKTRACE=1` for a backtrace.


```

- Checked openSSL install

```
$ openssl version -a
OpenSSL 1.0.2j  26 Sep 2016
built on: reproducible build, date unspecified
platform: Cygwin-x86_64
options:  bn(64,64) md2(int) rc4(16x,int) des(idx,cisc,16,int) idea(int) blowfish(idx)
compiler: gcc -I. -I.. -I../include  -D_WINDLL -DOPENSSL_PIC -DZLIB -DOPENSSL_THREADS  -DDSO_DLFCN -DHAVE_DLFCN_H -ggdb -O2 -pipe -Wimplicit-function-declaration -fdebug-prefix-map=/usr/src/ports/openssl/openssl-1.0.2j-1.x86_64/build=/usr/src/debug/openssl-1.0.2j-1 -fdebug-prefix-map=/usr/src/ports/openssl/openssl-1.0.2j-1.x86_64/src/openssl-1.0.2j=/usr/src/debug/openssl-1.0.2j-1 -DTERMIOS -DL_ENDIAN -O3 -Wall -DOPENSSL_IA32_SSE2 -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_MONT5 -DOPENSSL_BN_ASM_GF2m -DRC4_ASM -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DMD5_ASM -DAES_ASM -DVPAES_ASM -DBSAES_ASM -DWHIRLPOOL_ASM -DGHASH_ASM -DECP_NISTZ256_ASM
OPENSSLDIR: "/usr/ssl"

```
- Installed items under devel and libs when searched for openssl in cygwin installer

```

```


