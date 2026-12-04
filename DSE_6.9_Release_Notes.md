# Release notes for DataStax Enterprise 6.9
DSE 6.9.x is compatible with Apache Cassandra&trade; 3.11 and adds additional production-certified changes, if any.
Components that are indicated with an asterisk (&ast;) (if any) are known to be updated since the prior patch version.

# Release notes for 6.9.27
9 November 2026

## Components versions for DSE 6.9.27
 * Apache Solr™ 6.0.1.5.2994
 * Apache Spark™ 2.5.0.20&ast;
 * Apache TinkerPop™ 3.4.15-20260904-054eb244
 * Apache Tomcat® 9.0.123&ast;
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.137.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.27 DSE Core
* Improved logging/monitoring for commit log replay. (DSP-25212)
* Added metrics and StatusLogger diagnostics to track and identify write stalls waiting in TPC queues during memtable flushes. (DSP-25242)
* Fixed an issue where a table whose bloom filter would exceed 16GB made background compaction fail and retry in an endless loop. (DSP-25293)
* Fixed an issue where tables configured with `TimeWindowCompactionStrategy` and `unsafe_aggressive_sstable_expiration=true` did not drop fully expired SSTables during background compactions, causing repeated compactions and excessive disk usage. (DSP-25268)

## 6.9.27 DSE Docker
* Added missing numactl utilities to Docker images for performance improvements when running on NUMA nodes. (DSP-25369)

## 6.9.27 DSE Management API
* Upgraded Management API to version 0.1.127. (DSP-25354)

## 6.9.27 DSE CVE
* Upgraded Bouncy Castle to version 1.86. (DSP-25294, [CVE-2026-12185](https://nvd.nist.gov/vuln/detail/CVE-2026-12185), [CVE-2026-12803](https://nvd.nist.gov/vuln/detail/CVE-2026-12803), [CVE-2026-12816](https://nvd.nist.gov/vuln/detail/CVE-2026-12816), [CVE-2026-12860](https://nvd.nist.gov/vuln/detail/CVE-2026-12860), [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506), [CVE-2026-13586](https://nvd.nist.gov/vuln/detail/CVE-2026-13586), [CVE-2026-14682](https://nvd.nist.gov/vuln/detail/CVE-2026-14682), [CVE-2026-15055](https://nvd.nist.gov/vuln/detail/CVE-2026-15055), [CVE-2026-58059](https://nvd.nist.gov/vuln/detail/CVE-2026-58059), [CVE-2026-58060](https://nvd.nist.gov/vuln/detail/CVE-2026-58060), [CVE-2026-58061](https://nvd.nist.gov/vuln/detail/CVE-2026-58061), [CVE-2026-58062](https://nvd.nist.gov/vuln/detail/CVE-2026-58062), [CVE-2026-58063](https://nvd.nist.gov/vuln/detail/CVE-2026-58063), [CVE-2026-59647](https://nvd.nist.gov/vuln/detail/CVE-2026-59647), [CVE-2026-59648](https://nvd.nist.gov/vuln/detail/CVE-2026-59648), [CVE-2026-59650](https://nvd.nist.gov/vuln/detail/CVE-2026-59650), [CVE-2026-59651](https://nvd.nist.gov/vuln/detail/CVE-2026-59651), [CVE-2026-59652](https://nvd.nist.gov/vuln/detail/CVE-2026-59652), [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763), [CVE-2026-17508](https://nvd.nist.gov/vuln/detail/CVE-2026-17508), [CVE-2026-18036](https://nvd.nist.gov/vuln/detail/CVE-2026-18036), [CVE-2026-97873](https://nvd.nist.gov/vuln/detail/CVE-2026-97873))
* Upgraded calcite-core to 1.42.0. (DSP-24801, [CVE-2020-13955](https://nvd.nist.gov/vuln/detail/CVE-2020-13955), [CVE-2022-39135](https://nvd.nist.gov/vuln/detail/CVE-2022-39135))
* Upgraded apache mina core to 2.0.31. (DSP-25311, [CVE-2026-94301](https://nvd.nist.gov/vuln/detail/CVE-2026-94301))
* Fixed multiple CVEs found in tomcat. (DSP-25319, [CVE-2026-73581](https://nvd.nist.gov/vuln/detail/CVE-2026-73581), [CVE-2026-75973](https://nvd.nist.gov/vuln/detail/CVE-2026-75973), [CVE-2026-77756](https://nvd.nist.gov/vuln/detail/CVE-2026-77756), [CVE-2026-77762](https://nvd.nist.gov/vuln/detail/CVE-2026-77762), [CVE-2026-78383](https://nvd.nist.gov/vuln/detail/CVE-2026-78383), [CVE-2026-78437](https://nvd.nist.gov/vuln/detail/CVE-2026-78437), [CVE-2026-86350](https://nvd.nist.gov/vuln/detail/CVE-2026-86350), [CVE-2026-65182](https://nvd.nist.gov/vuln/detail/CVE-2026-65182), [CVE-2026-65183](https://nvd.nist.gov/vuln/detail/CVE-2026-65183), [CVE-2026-65637](https://nvd.nist.gov/vuln/detail/CVE-2026-65637), [CVE-2026-65905](https://nvd.nist.gov/vuln/detail/CVE-2026-65905), [CVE-2026-65927](https://nvd.nist.gov/vuln/detail/CVE-2026-65927), [CVE-2026-66422](https://nvd.nist.gov/vuln/detail/CVE-2026-66422), [CVE-2026-68525](https://nvd.nist.gov/vuln/detail/CVE-2026-68525), [CVE-2026-68569](https://nvd.nist.gov/vuln/detail/CVE-2026-68569), [CVE-2026-68763](https://nvd.nist.gov/vuln/detail/CVE-2026-68763))
* Upgraded logback version to 1.6.5 and slf4j version to 2.0.19. (DSP-25347, [CVE-2026-104721](https://nvd.nist.gov/vuln/detail/CVE-2026-104721))
* Upgraded `org.ow2.asm:asm` and related libraries to version 9.11. (DSP-25365, [CVE-2026-110257](https://nvd.nist.gov/vuln/detail/CVE-2026-110257), [CVE-2026-110258](https://nvd.nist.gov/vuln/detail/CVE-2026-110258), [CVE-2026-110259](https://nvd.nist.gov/vuln/detail/CVE-2026-110259), [CVE-2026-110260](https://nvd.nist.gov/vuln/detail/CVE-2026-110260), [CVE-2026-110261](https://nvd.nist.gov/vuln/detail/CVE-2026-110261), [CVE-2026-110263](https://nvd.nist.gov/vuln/detail/CVE-2026-110263), [CVE-2026-110591](https://nvd.nist.gov/vuln/detail/CVE-2026-110591), [CVE-2026-110262](https://nvd.nist.gov/vuln/detail/CVE-2026-110262), [CVE-2026-110270](https://nvd.nist.gov/vuln/detail/CVE-2026-110270))
* Upgraded Tomcat to version 9.0.123. (DSP-25379, [CVE-2026-101296](https://nvd.nist.gov/vuln/detail/CVE-2026-101296), [CVE-2026-101356](https://nvd.nist.gov/vuln/detail/CVE-2026-101356), [CVE-2026-74048](https://nvd.nist.gov/vuln/detail/CVE-2026-74048), [CVE-2026-80353](https://nvd.nist.gov/vuln/detail/CVE-2026-80353), [CVE-2026-88041](https://nvd.nist.gov/vuln/detail/CVE-2026-88041), [CVE-2026-93446](https://nvd.nist.gov/vuln/detail/CVE-2026-93446))
* Upgraded opentelemetry-java from 1.62.0 to 1.67.0. (DSP-25387, [CVE-2026-118259](https://nvd.nist.gov/vuln/detail/CVE-2026-118259))

# Release notes for 6.9.26
5 October 2026

## Components versions for DSE 6.9.26
 * Apache Solr™ 6.0.1.5.2994&ast;
 * Apache Spark™ 2.5.0.19&ast;
 * Apache TinkerPop™ 3.4.15-20260904-054eb244&ast;
 * Apache Tomcat® 9.0.120
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.137.1.dse&ast;
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.26 DSE Core
* Added Python version 3.13 support in `cqlsh`. (DSP-25207)
* Enabled Transparent Data Encryption (TDE) on secondary indexes after executing `nodetool upgradesstables`, ensuring proper index data rekeying by subsequently running `nodetool rebuild_index`. (DSP-24957)
* Reduced snapshot disk utilization by processing the largest snapshots first and deleting them immediately after upload, rather than waiting for all files to finish uploading. (DSP-25231)
* sstableloader can now bulk-load AstraDB Serverless SSTable dumps into a DSE 6.9 cluster. (DSP-25246)
* Fixed the scrubbing mechanism for SSTables that have static columns with overflowed TTL. (DSP-25097)

## 6.9.26 DSE Cassandra
* Improved the resiliency of the GCS backup uploads by extending the retry strategy. Each uploaded chunk is now retried independently. (DSP-25256)
* Fixed an issue where node decommissioning failed during data streaming when the node neared completing the handover of its owned ranges. (DSP-25264)

## 6.9.26 DSE Security
* Validate SSL certificates on hot reload and log warnings when invalid/expired certificates are found. (DSP-25237)

## 6.9.26 DSE CVE
* Upgraded okio to version 1.17.6. (DSP-25277, [CVE-2023-3635](https://nvd.nist.gov/vuln/detail/CVE-2023-3635))
* Upgraded Logback to version 1.6.3 and SLF4J to version 2.0.18. (DSP-24862, [CVE-2024-12798](https://nvd.nist.gov/vuln/detail/CVE-2024-12798), [CVE-2024-12801](https://nvd.nist.gov/vuln/detail/CVE-2024-12801), [CVE-2025-11226](https://nvd.nist.gov/vuln/detail/CVE-2025-11226), [CVE-2026-1225](https://nvd.nist.gov/vuln/detail/CVE-2026-1225), [CVE-2026-9828](https://nvd.nist.gov/vuln/detail/CVE-2026-9828), [CVE-2026-10532](https://nvd.nist.gov/vuln/detail/CVE-2026-10532), [CVE-2026-19880](https://nvd.nist.gov/vuln/detail/CVE-2026-19880))
* Upgraded to jQuery version 3.5.1 in Apache Spark Core. (DSP-25227, [CVE-2020-11022](https://nvd.nist.gov/vuln/detail/CVE-2020-11022))
* Upgraded Jackson FasterXML to version 2.18.9. (DSP-25228, [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888), [CVE-2026-77310](https://nvd.nist.gov/vuln/detail/CVE-2026-77310), [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512), [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513), [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514), [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515), [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889))
* Upgraded Netty to version 4.1.137.Final. (DSP-25260, [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901), [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745), [CVE-2026-56822](https://nvd.nist.gov/vuln/detail/CVE-2026-56822), [CVE-2026-56821](https://nvd.nist.gov/vuln/detail/CVE-2026-56821), [CVE-2026-56820](https://nvd.nist.gov/vuln/detail/CVE-2026-56820), [CVE-2026-56817](https://nvd.nist.gov/vuln/detail/CVE-2026-56817), [CVE-2026-55851](https://nvd.nist.gov/vuln/detail/CVE-2026-55851), [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921), [CVE-2026-59920](https://nvd.nist.gov/vuln/detail/CVE-2026-59920), [CVE-2026-59919](https://nvd.nist.gov/vuln/detail/CVE-2026-59919), [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900), [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899), [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898), [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819), [CVE-2026-56818](https://nvd.nist.gov/vuln/detail/CVE-2026-56818), [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746))

# Release notes for 6.9.25
10 August 2026

## 6.9.25 DSE Core
* Fixed unnecessary read repairs on user-defined type (UDT) schema changes. (DSP-25209)
* Fixed skipping in encrypted indices files during SSTable compaction and scrub operations. (DSP-25176)

## 6.9.25 DSE Management API
* Upgraded Management API to version 0.1.124. (DSP-25241)

## 6.9.25 DSE Node/DseTool
* Replaced obsolete command `egrep` with `grep -E` in scripts and tools. (DSP-25222)

## 6.9.25 DSE Miscellaneous
* Fixed incorrect issuance of "Detected corrupted type" log errors for legacy secondary indexes on user-defined type (UDT) columns. (DSP-25213)

## 6.9.25 DSE CVE
* Upgraded Apache Tomcat to version 9.0.120. (DSP-25226, [CVE-2026-59083](https://nvd.nist.gov/vuln/detail/CVE-2026-59083), [CVE-2026-59084](https://nvd.nist.gov/vuln/detail/CVE-2026-59084))

# Release notes for 6.9.24
13 July 2026

## Components versions for DSE 6.9.24
 * Apache Solr™ 6.0.1.4.2996&ast;
 * Apache Spark™ 2.5.0.13&ast;
 * Apache TinkerPop™ 3.4.15-20260626-9f600128&ast;
 * Apache Tomcat® 9.0.119&ast;
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.135.1.dse&ast;
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.24 DSE Cassandra
* Fixed a collision of table identifiers on secondary indices causing "Memory was freed" errors. (DSP-24879)
* Changed uploaded parts metadata validation logic during multipart upload to always sort the parts in ascending order during validation. (DSP-25205)

## 6.9.24 DSE Security
* Updated package signatures to use IBM official package signature keys. (DSP-25017)
* Upgraded the `snappy-java` library to version 1.1.10.8. (DSP-25140)

## 6.9.24 DSE Build
* Removed duplicate jarfiles and LOCALE warnings in Docker images. (DSP-25200)

## 6.9.24 DSE Upgrade
* Changed backup store creation/alteration logic to raise a warning instead of an error when passing a settings map with unknown flags. Changed backup store creation/alteration to save all passed flags in the database instead of only the familiar ones. (DSP-25181)

## 6.9.24 DSE Node/DseTool
* Added the ability to dynamically reload certificates for inter-node connections to eliminate the need for restarts. The reload can be triggered manually via `nodetool reloadssl`. (DSP-25085)

## 6.9.24 DSE Miscellaneous
* Added a consistency level field in the `ROWS_RETURNED_COUNT` event type in the audit logs. (DSP-25118)
* Added `AzureBlobStore` and `CompositeBlobStore` to the auto-fill options for a blob store class on backup store creation. (DSP-25186)
* Fixed vector index building to allocate a minimum of 1000 posting entries when the estimated size of the vector index is zero, preventing potential index creation failures. (DSP-25161)

## 6.9.24 DSE CVE
* Added an option to configure the locations to load from and where to save cqlsh history. (DSP-25099, [CVE-2026-27315](https://nvd.nist.gov/vuln/detail/CVE-2026-27315))
* Added a configurable minimum interval between password changes per role (default: 5 seconds) to prevent authenticated denial-of-service attacks through rapid password changes. (DSP-25098, [CVE-2026-32588](https://nvd.nist.gov/vuln/detail/CVE-2026-32588))
* Upgraded Netty to version 4.1.135.1.dse, which is based on version 4.1.135.Final. (DSP-25065, [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735), [CVE-2026-46340](https://nvd.nist.gov/vuln/detail/CVE-2026-46340), [CVE-2026-45536](https://nvd.nist.gov/vuln/detail/CVE-2026-45536), [CVE-2026-45673](https://nvd.nist.gov/vuln/detail/CVE-2026-45673), [CVE-2026-45674](https://nvd.nist.gov/vuln/detail/CVE-2026-45674), [CVE-2026-47691](https://nvd.nist.gov/vuln/detail/CVE-2026-47691), [CVE-2026-44249](https://nvd.nist.gov/vuln/detail/CVE-2026-44249), [CVE-2026-45416](https://nvd.nist.gov/vuln/detail/CVE-2026-45416), [CVE-2026-48006](https://nvd.nist.gov/vuln/detail/CVE-2026-48006), [CVE-2026-44893](https://nvd.nist.gov/vuln/detail/CVE-2026-44893), [CVE-2026-48059](https://nvd.nist.gov/vuln/detail/CVE-2026-48059), [CVE-2026-44249](https://nvd.nist.gov/vuln/detail/CVE-2026-44249))
* Upgraded OpenTelemetry to version 1.62.0. (DSP-25162, [CVE-2026-45292](https://nvd.nist.gov/vuln/detail/CVE-2026-45292))
* Upgraded Tomcat version to 9.0.119. (DSP-25210, [CVE-2026-55276](https://nvd.nist.gov/vuln/detail/CVE-2026-55276))
* Removed the earlier and unused Netty version 3.10.6 that was flagged in a security scanning tool. (DSP-25141, [CVE-2016-4970](https://nvd.nist.gov/vuln/detail/CVE-2016-4970), [CVE-2019-20444](https://nvd.nist.gov/vuln/detail/CVE-2019-20444), [CVE-2019-20445](https://nvd.nist.gov/vuln/detail/CVE-2019-20445), [CVE-2020-7238](https://nvd.nist.gov/vuln/detail/CVE-2020-7238), [CVE-2021-21290](https://nvd.nist.gov/vuln/detail/CVE-2021-21290), [CVE-2021-21295](https://nvd.nist.gov/vuln/detail/CVE-2021-21295), [CVE-2021-21409](https://nvd.nist.gov/vuln/detail/CVE-2021-21409), [CVE-2021-37136](https://nvd.nist.gov/vuln/detail/CVE-2021-37136), [CVE-2021-37137](https://nvd.nist.gov/vuln/detail/CVE-2021-37137), [CVE-2021-43797](https://nvd.nist.gov/vuln/detail/CVE-2021-43797), [CVE-2022-24823](https://nvd.nist.gov/vuln/detail/CVE-2022-24823), [CVE-2023-34462](https://nvd.nist.gov/vuln/detail/CVE-2023-34462), [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057))
* Upgraded aircompressor to version 2.0.3. (DSP-25158, [CVE-2025-67721](https://nvd.nist.gov/vuln/detail/CVE-2025-67721))

# Release notes for 6.9.23
15 June 2026

## Components versions for DSE 6.9.23
 * Apache Solr™ 6.0.1.5.2988
 * Apache Spark™ 2.5.0.12
 * Apache TinkerPop™ 3.4.15-20260327-330bc330
 * Apache Tomcat® 9.0.118&ast;
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.128.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.23 DSE Core
* Migrated production code to AWS SDK version 2. Added an option for S3 backup services to use either legacy or new AWS SDK API. Added an option to create a backup service that utilizes a session token for its connection. (DSP-24763)
* Fixed automatic cleanup of stale hint files and the handling of the hints window across node restarts. (DSP-25113)
* Fixed a bug in Server Side Backup and Restore (SSBR) to prevent corruption on restores that use parallel download. Added resumable retry to improve the resiliency of the restore procedure. (DSP-25130)
* Fixed validation of primary key types with nested frozen subtypes. (DSP-25132)

## 6.9.23 DSE Node/DseTool
* Fixed documentation for `dsetool unload_core` command. (DSP-24784)

## 6.9.23 DSE CVE
* Upgraded Bouncy Castle to version 1.84 to address several security vulnerabilities. (DSP-25123, [CVE-2025-14813](https://nvd.nist.gov/vuln/detail/CVE-2025-14813), [CVE-2026-5598](https://nvd.nist.gov/vuln/detail/CVE-2026-5598), [CVE-2026-0636](https://nvd.nist.gov/vuln/detail/CVE-2026-0636))
* Upgraded Tomcat version to 9.0.118. (DSP-25155, [CVE-2026-41284](https://nvd.nist.gov/vuln/detail/CVE-2026-41284), [CVE-2026-42498](https://nvd.nist.gov/vuln/detail/CVE-2026-42498), [CVE-2026-43514](https://nvd.nist.gov/vuln/detail/CVE-2026-43514), [CVE-2026-41293](https://nvd.nist.gov/vuln/detail/CVE-2026-41293), [CVE-2026-43512](https://nvd.nist.gov/vuln/detail/CVE-2026-43512), [CVE-2026-43513](https://nvd.nist.gov/vuln/detail/CVE-2026-43513), [CVE-2026-43515](https://nvd.nist.gov/vuln/detail/CVE-2026-43515))
* Upgraded Mina to version 2.0.29.  (DSP-25180, [CVE-2026-47065](https://nvd.nist.gov/vuln/detail/CVE-2026-47065), [CVE-2026-47321](https://nvd.nist.gov/vuln/detail/CVE-2026-47321))

# Release notes for 6.9.22
18 May 2026

## Components versions for DSE 6.9.22
* Apache Solr™ 6.0.1.5.2988
* Apache Spark™ 2.5.0.12
* Apache TinkerPop™ 3.4.15-20260327-330bc330
* Apache Tomcat® 9.0.117&ast;
* DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
* Netty 4.1.128.1.dse
* Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.22 DSE Cassandra
* Improved the ability to troubleshoot `sstableloader` command runs by adding file-level progress logging. Logging during bulk load operations tracks file in-process or complete status. (DSP-25007)

## 6.9.22 DSE Build
* Updated `.rpm` package signature key adding updated public key as part of the rpm packages bundle download in Fix Central. (DSP-25133)

## 6.9.22 DSE Miscellaneous
* Fixed a bug that could allow duplicate startup parameters for GC logs, overriding intended settings with defaults. (DSP-25126)

## 6.9.22 DSE CVE
* Upgraded Management API Netty to v4.1.132. Upgraded Final and Jackson to v2.21.2. (DSP-25106, [CVE-2026-3387](https://nvd.nist.gov/vuln/detail/CVE-2026-3387), [CVE-2026-33870](https://nvd.nist.gov/vuln/detail/CVE-2026-33870))
* Upgraded the Apache Mina Core library to version 2.0.28 to address several security vulnerabilities. (DSP-25120, [CVE-2026-42779](https://nvd.nist.gov/vuln/detail/CVE-2026-42779), [CVE-2026-42778](https://nvd.nist.gov/vuln/detail/CVE-2026-42778), [CVE-2026-41409](https://nvd.nist.gov/vuln/detail/CVE-2026-41409), [CVE-2026-41635](https://nvd.nist.gov/vuln/detail/CVE-2026-41635))
* Upgraded Tomcat version to 9.0.117. (DSP-25116, [CVE-2026-29145](https://nvd.nist.gov/vuln/detail/CVE-2026-29145))

# Release notes for 6.9.21
20 April 2026

## Components versions for DSE 6.9.21
* Apache Solr™ 6.0.1.5.2988&ast;
* Apache Spark™ 2.5.0.12&ast;
* Apache TinkerPop™ 3.4.15-20260327-330bc330&ast;
* Apache Tomcat® 9.0.113
* DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
* Netty 4.1.128.1.dse
* Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.21 DSE Core
* Fixed compaction level reporting in logs. (DSP-25086)
* Changed cleanup behavior to delete $TMPDIR/dse directories when DSE is stopped. (DSP-24998)
* Added the ability to remove time to live (TTL) settings from SSTables. (DSP-25046)
* Fixed DSE startup script to correctly detect container memory limits in Kubernetes pods instead of using free -m, preventing memory miscalculation and OOM kills in containerized deployments. (DSP-25063)

## 6.9.21 DSE Cassandra
* Fixed time window compaction strategy (TWCS) overlap handling to prevent indefinite SSTable reference retention when aggressive expiration is enabled. (DSP-25062)

## 6.9.21 DSE Management API
* Updated Management API for DSE 6.9. (DSP-25078)

## 6.9.21 DSE CVE
* Upgraded jackson-core to version 2.18.6 to address several security vulnerabilities. (DSP-25082, [CWE-770](https://nvd.nist.gov/vuln/detail/CWE-770))

# Release notes for 6.9.20
16 March 2026

## Components versions for DSE 6.9.20
 * Apache Solr™ 6.0.1.5.2983
 * Apache Spark™ 2.5.0.11
 * Apache TinkerPop™ 3.4.15-20260213-0bc240bd
 * Apache Tomcat® 9.0.113
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.128.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.20 DSE Cassandra
* Fixed bug with MIN() and MAX() functions when using DESC in column clustering definitions. (DSP-25080)

# Release notes for 6.9.19
9 March 2026

## Components versions for DSE 6.9.19
 * Apache Solr™ 6.0.1.5.2983&ast;
 * Apache Spark™ 2.5.0.11&ast;
 * Apache TinkerPop™ 3.4.15-20260213-0bc240bd&ast;
 * Apache Tomcat® 9.0.113
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.128.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.19 DSE Core
* Updated the JDK used to build and test DSE to versions 8u472 and 11.0.29. (DSP-25044)
* Fixed a bug where message starvation occurred after an assertion failed during query validation. (DSP-25032)

## 6.9.19 DSE Cassandra
* Fixed a deadlock on node shutdown during an upgrade when a node tries to pull schema from a node on a different DSE or HCD version. (DSP-25058)

## 6.9.19 DSE Classic
* Added metrics tracking for out-of-range token operations to improve observability and troubleshooting of misrouted requests. (DSP-25013)

## 6.9.19 DSE DSEFS
* Fixed a bug which stopped Cassandra from starting if it had an empty preexisting keyspace. (DSP-24946)

## 6.9.19 DSE CVE
* Upgraded Apache Commons IO to version 2.19.0. (DSP-24855, [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554), [CVE-2021-28168](https://nvd.nist.gov/vuln/detail/CVE-2021-28168))
* Upgraded `jackson-dataformat-msgpack` to version 0.9.11 and `jackson-databind` to version 2.18.4. (DSP-25026, [CVE-2026-21452](https://nvd.nist.gov/vuln/detail/CVE-2026-21452))
* Upgraded Jersey libraries to version 2.46. (DSP-24722, [CVE-2021-28168](https://nvd.nist.gov/vuln/detail/CVE-2021-28168))
* Upgraded 'commons-fileupload' to version 1.6.0 and 'commons-io' to version 2.19.0. (DSP-25043, [CVE-2025-48976](https://nvd.nist.gov/vuln/detail/CVE-2025-48976), [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554))

# Release notes for 6.9.18
19 January 2026

## Components versions for DSE 6.9.18
 * Apache Solr™ 6.0.1.5.2980
 * Apache Spark™ 2.5.0.9&ast;
 * Apache TinkerPop™ 3.4.15-20251209-8cac84f1
 * Apache Tomcat® 9.0.113&ast;
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.128.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.18 DSE Cassandra
* Added a metric to track sizes of read responses. (DSP-25035)

## 6.9.18 DSE CVE
* Upgraded the lz4-java library to version 1.10.2. (DSP-25027, [CVE-2025-66566](https://nvd.nist.gov/vuln/detail/CVE-2025-66566))
* Upgraded tomcat to version 9.0.113. (DSP-25009, [CVE-2025-24813](https://nvd.nist.gov/vuln/detail/CVE-2025-24813))

# Release notes for 6.9.17
15 December 2025

## Components versions for DSE 6.9.17
 * Apache Solr™ 6.0.1.5.2980
 * Apache Spark™ 2.5.0.8&ast;
 * Apache TinkerPop™ 3.4.15-20251209-8cac84f1&ast;
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.128.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.17 DSE Cassandra
* Added logging to print the last recovered row during the restore process. (DSP-24760)
* Fixed the broken timeout for the size estimation call that affects impacts consistent node replacement stability. (DSP-25000)

## 6.9.17 DSE CVE
* Upgraded the commons-lang3 library to version 3.20.0. (DSP-25001, [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924))
* Upgraded the lz4 library to version 1.8.1. (DSP-25002, [CVE-2025-12183](https://nvd.nist.gov/vuln/detail/CVE-2025-12183))
* Upgraded the okhttp library to version 4.9.2. (DSP-25004, [CVE-2021-0341](https://nvd.nist.gov/vuln/detail/CVE-2021-0341))
* Upgraded the jetty library to version 9.4.58.v20250814. (DSP-25005, [CVE-2025-5115](https://nvd.nist.gov/vuln/detail/CVE-2025-5115))
* Removed the unused tika-core 1.2.5 library. (DSP-25008, [CVE-2025-66516](https://nvd.nist.gov/vuln/detail/CVE-2025-66516))

# Release notes for 6.9.16
13 November 2025

## Components versions for DSE 6.9.16
 * Apache Solr™ 6.0.1.5.2980
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20251106-c1d743ea&ast;
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.128.1.dse&ast;
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.16 DSE Core
* Fixed `input_stream_channel_timeout_in_ms` always being enforced. (DSP-24963)

## 6.9.16 DSE Indexing
* Fixed query planner to allow SAI indexes with OR operators when regular indexes are also present on the table. (DSP-24966)

## 6.9.16 DSE CVE
* Upgraded Netty to version `4.1.128.1.dse`, which is based on version `4.1.128.Final`. (DSP-24977, [CVE-2025-59419](https://nvd.nist.gov/vuln/detail/CVE-2025-59419))

# Release notes for 6.9.15
14 October 2025

## Components versions for DSE 6.9.15
 * Apache Solr™ 6.0.1.5.2980
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20250910-4c524958
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.127.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.15 DSE Core
* Fixed backpressure counters on overloaded nodes. (DSP-24944)
* Fixed the handling of assertion errors in messaging subsystem to ensure the connection closes correctly. (DSP-24925)

## 6.9.15 DSE Search
* Fixed deadlock in real-time search index flushing. (DSP-24959)

## 6.9.15 DSE Spark
* Fixed the Spark .jar publication and client side dependency list. (DSP-24951)

## 6.9.15 DSE CVE
* Upgraded grpc-netty-shaded to address CVE-2025-55163. (DSP-24960, [CVE-2505-55163](https://nvd.nist.gov/vuln/detail/CVE-2505-55163))

# Release notes for 6.9.14
15 September 2025

## Components versions for DSE 6.9.14
 * Apache Solr™ 6.0.1.5.2977
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20250910-4c524958
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.127.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.14 DSE Core
* Fixed the version.properties file to display the correct Cassandra and DSE versions. (DSP-24934)
* Fixed the datacenter encryption mode so that it does not require an encrypted connection within the same datacenter. (DSP-24919)

## 6.9.14 DSE Cassandra
* Fixed an issue where SSTables with implicitly frozen UDTs, including those with dropped columns, became unreadable during upgrades. (DSP-24600)

## 6.9.14 DSE CVE
* Upgraded Netty to version `4.1.127.1.dse`, which is based on version `4.1.127.Final`. (DSP-24941, DSP-24942, [CVE-2505-55163](https://nvd.nist.gov/vuln/detail/CVE-2505-55163), [CVE-2025-58506](https://nvd.nist.gov/vuln/detail/CVE-2025-58056))
* Upgraded Management API component to pick up version 3.18.0 of Apache commons-lang2. (DSP-24941, [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924))

# Release notes for 6.9.13
11 August 2025

## Components versions for DSE 6.9.13
 * Apache Solr™ 6.0.1.5.2977
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20250603-0956e859
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.119.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.13 DSE Core
* Fixed logic in the `VERIFY BACKUP STORE` command to remove blobs after read validation failed. (DSP-22975)

## 6.9.13 DSE Cassandra
* Fixed an issue that occurred when you disabled the old SSL port, which might have impacted quorum-based queries. (DSP-24871)
* Fixed a UCS major compaction issue that occurred when you entered the `nodetool compact` command. (DSP-24886)
* Fixed an issue where incremental repairs failed during compaction. (DSP-24922)

## 6.9.13 DSE Docker
* Fixed Docker images to load client JVM properties correctly. (DSP-24928)

# Release notes for 6.9.12
17 July 2025

## Components versions for DSE 6.9.12
 * Apache Solr™ 6.0.1.5.2977
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20250603-0956e859
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.119.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.12 DSE Cassandra
* Fixed issues related to retaining data after memtable flushes. (DSP-24872)
* Fixed column filtering to avoid querying the cells of unselected complex columns. (DSP-24878)
* Fixed a timeout issue for SAI and range queries. This fix prevents draining nodes from replying to echo messages, and stops these nodes from executing faulty requests. (DSP-24792)

# Release notes for 6.9.11
25 June 2025

## Components versions for DSE 6.9.11
 * Apache Solr™ 6.0.1.5.2977
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20250603-0956e859
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.119.1.dse
 * Spark JobServer 0.8.0.57

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.11 DSE Docker
* Updated the Python version of the DSE 6.9 UBI 8 image to 3.9, as required by `cqlsh`. (DSP-24707)

# Release notes for 6.9.10
12 June 2025

## Components versions for DSE 6.9.10
 * Apache Solr™ 6.0.1.5.2977
 * Apache Spark™ 2.5.0.6
 * Apache TinkerPop™ 3.4.15-20250603-0956e859&ast;
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.119.1.dse&ast;
 * Spark JobServer 0.8.0.57&ast;

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.10 DSE Core
* Updated the Java Development Kit (JDK) versions to `8u452` and `11.0.27`. These JDKs help build and test DSE, and are available in DSE Docker images. (DSP-24710) The following exceptions for DSE UBI images apply: (DSP-24710)
  * The DSE 6.9 UBI images use JDK version `11.0.25` (from registry.access.redhat.com/ubi8/ubi-minimal:8.10-1255).
  * The DSE 6.8 UBI images use JDK versions `11.0.23` and `8u412` (from the deprecated registry.redhat.io/ubi7/ubi:7.9-1445).

## 6.9.10 DSE Cassandra
* Removed non-supported Java 8 configuration files. (DSP-24845)

## 6.9.10 DSE CVE
* Upgraded the `net.minidev:json-smart` Java JSON parser package to version `2.5.2`. (DSP-24851, [CVE-2024-57699](https://nvd.nist.gov/vuln/detail/CVE-2024-57699))
* Upgraded the Apache Commons BeanUtils library to version `1.11.0` to resolve a vulnerability. (DSP-24857, [CVE-2025-48734](https://nvd.nist.gov/vuln/detail/CVE-2025-48734))
* Upgraded Netty to version `4.1.119.1.dse`, which is based on version `4.1.119.Final`. (DSP-24850, [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970))
* Upgraded the protocol buffers (protobuf) to version `4.29.4` to support DSE core workloads. (DSP-24853, [CVE-2024-7254](https://nvd.nist.gov/vuln/detail/CVE-2024-7254))
* Added a fix for [HADOOP-19031](https://issues.apache.org/jira/browse/HADOOP-19031) into the DSE Hadoop software codebase. (DSP-24859, [CVE-2024-23454](https://nvd.nist.gov/vuln/detail/CVE-2024-23454))

# Release notes for 6.9.9
12 May 2025

## Components versions for DSE 6.9.9
 * Apache Solr™ 6.0.1.5.2977
 * Apache Spark™ 2.5.0.6&ast;
 * Apache TinkerPop™ 3.4.15-20250129-bd39a459
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.9 DSE Cassandra
* Fixed an issue to prevent a deadlock for some operator commands. (DSP-24701)
* Added expert-level system properties to work around invalid list keys. Contact DataStax Support to set these properties in DSE or in DSE client tools (such as `sstabledump`). (DSP-24819)
* Added `--address-config`, an `sstableloader` option to configure IP addresses from a `cassandra.yaml` file. (DSP-24826)

## 6.9.9 DSE CVE
* Upgraded the Apache Parquet and Apache Avro libraries used by Apache Spark to version `1.15.1`. (DSP-24802, [CVE-2025-30065](https://nvd.nist.gov/vuln/detail/CVE-2025-30065))

# Release notes for 6.9.8
7 April 2025

## Components versions for DSE 6.9.8
 * Apache Solr™ 6.0.1.5.2977&ast;
 * Apache Spark™ 2.5.0.5
 * Apache TinkerPop™ 3.4.15-20250129-bd39a459
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.8 DSE Indexing
* Fixed a hybrid vector query issue that occurred when sstable had rows containing null vectors. (DSP-24798)

## 6.9.8 DSE CVE
* Improved permissions checking on system keyspaces to limit user privileges appropriately. (DSP-24657, [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015))
* Removed Apache MINA from the DataStax Agent bundled with DSE Docker images. (DSP-24697, [CVE-2024-52046](https://nvd.nist.gov/vuln/detail/CVE-2024-52046))
* Removed an old jquery library from Apache Solr. (DSP-24777, [CVE-2020-11022](https://nvd.nist.gov/vuln/detail/CVE-2020-11022), [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023))
* Removed demonstration code from Docker images that was being used for testing purposes, and resolved some potential vulnerabilities. (DSP-24782, [CVE-2024-52046](https://nvd.nist.gov/vuln/detail/CVE-2024-52046))

# Release notes for 6.9.7
10 February 2025

## Components versions for DSE 6.9.7
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.5
 * Apache TinkerPop™ 3.4.15-20250129-bd39a459&ast;
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.7 DSE Core
* Updated the node startup process so that it verifies the minimum supported version of the Java Virtual Machine (JVM). If the current JVM version is not supported, the node startup process ends and notifies you of the minimum supported version. To view the latest recommended JVM patch version, see the DataStax Enterprise Release notes.  To disable the node startup JVM verification check,  set the `CASSANDRA_JDK_UNSUPPORTED` environment variable. (DSP-24659)
* Improved handling of 64-bit values defined in `/proc/self/limits` to prevent displaying an exception. Before the fix, if you set the `Max locked memory` field in `/proc/self/limits`  to a value larger than 2 GB, the DSE logs might report an exception in the description. (DSP-24705)

## 6.9.7 DSE Cassandra
* Introduced a transitional mode that enables both encrypted and unencrypted connections between nodes. This feature facilitates a seamless transition of node-to-node traffic from unencrypted to encrypted within a live cluster. 
**CAUTION**: To enable the cluster to continue to function during an upgrade, edit the `cassandra.yaml` file.
In the `server_encryption_options` section, set the `enable_legacy_ssl_storage_port` option to `true`. This setting enables listening on the original `ssl_storage_port`. When you complete the upgrade for the cluster, disable listening by setting the `enable_legacy_ssl_storage_port` option to `false`. For more information, see [Configure transitional mode for node-to-node connections](https://docs.datastax.com/en/dse/6.9/securing/internode-transitional-mode.html)). (DSP-24610)
* Fixed an issue where index entries were duplicated for tables with static columns and storage-attached indexing (SAI) on primary key components. Before the fix, the duplicated index entries would produce duplicated rows in SELECT queries using SAI indexes. After the fix, DSE prevents the creation of new duplicated index entries, but it doesn't remove the existing ones. If your tables contain duplicated index entries, rebuild the indexes in the affected tables. (DSP-24709)

## 6.9.7 DSE CVE
* Updated the Java Development Kit (JDK) versions to `8u432` and `11.0.25`. These JDKs help build and test DSE, and are available in DSE Docker images. For DSE versions that use JDK 8, this update also fixes known security vulnerabilities. (DSP-24611, [CVE-2024-21147](https://nvd.nist.gov/vuln/detail/CVE-2024-21147), [](https://nvd.nist.gov/vuln/detail/))
* Added a redaction flag for Apache Solr to improve security.  (DSP-24474, [CVE-2023-50291](https://nvd.nist.gov/vuln/detail/CVE-2023-50291))

# Release notes for 6.9.6
16 January 2025

## Components versions for DSE 6.9.6
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.5
 * Apache TinkerPop™ 3.4.15-20241206-b7790fff
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.6 DSE Cassandra
* Added functionality to compress the index status messages that the gossip protocol shares with other nodes. This enhancement ensures that the gossip message size guardrail allows an appropriate number of secondary indexes. (DSP-24654)

## 6.9.6 DSE SparkConnector
* Improved the reliability of the DataStax Connector for Apache Spark to Apache Cassandra. The connector now retries queries when it receives connectivity errors and timeouts. (DSP-24651)

## 6.9.6 DSE Miscellaneous
* Replaced the x86 System Information Gatherer And Reporter (Sigar) library with a Java-native Operating System and Hardware Information (OSHI) library. To provide compatibility with the OSHI library, this change also updates the Java Native Access (JNA) library version from `5.11.0` to `5.14.0`. (DSP-24647)

## 6.9.6 DSE CVE
* Upgraded the `ch.qos.logback` library to version `1.2.13`. (DSP-24016, [CVE-2023-6378](https://nvd.nist.gov/vuln/detail/CVE-2023-6378))
* Upgraded the Apache MINA core library to version `2.0.27`. (DSP-24667, [CVE-2024-52046](https://nvd.nist.gov/vuln/detail/CVE-2024-52046))

# Release notes for 6.9.5
16 December 2024

## Components versions for DSE 6.9.5
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.5
 * Apache TinkerPop™ 3.4.15-20241206-b7790fff&ast;
 * Apache Tomcat® 8.5.100
 * DSE Java Driver 1.10.0-dse-20241015 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.5 DSE Cassandra
* Improved `libjemalloc` implementation to detect `libmalloc2` in Amazon Linux 2023 and RedHat-based platforms. This is a subsequent fix from `DSP-24402`. (DSP-24632)
* Added configuration to warn or reject on wrong-topology single-partition local requests. These yaml configuration options are `log_out_of_token_range_requests` and `reject_out_of_token_range_requests`. They are not initially present in `cassandra.yaml` but can be added as desired. The defaults are `log_out_of_token_range_requests:true` and `reject_out_of_token_range_requests:false`. Enabling `reject_out_of_token_range_requests` is mutually exclusive with nodesync. That is, NodeSync must be disabled before enabling `reject_out_of_token_range_requests`. (DSP-24437)
* Fixed gossip issue with gossip-only and bootstrapping nodes missing DC/Rack/Host ID endpoint state. (DSP-24567)
* Added a new `nodetool` command: `nodetool checktokenmetadata`. This command verifies if the `TokenMetadata` is in sync with the Gossip `endpointState`.  To fix a node with `TokenMetadata` that is out of sync, restart the node. (DSP-24597)
* Fixed an issue where the outbound connection pending messages counter, `numPendingMessages`, did not reset correctly. This fix prevents the connection from stalling, and keeps a node in a reachable state. (DSP-24617)

## 6.9.5 DSE Platform
* Added support for Amazon Linux 2023 (DSP-23827).

## 6.9.5 DSE CVE
* Removed some Apache ZooKeeper JAR files from the tarball to remove potential security vulnerabilities. (DSP-24531, [CVE-2023-44981](https://nvd.nist.gov/vuln/detail/CVE-2023-44981))

# Release notes for 6.9.4
13 November 2024

## Components versions for DSE 6.9.4
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.5&ast;
 * Apache TinkerPop™ 3.4.15-20241028-a6bf761d&ast;
 * Apache Tomcat® 8.5.100&ast;
 * DSE Java Driver 1.10.0-dse-20241015&ast; (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.4 DSE Core
* Updated the JDK used to build DSE to versions `8u422` and `11.0.24`. (DSP-23997)
* Changed the MAX_HEAP_SIZE to avoid OOM errors with new Java 11 Garbage Collector. The change is done in the following scrips: `bin/dse`, `bin/dsetool`, `resources/cassandra/bin/nodetool`. (DSP-24431)

## 6.9.4 DSE Docker
* Changed DSE 6.9 images to load the OSS Management API as a Java Agent. As of DSE 6.9.3, the outdated in-tree Management API has been removed, and the OSS Management API has been bundled to replace it. (DSP-24564)

## 6.9.4 DSE Driver
* Updated DSE Java Driver with fix for JAVA-3125. (DSP-24556)

## 6.9.4 DSE CVE
* Updated the spark version to `2.4.0.31` to pull in the latest ivy library (vs 2.5.2) for a vulnerability fix. (DSP-23685, [CVE-2022-46751](https://nvd.nist.gov/vuln/detail/CVE-2022-46751))
* Upgraded tomcat-embed-core to version `8.5.100`. (DSP-24013, [CVE-2023-46589](https://nvd.nist.gov/vuln/detail/CVE-2023-46589))
* Upgraded nimbus-jose-jwt to `9.41.2`, json-smart to `2.5.1`, commons-lang3 to `3.17.0`, commons-io to `2.17.0`, and Azure SDK BOM to `1.2.28`. (DSP-24015, [CVE-2023-52428](https://nvd.nist.gov/vuln/detail/CVE-2023-52428))
* Updated aws-java-sdk library from `1.12.549` to `1.12.774` to address CVE 2024-21634. (DSP-24018, [CVE-2024-21634](https://nvd.nist.gov/vuln/detail/CVE-2024-21634))
* Upgraded orc-core from version `1.5.2` to `1.9.4`. (DSP-24538, [CVE-2024-36114](https://nvd.nist.gov/vuln/detail/CVE-2024-36114))
* Upgraded Apache Avro to version `1.11.4`. (DSP-24540, [CVE-2024-47561](https://nvd.nist.gov/vuln/detail/CVE-2024-47561), [CVE-2023-39410](https://nvd.nist.gov/vuln/detail/CVE-2023-39410))
* Upgraded reload4j to version `1.2.25`. (DSP-24551, [CWE-611](https://nvd.nist.gov/vuln/detail/CWE-611))
* Upgraded tika-core to version `1.28.5`. (DSP-23425, [CVE-2022-30126](https://nvd.nist.gov/vuln/detail/CVE-2022-30126), [CVE-2022-30973](https://nvd.nist.gov/vuln/detail/CVE-2022-30973))

# Release notes for 6.9.3
14 October 2024

## Components versions for DSE 6.9.3
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.2&ast;
 * Apache TinkerPop™ 3.4.15-20240705-ffb48eb3
 * Apache Tomcat® 8.5.94
 * DSE Java Driver 1.10.0-dse-20240930&ast; (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/java-drivers.html) to choose an appropriate version.

## 6.9.3 DSE Cassandra
* Fixed sstablescrub to run with `-t` disabled by default. (DSP-24501)
* Added guardrail warning for large columns in `cassandra.yaml` file. The new field is called `column_value_size_warn_threshold_in_kb` can can be used to get warned when a column is larger than a given value. By default this field is not used. (DSP-24384)
* Replaced the out-dated in-tree Management API code with the updated OSS version from GitHub [k8ssandra/management-api-for-apache-cassandra](https://github.com/k8ssandra/management-api-for-apache-cassandra). This should not affect any DSE 6.9 users except for situations where DSE 6.9 Docker images are being used with Management API enabled. Those cases will be fixed in a future DSE 6.9.x release.

## 6.9.3 DSE Graph
* Fixed count() query in classic graph. (DSP-24336)
* Fixed Spark default JVM options (resources/spark/conf/java-opts) to work with Java 11. (DSP-24512)

## 6.9.3 DSE Driver
* Updated DSE Java Driver with fix for JAVA-2738. (DSP-24514)

## 6.9.3 DSE Performance
* Changed the default location of the histogram aggregation work, offloading it by default to a thread pool different than the main one. This unblocks the TPC threads when large numbers of tables exist. (DSP-24520)

## 6.9.3 DSE Node/DseTool
* Updated Debian package dependencies on `libaio1` so that it can be installed on Ubuntu 24.04 (Noble Numbat). (DSP-24359)

## 6.9.3 DSE CVE
* Upgraded jetty to version `9.4.56.v20240826`. (DSP-24447, [CVE-2024-22201](https://nvd.nist.gov/vuln/detail/CVE-2024-22201))
* Upgraded Spotify DNS Wrapper Library to version 3.3.2 and dnsjava library to version 3.4.2. (DSP-24545, [CVE-2024-25638](https://nvd.nist.gov/vuln/detail/CVE-2024-25638), [CVE-2023-50868](https://nvd.nist.gov/vuln/detail/CVE-2023-50868), [CVE-2023-50387](https://nvd.nist.gov/vuln/detail/CVE-2023-50387))


# Release notes for 6.9.2
30 August 2024

## Components versions for DSE 6.9.2
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.1
 * Apache TinkerPop™ 3.4.15-20240705-ffb48eb3
 * Apache Tomcat® 8.5.94
 * DSE Java Driver 1.10.0-dse-20240621 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.2 DSE Cassandra
* Improved `libjemalloc` detection to detect `libmalloc2` in systems where this package is present. (DSP-24402)

## 6.9.2 DSE Upgrade
* Fixed a bug in 6.9 upgrade caused by DSE nodes in mixed-version mode choosing non-compatible checksum algorithms. (DSP-24364)


# Release notes for 6.9.1
14 August 2024

## Components versions for DSE 6.9.1
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.1
 * Apache TinkerPop™ 3.4.15-20240705-ffb48eb3
 * Apache Tomcat® 8.5.94
 * DSE Java Driver 1.10.0-dse-20240621 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.1 DSE Cassandra
* Improved memory footprint of `ORDER BY` queries. (DSP-24375)
* Fixed a bug in SAI filtering intersection for map types. (DSP-24389)
* Fixed a race condition in disabling of in-progress compactions when interrupting compaction types are initiated. Added debug logging to help identify in-progress and interrupting compactions. (DSP-24318)
* Made Kerberos authentication provider for `cqlsh` pluggable so customers can plug in and/or customize how it works in their environment. (DSP-24129)
* Fixed `OR` operator when using `ANALYZER_MATCHES` with n-grams. (DSP-24357)
* Fixed a bug in scheduling that resulted in searches resuming execution on different threads then when initialized. It resulted in invalid query results. (DSP-24385)
* Fixed a bug in backup error handling that led to backups being stuck indefinitely in the running state, resulting in snapshots not getting cleaned up. (DSP-24390)
* Fixed SSBR to prevent dropping not used UDTs on restore. (DSP-24376)

## 6.9.1 DSE CVE
* Upgraded commons-compress to version 1.26.2. (DSP-24380, [CVE-2024-25710](https://nvd.nist.gov/vuln/detail/CVE-2024-25710))


# Release notes for 6.9.0
10 July 2024

This is the first version of DSE 6.9 having Java 11 and Vector support.

## Components versions for DSE 6.9.0
 * Apache Solr™ 6.0.1.5.2973
 * Apache Spark™ 2.5.0.1
 * Apache TinkerPop™ 3.4.15-20240705-ffb48eb3
 * Apache Tomcat® 8.5.94
 * DSE Java Driver 1.10.0-dse-20240621 (DSE *internal-only* version)
 * Netty 4.1.100.1.dse
 * Spark JobServer 0.8.0.56

**NOTE**: above-listed DSE Java Driver is an _internal-version_ only.
If you're developing applications, please refer to the [Java Driver documentation](https://docs.datastax.com/en/driver-matrix/doc/java-drivers.html) to choose an appropriate version.

## 6.9.0 DSE Upgrade

* To upgrade to DSE 6.9 from an earlier release, you need to install the Java Development Kit (JDK) version `11.0.2` or later, and Python `3.8` to `3.11`. In general, follow the guidance listed in the Release Notes and upgrade to the JDK and Python versions recommended for a specific DSE 6.9 release. For more information, see [Preparing to upgrade](https://docs.datastax.com/en/upgrading/datastax-enterprise/dse-68-to-69.html#preparing-to-upgrade).
