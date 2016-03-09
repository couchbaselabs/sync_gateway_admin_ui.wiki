### Overview

Assumption is that the admin console operates on the local node only for MVP.

TBD: the supported set of browsers and versions.

Define a composeable "application bus" API for this app for modular plug-ability of sections.

### Major Sections

1. Dashboard
1. Documents
1. Users & Roles
1. Configuration
1. Monitoring

### Dashboard

Any item from the content sections should be able to be "promoted" or "pinned" to the Dashboard for quick access.

Expect the stats to come from the [`_expvars`](https://github.com/zgramana/expvarmon#sync-gateway-usage-guide) admin REST endpoint.

1. Summarize **Monitoring** section: Basic perf stats
  1. Basic system-level stats
    1. Uptime
    1. Running version
    1. Updates available?
    1. Something like `tail -n 20 sync_gateway_errors.log`
    1. Memory
    1. CPU
    1. Network throughput
  1. Basic cluster stats
    1. Uptime strip?
    1. CBS stuff?
1. Summarize **Configuration** section: 
  Foreach db: Basic SG database stats
    1. Total active sessions
1. Summarize **Users and Roles** section:
  1. Currently logged in users.
  1. Top 5 most active users?
  1. Total users
  1. Total roles
1. Summarize **Logging** section:
  1. Total size of logs on disk
  1. Something like `tail -n 5 sync_gateway_errors.log`
1. User-specified shortcuts

### Data

1. Documents
  1. Scroll through all_docs, limit 50 (use typical "scroll for more" pattern, following the standard 2*{number_of_rows_already_visible} paradigm).
  1. CRUD operations
  1. Revtree visualizer
  1. Conflict visualizer \ resolver (think `kdiff`, `opendiff`, etc)
1. Channels
  1. Scroll through list of channels
  1. Select a channel to view revisions contained in channel
1. Sync Function ('Routing' instead?)
  1. Sync Function Editor
    1. Preview mode
    1. Deploy mode
  1. [Deployed|Preview] Process a random document
    1. Channels
    1. Access
1. M/R Views
  1. Design doc editor
    1. Preview mode
    1. Deploy mode
  1. [Deployed|Preview] Process a random document
    1. Channels
    1. Access

### Users & Roles
1. Users
  1. List
  1. Detail
  1. If not read-only:
    1. Create
    1. Edit 
    1. Delete
1. Roles
  1. List
  1. Detail
  1. If not read-only:
    1. Create
    1. Edit 
    1. Delete

### Configuration
1. First-run experience
  1. Choose admin interface and port
  1. Choose admin model
    1. Password?
    1. Create admin users
  1. Save and reload, then continue with
  1. [optional] Advanced configuration options
  1. Create a database
     1. Name
     1. Choose storage type
       1. CB Bucket
       1. CBForest Bucket
       1. Walrus Bucket
     1. Provide storage settings (based on selected storage type)
     1. [optional] Advanced configuration options
  1. Continue at the dashboard with "first run hints"/quick tour.
1. Database Manager
1. Authentication Manager
1. Replication Manager
  1. Setup SG-to-SG replications
1. Webhook Manager
  1. List events
  1. Assign handlers to events
  1. Manage dead-letter queue
1. Advanced Server Settings

### Monitoring
1. Dashboard
   1. Alerts/inbox
   1. Key stats/trends
1. Perf counters
  1. Server stats
    1. Network throughput per interface
    1. Uptime
    1. Running version
    1. Updates available?
    1. Something like `tail -n 20 sync_gateway_errors.log`
    1. Memory
    1. CPU
    1. Network throughput
  1. Foreach db: SG database stats
    1. Writes per second
    1. Reads per second
    1. Total active docs
    1. Total channels
    1. Total users and roles
    1. Total active sessions
  1. Basic cluster stats
    1. Uptime strip?
    1. CBS stuff?
1. SG Log Manager
  1. View logs
  1. Filter logs
  1. Send logs to Couchbase (wraps `sgcollect_info` tool)
1. CB Lite Log Manager
  1. Aggregates
  1. Log Viewer
  1. Configure remote logging