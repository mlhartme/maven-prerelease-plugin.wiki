# Prerelease Plugin

is an alternative to Maven's Release Plugin. It aims for
* improved performance
* improved robustness
* support for continuous delivery

Limitations
* no multi-modules
* no site generation
* svn-only
* tag and next development version not queried interactively
* Java 7 only

Release Plugin and Pre-Release plugin can be used interchangingly: some users may prefer to stick to the offical release plugin, others may switch to the Pre-Release plugin.

TODO [[http://ivar.pustemanager64.schlund.de/webdav/sites/wsd/com.oneandone.devel.maven.plugins/prerelease/plugin-info.html][Goals]]

## Pre-Release

A pre-release is a directory on your local disk, usually in =~/.m2/prereleases=. It contains

   * an uncommitted tag
   * a local repository containing the artifacts that comprise this pre-release.
   * prerelease.propertiers with metadata

The pre-release directory has a unique name which is the svn revision of the last change contained in this prerelease.

## Usage

Basically, a prerelease can be created with `prerelease:create` and promoted with `prerelease:promote`. This is roughly comparable to Maven's `release:prepare` and `release:perform`. Create performs various checks and creates the prerelease directory. Promoting takes an existing pre-release and turns it into a normal release by comming the tag and deploying it's artifacts. 

Instead of the create goal, you can use `prerelease:update`, which creates the pre-release only if its necessary; creation is skipped if there is already a prerelese for the revision of the last modification.

Finally, you cam create a release in one single step: `prerelease:update-promote`.

## Notes

The plugin invokes `svn` and `mvn` command-line tools, you need them in your path.
