<!--section="google-ads_transformation_model"-->
# Google Ads dbt Package

This dbt package transforms data from Fivetran's Google Ads connector into analytics-ready tables.

## Resources

- Number of materialized models¹: 39
- Connector documentation
  - [Google Ads connector documentation](https://fivetran.com/docs/connectors/applications/google-ads)
  - [Google Ads ERD](https://fivetran.com/docs/connectors/applications/google-ads#schemainformation)
- dbt package documentation
  - [GitHub repository](https://github.com/fivetran/dbt_google_ads)
  - [dbt Docs](https://fivetran.github.io/dbt_google_ads/#!/overview)
  - [DAG](https://fivetran.github.io/dbt_google_ads/#!/overview?g_v=1)
  - [Changelog](https://github.com/fivetran/dbt_google_ads/blob/main/CHANGELOG.md)
- dbt Core™ supported versions
  - `>=1.10.0, <3.0.0`

## What does this dbt package do?
This package enables you to better understand the performance of your ads across varying grains and produces modeled tables that leverage Google Ads data. It creates enriched models with metrics focused on account, campaign, ad group, keyword, ad, and utm level reports.

### Output schema
Final output tables are generated in the following target schema:

```
<your_database>.<connector/schema_name>_google_ads
```

### Final output tables

By default, this package materializes the following final tables:

| Table | Description |
| :---- | :---- |
| [`google_ads__account_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__account_report) | Represents daily performance aggregated at the account level, including `spend`, `clicks`, `impressions`, and `conversions`.<br><br>**Example Analytics Questions:**<ul><li>How does performance compare across different accounts by account manager?</li><li>Are currency fluctuations affecting results across markets?</li></ul> |
| [`google_ads__ad_group_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__ad_group_report) | Represents daily performance aggregated at the ad group level, including `spend`, `clicks`, `impressions`, and `conversions`.<br><br>**Example Analytics Questions:**<ul><li>Which ad groups have the strongest engagement relative to their budget?</li><li>Do certain ad groups dominate impressions within a campaign?</li><li>Are new ad groups ramping up as expected after launch?</li></ul> |
| [`google_ads__ad_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__ad_report) | Represents daily performance at the individual ad level, including `spend`, `clicks`, `impressions`, and `conversions`.<br><br>**Example Analytics Questions:**<ul><li>Which ad creatives are driving the lowest cost per click?</li><li>Do expanded text ads perform better than responsive search ads?</li><li>How do performance trends change after refreshing ad copy?</li></ul> |
| [`google_ads__campaign_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__campaign_report) | Represents daily performance aggregated at the campaign level, including `spend`, `clicks`, `impressions`, and `conversions`.<br><br>**Example Analytics Questions:**<ul><li>Which campaigns are most efficient in terms of cost per conversion?</li><li>Are paused or limited-status campaigns still accruing impressions?</li><li>Which campaigns contribute most to overall spend or conversions?</li></ul> |
| [`google_ads__keyword_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__keyword_report) | Represents daily performance at the individual keyword level, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with account, campaign, ad group, and criterion context.<br><br>**Example Analytics Questions:**<ul><li>Which keywords are driving the highest quality traffic at the lowest cost?</li><li>Are branded vs. non-branded keywords performing differently?</li><li>Should underperforming keywords be reallocated to different match types?</li></ul> |
| [`google_ads__search_term_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__search_term_report) | Represents daily performance at the individual search term level, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with account, campaign, and ad group context.<br><br>**Example Analytics Questions:**<ul><li>What new search terms are emerging that I should add as keywords?</li><li>Which irrelevant search terms should be added as negatives to reduce wasted spend?</li><li>Are there seasonal shifts in search terms driving conversions?</li></ul> |
| [`google_ads__url_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__url_report) | Represents daily performance at the individual URL level, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with ad context. Includes URL breakdowns (`base_url`, `url_host`, `url_path`) and UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`).<br><br>**Example Analytics Questions:**<ul><li>Which landing pages are driving the highest conversion rates?</li><li>Are certain URLs performing better with specific ad creative combinations?</li><li>How much revenue is attributable to specific product landing pages?</li></ul> |
| [`google_ads__campaign_bid_modifiers_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__campaign_bid_modifiers_report) | Analyzes campaign bid modifiers and their effectiveness at the campaign and modifier level. Provides performance insights and configurable threshold-based recommendations for adding or adjusting bid modifiers based on CPC, CTR, and spend patterns.<br><br>**Example Analytics Questions:**<ul><li>Which campaigns would benefit from device or location bid modifiers?</li><li>Are current bid adjustments improving or hindering performance?</li><li>Which high-spend campaigns lack bid optimization opportunities?</li></ul> |
| [`google_ads__campaign_budget_diagnostics_report`](https://fivetran.github.io/dbt_google_ads/#!/model/model.google_ads.google_ads__campaign_budget_diagnostics_report) | Diagnoses daily campaign budget utilization and performance constraints over recent periods. Identifies budget-constrained campaigns, targeting limitations, and quality issues with prioritized, configurable threshold-based recommendations for optimization.<br><br>**Example Analytics Questions:**<ul><li>Which campaigns are limited by budget constraints vs targeting scope?</li><li>Are low-performing campaigns suffering from poor relevance or narrow targeting?</li><li>Which budget increases would have the highest impact on performance?</li></ul> |

¹ Each Quickstart transformation job run materializes these models if all components of this data model are enabled. This count includes all staging, intermediate, and final models materialized as `view`, `table`, or `incremental`.

---

## Visualizations
Many of the above reports are now configurable for [visualization via Streamlit](https://github.com/fivetran/streamlit_ad_reporting). Check out some [sample reports here](https://fivetran-ad-reporting.streamlit.app/ad_performance).

<p align="center">
  <a href="https://fivetran-ad-reporting.streamlit.app/ad_performance">
    <img src="https://raw.githubusercontent.com/fivetran/dbt_google_ads/main/images/streamlit_example.png" alt="Fivetran Ad Reporting Streamlit App" width="100%">
  </a>
</p>

## Prerequisites
To use this dbt package, you must have the following:

- At least one Fivetran Google Ads connection syncing data into your destination.
- A **BigQuery**, **Snowflake**, **Redshift**, **PostgreSQL**, **Databricks**, or **DuckDB** destination, or a Fivetran **Managed Data Lake Service (MDLS)** destination with [Lake Compute](https://docs.getdbt.com/docs/lake-compute) enabled (requires dbt v2).

## How do I use the dbt package?
You can either add this dbt package in the Fivetran dashboard or import it into your dbt project:

- To add the package in the Fivetran dashboard, follow our [Quickstart guide](https://fivetran.com/docs/transformations/data-models/quickstart-management).
- To add the package to your dbt project, follow the setup instructions in the dbt package's [README file](https://github.com/fivetran/dbt_google_ads/blob/main/README.md#how-do-i-use-the-dbt-package) to use this package.

<!--section-end-->

### Install the package (skip if also using the `ad_reporting` combo package)
Include the following google_ads package version in your `packages.yml` file _if_ you are not also using the upstream [Ad Reporting combination package](https://github.com/fivetran/dbt_ad_reporting):
> TIP: Check [dbt Hub](https://hub.getdbt.com/) for the latest installation instructions or [read the dbt docs](https://docs.getdbt.com/docs/package-management) for more information on installing packages.
```yaml
packages:
  - package: fivetran/google_ads
    version: [">=1.6.0", "<1.7.0"] # we recommend using ranges to capture non-breaking changes automatically
```
> All required sources and staging models are now bundled into this transformation package. Do not include `fivetran/google_ads_source` in your `packages.yml` since this package has been deprecated.

#### Databricks Dispatch Configuration
If you are using a Databricks destination with this package you will need to add the below (or a variation of the below) dispatch configuration within your `dbt_project.yml`. This is required in order for the package to accurately search for macros within the `dbt-labs/spark_utils` then the `dbt-labs/dbt_utils`.
```yml
dispatch:
  - macro_namespace: dbt_utils
    search_order: ['spark_utils', 'dbt_utils']
```

### Define database and schema variables
#### Option A: Single connection
By default, this package runs using your destination and the `google_ads` schema. If this is not where your Google Ads data is (for example, if your Google Ads schema is named `google_ads_fivetran`), add the following configuration to your root `dbt_project.yml` file:

```yml
vars:
    google_ads_database: your_destination_name
    google_ads_schema: your_schema_name
```

#### Option B: Union multiple connections
If you have multiple Google Ads connections in Fivetran and would like to use this package on all of them simultaneously, we have provided functionality to do so. For each source table, the package will union all of the data together and pass the unioned table into the transformations. The `source_relation` column in each model indicates the origin of each record.

To use this functionality, you will need to set the `google_ads_sources` variable in your root `dbt_project.yml` file:

```yml
# dbt_project.yml

vars:
  google_ads:
    google_ads_sources:
      - database: connection_1_destination_name # Required
        schema: connection_1_schema_name # Required
        name: connection_1_source_name # Required only if following the step in the following subsection

      - database: connection_2_destination_name
        schema: connection_2_schema_name
        name: connection_2_source_name
```

> Previous versions of this package employed two separate, mutually exclusive variables for unioning: `google_ads_union_schemas` and `google_ads_union_databases`. While these variables are still supported, `google_ads_sources` is the recommended variable to configure.

#### Optional: Incorporate unioned sources into DAG

If you use [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore) and are unioning multiple Google Ads connections, you can define your sources in a property `.yml` file, [using this as a template](https://github.com/fivetran/dbt_google_ads/blob/main/models/staging/src_google_ads.yml). Set the variable `has_defined_sources: true` under the Google Ads namespace in your `dbt_project.yml`. Otherwise, your Google Ads connections won't appear in your DAG. See the `union_connections` macro [documentation](https://github.com/fivetran/dbt_fivetran_utils/tree/releases/v0.4.latest#optional-union-connections-defined-sources-configuration) for full configuration details.

### (Optional) Additional configurations

#### Disable Search Term Keyword Stats
This package uses the `search_term_keyword_stats` pre-built report introduced in [April 2025](https://fivetran.com/docs/connectors/applications/google-ads/changelog#april2025), but takes into consideration that not every user may sync or want to use this table. By default, if you do not have the `search_term_keyword_stats` report and are not running the Google Ads package via Fivetran Quickstart, we will create empty staging `search_term_keyword_stats` models so as to not cause downstream transformation failures.

To **totally** disable transformations of `search_term_keyword_stats`, add the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    google_ads__using_search_term_keyword_stats: False # True by default
```

> This variable is dynamically set in Fivetran Quickstart.

#### Disable the URL null filter
By default, the `google_ads_url_report` model filters out records where the final URL is null to focus on meaningful URL performance data. If you want to include records with null URLs in your analysis, you can disable this filter by setting the following variable in your root `dbt_project.yml` file:

```yml
vars:
    ad_reporting__url_report__using_null_filter: False # True by default
```

#### Adding passthrough metrics
By default, this package will select `clicks`, `impressions`, `cost`, `conversions`, `conversions_value`, and `view_through_conversions` from the source reporting tables to store into the staging models. If you would like to pass through additional metrics to the staging models, add the below configurations to your `dbt_project.yml` file. These variables allow for the pass-through fields to be aliased (`alias`) if desired, but not required. Use the below format for declaring the respective pass-through variables:

> IMPORTANT: Make sure to exercise due diligence when adding metrics to these models. The metrics added by default (taps, impressions, and spend) have been vetted by the Fivetran team, maintaining this package for accuracy. There are metrics included within the source reports, such as metric averages, which may be inaccurately represented at the grain for reports created in this package. You must ensure that whichever metrics you pass through are appropriate to aggregate at the respective reporting levels in this package.

```yml
vars:
    google_ads__account_stats_passthrough_metrics: 
      - name: "new_custom_field"
        alias: "custom_field"
    google_ads__campaign_stats_passthrough_metrics:
      - name: "this_field"
    google_ads__ad_group_stats_passthrough_metrics:
      - name: "unique_string_field"
        alias: "field_id"
    google_ads__keyword_stats_passthrough_metrics:
      - name: "that_field"
    google_ads__ad_stats_passthrough_metrics: # these metrics are included in google_ads__url_report as well
      - name: "other_id"
        alias: "another_id"
    google_ads__search_term_keyword_stats_passthrough_metrics:
      - name: "some_metric"
        alias: "metric_pct"
        transform_sql: "metric_pct / 100.0"
```
#### Enable UTM Auto Tagging
This package assumes you are manually adding UTM tags to your ads. If you are leveraging the auto-tag feature within Google Ads then you will want to enable the `google_auto_tagging_enabled` variable to correctly populate the UTM fields within the `google_ads__utm_report` model.
```yml
vars:
    google_auto_tagging_enabled: true # False by default
```

#### Enable/Disable diagnostic reports
The diagnostic reports (`google_ads__campaign_bid_modifiers_report` and `google_ads__campaign_budget_diagnostics_report`) require history tables to function properly. By default, these models are enabled if the corresponding history tables are available in your source data. If you want to disable specific diagnostic reports or if certain history tables are not available, you can configure the following variables:

```yml
vars:
    google_ads__using_campaign_budget_history: True # True by default
    google_ads__using_campaign_bidding_strategy_history: True # True by default
    google_ads__using_campaign_criterion_history: True # True by default
    google_ads__using_campaign_bid_modifier_history: True # True by default
```

> **Note**: Each diagnostic report requires only its primary history table to be enabled. The `google_ads__campaign_budget_diagnostics_report` requires `google_ads__using_campaign_budget_history`, while the `google_ads__campaign_bid_modifiers_report` requires `google_ads__using_campaign_bid_modifier_history`. The other history table variables control additional functionality within the reports but are not required for the models to run.

#### Configure diagnostic report thresholds
The diagnostic reports (`google_ads__campaign_bid_modifiers_report` and `google_ads__campaign_budget_diagnostics_report`) use configurable thresholds to identify optimization opportunities persisted as the `calculated_*` fields. You can customize these thresholds for your use case in your `dbt_project.yml`:

```yml
vars:
    # Cost per click thresholds in your local currency.
    google_ads__cpc_low: 1.0      # Campaigns with CPC under this value = low CPC
    google_ads__cpc_high: 3.0     # Campaigns with CPC over this value = high CPC

    # Click-through rate thresholds as decimals.
    google_ads__ctr_low: 0.015    # Campaigns with CTR under 1.5% = low CTR
    google_ads__ctr_high: 0.03    # Campaigns with CTR over 3% = high CTR

    # Spend amount thresholds in your local currency.
    google_ads__spend_low: 100.0  # Campaigns with spend under this value = low spend
    google_ads__spend_high: 500.0 # Campaigns with spend over this value = high spend

    # Bid modifier thresholds as multipliers.
    google_ads__bid_modifier_low: 0.7   # Modifiers under 0.7 (-30%) = significant negative
    google_ads__bid_modifier_high: 1.5  # Modifiers over 1.5 (+50%) = high positive

    # Budget utilization thresholds as decimals (percent of daily budget spent).
    google_ads__budget_low: 0.75   # Budget utilization over 75% = moderate constraint
    google_ads__budget_high: 0.95  # Budget utilization over 95% = budget constrained

    # Location targeting count thresholds.
    google_ads__location_targeting_low: 5.0   # Campaigns targeting under 5 locations = limited reach
    google_ads__location_targeting_high: 50.0 # Campaigns targeting over 50 locations = broad reach
```

#### Change the build schema
By default, this package builds the Google Ads staging models (10 views, 10 tables) within a schema titled (`<target_schema>` + `_google_ads_source`) and your Google Ads modeling models (6 tables) within a schema titled (`<target_schema>` + `_google_ads`) in your destination. If this is not where you would like your Google Ads data to be written to, add the following configuration to your root `dbt_project.yml` file:

```yml
models:
    google_ads:
      +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
      staging:
        +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
```

#### Change the source table references
If an individual source table has a different name than the package expects, add the table name as it appears in your destination to the respective variable. This is not available when running the package on multiple unioned connections.

> IMPORTANT: See this project's [`dbt_project.yml`](https://github.com/fivetran/dbt_google_ads/blob/main/dbt_project.yml) variable declarations to see the expected names.

```yml
vars:
    google_ads_<default_source_table_name>_identifier: your_table_name 
```

#### Source casing for case-sensitive destinations
By default, the package applies case-insensitive comparisons when resolving `source_relation` values. If your destination is case-sensitive and you want downstream transformations to respect the exact casing of your source database and schema names, set the following variable:

```yml
vars:
    fivetran_using_source_casing: true
```

### (Optional) Orchestrate your models with Fivetran Transformations for dbt Core™
<details><summary>Expand for more details</summary>

Fivetran offers the ability for you to orchestrate your dbt project through [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore). Learn how to set up your project for orchestration through Fivetran in our [Transformations for dbt Core setup guides](https://fivetran.com/docs/transformations/dbt/setup-guide#transformationsfordbtcoresetupguide).

</details>

## Does this package have dependencies?
This dbt package is dependent on the following dbt packages. These dependencies are installed by default within this package. For more information on the following packages, refer to the [dbt hub](https://hub.getdbt.com/) site.
> IMPORTANT: If you have any of these dependent packages in your own `packages.yml` file, we highly recommend that you remove them from your root `packages.yml` to avoid package version conflicts.

```yml
packages:
    - package: fivetran/fivetran_utils
      version: [">=0.4.0", "<0.5.0"]

    - package: dbt-labs/dbt_utils
      version: [">=1.0.0", "<2.0.0"]

    - package: dbt-labs/spark_utils
      version: [">=0.3.0", "<0.4.0"]
```

<!--section="google-ads_maintenance"-->
## How is this package maintained and can I contribute?

### Package Maintenance
The Fivetran team maintaining this package only maintains the [latest version](https://hub.getdbt.com/fivetran/google_ads/latest/) of the package. We highly recommend you stay consistent with the latest version of the package and refer to the [CHANGELOG](https://github.com/fivetran/dbt_google_ads/blob/main/CHANGELOG.md) and release notes for more information on changes across versions.

### Contributions
A small team of analytics engineers at Fivetran develops these dbt packages. However, the packages are made better by community contributions.

We highly encourage and welcome contributions to this package. Learn how to contribute to a package by reading the guidelines in our [CONTRIBUTING.md](https://github.com/fivetran/dbt_google_ads/blob/main/CONTRIBUTING.md) document.

#### Contributors
We thank [everyone](https://github.com/fivetran/dbt_google_ads/graphs/contributors) who has taken the time to contribute. Each PR, bug report, and feature request has made this package better and is truly appreciated.

A special thank you to [Seer Interactive](https://www.seerinteractive.com/?utm_campaign=Fivetran%20%7C%20Models&utm_source=Fivetran&utm_medium=Fivetran%20Documentation), who we closely collaborated with to introduce native conversion support to our Ad packages.

### Opinionated Decisions
In creating this package, which is meant for a wide range of use cases, we had to take opinionated stances on a few different questions we came across during development. We've consolidated significant choices we made in the [DECISIONLOG.md](https://github.com/fivetran/dbt_google_ads/blob/main/DECISIONLOG.md), and will continue to update as the package evolves. We are always open to and encourage feedback on these choices, and the package in general.

<!--section-end-->

## Are there any resources available?
- If you have questions or want to reach out for help, see the [GitHub Issue](https://github.com/fivetran/dbt_google_ads/issues/new/choose) section to find the right avenue of support for you.
- If you would like to provide feedback to the dbt package team at Fivetran or would like to request a new dbt package, fill out our [Feedback Form](https://www.surveymonkey.com/r/DQ7K7WW).