# AtmoSync — Micro-Climate Arbitrage Analytics

## Project summary

AtmoSync is an end-to-end proof-of-concept analytics platform for monitoring simulated environmental conditions inside perishable-goods containers and evaluating whether a different destination market could improve expected value per kilogram.

The project demonstrates a pipeline that combines container telemetry, spoilage-risk indicators, simulated commodity prices, and simulated transport costs. It is designed as decision support for a trader—not as an autonomous routing system.

> **Data and model disclaimer:** Market prices, transport costs, telemetry, and spoilage-loss allowances used in this demonstration are simulated. The risk-score-to-loss allowances are illustrative assumptions, not measured or scientifically calibrated spoilage rates. Net uplift is a per-kilogram proxy, not total shipment profit.

## Problem statement

Supply-chain monitoring based only on route transit time and broad weather conditions can miss the micro-climate experienced inside an individual container. Temperature, humidity, and vibration changes may indicate that a perishable shipment is deteriorating before it reaches its planned market.

AtmoSync demonstrates how container-level telemetry can be combined with market and transport information to:

- Monitor simulated container conditions.
- Estimate relative spoilage risk.
- Compare current and alternative market prices.
- Subtract estimated transport and spoilage costs.
- Highlight the best positive net-uplift destination when one exists.

## Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Telemetry simulation | Python | Generates sensor readings for simulated avocado containers. |
| Streaming | Apache Kafka | Publishes events to the `container_telemetry` topic. |
| Ingestion | Python Kafka consumer | Reads Kafka messages and inserts records into Snowflake. |
| Data warehouse | Snowflake | Stores raw telemetry, seed data, and dbt analytical models. |
| Transformation | dbt + SQL | Builds staging, intermediate, and mart models; loads reference seeds; runs tests. |
| Dashboard | Apache Superset | Displays KPIs, risk charts, market comparisons, and net-arbitrage details. |
| Local services | Docker | Runs Kafka-related services and the Superset stack. |

## Architecture and data flow

```text
Python IoT simulator
        |
        v
Kafka topic: container_telemetry
        |
        v
Python Kafka-to-Snowflake consumer
        |
        v
Snowflake raw table
ATMOSYNC_DB.RAW_SCHEMA.CONTAINER_TELEMETRY_RAW
        |
        v
dbt staging models
        |
        v
dbt intermediate models
        |
        v
dbt marts in ATMOSYNC_DB.PUBLIC
        |
        v
Apache Superset dashboard
AtmoSync – Live Supply Chain Intelligence
```

### Telemetry

The current producer simulates three primary avocado containers:

| Container | Simulated location |
|---|---|
| CONTAINER_A | Mumbai |
| CONTAINER_B | Bengaluru |
| CONTAINER_C | Chennai |

Each event includes:

- `container_id`
- `temperature`
- `humidity`
- `vibration`
- `commodity`
- `location`
- `timestamp` (UTC)

The current producer sends readings at approximately five-second intervals. A Python consumer reads the Kafka topic and inserts telemetry into Snowflake.

## Snowflake objects

- Database: `ATMOSYNC_DB`
- Raw schema: `RAW_SCHEMA`
- Raw telemetry table: `CONTAINER_TELEMETRY_RAW`
- dbt target schema: `PUBLIC`

Reference data is loaded through dbt seeds:

### Simulated market prices

| City | Avocado market price (INR/kg) |
|---|---:|
| Mumbai | 95 |
| Bengaluru | 108 |
| Chennai | 103 |
| Hyderabad | 105 |
| Pune | 100 |

Seed file: `seeds/simulated_market_prices.csv`

### Simulated transport costs

Route-specific costs are stored in `seeds/simulated_transport_costs.csv`, with values in INR/kg. They are demonstration values and should not be treated as carrier quotations.

## dbt transformation logic

The dbt project separates data preparation from business-facing analytical models.

### Container condition and spoilage risk

The container-risk mart aggregates environmental readings and derives a relative risk score and category. The implemented demonstration uses temperature, humidity, and exposure-related components.

Current category bands:

| Risk category | Score band |
|---|---:|
| LOW | Below 25 |
| MEDIUM | 25 to below 50 |
| HIGH | 50 to below 75 |
| CRITICAL | 75 or above |

These are project-model thresholds, not certified food-safety limits.

### Gross arbitrage

The gross-arbitrage model joins the latest known container location with simulated market prices. It compares destination and current market prices:

`Gross uplift/kg = Destination market price/kg - Current market price/kg`

Alternative destinations are ranked by gross uplift.

### Net arbitrage

The new mart is:

`models/marts/fct_net_spoilage_arbitrage.sql`

It joins gross-arbitrage results with `simulated_transport_costs` and applies an illustrative loss allowance by risk category:

| Risk category | Assumed loss allowance |
|---|---:|
| LOW | 1% |
| MEDIUM | 3% |
| HIGH | 6% |
| CRITICAL | 10% |

The calculation is:

`Estimated spoilage loss/kg = Current market price/kg × Assumed loss allowance`

`Net uplift/kg = Gross uplift/kg - Transport cost/kg - Estimated spoilage loss/kg`

A destination is flagged as net-profitable only if:
1. A transport-cost record exists.
2. Net uplift is greater than zero.
3. It is the highest-ranked alternative for that container and commodity.

The loss allowance is not derived directly from the spoilage-risk score. It is a separately defined demonstration assumption. The model currently does not include shipment quantity, route duration, handling fees, or destination-specific quality decay.

## Verified implementation status

The following project stages have been run and verified during implementation:

- Kafka broker and Kafka UI were running locally.
- The producer published telemetry for the three primary containers.
- The consumer inserted fresh telemetry into Snowflake.
- Snowflake raw telemetry contained recent readings for CONTAINER_A, CONTAINER_B, and CONTAINER_C.
- dbt seed loading succeeded for simulated market prices and simulated transport costs.
- The full dbt build completed successfully with 10 models, 23 tests, and 1 seed before the new transport-cost seed/model was added.
- The new `fct_net_spoilage_arbitrage` model was created successfully as a Snowflake table.
- Superset was connected to Snowflake and the AtmoSync dashboard was saved with the new net-arbitrage chart, KPI, and detail table.

The new model run reported: **1 table created, PASS=1, WARN=0, ERROR=0**.

## Latest net-arbitrage demonstration result

The latest verification summary returned:

| Container | Current location | Profitable alternatives | Recommended destination | Net uplift (INR/kg) |
|---|---|---:|---|---:|
| CONTAINER_A | Mumbai | 1 | Bengaluru | +3.30 |
| CONTAINER_B | Bengaluru | 0 | None | — |
| CONTAINER_C | Chennai | 0 | None | — |

Additional `CONTAINER_DEMO` and `CONTAINER_LIVE_TEST` records with location `TEST` were also present in the model output. Filter test records out of operational dashboard views where appropriate.

### CONTAINER_A worked example

- Current market: Mumbai at ₹95/kg.
- Destination market: Bengaluru at ₹108/kg.
- Gross uplift: ₹13/kg.
- Simulated transport cost: ₹4/kg.
- Risk category in the example: HIGH.
- Assumed loss allowance: 6% × ₹95 = ₹5.70/kg.
- Net uplift proxy: ₹13 - ₹4 - ₹5.70 = **₹3.30/kg**.

Hyderabad also had a positive but lower illustrative net uplift of ₹1.30/kg, so Bengaluru ranked first. CONTAINER_B and CONTAINER_C had no positive net-uplift destination under the current simulated inputs.

## Superset dashboard

Dashboard name: **AtmoSync – Live Supply Chain Intelligence**

Existing dashboard components include container-risk KPIs/charts, environmental monitoring, and destination market comparisons.

New net-arbitrage components:

1. **Net Arbitrage Uplift by Destination** — bar chart of net uplift by destination.
2. **Net Profitable Destinations** — KPI counting rows where the net-profitable flag is true. Latest verified demo value: 1.
3. **Net Arbitrage Detailed Analysis** — table exposing gross uplift, transport cost, estimated spoilage loss, net uplift, status, and recommendation flag.

### Screenshot evidence to add

Capture current screenshots from the Superset dashboard and place them in a project folder such as `docs/screenshots/`:

- Full dashboard view.
- Net Arbitrage Uplift by Destination chart.
- Net Profitable Destinations KPI.
- Net Arbitrage Detailed Analysis table.

## Business value

AtmoSync demonstrates how a trader could gain:

- Earlier visibility into container-level environmental deterioration.
- A combined view of container health, market-price differences, and transport costs.
- A transparent comparison of alternative markets.
- A traceable calculation showing why a destination is or is not recommended.
- An extensible data pipeline that could be adapted to other perishable commodities and markets.

The platform is a proof of concept. It should not be used to make real shipment-routing decisions until its data sources, thresholds, and spoilage-loss assumptions are validated.

## Limitations and future enhancements

- Replace simulated market prices and transport costs with reliable, timestamped operational feeds.
- Calibrate commodity-specific spoilage curves using real sensor and quality-inspection data.
- Include shipment quantity to estimate total shipment value impact.
- Include route duration, remaining shelf life, handling charges, insurance, and other rerouting costs.
- Model destination-specific quality deterioration.
- Add data-quality checks for duplicate events, stale telemetry, missing locations, and invalid sensor readings.
- Separate test container IDs from active simulated shipments in dashboard filters.
- Add alerts for critical risk, telemetry gaps, and positive net-arbitrage opportunities.

## Key project paths and objects

| Item | Value |
|---|---|
| Local project root | `C:\AtmoSync_Project` |
| Main producer | `atmosync_producer.py` |
| Kafka consumer | `python\kafka_to_snowflake.py` |
| dbt project | `dbt_atmosync` |
| Market seed | `seeds/simulated_market_prices.csv` |
| Transport seed | `seeds/simulated_transport_costs.csv` |
| Net arbitrage model | `models/marts/fct_net_spoilage_arbitrage.sql` |
| Kafka topic | `container_telemetry` |
| Superset dashboard | `AtmoSync – Live Supply Chain Intelligence` |

## Conclusion

AtmoSync demonstrates an end-to-end streaming analytics workflow that transforms simulated container telemetry into relative spoilage-risk indicators and market-routing decision support. It connects Python, Kafka, Snowflake, dbt, Docker, and Apache Superset, and adds a net-arbitrage layer that accounts for simulated transportation costs and an explicitly assumed spoilage-loss allowance.

The result is a working proof of concept for micro-climate-aware supply-chain analytics, with a clear path toward validated data, calibrated models, and more complete commercial decision support.
