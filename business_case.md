# Recruitment Operations Data Analysis: Business Case

## Background
Our company is experiencing rapid growth, but the Talent Acquisition (TA) team is facing challenges in meeting the hiring demands. Hiring managers have raised concerns about the time it takes to fill certain roles, and the finance department is questioning the ROI of our current sourcing channels. 

As a Data Analyst, your task is to analyze the historical recruitment operations data to uncover inefficiencies, identify successful patterns, and provide actionable recommendations to optimize our hiring process.

## Dataset Overview
You have been provided with `recruitment_ops_dataset.csv`, which contains historical data on job applications, including candidate experience, sourcing channels, progression through the recruitment funnel (screening, interview, offer), and final outcomes.

## Business Problems to Solve

### 1. Sourcing Channel Effectiveness
**Problem:** We invest heavily in various sourcing channels, but we don't know which ones yield the highest quality candidates or the fastest time-to-hire.
**Tasks:**
- Calculate the conversion rate for each sourcing channel.
- Analyze the average "Time to Fill" for each channel.

### 2. Funnel Bottleneck Analysis
**Problem:** Hiring managers in the Engineering department complain that it takes too long to hire Software Engineers.
**Tasks:**
- Analyze the average duration between each stage for different job roles.
- Identify specifically where the delays are occurring for Software Engineers compared to other roles.

### 3. Rejection Reason Analysis
**Problem:** A significant amount of time is spent interviewing candidates who are ultimately rejected. 
**Tasks:**
- Analyze the primary reasons for rejection across different roles and experience levels.
- Determine if certain roles have abnormally high rejection rates for specific reasons.

### 4. Offer Acceptance and Compensation
**Problem:** We suspect we are losing strong candidates at the very end of the process due to uncompetitive offers, particularly for strategic roles.
**Tasks:**
- Calculate the Offer Acceptance Rate (Hired / (Hired + Offer Declined)).
- Analyze the reasons for offer declines, segmenting by Job Role.

