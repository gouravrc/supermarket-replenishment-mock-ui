# Supply Chain ML Replenishment Dashboard

This project is a mock UI dashboard for monitoring and managing a supermarket's machine learning-based replenishment system. The dashboard provides real-time insights into supply chain performance, including key metrics, geographic performance, alerts, and system status.

## Features

- **Geographic Performance Heat Map:**  
  Visualizes country-level supply chain health with color-coded performance indicators and tooltips.

- **KPI Cards:**  
  Displays key metrics such as Stock-out Rate, Forecast Accuracy, System Uptime, Overstock Level, Order Fulfillment, and Model Drift Score.

- **Interactive Filters:**  
  Filter data by time range, product category, and alert threshold.

- **Forecast Accuracy Trend Chart:**  
  Shows a 30-day trend of forecast accuracy, with breakdowns for global average, critical regions, and top performers.

- **Alert Queue:**  
  Lists real-time alerts with priority levels. Clicking an alert opens a detailed modal with root cause analysis and recommended actions.

- **Real-time Processing Status:**  
  Summarizes order throughput, processing time, active ML models, and API response rate.

## Usage

1. Open `supply_chain_dashboard.html` in your web browser.
2. Interact with the dashboard:
   - Click on countries in the heat map for drill-down.
   - Adjust filters to update displayed data.
   - Click on alerts to view detailed information in a modal.

## File Structure

- `supply_chain_dashboard.html`  
  Main HTML file containing all UI, styles, and JavaScript logic.

- `README.md`  
  Project overview and usage instructions.

## Notes

- This dashboard is a static mockup and does not connect to a backend or real data sources.
- All data and charts are simulated for demonstration purposes.

## Screenshot

![Dashboard Screenshot](supply_chain_dashboard.png) <!-- Add a screenshot if available -->

---

© 2024 Supply Chain ML Replenishment Dashboard Mock UI