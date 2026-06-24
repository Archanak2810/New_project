# v8 Fix Summary

## Resolved: `StreamlitDuplicateElementId`
The Marketing and Cross-Functional tabs previously displayed visually similar Plotly charts without explicit Streamlit element keys. Streamlit executes all tab content on every rerun, so it detected duplicate chart identities.

Every `st.plotly_chart()` call now has a stable, unique key.

## Resolved: clipped dashboard header
The Streamlit header overlaps the first content area in cloud deployment. The main content container now has increased top padding, ensuring that the dashboard title and subtitle remain fully visible.

## Executive overview refinement
The lower Executive Overview KPI row now contains Operating Expenses, Gross Payroll, Below Reorder SKUs, and Revenue per Employee. This avoids duplicating the global Revenue, Profit, Margin, and Orders cards above the tabs.
