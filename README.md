![Mouad Boughadi | Data engineering, Python and real-time systems](./header.svg)

I build Python applications that turn sensor readings into live dashboards. My work focuses on two questions: how can a pipeline recover after an interruption, and how can a dashboard make missing data visible?

## Featured project

### [Wind farm telemetry](https://github.com/mouadboughadi/wind-farm-nosql)

Three simulated turbines send a reading every second. The dashboard shows power output, wind speed and energy production, with a separate status for turbines that stop reporting.

[![Live power gauges for three simulated wind turbines](./turbines.jpg)](https://github.com/mouadboughadi/wind-farm-nosql#dashboard)

| Stage | Implementation |
| --- | --- |
| Ingestion | Validate MQTT messages and route each turbine to its own Redis stream. |
| Storage | Write to MongoDB before removing a queued reading. A retry can safely replay the same measurement. |
| Visualization | Compare turbine performance in Streamlit and Plotly, even when one turbine has yet to report. |

[Explore the code](https://github.com/mouadboughadi/wind-farm-nosql) &nbsp; / &nbsp; [See the dashboard](https://github.com/mouadboughadi/wind-farm-nosql#dashboard) &nbsp; / &nbsp; [Read the tests](https://github.com/mouadboughadi/wind-farm-nosql/blob/main/test_pipeline.py)
