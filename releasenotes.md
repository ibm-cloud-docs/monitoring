---

copyright:
  years:  2018, 2026
lastupdated: "2026-12-02"


keywords:

subcollection: monitoring

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}

# Release notes for {{site.data.keyword.mon_full_notm}}
{: #monitoring-release-notes}

Use these release notes to learn about the latest updates to {{site.data.keyword.mon_full}}.
{: shortdesc}

## November 25 2026
{: #monitoring-Nov252026}
{: release-note}

Export and Import Dashboards as JSON now available
:   You can export dashboards as JSON files, from the Dashboard Manager or from the dashboard itself, and import them back, one at a time or in bulk using a ZIP file.

## July 30 2026
{: #monitoring-July302026}
{: release-note}

Reusable notification templates for alerts now available
:   {{site.data.keyword.mon_full_notm}} now supports reusable notification templates for alerts. You can create a template once and apply it across multiple alerts. When you update a template, the change is applied automatically to every alert that uses it. A new **Notification Templates** page under **Settings** lets you create, edit, and manage templates independently of individual alerts. You can also select or create a template directly from the alert editor.

The reusable notification templates are available for **PagerDuty**. 

This release also includes the following capabilities:

   * Sectioned template editor: Customize notification content by adding, removing, and reordering sections built from alert variables such as severity, scope, threshold, and alert name
   * Test notifications: Send a test notification to preview how a template renders before you use it in an alert.
   * API support: Manage templates through a public API and reference a template by ID when configuring alerts. 


## April 20 2026
{: #monitoring-apr202026}
{: release-note}

Monitoring for NVIDIA GPUs is now available
:   {{site.data.keyword.mon_full_notm}} now supports NVIDIA GPUs for {{site.data.keyword.cloud_notm}} Kubernetes services (IKS and ROKS) and VSIs for VPC. The new out-of-the-box dashboard and alerts allow you to proactively monitor your GPUs. For more information, see the [Monitoring NVIDIA GPUs](/docs/monitoring?topic=monitoring-nvidia-gpu-monitoring).

OpenShift Virtualization Monitoring with {{site.data.keyword.mon_full_notm}}
:   The {{site.data.keyword.mon_full_notm}} agent deployed in the cluster automatically collects performance and status metrics for the OpenShift Virtualization platform and virtual machines. Get instant visibility with pre-built dashboards and configure proactive alerting through the Alerts Library. 

## March 19 2026
{: #monitoring-mar192026}
{: release-note}

Send notifications to Event Notifications with private network
:   {{site.data.keyword.mon_full_notm}} now supports integrating with Event Notifications when configured with private network only. 


## February 20 2026
{: #pricing-change-2026}
{: release-note}

Reduction in {{site.data.keyword.mon_full_notm}} Pricing

:   We are announcing a price reduction for components of {{site.data.keyword.mon_full_notm}}.

    As part of our commitment to delivering maximum value, we regularly evaluate our cost structures and operational efficiency, to ensure we are delivering the maximum possible value to our users.

    Summary of Changes:
    * Metric Time Series: Charges reduced by 20%.
    * Orchestrated Agents: Charges reduced by approximately 20%.
    * Other Components: All other pricing remains unchanged.

    The updated rates will be updated the {{site.data.keyword.mon_full_notm}} [Pricing Details](/docs/monitoring?topic=monitoring-pricing_plans) page and on the {{site.data.keyword.mon_full_notm}} [Instance creation](https://cloud.ibm.com/observability/catalog/ibm-cloud-monitoring) page. The changes will be effective in the February 2026 billing cycle.



## 26 January 2026
{: #monitoring-jan262026}
{: release-note}

Monitoring for Enterprise Application Service is now available
:   {{site.data.keyword.mon_full}} now integrates with [Enterprise Application Service](https://www.ibm.com/docs/en/ease?topic=overview). This integrations helps you monitoring the status, performance and business metrics of your applications. For more information, see [Monitoring metrics for EASeJ with IBM Cloud Monitoring
](https://www.ibm.com/docs/en/ease?topic=observability-monitoring-metrics-cloud-monitoring).





## 4 September 2025
{: #monitoring-sep042025}
{: release-note}

VSI for VPC Advisor is now available
:   {{site.data.keyword.mon_full}} now features the VSI for VPC Advisor, a tool designed to help you oversee your Virtual Server Instances (VSIs) across your entire infrastructure. This new capability allows you to not only monitor the status of your instances but also identify potential issues (such as CPU throttling or out-of-memory errors) and get guidance on troubleshooting and resolution. Start today by accessing your {{site.data.keyword.mon_short}} UI and navigating to **Advisor** / **VSI for VPC**. For more information, see the [Advisor](/docs/monitoring?topic=monitoring-advisors).



## 31 July 2025
{: #monitoring-jul31125}
{: release-note}

Montreal support
:   The {{site.data.keyword.mon_full_notm}} service is fully supported in the Montreal (`ca-mon`) region.


## 9 July 2025
{: #monitoring-jul0925}
{: release-note}

Updated Montreal considerations
:   As {{site.data.keyword.cloud_notm}} provides support for the Montreal (`ca-mon`) region, you need to understand how {{site.data.keyword.cloud_notm}} Observability services are made available and the actions you need to take to operate in Montreal.

## 17 June 2025
{: #monitoring-jun17625}
{: release-note}

Updates to the {{site.data.keyword.mon_full_notm}} infrastructure & IP address by MZR rollout plan
:   {{site.data.keyword.mon_full_notm}} is upgrading its network load balancers and service endpoints infrastructure. With this change the regional endpoints (public and private) use new virtual IP addresses. Action might be required when accessing {{site.data.keyword.mon_full_notm}}:

    * If you use an IP address other than the URL domain name
    * If you have IP-based allowlists or firewall rules running in your environment
    * If you have IP address-specific routing

    For details on the changes and the new IP addresses, see [Endpoints](/docs/monitoring?topic=monitoring-endpoints).



## 20 March 2025
{: #monitoring-mar2025}
{: release-note}

IBM Platform Metrics groupings
:    {{site.data.keyword.mon_full_notm}} supports a new grouping within the **Metrics Explore** Scope Tree. With this new grouping you can navigate metrics from specific regions through service names and instances. This streamlined view enhances your ability to efficiently monitor and manage your IBM Cloud services.

## 7 March 2025
{: #monitoring-mar0725}
{: release-note}

Updates to the {{site.data.keyword.mon_full_notm}} infrastructure
:   {{site.data.keyword.mon_full_notm}} is upgrading its network load balancers and service endpoints infrastructure. With this change the regional endpoints (public and private) use new virtual IP addresses. Action might be required when accessing {{site.data.keyword.mon_full_notm}}:

    * If you use an IP address other than the URL domain name
    * If you have IP-based allowlists or firewall rules running in your environment
    * If you have IP address-specific routing

    For details on the changes and the new IP addresses, see [Endpoints](/docs/monitoring?topic=monitoring-endpoints).



## 27 November 2024
{: #monitoring-nov2724}
{: release-note}

Updates to alert terminology
:   Terminology related to alerts has been updated:

    * Metric Alerts are now called Threshold Alerts.
    * Threshold Alerts now include a Duration setting, specifying how long an alert condition must be continuously satisfied before triggering the alert rule.
    * PromQL Alerts are now called Prometheus Alerts.
    * Standarized terminology:
       * Range refers to the time period over which a metric is aggregated. The Alert Editor still refers to this field with “over the last”.
       * Duration refers to how long an alert condition must be continuously met to trigger an alert rule.

## 14 November 2024
{: #monitoring-nov1424}
{: release-note}

Removal of `Graduated Tier - Sysdig Secure + Monitor` service plan
:   The [`Graduated Tier - Sysdig Secure + Monitor` service plan](#monitoring-jan1824) is no longer supported and all references to this plan have been removed from the service and the service documentation.

## 3 May 2024
{: #monitoring-may0324}
{: release-note}

Support for virtual private endpoints for VPC
:   Support for virtual private endpoints is available. For more information, see [Using virtual private endpoints for VPC to privately connect to {{site.data.keyword.mon_full_notm}}](/docs/monitoring?topic=monitoring-vpe-connection).

## 24 April 2024
{: #monitoring-apr2424}
{: release-note}

Translate to PromQL available for all metric alerts
:   The ability to translate a metric alert form definition to PromQL is now available for all new and existing metric alerts. The PromQL can be used for Terraform and other automation. For more information, see [Metric Alerts.](https://docs.sysdig.com/en/docs/sysdig-monitor/alerts/alert-types/metric-alerts/){: external}

## 29 March 2024
{: #monitoring-mar2924}
{: release-note}

Unified search available in all regions.
:   With unified search you can search across name, description, and scope values in a single, unified search bar.

    For alert events you can search the condition, state, threshold, alert type, and the alert notification title.

    Filtering by event titles lets you quickly filter events by title.

    You can bookmark and keep a history of searches.

    For more information, see [Filter and Search Events](https://docs.sysdig.com/en/docs/sysdig-monitor/events/filter-and-search-events/){: external}

## 29 February 2024
{: #monitoring-feb2924}
{: release-note}

Teams support
:   The {{site.data.keyword.mon_full_notm}} Prometheus Remote Write feature now supports teams.

## 18 February 2024
{: #monitoring-feb1824}
{: release-note}

Deprecation of Prometheus ingestion endpoints
:   {{site.data.keyword.mon_full_notm}} has deprecated the current Prometheus ingestion endpoints. New Prometheus ingestion endpoints are available. All customers using Prometheus Remote Write must move to using the new [Prometheus ingestion endpoints](/docs/monitoring?topic=monitoring-endpoints#prometheus_remote_write_endpoints) by 31 May 2024.

## 18 January 2024
{: #monitoring-jan1824}
{: release-note}

Deprecation of `Graduated Tier - Sysdig Secure + Monitor` plan
:   {{site.data.keyword.mon_full_notm}} has deprecated the `Graduated Tier - Sysdig Secure + Monitor` pricing plan. Users can maintain the same functionality by configuring an {{site.data.keyword.mon_full_notm}} instance connected to an {{site.data.keyword.sysdigsecure_full_notm}} instance by 18 August 2024.

    For more information, see [Can {{site.data.keyword.mon_full_notm}} and {{site.data.keyword.sysdigsecure_full_notm}} be used together?](/docs/monitoring?topic=monitoring-faq#faq_4).

Deprecation of Python sdc-client library
:   The Python library for {{site.data.keyword.mon_full_notm}} is deprecated.

    Users using the library will need to migrate to [Terraform](https://registry.terraform.io/providers/sysdiglabs/sysdig/latest/docs){: external} or the [REST API](/docs/apis/monitor) before the library is removed on 18 January 2025.

Deprecation of legacy Metrics Explorer
:   The {{site.data.keyword.mon_full_notm}} legacy Metrics Explorer is deprecated and will be removed on 18 January 2025.

    Users should use the [new Metrics Explorer](/docs/monitoring?topic=monitoring-monitoring#monitoring_explore).

Deprecation of legacy Alerts Editor
:   The {{site.data.keyword.mon_full_notm}} legacy Alerts Editor is deprecated and will be removed on 18 April 2024.

    Users should use the [new Alerts Editor](/docs/monitoring?topic=monitoring-alert-config).

Deprecation of {{site.data.keyword.sysdigsecure_short}} Scanning Engine V1
:   {{site.data.keyword.sysdigsecure_full_notm}} can be used in conjunction with {{site.data.keyword.mon_full_notm}}. The {{site.data.keyword.sysdigsecure_short}} Scanning Engine V1 is deprecated and replaced with a new scanning engine wih better performace and capabilities.

    New instances will automatically have the new scanning engine deployed. Existing instances will need to be migrated to the new scanning engine by 18 January 2025. [Learn more](https://docs.sysdig.com/en/docs/sysdig-secure/scanning/new-scanning-engine/){: external}

    When migrating, customers need to migrate from the legacy node-analyzer to the new node-analyzer. In some cases uninstalling and reinstalling using Helm is the simplest approach. Customers using Pipeline or Registry Scanning need to start using the new scanning components.

## 30 November 2023
{: #monitoring-nov3023}
{: release-note}

Changes to private API endpoints:
:   Private REST API endpoint IP addresses are enabled. If your service is configured to use specific IP addresses or firewall to a specific IP address, then modification to the new IP addresses might be required. For more information, see [Private REST API endpoints](/docs/monitoring?topic=monitoring-endpoints#endpoints_rest_api_private).

## 15 November 2023
{: #monitoring-nov1523}
{: release-note}

Context-based restrictions support
:   {{site.data.keyword.mon_full_notm}} now supports [context-based restrictions.](/docs/monitoring?topic=monitoring-cbr)

## 31 October 2023
{: #monitoring-oct3123}
{: release-note}

Services now sending metrics to Madrid
:   Some services are now sending metrics to Madrid. See [services generating metrics by location](/docs/monitoring?topic=monitoring-cloud_services_locations) for the services sending metrics to Madrid.


## 26 September 2023
{: #monitoring-sep2623}
{: release-note}

Madrid region support
:   Madrid is now an online region for {{site.data.keyword.mon_full_notm}}. Services can now be provisioned in Madrid and Madrid endpoints can be used. Platform metrics will continue flowing to the Frankfurt region.

## 26 July 2023
{: #monitoring-july2623}
{: release-note}

New support documentation is available for VMware and Windows.
:  Documentation has been updated to include the following:

   * Information on using {{site.data.keyword.mon_full}} to monitor [VMware vCenter Server deployments.](/docs/monitoring?topic=monitoring-vmware-vcenter)

   * Information on a new method to monitor Windows environments using the [Windows Prometheus Bundle.](/docs/monitoring?topic=monitoring-agent_windows)

## 7 July 2023
{: #monitoring-july0723}
{: release-note}

{{site.data.keyword.mon_full}} {{site.data.keyword.sysdigsecure_short}} documentation location has changed.
:  The documentation for the [{{site.data.keyword.mon_full}} {{site.data.keyword.sysdigsecure_short}} service](#monitoring-apr1423) has moved from the {{site.data.keyword.mon_full}} documentation to the [{{site.data.keyword.sysdigsecure_full_notm}} documentation.](/docs/workload-protection)

    Links to the {{site.data.keyword.sysdigsecure_full_notm}} documentation are included in the {{site.data.keyword.mon_full}} documentation as appropriate.

## 22 June 2023
{: #monitoring-jun2223}
{: release-note}

Change to alerts editor
:   The [alerts editor](https://docs.sysdig.com/en/docs/sysdig-monitor/alerts/){: external} has been changed. The [legacy alerts editor](https://docs.sysdig.com/en/sysdig-monitor/-legacy-alerts-editor/){: external} is still available, but requires the follow steps to access it:

    1. [Launch {{site.data.keyword.mon_full_notm}}.](/docs/monitoring?topic=monitoring-getting-started#getting-started-step4)

    2. Click the center of the UI and open the frame as a new tab. How to open the frame in a new tab will be determined by the browser you are using.

    3. In the URL replace the value beginning with `#` with `#/alerts/legacy-editor/new`. The legacy editor will be displayed.

    For example, change `https://us-east.monitoring.cloud.ibm.com/#/alerts/rules?direction=asc&sortBy=name` to `https://us-east.monitoring.cloud.ibm.com/#/alerts/legacy-editor/new`

## 14 April 2023
{: #monitoring-apr1423}
{: release-note}

{{site.data.keyword.mon_full}} `Secure` is now {{site.data.keyword.mon_full}} {{site.data.keyword.sysdigsecure_short}}
:   The UI now displays {{site.data.keyword.mon_full}} `Secure` functions under the new name {{site.data.keyword.sysdigsecure_short}}.

    * The `Secure` icon has changed and now includes the text {{site.data.keyword.sysdigsecure_short}}.

    * To access the `Secure` UI, select `Workload Protection` instead of `Secure`.

    * All instructions in the [{{site.data.keyword.mon_full}} documentation](/docs/monitoring) referring to `Secure` apply to {{site.data.keyword.sysdigsecure_short}}.

## 07 October 2022
{: #monitoring-oct070522}
{: release-note}

{{site.data.keyword.mon_full}} has improved Explorer support for customers with only platform metrics.
:   For customers monitoring only platform metrics, the Explorer view will now show the metrics organized by metric namespace.  The ability to query metrics using PromQL is also supported.

## 05 August 2022
{: #monitoring-aug0522}
{: release-note}

{{site.data.keyword.mon_full}} has released support for trusted profiles.
:   For more information, see [Trusted Profiles](/docs/monitoring?topic=monitoring-trusted_profiles).

## 06 July 2022
{: #monitoring-jul0622}
{: release-note}

{{site.data.keyword.mon_full}} has released a new *Alert Editor* interface.
:   The following changes have been made:

    - New user interface to manage alerts.

        You can still manage alerts by using the legacy editor. However, notice that new features are only available through the new editor.

    - New configuration settings to help you troubleshoot issues. You can configure a dashboard and a runbook with an alert.

    Deprecated features:

    - Deprecation of the Anomaly Detection and Group Outlier alert types. You can view and manage existing alerts but you cannot define new ones.

    For more information, see [Configure alerts](https://docs.sysdig.com/en/docs/sysdig-monitor/alerts/configure-alerts/){: external}.

## 15 June 2022
{: #monitoring-jun1522}
{: release-note}

{{site.data.keyword.mon_full}} has made available a proprietary time series database that is designed for storing and serving metrics at scale. [Learn more](https://docs.sysdig.com/en/release-notes/enhanced-metric-store/){: external}
:   The following changes have been made:

    - Metrics and labels are stored and displayed in a Prometheus compatible naming convention

    - Some metrics and labels have been deprecated. Deprecated metrics and labels will no longer be available 30 days after this release.

    - Classic metrics have been replaced with context-explicit metrics.

    - Troubleshooting metrics are collected at 10s intervals and stored for 4 days for program metrics, connection-level network metrics, and Kubernetes troubleshooting metrics. See [Troubleshooting Metrics](https://docs.sysdig.com/en/docs/sysdig-monitor/using-monitor/metrics/metrics-library/troubleshooting-metrics/){: external}.

    - You can use PromQL to query the metrics in the time series database.

       - You can run queries that handle larger volumes of data and perform faster.

       - You can reference the scope of a dashboard in PromQL queries by using `$__scope`.

    - You can view the latest value of an entity in number panels, tables, histograms, and toplist panels.

    - In the *Overview* section, you can view the latest data as opposed to an aggregated value for widgets over the time window that is selected.

    - You can display metrics that are scraped at different intervals on the same graph.

    - Realignment of time selections has been removed.

    The following are known limitations in this release:

    - Querying labels as metrics is limited to Infrastructure labels in Table panels.
    - Panels that are not timecharts, such as Number panels, might not display aggregated data for the full requested time range.

    Deprecated features:

    - Topology Maps are deprecated due to their incompatibility with the new data store.
    - Agent derived percentiles are deprecated.

    Impact to your environment:

    - Your existing dashboards, alerts and notifications will be automatically migrated to the new metric naming convention.
    - Notifications that are sent by alerts (webhooks, PagerDuty, and so on) will use the new metric and label convention.  If you are doing further processing to parse metrics or labels, you will need to update your scripts accordingly.
    - Terraform or configuration scripts that are used for dashboards, alerts and notifications might need updating.


## 18 May 2022
{: #monitoring-may1822}
{: release-note}

Availability of Advisor
:   {{site.data.keyword.mon_full}} has released Advisor to help and simplify how you monitor and troubleshoot the health, risk, and capacity of hosts and Kubernetes clusters.  [Learn more](/docs/monitoring?topic=monitoring-monitoring#monitoring_advisor).


## 14 December 2021
{: #monitoring-dec1421}
{: release-note}

SMS event notification support
:   {{site.data.keyword.mon_full_notm}} now supports SMS notifications based on events.

## 2 November 2021
{: #monitoring-nov0221}
{: release-note}

Email event notification support
:   {{site.data.keyword.mon_full_notm}} now supports email notifications based on events.

## 30 September 2021
{: #monitoring-sep3021}
{: release-note}

Metrics streaming support
:   You can use {{site.data.keyword.mon_full_notm}} to push a set of selected metrics to a Kafka service such as Event Streams. [Learn more about metric streaming](/docs/monitoring?topic=monitoring-data_streaming)

## 8 September 2021
{: #monitoring-sep0821}
{: release-note}

Secure support for new and updated compliance standards
:   New and updates compliance standards are supported.

    * Updates to PCI DSS V3.2.1.
    * New NIST 800-171 rev2 compliance.

## 31 August 2021
{: #monitoring-aug3121}
{: release-note}

Agent update
:   Added support for agent version 11.4.1. To see the the agent versions that are available, see the [monitoring agent Release Notes](https://docs.sysdig.com/en/sysdig-agent-release-notes.html){: external}.

## 12 August 2021
{: #monitoring-aug1221}
{: release-note}

Secure support for Inline Scanner
:   V2.4.6 is supported which adds support for images with manifest schema V1.

## 10 August 2021
{: #monitoring-aug1021}
{: release-note}

Monitoring integrations
:   You can monitor integrations using the integrations library.

Alert enhancements
:   The following alert enhancements are available:

    * The alert library provides a recommended list of alerts you can configure based on the services running in your infrastructure.

    * The alerts page has been enhanced.  Visual cues have been added to identify alerts that have not been resolved.  Alerts can also be grouped based on the service they represent.

Dashboard enhancements
:   The following Kubernetes dashboard enhancements have been made:

    * Workload dashboards are refreshed.
    * Changes to the panel location and color coding.
    * Workflow simplification.
    * Improved capacity planning.
    * Easier to read text boxes.

## 30 July 2021
{: #monitoring-jul3021}
{: release-note}

Secure support for Inline Scanner
:   V2.4.5 is supported which fixes an issue when using `--verbose` with `--format json` resulting in corrupted JSON output.

## 28 July 2021
{: #monitoring-jul2821}
{: release-note}

Secure support for Inline Scanner
:   V2.4.4 is supported including the following updates:

    * Security fixes.
    * Adding a retry mechanism when pulling images from registries.
    * Adding the ability to write a JSON log to a file.
    * Fixed a malware scan issue.
    * Fixed issue when getting images for registries not supporting tag listing.

## 27 July 2021
{: #monitoring-jul2721}
{: release-note}

Secure support for Kubernetes Audit functionality
:   General available support of Kubernetes Audit functionality as part of the Admission Controller.

## 2 July 2021
{: #monitoring-jul0221}
{: release-note}

Secure support for Inline Scanner
:   V2.4.3 is supported including security fixes and a problem with incorrect version detection for Apache Struts 2.

## 1 July 2021
{: #monitoring-jul0121}
{: release-note}

Secure support for Node Image Analyzer
:   V0.1.13 is available.

## 14 June 2021
{: #monitoring-jun1421}
{: release-note}

Secure support for RedHat OpenShift Container Platform v4 benchmark
:   You can now scan and validate compliance with the controls included in the CIS benchmark requirements.

## 9 June 2021
{: #monitoring-jun0921}
{: release-note}

Secure change improvements to navigation and activity audit
:   Updates include:

    * Moving **Network** from under **Policies** in the menu.
    * Grouping **Activity Audit** and **Captures** into the **Investigation** menu item.
    * Runtime scope moved in **Activity Audit** to allow more space for activity data.
    * Activity types can be filtered directly from the graph.
    * Displayed element attributes can be filtered from the list.

## 4 June 2021
{: #monitoring-jun0421}
{: release-note}

Secure changes to Kubernetes network security configuration and user experience
:   Changes include:

    * New configuration panel allowing you to include or exclude a set of labels for a cluster or namespace.
    * Adding the ability to label IPs not mapped to Kubernetes or OpenShift entities.
    * Adding the ability to to configure internal subnets for clusters.
    * Adding additional information when hovering over a network connection or network node.
    * Adding unresolved IP filtering.
    * Adding **Network** as an item in the navigation.

## 1 June 2021
{: #monitoring-jun0121}
{: release-note}

PromQL library
:   A library of PromQL queries now available.

Prometheus remote write
:   Prometheus remote write support is now supported for ingesting metrics.

Improved dashboard templates
:   Dashboard templates have been improved for better data display and improved results.

## 27 May 2021
{: #monitoring-may2721}
{: release-note}

Secure beta support for Falco policy tuner
:   A managed version of the Falco policy tuner is new available.

## 19 May 2021
{: #monitoring-may1921}
{: release-note}

Secure compliance support
:   New compliance features for ISO27001:2013 and HIPAA are available.

Secure support for Inline Scanner
:   V2.4.1 is supported.

## 18 May 2021
{: #monitoring-may1821}
{: release-note}

Secure updates for new and improved host OS and container scanning tools
:   Functional updates include:

    * The ability to scan hosts in addition to container images.
    * Host benchmarks have been updated with additional checks and cluster aggregation.
    * Image scanning is updated to automatically scan images if they have not been scanned.

## 10 May 2021
{: #monitoring-may1021}
{: release-note}

Silencing alert notifications
:   You can silence alert notifications for a given scope or period of time.

New Kubernetes labels
:   The following labels have been added that can be used to scope dashboards and configure groups.

    * `kubernetes.workload.name`
    * `kubernetes.workload.type`

New Kubernetes dashboards
:   A number of new Kubernetes dashboards are available in beta.

## 29 April 2021
{: #monitoring-apr2921}
{: release-note}

Secure updates to scan results page
:   The layout of the scan results page has been reorganize to clearly distinguish policy evaluation from vulnerability matching and better summarize the information.

## 26 April 2021
{: #monitoring-apr2621}
{: release-note}

Extended label set
:   An extended label set is available for PromQL queries.

Microsoft Teams integration
:   You can use Microsoft Teams as a notification channel.

Capture files
:   S3 compatible storage can be used for capture files.

Webhook channel integration
:   The following updates have been made to webhook integration:

    * TLS verification can be skipped.
    * The ability to add custom headers to append to the alert format.

Secure support for Inline Scanner
:   V2.4.0 is supported with the following changes:

    * Security fixes.
    * Addition of `HTTP_PROXY` and `HTTPS_PROXY` environment variables to retrieve the malware database inline behind a proxy.
    * Addition of support for the `.dockercfg` repository authorization method.
    * Use of HTTP1.1 by default.
    * Fix for when a Docker UID is not 1000.


## 31 March 2021
{: #monitoring-mar3121}
{: release-note}

CLI support
:   New CLI added that you can use to access information in {{site.data.keyword.mon_full_notm}}. [Learn more about the CLI](/docs/monitoring?topic=monitoring-monitor-cli).

API support
:   New API added that can be used to manage the {{site.data.keyword.mon_full_notm}} service. [Learn more about the API](/apidocs/monitor).

## 24 March 2021
{: #monitoring-mar2421}
{: release-note}

Secure beta support for image scanning reports
:   V3 of the image scanning reports is available in beta.  Functional changes include:

    * Allowing scheduling of reports and sending them through notification channels.
    * Allowing a preview of the report structure in the UI.
    * Adding an advanced query builder.
    * Adding more data columns and filters.
    * Adding two report types: vulnerability and policy.


## 22 March 2021
{: #monitoring-mar2221}
{: release-note}

Secure support for policy types
:   Policy types allows you to group policies into logical groups based on the sources used in the policy engine.

## 17 March 2021
{: #monitoring-mar1721}
{: release-note}

Secure UI enhancements and additional functionality
:   The following changes have been made:

    * Updates have been made to the scan results list.
    * New table design for the vulnerabilities list.
    * Ability to open individual vulnerabilities and display additional information.

## 12 March 2021
{: #monitoring-mar1221}
{: release-note}

Secure deprecation
:  The following features are deprecated for Secure:

    * Commands Audit has been deprecated in favor of Activity Audit.
    * Policy Events is deprecated in favor of the Events feed.

## 3 March 2021
{: #monitoring-mar0321}
{: release-note}

PromQL query explorer
:   The PromQL query explorer helps you understand metrics and their labels and values and create queries even faster than before.

IBM Cloud Functions integration
:   IBM Cloud Functions can be used as a notification channel.

Persistence of dashboard scope
:   When returning to a previously visited dashboard, the last used scope will be retained.

## 2 March 2021
{: #monitoring-mar0221}
{: release-note}

Secure support for SOC 2, NIST 800-53 rev4 and rev5 regulatory compliance
:   SOC2, NIST 800-53 rev4 and NIST 800-53 rev5 standards have been added to the compliance feature.  New checks have also been added to the admission controller, network security policies, and node analyzer.

## 23 February 2021
{: #monitoring-feb2321}
{: release-note}

Secure support for Windows scanning in beta
:   A beta version of Windows scanning is available as a standalone scanning engine.  No UI, management, or historical data is available.

Secure support for a UI-based admission controller
:   Kubernetes admission controlers define and customize the requests that are allowed on the cluster.  An admission controller intercepts and process requests to the Kubernetes API prior to persisting the object and after the request is authenticated.  Additional functionality is added to check images for common vulnerabilities and exposures (CVEs), misconfiguration, outdated images and so on.  Container images that do not meet the configured admission policies are rejected from the cluster before being allowed to run.


## 20 February 2021
{: #monitoring-feb2021}
{: release-note}

Secure support for CronJobs, Weave, and Cilium CNIs
:   The network security policy tool has been upgraded to add CronJob, Weave, and Cilium CNIs in addition to Calico support.

## 16 February 2021
{: #monitoring-feb1621}
{: release-note}

Secure support for multiple credentials
:   You can now assign multiple credentials to the same registry depending on the relative internal registry path that is used to pull the image.

## 10 February 2021
{: #monitoring-feb1021}
{: release-note}

Secure support for Inline Scanner
:   V2.3 is supported with the following changes:

    * Removes the prefixing of image names with `localbuild` when unneccessary.
    * Improved version detection for Logback, SpringFramework, and Tomcat Java.
    * Allows setting `openssl` using the `OPENSSL_SECLEVEL` environment variable to support old certificates.
    * Creation of a more robust image ID to avoid unnecessary image rescans.
    * Added malware detection.

## 5 February 2021
{: #monitoring-feb0521}
{: release-note}

Importing Prometheus alert rules
:   You can now import Prometheus alert rules.

Dashboard enhancements
:   The following dashboard enhancements have been released:

    * You can edit the dashboard scope within the panel editor.
    * You can set a dashboard template as the team entry point.

## 4 February January 2021
{: #monitoring-feb0421}
{: release-note}

Secure support for enhanced activity audit filters
:   The noise-reduction filter has been improved to automatically filter duplicate entries in the feed with a high number of occurances.

## 31 January 2021
{: #monitoring-jan3121}
{: release-note}

Authentication token configuration
:   You can configure the authentication token that is allowed in a monitoring instance when you use Python scripts or the {{site.data.keyword.mon_short}} REST API to manage resources. By default, you can use an IAM token or a Monitoring API token. However, you can restrict the monitoring instance to only allow IAM tokens. [Learn more](/docs/monitoring?topic=monitoring-iam_instance_auth).

## 28 January 2021
{: #monitoring-jan2821}
{: release-note}

Secure support for Node Image Analyzer
:   V0.1.9 is available with the following changes:

    * Added support for running the analyzer in non-Kubernetes environments.
    * Fixed an issue scanning images processed on GKE clusters using Docker and Containerd.
    * Fixed an issue that prevented images without full tags from being processed on OpenShift.
    * Improved version detection for Logback, SpringFramework, and Tomcat Java packages.
    * Fixed issues when an incorrect Docker socket path was provided.


## 5 January 2021
{: #monitoring-jan0521}
{: release-note}

Improved alerts
:   The alert interface has been improved for faster browsing and easier management.

## 23 December 2020
{: #monitoring-dec2320}
{: release-note}

Secure support for Jenkins
:   Plug-in V2.1 is available with the following changes:

    * Improved scanning performance and execution.
    * Proxy support for master and worker nodes.

## 16 December 2020
{: #monitoring-dec1620}
{: release-note}

Secure support for Node Image Analyzer
:   V0.1.7 is available.  This release fixes image analysis errors for OpenShift clusters configured in FIPS mode.

## 14 December 2020
{: #monitoring-dec1420}
{: release-note}

Secure support to scan images as a GitHub action
:   Support to do image analysis on locally built container images.

## 11 December 2020
{: #monitoring-dec1120}
{: release-note}

Secure support runtime policy events JSON format
:   A new JSON format for runtime policy events including full scope information, rule labels, and a single-line representation for event field keys and values.

## 7 December 2020
{: #monitoring-dec0720}
{: release-note}

Secure support for Node Image Analyzer
:   V0.1.6 is available with the following changes:

    * Proxy configuration support to run the analyzer behind a proxy.
    * Support to scan images without a `Repo` tag.

## 2 December 2020
{: #monitoring-dec0220}
{: release-note}

Secure support for inline scanner
:   V2.2 is available with the following changes:

    * Vulnerability report added to the container output.
    * Scanned images using the digest pullstring is stored using the truncated digest as a tag.
    * Users running other than as root have a permission issue resolved.

## 23 November 2020
{: #monitoring-nov2320}
{: release-note}

Secure support for inline scanner
:   V2.1 is available with the following changes:

    * The ability to analyze scratch-based images.
    * Fixes for retrieved PDF output for previously scanned images.
    * Fixes for container vulnerabilities.

## 20 November 2020
{: #monitoring-nov2020}
{: release-note}

Secure support
:   In architectures that are focused on container and microservices, you can use Secure to protect, monitor, and enhance forensic analysis of your pipeline and runtime components.

## 19 November 2020
{: #monitoring-nov1920}
{: release-note}

Enhancements to Explore
:   A new grouping editor helps you create and manage infrastructure groupings.

Dashboard ownership
:   You can now transfer dashboard ownership to another user.

Dashboard enhancements
:   The following dashboard enhancements are now available:

    * The ability the dashboard menu to the sidebar.
    * The ability to specify your preference for open or closed categories.

## 27 July 2020
{: #monitoring-jul2720}
{: release-note}

Hosts overview
:   The hosts overview provides a view of the performance and health of the physical hosts in your infrastructure.

## 17 June 2020
{: #monitoring-jun1720}
{: release-note}

General availability of new dashboards
:   New functionality to improve the editing experience and add new ways to visualize and consume data.  Functional changes include:

    * Addition of a form-based and PromQL method of building dashboards.
    * Adding the ability to share dashboards with team members.
    * Customizing time series names and exes values on the legend.
    * The ability to configure multiple queries in a single panel.
    * Adding the ability to create a unified view of both metrics and events.
    * Availability of dashboard templates.
    * The ability to map values to text.

Limited availability of PromQL support
:   PromQL support for querying Prometheus metrics has been added for a subset of users.

Major functional changes
:   The following major changes are made in this release:

    * Topology maps are no longer available in dashboards.  Topology maps can be accessed through the **Explore** option.
    * **My Dashboards** are no longer available under **Explore**.
    * The dashboard wizard has been removed.  Use the dashboard templates in place of thd dashboard wizard.
    * History and summary metrics have been deprecated.
    * Ability to configure scope variables on a dashboard to quickly filter metrics.
    * Addition of intelligent auto-completion and syntax highlighting.
    * The ability to define a default role when a new member is added to a team.
    * Enhanced RBAC support.

## 16 April 2020
{: #monitoring-apr1620}
{: release-note}

Dashboard support for Istio 1.5
:   Addition of dashboard support for Istio 1.5, in addition to Istio 1.0.

## 8 April 2020
{: #monitoring-apr0820}
{: release-note}

Global support
:   Worldwide support for {{site.data.keyword.mon_full_notm}}.

## 21 November 2019
{: #monitoring-nov2119}
{: release-note}

Overview generally available
:   Functional enhancements include:

    * Metrics prioritized by event count and severity.
    * Dashboards for insights.
    * Added new default dashboards while retaining some existing dashboards and removing others.

Filtering events by scope
:    Events can be filtered by scope to show the most relevant events.  Filtering is available in the **Explore** and **Dashboards** views.

Beta support for Prometheus and new dashboards
:   Functional enhacements in beta include:

    * Support of native Prometheus time series ingestion.
    * Addition of a PromQL dashboard.
    * New dashboard functionality for greater configuration flexibility and query support.

## 11 October 2019
{: #monitoring-oct1119}
{: release-note}

Dashboard updates
:   The ability to mark a dashboard as a "favorite" has been added.

Additional metrics segmentation
:   The ability to segment metrics by the following have been added:

    * `file.bytes.in`
    * `file.bytes.out`
    * `file.mount`
    * `file.name`

## 14 August 2019
{: #monitoring-aug1419}
{: release-note}

New Kubernetes groupings
:   Groupings for Kubernetes have been modified.

Enhanced event notification
:   The ability to customize the subject and body of an alert notification with variables has been extended.

Units for metrics
:   Introduction of a common metrics format to ease comparison.

Display instance name
:   The instance name is now visible when creating and editing the instance name.

Kubernetes dashboard updates
:   Kubernetes cluster and node capacity dashboards now have actual CPU and memory usage compared to requests, limits, and capacity that can be allocated.

    In addition the Kubernetes health dashboard has been updated with metric aggregation across all containers running on the node.

## 11 July 2019
{: #monitoring-jul1119}
{: release-note}

Enhanced dashboard menu
:   Addition of a menu where you can add new dashboards and search for existing ones.

Customize alert notification template
:   Added the ability to customize messages sent with alert notifications.

Prometheus remote scraping
:   Added the ability to collect Prometheus metrics from remote endpoints.

Additional enhancements
:   The following additional enhancements were added.

    * Kafka integration support for authentication and SSL/TLS.

    * Addition of new Kubernetes metrics for pod counts.


## 1 December 2018
{: #monitoring-dec0118}
{: release-note}

Introducing {{site.data.keyword.mon_full_notm}}
:   {{site.data.keyword.mon_full}} is a cloud-native, and container-intelligence management system that you can include as part of your {{site.data.keyword.cloud_notm}} architecture. Use it to gain operational visibility into the performance and health of your applications, services, and platforms. It offers administrators, DevOps teams and developers full stack telemetry with advanced features to monitor and troubleshoot, define alerts, and design custom dashboards. In architectures that are focused on container and microservices, you can use Secure to protect, monitor, and enhance forensic analysis of your pipeline and runtime components.  [Learn more](/docs/monitoring?topic=monitoring-getting-started)
