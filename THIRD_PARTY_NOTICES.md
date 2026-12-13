# Third-party notices

## The compiler executable (`llama`)

The `llama` executable was built with **GraalVM Community Edition** Native Image.
It therefore contains parts of the GraalVM Native Image runtime ("Substrate VM")
and of the OpenJDK class library.

| Component | License | Source |
|---|---|---|
| GraalVM Community Edition (Native Image runtime) | GNU GPL v2 with the Classpath Exception | https://github.com/oracle/graal |
| OpenJDK class library | GNU GPL v2 with the Classpath Exception | https://openjdk.org/ |

These components are NOT covered by the Llama compiler license (`LICENSE`); they
remain under their own licenses. The corresponding source code is available from
the links above, matching the GraalVM version used to build this release:
**GraalVM CE [VERSION, e.g. 25.0.2 / JDK 25.0.2]**.

The Classpath Exception permits linking these components into an independent
program without that program becoming subject to the GPL; the Llama compiler
code is an independent work.

The full license texts for these components are in third_party/graalvm/ (LICENSE.txt, LICENSE_NATIVEIMAGE.txt, THIRD_PARTY_LICENSE.txt, and the per-module notices in legal/).

## External tools used at run time (not distributed)

The compiler invokes the macOS C toolchain (`clang`, from Apple's Xcode Command
Line Tools) installed on the user's own machine to assemble and link programs.
It is not included in this package and remains under Apple's license terms.
Programs linking against macOS frameworks (e.g. Cocoa) are subject to Apple's
SDK license terms.
