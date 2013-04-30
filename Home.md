---+ Prerelease Plugin

is an alternative to Maven's Release Plugin. It aims for
   * improved performance
   * improved robustness
   * support for continuous delivery

Limitations
   * no multi-modules
   * no site generation
   * svn-only
   * tag and next development version not queried interactively

Release Plugin and Pre-Release plugin can be used interchangingly: some users may prefer to stick to the offical release plugin, others may switch to the pre-release plugin.
Both plugins are readily configured in the wsd parent pom (the prerelease plugin configuration was added in 1.10.14). 

Additionally, the Pre-Release Plugin provides Changes- and Frischfleisch Goals.

[[http://ivar.pustemanager64.schlund.de/webdav/sites/wsd/com.oneandone.devel.maven.plugins/prerelease/plugin-info.html][Goals]]

---++ Pre-Release

A pre-release is a directory on your local disk, usually in =~/.m2/prereleases=. It contains

   * an uncommitted tag
   * a local repository containing the artifacts that comprise this pre-release.
   * prerelease.propertiers with metadata

The pre-release directory has a unique name which is the svn revision of that last change contained in this prerelease.

---++ Usage

Basically, a prerelease can be created with =prerelease:create= and promoted with =prerelease:promote=. This is roughly comparable to Maven's =release:prepare= and =release:perform=. Create performs various checks and creates the prerelease directory. Promoting takes a given pre-release and turns it into a normal release by comming the tag and deploying it's artifacts. 

Instead of the create goal, you can use =prerelease:update=, which creates the pre-release only if its necessary; creation is skipped if there is already a prerelese for the revision of the last modification.

Finally, you cam create a release in one single step: =prerelease:update-promote=. This is similar to the mvnrelease script.

---++ Changes Goals

In addition to pre-release, this plugin provides tools for Maven Changes files:
   * add a change item
   * set the release date
   * send changes as Release mails or rss feeds.

---++ Frischfleisch

In addition to pre-releases, this plugin provides a Frischfleisch goal, that runs after deployment to notify about the new artifact via rss feeds and emails.

Subscribe RSS feeds [[http://ivar.pustemanager64.schlund.de/webdav/frischfleisch][here]].

If you want to receive Frischfleisch emails, you have to subscribe to the [[https://inside.1and1.org/config/groups/groupsubscription][Web Sales Deployment]] list (see "Websites" in the "Offene Listen" tab).

To disable execution, invoke Maven with =-Dprerelease.frischfleisch.skip=.

Note: Frischfleisch used to be a separate plugin, but functionality has been merged into the pre-release plugin.

---++ Notes

The plugin invokes =svn= and =mvn= command-line tools, you need them in your path.
