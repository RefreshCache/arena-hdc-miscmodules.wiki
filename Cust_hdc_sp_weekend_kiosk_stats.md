```sql
CREATE PROC [dbo].[cust_hdc_sp_weekend_kiosk_stats]
AS
BEGIN
DECLARE @StartDate DATETIME
DECLARE @EndDate DATETIME

SET @StartDate = GETDATE()
SET @StartDate = DATEADD(WEEKDAY, 0 - DATEPART(WEEKDAY, @StartDate), @StartDate)
SET @StartDate = DATEADD(HOUR, -DATEPART(HOUR, @StartDate), @StartDate)
SET @StartDate = DATEADD(MINUTE, -DATEPART(MINUTE, @StartDate), @StartDate)
SET @StartDate = DATEADD(SECOND, -DATEPART(SECOND, @StartDate), @StartDate)

SET @EndDate = @StartDate
SET @EndDate = DATEADD(DAY, 1, DATEADD(SECOND, 59, DATEADD(MINUTE, 59, DATEADD(HOUR, 23, @EndDate))))

SELECT
     cs.system_name
    ,COUNT(coa.occurrence_attendance_id) AS 'count'
    FROM core_occurrence_attendance AS coa
    LEFT JOIN chkn_session AS sess ON sess.session_id = coa.session_id
    LEFT JOIN comp_system AS cs ON cs.system_id = sess.system_id
    WHERE sess.date_created BETWEEN @StartDate AND @EndDate
      AND coa.check_in_time > '2000-01-01'
    GROUP BY cs.system_name
    ORDER BY [count] DESC
END
GO
```