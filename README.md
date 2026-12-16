# eMudhra Certificate Compromise Check

Read-only checks for eMudhra-related certificates in WebLogic and Java keystores.

[Download the WAR](../../releases/latest)
[Read the Medium walkthrough](https://blogbypuneeth.medium.com/how-to-check-weblogic-and-java-keystores-for-the-emudhra-certificate-compromise-885b22045fc2)
[Official Oracle eMudhra guidance](https://ops.java/emudhra)

## Deploy

Deploy the WAR to WebLogic and open `/emudhra-check/`.
Use localhost for manual paths and keystore passwords.

## What it checks

**JDK checks:** Inspect the running WebLogic JVM's JSSE truststore or another JDK on the host.

**Domain checks:** Use the current domain or a supplied `config.xml`.

## Read the results

Red: a match was found. Green: no match in this store. Amber: check incomplete.

The eMudhra Certificate Compromise Check uses the same root CA names as the OpenJDK CheckCerts.java utility referenced in Oracle’s guidance. The WAR adds a WebLogic UI, custom keystore discovery, and a public-key fingerprint check for known compromised intermediate certificates.
