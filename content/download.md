# Download Nimony

Nimony ships as a **prebuilt toolchain**: a stable release, or a nightly build
rebuilt every day from the latest `master` of [nim-lang/nimony](https://github.com/nim-lang/nimony). Unpack it,
put `bin/` on your `PATH`, and you have the compiler, the standard library and
every [tool](tools.html) in one directory. With the native backend no other tools (C compiler, assembler, linker) are required.

.. raw:: html

   <div class="download-panel" data-tabs>
     <p class="download-kicker">Download the toolchain</p>
     <div class="spice-tabs" role="tablist" aria-label="Release channel" hidden>
       <button class="spice-tab" role="tab" id="dl-tab-stable" aria-controls="dl-stable" aria-selected="true">Stable release</button>
       <button class="spice-tab" role="tab" id="dl-tab-nightly" aria-controls="dl-nightly" aria-selected="false" tabindex="-1">Nightly build</button>
     </div>
     <section class="spice-pane" role="tabpanel" id="dl-stable" aria-labelledby="dl-tab-stable">
       <p class="spice-title">Stable release</p>
       <p class="download-version">Nimony 6.0.0, released 2026-12-29. <a href="version_6_0_0.html">Announcement</a> &middot; <a href="version_6_0_0-changelog.html">Changelog</a></p>
       <div class="download-grid">
         <a class="download-btn" href="https://github.com/nim-lang/nimony-website/releases/download/nightly-6.0.0-a02d1c5c4/nimony-6.0.0-a02d1c5c4-linux_amd64.tar.xz">
           <span class="download-os">Linux</span>
           <span class="download-arch">x86_64 &middot; tar.xz</span>
         </a>
         <a class="download-btn" href="https://github.com/nim-lang/nimony-website/releases/download/nightly-6.0.0-a02d1c5c4/nimony-6.0.0-a02d1c5c4-linux_arm64.tar.xz">
           <span class="download-os">Linux</span>
           <span class="download-arch">ARM64 &middot; tar.xz</span>
         </a>
         <a class="download-btn" href="https://github.com/nim-lang/nimony-website/releases/download/nightly-6.0.0-a02d1c5c4/nimony-6.0.0-a02d1c5c4-macos_arm64.tar.xz">
           <span class="download-os">macOS</span>
           <span class="download-arch">Apple silicon &middot; tar.xz</span>
         </a>
         <a class="download-btn" href="https://github.com/nim-lang/nimony-website/releases/download/nightly-6.0.0-a02d1c5c4/nimony-6.0.0-a02d1c5c4-windows_amd64.zip">
           <span class="download-os">Windows</span>
           <span class="download-arch">x86_64 &middot; zip</span>
         </a>
       </div>
     </section>
     <section class="spice-pane" role="tabpanel" id="dl-nightly" aria-labelledby="dl-tab-nightly">
       <p class="spice-title">Nightly build</p>
       <p class="download-version" data-nightly-version>Fresh build from nimony&rsquo;s <code>master</code>, published daily.</p>
       <div class="download-grid">
         <a class="download-btn" data-nightly="linux_amd64" href="https://github.com/nim-lang/nimony-website/releases">
           <span class="download-os">Linux</span>
           <span class="download-arch">x86_64 &middot; tar.xz</span>
         </a>
         <a class="download-btn" data-nightly="linux_arm64" href="https://github.com/nim-lang/nimony-website/releases">
           <span class="download-os">Linux</span>
           <span class="download-arch">ARM64 &middot; tar.xz</span>
         </a>
         <a class="download-btn" data-nightly="macos_arm64" href="https://github.com/nim-lang/nimony-website/releases">
           <span class="download-os">macOS</span>
           <span class="download-arch">Apple silicon &middot; tar.xz</span>
         </a>
         <a class="download-btn" data-nightly="windows_amd64" href="https://github.com/nim-lang/nimony-website/releases">
           <span class="download-os">Windows</span>
           <span class="download-arch">x86_64 &middot; zip</span>
         </a>
       </div>
     </section>
     <p class="download-note">
       Every build is a separate, versioned release &mdash; the download URL
       pins an exact commit, so a build you tested never changes underneath you.
       <a href="https://github.com/nim-lang/nimony-website/releases">All releases</a>
       &middot; <a href="install.html">Build from source</a>
     </p>
   </div>

## Install

Linux and macOS:

```
tar xf nimony-*-linux_amd64.tar.xz
export PATH="$PWD/nimony/bin:$PATH"
nimony --version
```

On macOS, if you downloaded the archive with a browser, run this before you start
`nimony`:

```
xattr -dr com.apple.quarantine nimony
```

The binaries are not notarized by Apple, and macOS kills them as long as they carry the
browser's quarantine mark. A download with `curl -LO` does not have it.

Windows: unzip the archive and add the extracted `nimony\bin` to your `PATH`.

The archive ships a
native backend, and `nimony n` goes from your source to a finished executable
using nothing but the tools in `bin/`. `arkham` generates machine code and `nifasm` writes the ELF, Mach-O or
PE image itself. This works on every platform we publish, and it is particularly useful on Window which does not ship with a C compiler.

The C backend (`nimony c`) is still the default and does need a C compiler on
the `PATH` — `gcc` or `clang` on Unix. On Windows, run

```
hastur install
```

from the extracted directory once and it downloads a bundled MinGW + LLVM
toolchain into `external/`.

## First program

```nim
import std / syncio

echo "Hello from Nimony!"
```

Via the native backend — no C compiler involved:

```
nimony n -r hello.nim
```

Or via the C backend:

```
nimony c -r hello.nim
```

See the [manual](language.html) for the language, the
[library index](stdlib/theindex.html) for what is available to import, and
[Tools](tools.html) for the rest of the toolchain — including `pnak`, which
fetches the dependencies of a project.

## What is in the archive

| Path | Contents |
| ---- | -------- |
| `bin/` | `nimony` and every tool it shells out to |
| `lib/` | the Nimony standard library |
| `src/lib/` | NIF libraries used by macros and plugins |
| `doc/` | the documentation as Markdown files |
| `NIGHTLY.txt` | the exact nimony commit, date and platform of this build |

Each archive is smoke-tested in CI before it is published: the packaged tree
alone — nothing else installed — has to compile and run a hello-world program.

## Other ways to get Nimony

- [Build from source](install.html) — needs Nim 2.0 or later and one
  `hastur build all` invocation. This is the path to take if you want to hack
  on the compiler itself.
- [All nightly releases](https://github.com/nim-lang/nimony-website/releases) —
  every published build, newest first, with per-commit tags.
