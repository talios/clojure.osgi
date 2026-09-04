# Releasing

* Commit your changes
* git tag n.n.n on the commit you wish to relese
* `mvn clean install deploy` to prepare/deploy loclly
* `mvn njord:publish` to release - go to central.sonatype.com and approve the release (for now)


