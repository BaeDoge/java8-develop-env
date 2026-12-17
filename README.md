# Java 8 + Gradle 7.0.2 Offline Setup Kit for Windows

[한국어 문서](README.ko.md)

A CMD-only setup kit for preparing a Java 8 JDK and Gradle 7.0.2 on an external Windows PC, then transferring the required toolchain into a restricted or offline environment through an approved process.

The scripts use Windows Command Prompt batch files. PowerShell, Node.js, and npm are not required.

## Purpose

![Offline toolchain preparation workflow](docs/diagrams/offline-toolchain-workflow.svg)


Some build environments have a Java Runtime Environment but do not have the JDK compiler (javac). This kit prepares a matching Java 8 JDK and Gradle distribution, verifies the downloaded JDK using the official SHA-256 value from Azul metadata, and registers user-level environment variables.

The kit detects the Windows architecture and selects an appropriate JDK archive:

- 32-bit Windows: i686 JDK
- 64-bit Windows: x64 JDK

The Java architecture reported by a running JVM is not used as a substitute for detecting the Windows operating-system architecture.

## Directory layout

~~~text
tools/
  jdk8/                    Extracted Java 8 JDK
  gradle-7.0.2/             Extracted Gradle distribution
  distributions/            Source archives, checksums, and metadata
cache/
  gradle/                   Gradle user home and dependency cache
project-meta/               Build metadata approved for transfer
output/                     Offline transfer package output
scripts/                    Windows CMD batch files
~~~

## Requirements

- Windows 10 or later
- Windows Command Prompt (CMD)
- Network access to the official JDK and Gradle distribution endpoints on the external preparation PC
- Windows built-in curl.exe, tar.exe, and certutil.exe

Administrator privileges are not required for user-level environment-variable registration.

## Prepare the toolchain on an external PC

Open CMD and change to the directory where this kit was extracted:

~~~cmd
cd /d <KIT_ROOT>
SETUP-CMD.bat
~~~

The setup can also be run step by step:

~~~cmd
scripts\01-prepare-jdk8.bat
scripts\02-prepare-gradle.bat
scripts\03-register-environment.bat
scripts\04-verify-environment.bat
~~~

The scripts:

1. Detect the Windows architecture.
2. Query Azul Metadata API for the matching Java 8 JDK archive URL and official SHA-256.
3. Download and verify the JDK archive.
4. Extract the JDK and check java -version and javac -version.
5. Verify and extract Gradle 7.0.2.
6. Register JAVA_HOME, GRADLE_HOME, and GRADLE_USER_HOME as user environment variables.
7. Verify the toolchain and command locations.

## Configure PATH

The registration script creates or updates JAVA_HOME, GRADLE_HOME, and GRADLE_USER_HOME. It intentionally does not rewrite the existing PATH value.

Add these two entries to the user Path environment variable:

~~~text
%JAVA_HOME%\bin
%GRADLE_HOME%\bin
~~~

Do not replace the existing Path value. Open a new CMD window after changing environment variables, then verify:

~~~cmd
java -version
javac -version
gradle --version
~~~

You can also run scripts\04-verify-environment.bat from the kit directory. The verification script uses JAVA_HOME and GRADLE_HOME when checking the toolchain.

## Transfer into the restricted environment

Use the organisation's approved transfer process. The prepared items are:

- tools/jdk8/
- tools/gradle-7.0.2/
- tools/distributions/ (archives, SHA-256 values, and JDK metadata)
- scripts/
- README.md and README.ko.md

Place the directories in the corresponding locations on the internal PC. Run scripts\03-register-environment.bat and add the two bin paths to the user's Path variable.

## Application dependencies are separate from the toolchain

The Gradle distribution provides the Gradle build tool. It does not include every plugin or Maven dependency required by an application project.

The exact dependency set depends on the application's settings.gradle, build.gradle, gradle.properties, buildSrc, included builds, and repository configuration. These files may contain internal repository URLs or credentials and should not be transferred outside the organisation without security review.

For an offline project build, identify missing Maven coordinates from Gradle resolution logs and obtain the approved artifacts through the organisation's dependency-management process. Register them in the internal Nexus/Artifactory service or use the approved offline cache. This kit does not guess or download application dependencies.

## Checksum notes

- The JDK archive is checked against the SHA-256 value returned by Azul Metadata API.
- The Gradle archive's local SHA-256 is recorded after download. That locally calculated value is not presented as an official checksum from the Gradle distribution publisher.

## Download troubleshooting

In some Windows environments, certificate revocation checks can fail because a corporate proxy or firewall blocks CRL/OCSP endpoints. The download script uses curl's --ssl-no-revoke option for that specific revocation-check issue.

This option skips certificate revocation checking; it does not disable certificate-chain and hostname validation like --insecure. Use it only where permitted by the organisation's security policy.

If JDK metadata retrieval or downloads fail:

1. Confirm that the latest scripts are present.
2. Check whether the proxy or firewall allows api.azul.com, cdn.azul.com, services.gradle.org, and the relevant redirect destinations.
3. Review the CMD output and network policy.
4. Do not replace certificate validation with an insecure TLS option.

## License

See the repository's LICENSE file, if present, for applicable terms.
