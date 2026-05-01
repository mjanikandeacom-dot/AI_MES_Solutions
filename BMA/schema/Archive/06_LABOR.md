# Cluster 06 — Labor & Scheduling
_Column detail: see **cols_06_LABOR.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
LABOR, LABOR_DETAIL, LABOR_HOURS, LABOR_STATUS, LABOR_TYPE, LABOR_CODE, LABOR_GRADE,
LABOR_APPROVAL, LABOR_AUDIT, LABOR_PRORATE_TYPE,
ATTENDANCE, ATTENDANCE_ACTION_FLAG, ATTENDANCE_APPROVAL, ATTENDANCE_AUDIT, ATTENDANCE_BREAK,
ATTENDANCE_HOURS, ATTENDANCE_STATUS,
WORK_SHIFT, WORK_SHIFT_BREAK, WORK_SHIFT_TYPE,
WORK_PERIOD, WORK_PERIOD_BREAK,
CALENDAR, CALENDAR_DAY, CALENDAR_TYPE,
ROTATING_WORK_SCHEDULE, ROTATING_WORK_SCHEDULE_DETAIL,
EMPLOYEE_WORK_SCHEDULE, EMPLOYEE_BREAK_SCHEDULE, EMPLOYEE_CALENDAR, EMPLOYEE_PAY_CYCLE,
RESOURCE_WORK_SCHEDULE, RESOURCE_BREAK_SCHEDULE,
WORK_CENTER_WORK_SCHEDULE, WORK_CENTER_BREAK_SCHEDULE,
PAY_CYCLE, PAY_CYCLE_FORMAT, PAY_PERIOD, PAY_PERIOD_STATUS,
PAY_RULE, PAY_RULE_EARN_CODE, EARN_CODE, EARN_CODE_CLASS,
OCCUPATION, OCCUPATION_LABOR_GRADE

---

## LABOR
**Description:** Runtime Labor data for EMPLOYEE. Contains PayDay, Start/Stop times, earn code, links to entities the employee performed work against.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for LABOR]_ | | | | |

---

## LABOR_DETAIL
**Description:** Runtime production data linked to LABOR.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for LABOR_DETAIL]_ | | | | |

---

## ATTENDANCE
**Description:** Runtime Attendance data for EMPLOYEE. Includes Pay Day, Start/Stop Times, earn code hours.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for ATTENDANCE]_ | | | | |

---

## WORK_SHIFT
**Description:** Available work shifts. Employee schedule = Work Shift + Work Period + breaks.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WORK_SHIFT]_ | | | | |

---

## CALENDAR
**Description:** Calendars organised by Facility and Calendar Year.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for CALENDAR]_ | | | | |

---

## CALENDAR_DAY
**Description:** Calendar details for every day of a calendar year. Each CALENDAR has 365 CALENDAR_DAY rows.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for CALENDAR_DAY]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
