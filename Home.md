# Prerelease Plugin

## Overview

The Prerelease Plugin is an alternative to Maven's Release Plugin. It aims for
* improved performance
* improved robustness
* support for continuous delivery

Limitations
* no multi-modules
* no site generation
* svn-only
* tag and next development version not queried interactively
* Java 7 only

Release Plugin and Prerelease plugin can be used interchangingly: some users may prefer to stick to the offical release plugin, others may switch to the Prerelease plugin.

TODO [[http://ivar.pustemanager64.schlund.de/webdav/sites/wsd/com.oneandone.devel.maven.plugins/prerelease/plugin-info.html][Goals]]

## Quickstart

To create a release:

   * enter your project directory
   * run `mvn net.oneandone.maven.plugins:prerelease:update-promote`.

The resulting release is similar to `mvn -B release:prepare release:perform`.

## Prerelease

A prerelease is a directory on your local disk, usually in `~/.m2/prereleases`. It contains

   * an uncommitted tag
   * a local repository containing the artifacts that comprise this prerelease.
   * prerelease.propertiers with metadata

The prerelease directory has a unique name which is the svn revision of the last change contained in this prerelease.

## Usage

Basically, a prerelease can be created with `prerelease:create` and promoted with `prerelease:promote`. This is roughly comparable to Maven's `release:prepare` and `release:perform`. Create performs various checks and creates the prerelease directory. Promoting takes an existing prerelease and turns it into a normal release by comming the tag and deploying it's artifacts. 

Instead of the create goal, you can use `prerelease:update`, which creates the prerelease only if its necessary; creation is skipped if there is already a prerelese for the revision of the last modification.

Finally, you cam create a release in one single step: `prerelease:update-promote`.

## Implementation

A prerelease is basically created by running "mvn install", it's promoted by running the remaining plugins for the "deploy phase. The plugin calls Maven directly in Java, not as a separate process. A MavenExecutionListener is used record the necessary state after the "install" step. This state (which is currently the list of artifacts attached to the projects, and the Project properties defined by other plugins (like build numbers)) is used for prerelease:promote to resume the build after the install step and run only the deploy goal.

The plugin invokes `svn` command-line tools, you need it in your path.