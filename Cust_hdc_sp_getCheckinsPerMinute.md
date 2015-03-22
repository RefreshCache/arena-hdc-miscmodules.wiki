```sql
CREATE PROC [dbo].[cust_hdc_sp_getCheckinsPerMinute](
    @startTime AS TIME,
    @endTime AS TIME,
    @campus AS INT = 1
)
AS
DECLARE @base AS DATETIME
DECLARE @start AS DATETIME
DECLARE @end AS DATETIME
DECLARE @locations AS TABLE (location_id INT)

--
-- Set base date to work with.
--
SET @base = convert(DATETIME, CONVERT(DATE, GETDATE()))
SET @base = DATEADD(DAY, -(DATEPART(WEEKDAY, @base) - 1), @base)

SET @start = @base + @startTime
SET @end = @base + @endTime

INSERT @locations SELECT location_id FROM orgn_location WHERE campus_luid = @campus;-- OR campus_luid IS NULL;

with Calendar as
    (
    select @start as [Date]
    union all
    select dateadd(mi, 1, [Date])
    from Calendar
    where [Date] < @end
    )
select 
    LTRIM(SUBSTRING(CONVERT(varchar, Calendar.[Date], 100), 13, LEN(Calendar.[Date]) - 12)) AS [Time],
    (SELECT COUNT(*)
        FROM chkn_session AS chk2
        LEFT JOIN core_occurrence_attendance AS att ON att.session_id = chk2.session_id
        LEFT JOIN core_occurrence AS oc ON oc.occurrence_id = att.occurrence_id
        WHERE oc.location_id IN (SELECT location_id FROM @locations)
          AND dateadd(mi, datediff(mi, '1970-01-01', chk2.date_created), '1970-01-01') = dateadd(mi, datediff(mi, '1970-01-01', Calendar.Date), '1970-01-01')) AS [Children]
    FROM Calendar
    LEFT JOIN chkn_session as chk on dateadd(mi, datediff(mi, '1970-01-01', chk.date_created), '1970-01-01') = dateadd(mi, datediff(mi, '1970-01-01', Calendar.Date), '1970-01-01')
    GROUP BY Calendar.[Date]
    ORDER BY Calendar.[Date] ASC
    OPTION(maxrecursion 0);
GO
```