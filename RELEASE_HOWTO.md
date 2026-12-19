# How to produce a `tokenproducer` release

Please follow these steps to produce a new release of tokenproducer.

## Requirements

- The [Git version control system](https://git-scm.com/downloads) is required to
obtain the sources. Any recent version should suffice.

- Java 11 or later. You can install it from your favourite package manager or by
downloading from [Adoptium](https://adoptium.net/). Generally, Java 21 is used.

- The [`genindex.py`](https://github.com/carlosame/index-html-generator/blob/main/genindex.py)
script and a recent version of [Python](https://www.python.org/) (required to
run it). The script is necessary to create the index files in the bare-bones
Maven repository currently used by tokenproducer.

- If you plan to sign the artifacts, a PGP key in the `ORG_GRADLE_PROJECT_SIGNINGKEY`
environment variable, or a `signingSecretKeyFile` property (in your local
`gradle.properties` file) with the path to the armor-exported key (if you use
the Windows operating system, remember to escape the backslashes `\\`). There is
also a `SIGNINGKEYID` property (or a `ORG_GRADLE_PROJECT_SIGNINGKEYID`
environment variable) for the ID of the key (signing with a [subkey](https://gist.github.com/rdnt/962e90b5a07c32ff2778de71b2e1cef2)
is recommended). It is also possible to put the `signingPassword` parameter in
the properties file unless you prefer to specify it on the command line.

Example:

```properties
signingSecretKeyFile=C:\\the\\key\\location\\ABCDEFGH.key
SIGNINGKEYID=ABCDEFGH
signingPassword=my-password
```
If you use a subkey it is recommended to export only that key to the file, adding
a `!` to the subkey ID:
```shell
gpg --armor --export-secret-subkeys ABCDEFGH! > ABCDEFGH.key
```

## Steps

1) In the `master` branch of your local copy of the tokenproducer Git repository,
bump the `version` in the [`build.gradle`](build.gradle) file or remove the
`-SNAPSHOT` suffix as necessary. Commit the change to the Git repository.

2) If there is an issue tracking the release, close it (could be done adding a
'closes...' to the message in the previously described commit).

3) If your local copy of the tokenproducer Git repository exactly matches the current
`master` HEAD, use that copy to execute the `gradlew` commands shown later,
otherwise create a new clone of the `git@github.com:css4j/tokenproducer.git`
repository with `git clone` and use it.

For reference, let your copy of the tokenproducer release code be at
`/path/to/tokenproducer`.

4) To check that everything is fine, build the code:

```shell
cd /path/to/tokenproducer
./gradlew build
```

5) Use `changes.sh <new-version>` to create a `CHANGES.txt` file with the
changes from the latest tag. For example if you are releasing `3.2.1`:

```shell
./changes.sh 3.2.1
```

Edit the resulting `CHANGES.txt` as convenient, to use it as the basis for the
detailed list of changes when you create the new release in Github.

6) Clone the `git@github.com:css4j/css4j.github.io.git` repository (which
contains a bare-bones Maven repository) and let `/path/to/css4j.github.io` be
its location.

7) From your copy of the tokenproducer release code, write the new artifacts into
the local copy of the bare-bones Maven repository with:

```shell
cd /path/to/tokenproducer
./gradlew publish -PmavenReleaseRepoUrl="file:///path/to/css4j.github.io/maven" -PsigningPassword=<password>
```
If you are not signing the artifacts you can omit the `-PsigningPassword`.

8) Produce the necessary directory indexes in the local copy of the bare-bones
Maven repository using [`genindex.py`](https://raw.githubusercontent.com/carlosame/index-html-generator/refs/heads/main/genindex.py):

```shell
cd /path/to/css4j.github.io/maven/io/sf/carte
genindex.py -t -r tokenproducer
```

If the changes to the `css4j.github.io` repository look correct, commit them but
do not push yet.

9) Clone the [css4j-dist](https://github.com/css4j/css4j-dist) repository and
execute `./gradlew mergedJavadoc`. Move the javadocs from `build/docs/javadoc`
to `/path/to/css4j.github.io/api/latest`:

```shell
rm -fr /path/to/css4j.github.io/api/latest
mkdir /path/to/css4j.github.io/api/latest
mv /path/to/css4j-dist/build/docs/javadoc/* /path/to/css4j.github.io/api/latest
```

If the changes to the `css4j.github.io` repo look correct, commit them with a
description like "Latest modular Javadocs after tokenproducer 3.2.1" and push.

Check whether the ["Examples" CI](https://github.com/css4j/css4j.github.io/actions/workflows/examples.yml)
triggered by that commit to the `css4j.github.io` repository completed
successfully. A failure could mean that the jar file is not usable with Java 8,
for example.

10) Create a `v<version>` tag in the tokenproducer Git repository. For example:

```shell
cd /path/to/tokenproducer
git tag -s v3.2.1 -m "Release 3.2.1"
git push origin v3.2.1
```

or `git tag -a` instead of `-s` if you do not plan to sign the tag. But it is
generally a good idea to sign a release tag.

Alternatively, you could create the new tag when drafting the Github release
(next step).

11) Draft a new Github release at https://github.com/css4j/tokenproducer/releases

Summarize the most important changes in the release description, then create a
`## Detail of changes` section and paste the contents of the `CHANGES.txt` file
under it.

Add to the Github release the _jar_ files from this release.

12) Verify that the new [Github packages](https://github.com/orgs/css4j/packages?repo_name=tokenproducer)
were created successfully by the [Gradle Package](https://github.com/css4j/tokenproducer/actions/workflows/gradle-publish.yml)
task.

13) In your local copy of the [css4j-dist](https://github.com/css4j/css4j-dist)
repository, update the tokenproducer version number in the
[maven/install-css4j.sh](https://github.com/css4j/css4j-dist/blob/master/maven/install-css4j.sh)
script. Commit the change, push and look for the completion of that project's
CI.
