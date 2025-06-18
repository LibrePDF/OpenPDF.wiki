Full documentation from Central Portal: https://central.sonatype.org/register/central-portal/

PAGE IS WIP.

## Prerequisites

To be able to deploy the new artifacts to maven central, you need a JIRA account in Sonatype. And with that you can publish the artifacts on OSSRH (OSS Repository Hosting). As the artifacts need to be PGP signed, you also need a working infrastructure for doing this with PGP/GPG.

### First, make sure you have a JIRA account

This step is only needed once.

If you don't already have a Sonatype JIRA login, then [register to create a new account](https://issues.sonatype.org/secure/Signup!default.jspa). You will use your username and password to sign files and upload them to the OSSRH Repository.

Currently, [@tlxtellef](https://github.com/tlxtellef), [@bengolder](https://github.com/bengolder) and [@asturio](https://github.com/asturio) are the only users authorized to publish new releases. If you'd like to help us publish releases, let us know. This repository wouldn't exist without the generous help of newcomers. New contributors are welcome. :)

### Second, create and publish your public PGP/GPG key

This step is only needed once, and every time you create a new GPG key.

1. install `gpg2` and make sure it is on your `PATH`
2. If you don't already have a key, create a key with:

	```sh
	gpg2 --gen-key
	```

	Use your email and full name and a secure passphrase.

3. Get the ID for your public key.

	```sh
	gpg2 --list-keys
	```

	Will show you a list of your keys and their IDs. For example, my key ID is `3806A4CD`.

4. Upload your public key to a keyserver. For example:

	```sh
	gpg2 --keyserver hkp://pool.sks-keyservers.net --send-keys 3806A4CD
	```

	... where `3806A4CD` is the ID of your public key. It will take 5-30 minutes for the key to become available on the server.

6. Create a local settings file so that the maven gpg plugin can use your key to sign files. For example, make a file at `~/.m2/settings.xml` with [similar contents to this example](https://gist.github.com/bengolder/0239819c38a3c89d5eaac49b5e791cfc) and replace the example JIRA login information and gpg passphrase with your JIRA login and gpg passphrase.

