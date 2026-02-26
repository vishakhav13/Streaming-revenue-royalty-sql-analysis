Project Objective
This project simulates a large-scale music distribution analytics environment to model streaming revenue, royalty payouts, and artist-level profitability.
The objective was to own the full analytics lifecycle. From raw streaming data to finance-ready revenue reporting and reconciliation insights.
Dataset Overview
12.4M simulated streaming records
3 DSPs. Spotify, Apple Music, YouTube
220 artists
4,800 tracks
18 months of historical data
Simulated payout file for finance reconciliation
Business Questions Addressed
What is total gross streaming revenue by DSP and artist?
How do royalty splits impact artist payout and label margin?
Which artists drive the highest profitability vs highest streams?
Is there revenue concentration risk by platform?
Are there discrepancies between modeled revenue and payout files?
Data Model
The project integrates the following tables:
streams – Raw streaming activity
dsp_rates – Revenue per stream by platform
royalty_split – Contractual revenue share structure
artists – Artist metadata
payout_file – Simulated finance payout reference
 Methodology
1️⃣ Revenue Modeling
Joined streaming data with DSP rate tables to calculate gross revenue per artist and platform.
2️⃣ Royalty Application
Applied contractual revenue splits to compute artist payout and label margin.
3️⃣ Performance Analysis
Used window functions to calculate MoM growth and identify high-growth vs declining artists.
4️⃣ Financial Reconciliation
Compared modeled revenue against payout file to detect reporting variance and data integrity gaps.
 Key Findings
Total modeled gross revenue: $6.8M
Spotify contributed 72% of total revenue, indicating platform concentration risk
Top 12% of artists generated 64% of revenue
Identified 16% margin variance due to royalty contract differences
Detected 1.9% reconciliation variance between modeled revenue and payout data
Business Impact
This case study demonstrates the ability to:
Translate operational streaming data into finance-ready reporting
Build scalable SQL revenue models
Standardize KPI definitions across stakeholders
Identify revenue discrepancies proactively
Generate strategic insights for Music Operations and Finance teams
Technical Stack
SQL
Data modeling
Window functions
Revenue forecasting logic
Financial variance analysis
