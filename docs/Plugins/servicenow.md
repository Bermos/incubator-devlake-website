---
title: "ServiceNow"
description: >
  ServiceNow Plugin
---

## Summary

This plugin collects incidents from ServiceNow, per business service, and uses them to compute incident-type DORA metrics. Namely,
* [Median time to restore service](/Metrics/MTTR.md)
* [Change failure rate](/Metrics/CFR.md)
* [Incident Age](/Metrics/IncidentAge.md)

It reads the REST Table API (`/api/now/table/incident` and `/api/now/table/cmdb_ci_service`) with Basic authentication or the OAuth 2.0 password grant. Collection is incremental by `sys_updated_on`.

## Supported Versions
ServiceNow instances that offer the REST Table API (all current releases). Check [this doc](https://devlake.apache.org/docs/Overview/SupportedDataSources#data-sources-and-data-plugins) for more details.

## Configuration
* Configure ServiceNow via Config UI. See instructions [here](/Configuration/ServiceNow.md).
* Configure ServiceNow via Config UI's [advanced mode](/Configuration/AdvancedMode.md), with the task options `connectionId` and `serviceId` (the `sys_id` of the business service).

## Migrating from webhooks
See [Migrating from incidents pushed through webhooks](/Configuration/ServiceNow.md#migrating-from-incidents-pushed-through-webhooks).
