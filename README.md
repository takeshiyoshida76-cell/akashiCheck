# AKASHI Attendance Check

A browser-based local tool for checking AKASHI attendance records against planned work schedules.

The app runs entirely in the browser. It does not connect to AKASHI, upload CSV files, send data to a webhook, or store attendance records remotely.

## Features

- Detects potential attendance and schedule discrepancies from two CSV exports
- Supports UTF-8 and Shift-JIS (CP932) CSV files
- Filters records by cutoff date and optional employee numbers
- Reports missing timestamps, schedule mismatches, leave inconsistencies, overtime issues, and break-time concerns
- Generates notification text for Google Chat
- Exports issue rows to CSV and notification text to a `.txt` file
- Uses a responsive layout with light and dark color schemes

## Run Locally

This is a static web application with no build step or package dependencies.

1. Download or clone this repository.
2. Open `index.html` directly in a modern browser, or serve the repository with a local static server:

   ```bash
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

Opening the app through a local server or HTTPS is recommended for browser features such as copying text to the clipboard.

## CSV Inputs

### 1. Daily Attendance Data

Select the daily attendance CSV in the **日次勤務データ CSV** field.

The input must include the following columns:

| Column name | Purpose |
| --- | --- |
| `従業員番号` | Employee number |
| `従業員名` | Employee name |
| `日付(表示用)` | Attendance date |
| `勤務状況` | Work status, such as late arrival or leave |
| `打刻(出)` | Clock-in stamp |
| `打刻(退)` | Clock-out stamp |
| `実績(出)` | Actual clock-in time |
| `実績(退)` | Actual clock-out time |
| `総労働時間` | Total working time |
| `休憩時間` | Break time |
| `所定外残業時間` | Overtime |
| `理由` | Reason or instruction text |

### 2. Planned and Actual Schedule

Select the planned attendance CSV in the **予定実績 CSV** field.

The input must include:

| Column name | Purpose |
| --- | --- |
| `従業員番号` | Employee number |
| `勤務日` | Work date |
| `予定開始時刻` | Planned start time |
| `予定終了時刻` | Planned end time |
| `実績開始時刻` | Actual start time |
| `実績終了時刻` | Actual end time |

## Checking Records

1. Select both CSV files.
2. Set the **cutoff date**. Records on or after this date are excluded.
3. Optionally enter employee numbers separated by commas.
   - Leave the field empty to check every employee in the daily CSV.
   - The default value contains example employee numbers and should be changed or cleared as needed.
4. Click **チェック実行**.

The results page separates issues from input warnings:

- **Issues** are listed with employee, date, reason, work status, and the detected concern.
- **Warnings** cover duplicate keys, invalid dates, missing planned records, and other data-quality problems.
- Warnings do not count as attendance issues.

## Exporting and Sharing

Use the buttons in the results section to:

- Copy notification text for Google Chat
- Save issue details as a UTF-8 CSV file
- Save the notification text as a `.txt` file

Always review the generated results before sharing or sending them. The app cannot determine whether a request is awaiting approval because that information is not included in the CSV inputs.

## Data and Privacy

All CSV parsing and checks happen in the user's browser. Selected files are not sent over the network by this application.

The app does not:

- Authenticate with AKASHI
- Call the AKASHI API
- Send webhook messages
- Send data to Google Chat automatically
- Persist CSV contents in browser storage

## Limitations

- This tool depends on the current column names and CSV export format.
- Japanese labels are used in the interface and export files.
- Checks are rule-based and may generate false positives or miss unmodeled situations.
- The application does not verify application or approval state.
- The cutoff date is based on the daily attendance CSV's date values.

## Project Structure

```text
.
├── index.html  # Interface, CSV parsing, rules, and exports
└── README.md
```
