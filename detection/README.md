# Custom Monitor Reference

The JSON file in this directory documents the monitor tested in the Wazuh 5.0.0 lab.

- [repeated-windows-logon-failures.json](repeated-windows-logon-failures.json)
- [Detection design and test results](../case-studies/07-logon-correlation.md)

The reference preserves the original query, schedule, grouping, threshold, severity, and empty actions list. Instance-specific trigger IDs and UI metadata have been removed. It is not a tested import package; use it to recreate or adapt the monitor in an authorized lab, checking your deployment's index names, field mappings, alerting version, and generated metadata before enabling it. No credentials or notification destinations are included.
