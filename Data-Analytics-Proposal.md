
# Introduction

## Purpose
The purpose of this document is to give an overview of the required metrics that we will be analyzing and visualizing as part of the trend analysis for Saayam functionality task. This includes counting the number of beneficiaries, volunteers, voluntary organizations, and donors over periods of time, or by country or region. 

# Data Fetching Strategy
Database Architecture
We will utilize SQL queries to extract data from our RDBMS database, ensuring secure connections through proper authentication credentials. The data extraction process will focus on aggregating user activities across specified time ranges.

# Beneficiaries
Beneficiaries are the people who receive help from Saayam for All volunteers. The metrics we will visualize for beneficiaries are the following:
1. Count the number of help requests in the past 7 days, month, year or custom range
2. Break down the number of help requests by country and region
3. Break down the number of help request by categories
4. Count the number of beneficiaries in the past 7 days, month, year or custom range
5. Break down the number of beneficiaries by country and region

# Volunteers
Volunteers carry out help requests for Saayam for All and we will be aggregating data to perform analysis on their activities.
Metrics to be Tracked:
* Volunteer Count: Track the number of volunteers in the past 7 days, month, year or custom range
Geographical Distribution: Break down the number of volunteers by country and region
User Count: Count the number of Saayam users in the past 7 days, month, year or custom range
User Geographical Distribution: Break down the number of Saayam users by country and region

# Voluntary Organizations
1. Count the numbers of volunteers categorized by organization

# Donors
Metrics to be Tracked
Donor Metrics
● Donor Count Analysis: Track active donors over 7 days, month, year, or custom date ranges.
● Geographic Distribution: Break down donor participation by country and region.
● Top Donors by Contribution: Identify donors with the highest donation amounts in a given time period or region.
● Average Donation per Donor: Calculate the average donation amount per donor across selected periods.
● New Donor Trends : Monitor how many donors are new in a given time period.

Query Strategy Examples
● Donor Count Analysis: Query donation records filtered by specified date ranges, aggregating distinct donor IDs by day, week, or month. Include status filters to ensure we are counting only successful donations.
● Geographic Distribution Analysis: Join donor tables with location data to aggregate donor counts by country and region. This will involve cross-referencing donor location information with donation activity records.
● Top Donors by Contribution: Aggregate donation amounts per donor and rank donors to highlight the top contributors in each region or time window.
● Average Donation per Donor: Divide the total donation amount by the number of donors in a period to track donation behavior across regions.
● New Donor Tracking: Identify the first successful donation date for each donor, then count donors whose first donation falls within the specified period.

# Key Performance Indicators
This is another metric we are using to determine how quickly help requests are being resolved:
1. Determine how fast we are resolving a help request
2. Include minimum time, maximum time, and average time
3. Show how we are improving on the average time


