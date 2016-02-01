The basic documentation building process is:
````
cd build
make doc
````

This will build the Hakyll site generator and run it to produce HTML documentation under the directory `build/www`.

## Prerequisites

Hakyll requires a Haskell compiler ([GHC](https://www.haskell.org/ghc/)), and the [hakyll package](http://hackage.haskell.org/package/hakyll). Using `cabal install` to install Hakyll will pull in the required dependencies.

## Site generator

The site generation program is located at `doc/src/site.hs`. In order to support the usage in the Makefile, it parses its command-line arguments itself, instead of delegating to Hakyll.

## Deploying

The make target `gh-pages` will commit the contents of the generated site under `www` to a local `gh-pages` branch, overwriting the contents (but maintaining history.) This is done via the included `commit-dir` script, which engages in some lower level git manipulations to avoid mucking about with local git state.

Pushing this branch to the `BlueBrain/rdmini` `gh-pages` branch will then publish the documentation on the [project documentation page](http://bluebrain.github.io/rdmini).