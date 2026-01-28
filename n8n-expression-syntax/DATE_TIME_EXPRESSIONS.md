# Date & Time Expressions

**Purpose**: Comprehensive DateTime/Luxon expression guide for timezone handling, formatting, arithmetic, and business logic.

---

## Basics — $now and $today

```
{{ $now }}                              → Current date and time
{{ $now.toISO() }}                      → "2025-01-15T14:30:00.000+00:00"
{{ $today }}                            → Today at midnight (00:00:00)
{{ $today.toISO() }}                    → "2025-01-15T00:00:00.000+00:00"
```

---

## Formatting Dates

### Common Formats

```
{{ $now.toFormat("yyyy-MM-dd") }}              → "2025-01-15"
{{ $now.toFormat("dd/MM/yyyy") }}              → "15/01/2025"
{{ $now.toFormat("MM/dd/yyyy") }}              → "01/15/2025"
{{ $now.toFormat("yyyy-MM-dd HH:mm:ss") }}    → "2025-01-15 14:30:00"
{{ $now.toFormat("HH:mm") }}                  → "14:30"
{{ $now.toFormat("h:mm a") }}                 → "2:30 PM"
{{ $now.toFormat("EEEE, MMMM d, yyyy") }}     → "Wednesday, January 15, 2025"
{{ $now.toFormat("EEE MMM d") }}              → "Wed Jan 15"
{{ $now.toFormat("yyyy'T'HH:mm") }}           → "2025T14:30"
```

### Format Tokens Reference

| Token | Output | Example |
|-------|--------|---------|
| `yyyy` | 4-digit year | 2025 |
| `yy` | 2-digit year | 25 |
| `MM` | Month (01-12) | 01 |
| `MMM` | Month short | Jan |
| `MMMM` | Month full | January |
| `dd` | Day (01-31) | 15 |
| `d` | Day (1-31) | 15 |
| `EEE` | Weekday short | Wed |
| `EEEE` | Weekday full | Wednesday |
| `HH` | Hour 24h (00-23) | 14 |
| `hh` | Hour 12h (01-12) | 02 |
| `h` | Hour 12h (1-12) | 2 |
| `mm` | Minutes (00-59) | 30 |
| `ss` | Seconds (00-59) | 00 |
| `a` | AM/PM | PM |
| `Z` | Timezone offset | +00:00 |
| `z` | Timezone name | UTC |

---

## Parsing Dates

### From ISO String

```
{{ DateTime.fromISO($json.dateString) }}
{{ DateTime.fromISO("2025-01-15T14:30:00Z") }}
```

### From Custom Format

```
{{ DateTime.fromFormat($json.date, "dd/MM/yyyy") }}
{{ DateTime.fromFormat("15-01-2025", "dd-MM-yyyy") }}
{{ DateTime.fromFormat("Jan 15, 2025", "MMM d, yyyy") }}
```

### From Unix Timestamp

```
{{ DateTime.fromMillis($json.timestampMs) }}          // Milliseconds
{{ DateTime.fromSeconds($json.timestampSec) }}        // Seconds
```

---

## Date Arithmetic

### Adding Time

```
{{ $now.plus({days: 7}) }}                  → 7 days from now
{{ $now.plus({hours: 2}) }}                 → 2 hours from now
{{ $now.plus({months: 1}) }}                → 1 month from now
{{ $now.plus({years: 1, months: 6}) }}      → 1.5 years from now
{{ $now.plus({minutes: 30}) }}              → 30 minutes from now
{{ $now.plus({weeks: 2}) }}                 → 2 weeks from now
```

### Subtracting Time

```
{{ $now.minus({days: 30}) }}                → 30 days ago
{{ $now.minus({hours: 24}) }}               → 24 hours ago
{{ $now.minus({months: 3}) }}               → 3 months ago
```

### Difference Between Dates

```
// Days between two dates
{{ DateTime.fromISO($json.endDate).diff(DateTime.fromISO($json.startDate), "days").days }}

// Hours between dates
{{ DateTime.fromISO($json.endDate).diff(DateTime.fromISO($json.startDate), "hours").hours }}

// Multiple units
{{ DateTime.fromISO($json.endDate).diff(DateTime.fromISO($json.startDate), ["days", "hours"]).toObject() }}
// → { days: 5, hours: 3 }
```

---

## Start/End of Periods

```
{{ $now.startOf("day") }}                   → Today at 00:00:00
{{ $now.endOf("day") }}                     → Today at 23:59:59.999
{{ $now.startOf("week") }}                  → Monday 00:00:00 (this week)
{{ $now.endOf("week") }}                    → Sunday 23:59:59.999
{{ $now.startOf("month") }}                 → 1st of current month
{{ $now.endOf("month") }}                   → Last day of current month
{{ $now.startOf("year") }}                  → January 1st, 00:00:00
```

**Use cases**:
```
// "Last 7 days" date range
{{ $now.minus({days: 7}).startOf("day").toISO() }}    → Start
{{ $now.endOf("day").toISO() }}                       → End

// "This month" date range
{{ $now.startOf("month").toISO() }}                   → Start
{{ $now.endOf("month").toISO() }}                     → End

// "Last month" date range
{{ $now.minus({months: 1}).startOf("month").toISO() }}  → Start
{{ $now.minus({months: 1}).endOf("month").toISO() }}    → End
```

---

## Timezone Handling

### Set Timezone

```
{{ $now.setZone("America/New_York").toFormat("HH:mm") }}      → Eastern time
{{ $now.setZone("Europe/London").toFormat("HH:mm") }}         → UK time
{{ $now.setZone("Asia/Tokyo").toFormat("HH:mm") }}            → Japan time
{{ $now.setZone("UTC").toFormat("yyyy-MM-dd HH:mm:ss") }}     → UTC time
```

### Convert Between Timezones

```
// Parse in one timezone, format in another
{{ DateTime.fromISO($json.date, {zone: "America/Los_Angeles"}).setZone("Europe/Paris").toFormat("yyyy-MM-dd HH:mm") }}
```

### Get Timezone Info

```
{{ $now.zoneName }}                → "UTC" or "America/New_York"
{{ $now.offset }}                  → Offset in minutes (e.g., -300 for EST)
{{ $now.offsetNameLong }}          → "Eastern Standard Time"
```

---

## Weekday & Date Properties

```
{{ $now.weekday }}                 → 1 (Monday) to 7 (Sunday)
{{ $now.day }}                     → Day of month (1-31)
{{ $now.month }}                   → Month (1-12)
{{ $now.year }}                    → Year (2025)
{{ $now.hour }}                    → Hour (0-23)
{{ $now.minute }}                  → Minute (0-59)
{{ $now.daysInMonth }}             → Days in current month (28-31)
{{ $now.daysInYear }}              → 365 or 366
{{ $now.weekNumber }}              → ISO week number (1-53)
{{ $now.ordinal }}                 → Day of year (1-366)
{{ $now.isWeekend }}               → true if Saturday or Sunday (Luxon ≥ 3.x)
```

---

## Business Logic Patterns

### Check if Weekday

```
{{ $now.weekday <= 5 ? "Weekday" : "Weekend" }}
{{ $now.weekday >= 1 && $now.weekday <= 5 }}     → true if weekday
```

### Check Business Hours

```
{{ $now.hour >= 9 && $now.hour < 17 ? "Business hours" : "After hours" }}
```

### Deadline/Expiry Check

```
{{ DateTime.fromISO($json.expiryDate) < $now ? "Expired" : "Valid" }}
{{ DateTime.fromISO($json.deadline).diff($now, "hours").hours }}  → Hours remaining
```

### Relative Time Description

```
{{ DateTime.fromISO($json.createdAt).toRelative() }}
// → "2 hours ago", "in 3 days", "5 minutes ago"
```

---

## Common Gotchas

### 1. String Date Not Parsed
❌ `{{ $json.date.toFormat("yyyy-MM-dd") }}` — $json.date is a string, not DateTime

✅ `{{ DateTime.fromISO($json.date).toFormat("yyyy-MM-dd") }}`

### 2. Timezone Not Set Explicitly
❌ `{{ $now.toFormat("HH:mm") }}` — uses server timezone (may vary)

✅ `{{ $now.setZone("America/New_York").toFormat("HH:mm") }}` — explicit timezone

### 3. Month Counting
Luxon months are 1-indexed (January = 1), not 0-indexed like JavaScript's Date.

### 4. ISO vs Custom Format
❌ `{{ DateTime.fromISO("15/01/2025") }}` — not ISO format

✅ `{{ DateTime.fromFormat("15/01/2025", "dd/MM/yyyy") }}` — use fromFormat for custom

---

## Summary

1. **$now** for current time, **$today** for start of today
2. **toFormat()** with Luxon tokens for custom formatting
3. **plus()/minus()** for date arithmetic
4. **diff()** to calculate duration between dates
5. **setZone()** to convert timezones — always be explicit
6. **startOf()/endOf()** for date ranges (day, week, month, year)
7. **DateTime.fromISO()** or **fromFormat()** to parse date strings
