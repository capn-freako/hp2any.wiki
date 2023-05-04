# Missing `pkg-config`

The second complained of a missing `pkg-config` application.
So, I installed that, using _HomeBrew_: `brew install pkg-config`

# Missing `glib` and `cairo` packages

The next issue I bumped into was missing `glib` and `cairo` packages.
So, I installed them, also using `brew install`.

# Intel/ARM mismatch

Next problem: `stack` is attempting to build for `macos-x86_64`, but `brew` (correctly) installed `macos-arm64` versions of `glib` and `cairo`.

Reading [_How to Install x86_64 Homebrew Packages on Apple M1 MacBook_](https://medium.com/mkdir-awesome/how-to-install-x86-64-homebrew-packages-on-apple-m1-macbook-54ba295230f), I note:

1. Intel packages live in: `/usr/local/homebrew/...`
2. ARM packages live in: `/opt/homebrew/...`

**==> Use `axbrew install <package>` to install the _Intel_ version of \<package\>.**

I have done this for: `glib`, `cairo`, and `pango`.

# Adding new _Intel_ HomeBrew installation directory to `stack`'s search path

Despite the above machanations, my `stack build` process doesn't seem to be finding the new _Intel_ packages I've installed.
I suspect that this is because I need to explicitly tell `stack` to look for libraries in the non-standard (on M1/M2 Macs) location: `/usr/local/homebrew/lib/`.
I want to do this in general, not just for this project.
So, I'll want to modify: `~/.stack/config.yaml`.
I found [this reference](https://docs.haskellstack.org/en/stable/yaml_configuration/) on the _Haskell Tool Stack_ GitHub site, which I'm using as my guide.

Wow! This is turning into quite the slog.
Here is a list of references encountered along the way:

- [_GitHub_ Issue raised by someone having similar difficulties](https://github.com/haskell/cabal/issues/2997)

**==> I gave up on doing this in a global/general fashion and just added the following lines to the `stack.yaml` file for the `hp2any` package:**

```yaml
# Extra directories used by stack for building
extra-include-dirs: [/usr/local/homebrew/include]
extra-lib-dirs: [/usr/local/homebrew/lib]
```

# Installing _ARM_ version of `pango`

Hmmm, this is interesting: I was able to make some forward progress, by installing the _ARM_ (i.e. - M1/M2) version of the `pango` package, using _HomeBrew_:

```
[23-05-04 6:49] dbanas@Davids-Air-M2:~/prj/hp2any
% brew install pango
```

# Installing _Intel_ version of `freeglut`

Now, my sole failure is the `hp2any-graph` package itself:

<detail>
    <summary><code>stack build</code> output</summary>

```
[23-05-04 6:49] dbanas@Davids-Air-M2:~/prj/hp2any
% stack build
Cabal file warning in /Users/dbanas/prj/hp2any/core/hp2any-core.cabal@40:30: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@65:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@57:34: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@43:33: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/manager/hp2any-manager.cabal@30:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
WARNING: Ignoring glade's bounds on Cabal (>=1.24 && <1.25); using Cabal-2.2.0.1.
Reason: allow-newer enabled.
WARNING: Ignoring gtkglext's bounds on gtk2hs-buildtools (>=0.13.9 && <0.14); using gtk2hs-buildtools-0.13.4.0.
Reason: allow-newer enabled.
Building all executables for `hp2any-graph' once. After a successful build of all of them, only specified executables will be rebuilt.
hp2any-graph  > configure (lib + exe)
hp2any-graph  > Configuring hp2any-graph-0.5.4.2...
hp2any-graph  >
hp2any-graph  > on the commandline: warning:
hp2any-graph  >     unrecognised warning flag: -Wno-pointer-sign
hp2any-graph  > clang: warning: argument unused during compilation: '-no-pie' [-Wunused-command-line-argument]
hp2any-graph  > Cabal-simple_SvXsv1f__2.2.0.1_ghc-8.4.3: Missing dependency on a foreign
hp2any-graph  > library:
hp2any-graph  > * Missing (or bad) C library: glut
hp2any-graph  > This problem can usually be solved by installing the system package that
hp2any-graph  > provides this library (you may need the "-dev" version). If the library is
hp2any-graph  > already installed but in a non-standard location then you can use the flags
hp2any-graph  > --extra-include-dirs= and --extra-lib-dirs= to specify where it is.If the
hp2any-graph  > library file does exist, it may contain errors that are caught by the C
hp2any-graph  > compiler at the preprocessing stage. In this case you can re-run configure
hp2any-graph  > with the verbosity flag -v3 to see the error messages.
hp2any-graph  >
pango         > configure
pango         > [1 of 2] Compiling Main             ( /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/Setup.hs, /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/.stack-work/dist/x86_64-osx/Cabal-2.2.0.1/setup/Main.o )
pango         >
pango         > /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/Setup.hs:45:3: warning: [-Wdeprecations]
pango         >     In the use of ‘rewriteFile’
pango         >     (imported from Distribution.Simple.Utils):
pango         >     Deprecated: "Use rewriteFileEx so that Verbosity is respected"
pango         >    |
pango         > 45 |   rewriteFile targetFile $ unlines
pango         >    |   ^^^^^^^^^^^
pango         >
pango         > /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/Setup.hs:51:18: warning: [-Wdeprecations]
pango         >     In the use of ‘autogenModulesDir’
pango         >     (imported from Distribution.Simple.BuildPaths):
pango         >     Deprecated: "If you can, use 'autogenComponentModulesDir' instead, but if you really wanted package-global generated modules, use 'autogenPackageModulesDir'.  In Cabal 2.0, we avoid using autogenerated files which apply to all components, because the information you often want in these files, e.g., dependency information, is best specified per component, so that reconfiguring a different component (e.g., enabling tests) doesn't force the entire to be rebuilt.  'autogenPackageModulesDir' still provides a place to put files you want to apply to the entire package, but most users of 'autogenModulesDir' should seriously consider 'autogenComponentModulesDir' if you really wanted the module to apply to one component."
pango         >    |
pango         > 51 |     targetDir  = autogenModulesDir lbi
pango         >    |                  ^^^^^^^^^^^^^^^^^
pango         >
pango         > /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/Setup.hs:55:3: warning: [-Wdeprecations]
pango         >     In the use of ‘die’ (imported from Distribution.Simple.Utils):
pango         >     Deprecated: "Messages thrown with die can't be controlled with Verbosity; use die' instead, or dieNoVerbosity if Verbosity truly is not available"
pango         >    |
pango         > 55 |   die $ "unexpected pango version number: " ++ display version
pango         >    |   ^^^
pango         > [2 of 2] Compiling StackSetupShim   ( /Users/dbanas/.stack/setup-exe-src/setup-shim-SvXsv1f_.hs, /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/.stack-work/dist/x86_64-osx/Cabal-2.2.0.1/setup/StackSetupShim.o )
pango         > Linking /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-c1bb7ac040c77d34/pango-0.13.5.0/.stack-work/dist/x86_64-osx/Cabal-2.2.0.1/setup/setup ...
pango         > clang: warning: argument unused during compilation: '-no-pie' [-Wunused-command-line-argument]
pango         > clang: warning: argument unused during compilation: '-no-pie' [-Wunused-command-line-argument]
pango         > Configuring pango-0.13.5.0...
pango         > clang: warning: argument unused during compilation: '-no-pie' [-Wunused-command-line-argument]
pango         > build
pango         > Preprocessing library for pango-0.13.5.0..
pango         > Building library for pango-0.13.5.0..
pango         > [ 1 of 14] Compiling Graphics.Rendering.Pango.Types
pango         > [ 2 of 14] Compiling Graphics.Rendering.Pango.BasicTypes
pango         > [ 3 of 14] Compiling Graphics.Rendering.Pango.Structs
pango         > [ 4 of 14] Compiling Graphics.Rendering.Pango.GlyphStorage
pango         > [ 5 of 14] Compiling Graphics.Rendering.Pango.Enums
pango         > [ 6 of 14] Compiling Graphics.Rendering.Pango.Description
pango         > [ 7 of 14] Compiling Graphics.Rendering.Pango.Font
pango         > [ 8 of 14] Compiling Graphics.Rendering.Pango.Context
pango         > [ 9 of 14] Compiling Graphics.Rendering.Pango.Attributes
pango         > [10 of 14] Compiling Graphics.Rendering.Pango.Rendering
pango         > [11 of 14] Compiling Graphics.Rendering.Pango.Markup
pango         > [12 of 14] Compiling Graphics.Rendering.Pango.Layout
pango         > [13 of 14] Compiling Graphics.Rendering.Pango.Cairo
pango         > [14 of 14] Compiling Graphics.Rendering.Pango
pango         > ld: warning: -undefined dynamic_lookup may not work with chained fixups
pango         > ignoring (possibly broken) abi-depends field for packages
pango         > copy/register
pango         > Installing library in /Users/dbanas/.stack/snapshots/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/lib/x86_64-osx-ghc-8.4.3/pango-0.13.5.0-9Ppj0iNVrww8InFTamPfKW
pango         > Registering library for pango-0.13.5.0..
Progress 2/6

Error: [S-7282]
       Stack failed to execute the build plan.

       While executing the build plan, Stack encountered the following errors:

       [S-7011]
       While building package hp2any-graph-0.5.4.2 (scroll up to its section to see the error) using:
       /Users/dbanas/.stack/setup-exe-cache/x86_64-osx/Cabal-simple_SvXsv1f__2.2.0.1_ghc-8.4.3 --verbose=1 --builddir=.stack-work/dist/x86_64-osx/Cabal-2.2.0.1 configure --with-ghc=/Users/dbanas/.stack/programs/x86_64-osx/ghc-8.4.3/bin/ghc-8.4.3 --with-ghc-pkg=/Users/dbanas/.stack/programs/x86_64-osx/ghc-8.4.3/bin/ghc-pkg-8.4.3 --user --package-db=clear --package-db=global --package-db=/Users/dbanas/.stack/snapshots/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/pkgdb --package-db=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/pkgdb --libdir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/lib --bindir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/bin --datadir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/share --libexecdir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/libexec --sysconfdir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/etc --docdir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/doc/hp2any-graph-0.5.4.2 --htmldir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/doc/hp2any-graph-0.5.4.2 --haddockdir=/Users/dbanas/prj/hp2any/.stack-work/install/x86_64-osx/f14ec8d5aaf15db45e0586c972d35c817c89e819fbc638abfd7f7891a02c7ab6/8.4.3/doc/hp2any-graph-0.5.4.2 --dependency=GLUT=GLUT-2.7.0.14-LZrilQAppCSJ1VKXmQA2LJ --dependency=OpenGL=OpenGL-3.0.2.2-9iqtjP40vOM7aqq9asawLD --dependency=base=base-4.11.1.0 --dependency=bytestring=bytestring-0.10.8.2 --dependency=containers=containers-0.5.11.0 --dependency=directory=directory-1.3.1.5 --dependency=filepath=filepath-1.4.2 --dependency=hp2any-core=hp2any-core-0.11.2-KFXsXgmGn9U6F7WAfUoEjR --dependency=network=network-2.6.3.6-2g6VId0Xlc85XRtUcfQj0T --dependency=parseargs=parseargs-0.2.0.8-KwKZjHm77A8IR7vEqF7Lr0 --dependency=process=process-1.6.3.0 -f-serveronly --ghc-options -Wno-pointer-sign --extra-include-dirs=/usr/local/homebrew/include --extra-lib-dirs=/usr/local/homebrew/lib --exact-configuration --ghc-option=-fhide-source-paths
       Process exited with code: ExitFailure 1
```
</detail>

It looks like I'm missing `glut`:

```
hp2any-graph  > Cabal-simple_SvXsv1f__2.2.0.1_ghc-8.4.3: Missing dependency on a foreign library:
hp2any-graph  > * Missing (or bad) C library: glut
```

[This `haskell-opengl` GitHub issue](https://github.com/haskell-opengl/OpenGLRaw/issues/34) appears related to my problem.

Ah, okay, this: `axbrew install freeglut` got me unstuck.
(I tried `brew install freeglut` firs and that did _not_ work.)

Now, the `gtk` build is failing:

```
gtk           > setup: The pkg-config package 'gtk+-2.0' is required but it could not be found.
```

# Installing `gtk+` for ?

This time, it was: `brew install gtk+`, that got me unstuck and moving forward again.
It seems these dependencies are split about 50/50 between those, which have been updated to support the new M1/M2 Macs and those, which haven't.
Going forward, I suppose the safest bet is to just install both flavors for any missing packages, libraries, etc.

# Failed (Haskell) build of `gtk`

The (Haskell) compilation of the `gtk` package is failing:

```
gtk           > /private/var/folders/pf/9gjf96y54f55tdz0vt0wq4kh0000gn/T/stack-086f8a19c24d79a6/gtk-0.14.10/Graphics/UI/Gtk/Embedding/Socket.chs:175:6: error:
gtk           >     • Couldn't match expected type ‘Ptr ()’
gtk           >                   with actual type ‘Maybe DrawWindow’
gtk           >     • In the second argument of ‘\ (Socket arg1) arg2
gtk           >                                    -> withForeignPtr arg1
gtk           >                                         $ \ argPtr1 -> gtk_socket_add_id argPtr1 arg2’, namely
gtk           >         ‘(fromNativeWindowId windowId)’
gtk           >       In the expression:
gtk           >         (\ (Socket arg1) arg2
gtk           >            -> withForeignPtr arg1
gtk           >                 $ \ argPtr1 -> gtk_socket_add_id argPtr1 arg2)
gtk           >           (toSocket self) (fromNativeWindowId windowId)
gtk           >       In an equation for ‘socketAddId’:
gtk           >           socketAddId self windowId
gtk           >             = (\ (Socket arg1) arg2
gtk           >                  -> withForeignPtr arg1
gtk           >                       $ \ argPtr1 -> gtk_socket_add_id argPtr1 arg2)
gtk           >                 (toSocket self) (fromNativeWindowId windowId)
gtk           >     |
gtk           > 175 |     (fromNativeWindowId windowId)
gtk           >     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

This may have to do with:

```
WARNING: Ignoring gtkglext's bounds on gtk2hs-buildtools (>=0.13.9 && <0.14); using gtk2hs-buildtools-0.13.4.0.
Reason: allow-newer enabled.
```

**Note:** It turns out the `allow-newer` option is a bit of a misnomer.
It _does_ allow newer versions, but it _also_ allows older versions.
Unfortunately, changing the value of the `allow-newer` flag to: `false`, in the `stack.yaml` file for the `hp2any` package, does _not_ yield a successful build:

<detail>
    <summary><code>stack build</code> output, after setting <code>allow-newer</code> flag to: <em>false</em></summary>

```
[23-05-04 8:07] dbanas@Davids-Air-M2:~/prj/hp2any
% stack build
Cabal file warning in /Users/dbanas/prj/hp2any/core/hp2any-core.cabal@40:30: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@65:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@57:34: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@43:33: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/manager/hp2any-manager.cabal@30:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.

Error: [S-4804]
       Stack failed to construct a build plan.

       While constructing the build plan, Stack encountered the following errors:

       In the dependencies for glade-0.13.1:
           Cabal-2.2.0.1 from Stack configuration does not match >=1.24 && <1.25 (latest matching version is 1.24.2.0)
       needed due to hp2any-manager-0.4.6 -> glade-0.13.1

       In the dependencies for gtkglext-0.13.2.0:
           gtk2hs-buildtools-0.13.4.0 from Stack configuration does not match >=0.13.9 && <0.14
       needed due to hp2any-manager-0.4.6 -> gtkglext-0.13.2.0

       Some different approaches to resolving this:

         * Set 'allow-newer: true' in /Users/dbanas/.stack/config.yaml to ignore all version constraints and build anyway.

         * Recommended action: try adding the following to your extra-deps in /Users/dbanas/prj/hp2any/stack.yaml:

       - Cabal-1.24.2.0@sha256:b2adb58476f49a514c4cd4542d55857f25733c440cd6528185e451d14fcdcc96,14791


[23-05-04 8:54] dbanas@Davids-Air-M2:~/prj/hp2any
% stack build
Cabal file warning in /Users/dbanas/prj/hp2any/core/hp2any-core.cabal@40:30: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@65:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@57:34: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@43:33: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/manager/hp2any-manager.cabal@30:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.

Error: [S-4804]
       Stack failed to construct a build plan.

       While constructing the build plan, Stack encountered the following errors:

       In the dependencies for Cabal-1.24.2.0:
           process-1.6.3.0 from Stack configuration does not match >=1.1.0.1 && <1.5 (latest matching version is 1.4.3.0)
       needed due to hp2any-manager-0.4.6 -> Cabal-1.24.2.0

       Some different approaches to resolving this:

         * Set 'allow-newer: true' in /Users/dbanas/.stack/config.yaml to ignore all version constraints and build anyway.

         * Recommended action: try adding the following to your extra-deps in /Users/dbanas/prj/hp2any/stack.yaml:

       - process-1.4.3.0@sha256:cf30533f073721fd059790f0b963fb9b57e3507cffef5141e9377449570b07ca,2021


[23-05-04 8:56] dbanas@Davids-Air-M2:~/prj/hp2any
% stack build
Cabal file warning in /Users/dbanas/prj/hp2any/core/hp2any-core.cabal@40:30: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@65:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@57:34: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/graph/hp2any-graph.cabal@43:33: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.
Cabal file warning in /Users/dbanas/prj/hp2any/manager/hp2any-manager.cabal@30:31: version operators used. To use version operators the package needs to specify at least 'cabal-version: >= 1.8'.

Error: [S-4804]
       Stack failed to construct a build plan.

       While constructing the build plan, Stack encountered the following errors:

       In the dependencies for process-1.4.3.0:
           base-4.11.1.0 from Stack configuration does not match >=4.4 && <4.11 (latest matching version is 4.10.1.0)
       needed due to hp2any-core-0.11.2 -> process-1.4.3.0

       Some different approaches to resolving this:

         * Set 'allow-newer: true' in /Users/dbanas/.stack/config.yaml to ignore all version constraints and build anyway.

         * Build requires unattainable version of base. Since base is a part of GHC, you most likely need to use a different GHC version with the matching
           base.
```

**Note:** Both recommended actions were taken.

# All `brew` commands & caveats

For reference, here are all the brew installation commands I executed:

```
[23-05-04 8:56] dbanas@Davids-Air-M2:~/prj/hp2any
% hgrep 'brew install'
  792  2023-05-02 14:46  0:00  brew install pkg-config
  794  2023-05-02 14:46  0:00  brew install glib
  795  2023-05-02 14:46  0:00  brew install cairo
  813  2023-05-02 14:47  198:00  axbrew install glib
  814  2023-05-02 18:12  4:19  axbrew install cairo
  818  2023-05-03 05:58  0:41  axbrew install pangocairo
  826  2023-05-03 06:18  0:31  axbrew install pango
  862  2023-05-04 06:48  0:26  brew install pango
  869  2023-05-04 07:18  0:37  brew install freeglut
  872  2023-05-04 07:21  2:12  axbrew install freeglut
  875  2023-05-04 07:46  9:29  axbrew install gtk+
  877  2023-05-04 08:01  1:07  brew install gtk+
```

**Note:** I found the handy `hgrep` function defined in [this helpful article on `zsh` history searching](https://superuser.com/questions/232457/zsh-output-whole-history).

And here are any caveats issued along the way:

```
==> Caveats
==> gtk+
To avoid a conflict with `gtk+3` formula, `gtk-update-icon-cache` is installed at
  /usr/local/homebrew/opt/gtk+/libexec/gtk-update-icon-cache
A versioned symlink `gtk2-update-icon-cache` is linked for convenience.
==> openblas
openblas is keg-only, which means it was not symlinked into /opt/homebrew,
because macOS provides BLAS in Accelerate.framework.

For compilers to find openblas you may need to set:
  export LDFLAGS="-L/opt/homebrew/opt/openblas/lib"
  export CPPFLAGS="-I/opt/homebrew/opt/openblas/include"

For pkg-config to find openblas you may need to set:
  export PKG_CONFIG_PATH="/opt/homebrew/opt/openblas/lib/pkgconfig"
```
