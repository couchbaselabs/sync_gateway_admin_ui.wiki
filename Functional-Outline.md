### Overview

Assumption is that the admin console operates on the local node only for MVP.

### Major Sections

1. Dashboard
1. Data
1. Users & Roles
1. Configuration
1. Monitoring

### Dashboard

Expect the stats to come from the [`_expvars`](https://github.com/zgramana/expvarmon#sync-gateway-usage-guide) admin REST endpoint.

1. Basic perf stats
  1. Memory
  1. CPU
  1. Network throughput per interface

1. Foreach db: Basic SG database stats
  1. Writes per second
  1. Reads per second
  1. Total active docs
  1. Total channels
  1. Total users and roles

1. Basic cluster stats
  1. CBS stuff?

1. Basic monitoring stats
  1. Uptime
  1. Running version
  1. Updates available?
  1. Something like `tail -n 20 sync_gateway_errors.log`

### Data

1. View docs

### Users & Roles

### Configuration

### Monitoring