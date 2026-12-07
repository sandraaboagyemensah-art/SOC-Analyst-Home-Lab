# Project 04: Windows and Linux Security Event Correlation

## Project Overview

This project investigates authentication activity across Windows and Linux systems using Splunk. The goal is to understand failed-login activity, identify where authentication events originate, compare event patterns across platforms, and investigate the timing of repeated authentication failures.

The investigation combines Windows Security Event Logs and Linux authentication logs to demonstrate how a SOC Analyst can monitor and correlate security events across different operating systems.

## Completed and Verified Work

### 1. Combined Windows and Linux Authentication Investigation — Step 26

- Successfully searched for and combined Windows and Linux authentication events.
- Identified five events in the investigation:
  - Four Linux events.
  - One Windows event.
- Verified the results in Splunk.

### 2. Authentication Origin Classification — Step 27

- Classified authentication events according to their originating platform and location.
- Linux events were associated with the local Linux terminal (`/dev/pts/0`).
- The Windows event was associated with localhost (`127.0.0.1`).
- Verified the classification results in Splunk.

### 3. Failed-Login Timing Analysis — Step 28.35

- Analyzed five failed-login events recorded on November 9, 2026.
- Identified two rapid attempts.
- Rapid attempts represented 40% of the five events.

### 4. Failed-Login Attempt Categorization — Steps 28.36–28.37

Categorized failed-login events according to the time between consecutive events on the same platform.

A 60-second threshold was used to distinguish rapid attempts from longer intervals.

Verified combined results:

| Attempt Category | Number of Events |
|---|---:|
| First event | 2 |
| Rapid attempts | 2 |
| Longer interval | 1 |
| **Total** | **5** |

The results were also separated by operating system:

| Platform | First Event | Longer Interval | Rapid Attempts | Total |
|---|---:|---:|---:|---:|
| Linux | 1 | 1 | 2 | 4 |
| Windows | 1 | 0 | 0 | 1 |
| **Combined** | **2** | **1** | **2** | **5** |

### 5. Linux Rapid Authentication Investigation — Steps 28.38–28.42

Inspected the Linux authentication failure events and investigated the timing between consecutive attempts.

Verified findings:

- Host: `kali`
- User: `kali`
- Authentication mechanism: `sudo` / PAM
- Terminal: `/dev/pts/0`
- No remote host was identified in the inspected messages.

#### Original Linux authentication event timestamps

The original Splunk results recovered four Linux authentication failure events on November 9, 2026.

| Event | Timestamp | Gap from Previous Event |
|---|---|---:|
| Event 1 | 15:46:51.279 | First event |
| Event 2 | 16:00:40.119 | 828.841 seconds |
| Event 3 | 16:01:06.452 | 26.333 seconds |
| Event 4 | 16:01:16.910 | 10.459 seconds |

All timestamps are displayed in the Splunk results' local time zone (UTC−05:00).

#### Rapid-event timing calculations

The two rapid gaps were:

- 26.333 seconds.
- 10.459 seconds.

Verified rapid-event measurements:

| Measurement | Verified Result |
|---|---:|
| Number of rapid gaps | 2 |
| Average gap | 18.40 seconds |
| Shortest gap | 10.46 seconds |
| Longest gap | 26.33 seconds |
| First-to-last rapid-event span | 10.46 seconds |

The average was calculated as:

`(26.333 + 10.459) / 2 = 18.396 seconds`

Rounded to two decimal places:

`18.40 seconds`

The first-to-last rapid-event span is 10.459 seconds because it measures the difference between the timestamps of the two rapid events.

#### Complete Linux authentication event timing analysis

A separate Splunk investigation was performed to calculate the timing across all four Linux authentication failure events.

Verified results:

| Measurement | Verified Result |
|---|---:|
| Total authentication events | 4 |
| Total time gaps | 3 |
| Average gap | 288.54 seconds |
| Shortest gap | 10.46 seconds |
| Longest gap | 828.84 seconds |
| First-to-last event span | 865.63 seconds |

The complete first-to-last calculation was:

`828.841 + 26.333 + 10.459 = 865.633 seconds`

Rounded to two decimal places:

`865.63 seconds`

This is approximately 14 minutes and 25.63 seconds.

**Important distinction:** The 18.40-second average applies only to the two rapid gaps. The 288.54-second average applies to all three gaps across the four Linux authentication events.

### 6. Platform-Specific Rapid Attempt Analysis — Steps 28.43–28.45

Calculated the percentage of rapid attempts across all events and separately for each platform.

Verified results:

| Platform | Total Events | Rapid Attempts | Rapid Percentage |
|---|---:|---:|---:|
| Linux | 4 | 2 | 50.00% |
| Windows | 1 | 0 | 0.00% |
| **Combined** | **5** | **2** | **40.00%** |

The percentage was calculated using:

`(Rapid Attempts / Total Events) × 100`

For example, Linux:

`(2 / 4) × 100 = 50%`

Combined:

`(2 / 5) × 100 = 40%`

### 7. Final Authentication Category Summary — Steps 28.46–28.47

Completed the final category-count analysis by platform and across both operating systems.

Verified platform breakdown:

| Platform | First Event | Longer Interval | Rapid Attempts | Total |
|---|---:|---:|---:|---:|
| Linux | 1 | 1 | 2 | 4 |
| Windows | 1 | 0 | 0 | 1 |
| **Combined** | **2** | **1** | **2** | **5** |

All five events were accounted for in the final classification.

## Screenshot Evidence

The following screenshots are available in the project's GitHub screenshots folder.

**Combined Windows and Linux investigation**

- [Combined authentication investigation](screenshots/windows-linux-combined-authentication-investigation.png)
- [Authentication origin classification](screenshots/windows-linux-authentication-origin-classification.png)
- [Security event trend — Visualization](screenshots/windows-linux-security-event-trend.png)
- [Security event trend — Statistics](screenshots/windows-linux-security-event-trend%20%282%29.png)

**Linux authentication investigation**

- [Linux authentication failure details](screenshots/linux-authentication-failures-detail.png)
- [Linux authentication timing analysis](screenshots/linux-authentication-failure-time-analysis.png)

**Final investigation steps**

- [Step 28.37 — Category counts by platform](screenshots/step-28-37-category-counts-by-platform.png)
- [Step 28.38 — Linux rapid failure raw events](screenshots/step-28-38-linux-rapid-failure-raw-events.png)
- [Step 28.39–28.42 — Linux rapid timing analysis](screenshots/step-28-39-42-linux-rapid-timing-analysis.png)
- [Step 28.43 — Overall rapid attempt percentage](screenshots/step-28-43-overall-rapid-attempt-percentage.png)
- [Step 28.44–28.45 — Platform rapid attempt analysis](screenshots/step-28-44-45-platform-rapid-attempt-analysis.png)
- [Step 28.46 — Category counts by platform](screenshots/step-28-46-category-counts-by-platform.png)
- [Step 28.47 — Overall authentication category summary](screenshots/step-28-47-overall-authentication-category-summary.png)
- [Complete Linux authentication timing statistics](screenshots/linux-authentication-complete-timing-statistics.png)
- [Original Linux authentication event timestamps and gaps](screenshots/linux-authentication-event-timestamps-and-gaps.png)

## Key Learning Outcomes

Through this project, I learned how to:

- Search and correlate Windows and Linux authentication events in Splunk.
- Identify the originating platform for authentication activity.
- Analyze failed-login event timestamps.
- Use SPL commands such as `eval`, `case`, `sort`, `streamstats`, `stats`, and `timechart`.
- Calculate time differences between authentication events.
- Calculate averages, minimums, maximums, and percentages.
- Categorize authentication activity using time-based thresholds.
- Investigate local Linux sudo/PAM authentication failures.
- Compare authentication patterns across multiple operating systems.
- Interpret event timing to help identify potentially suspicious authentication activity.
- Present investigation findings using Splunk statistics and visualizations.

### Security Analyst Observation

Rapid failed-login attempts are indicators worth investigating, but they do not independently prove that a brute-force attack occurred.

The 60-second threshold was used as a triage guideline to categorize authentication activity. Additional investigation, including account activity, source information, event context, and surrounding security logs, would be needed before concluding that an attack had occurred.

## Project Outcome

Successfully completed a cross-platform authentication investigation using Splunk Enterprise.

The investigation demonstrated how to combine Windows and Linux security events, identify authentication origins, classify failed-login patterns, and calculate the timing and frequency of repeated authentication failures.

The final investigation identified:

- Five combined failed-authentication events.
- Four Linux authentication failures.
- One Windows failed-login event.
- Two rapid attempts across both platforms.
- A 40% overall rapid-attempt percentage.
- A 50% Linux rapid-attempt percentage.
- A 0% Windows rapid-attempt percentage.

The Linux investigation also demonstrated how to recover original event timestamps and calculate the time between consecutive authentication failures, both for rapid attempts and across the complete event sequence.

This project strengthened my understanding of how a Tier 1 SOC Analyst can use Splunk to investigate authentication activity, recognize unusual patterns, and document findings across Windows and Linux environments.

## Project Status

**Project 04 investigation and analysis: Completed through Step 28.47.**

Steps 1–28.47 have been completed according to the available project records and investigation results.

Query 92 in the original query document duplicates Query 91, which was already completed as Step 28.47.

The final project documentation and README updates are part of the portfolio wrap-up process.
