## Cust hdc sp weekendAttendanceStats

* This SQL uses a few custom functions to retrieve the actual head counts. A sample one is provided here to get an idea of what to do: [[cust_hdc_fn_victorville_headcount]]

```sql
CREATE PROC [dbo].[cust_hdc_sp_weekendAttendanceStats]
	(@HoursCached INT = 36)
AS
BEGIN
DECLARE @WeekStartDate DATETIME
DECLARE @WeekEndDate DATETIME
DECLARE @StartDate DATETIME
DECLARE @EndDate DATETIME
DECLARE @Results TABLE (Ordering INT, Campus VARCHAR(30), RealDate DATETIME, [Date] VARCHAR(30), HeadCount INT)
DECLARE @Count INT
DECLARE @HeadCount INT
DECLARE @Loop INT
DECLARE @PastWeekends INT
DECLARE @guid UNIQUEIDENTIFIER

SET @WeekStartDate = DATEADD(dd, DATEDIFF(dd,0,DATEADD(dd, 0 - DATEPART(dw, getdate()), getdate())), 0)
SET @WeekEndDate = DATEADD(dd, 1+DATEDIFF(dd,0,DATEADD(dd, 1 - DATEPART(dw, getdate()), getdate())), 0)
SET @PastWeekends = 12
SET @guid = '121B8F1D-8C4D-42AE-BB49-3AA17F9D7BB0'

--
-- Check for a valid cached entry, if found use it.
--
IF EXISTS (SELECT * FROM util_blob WHERE [guid] = @guid AND date_modified >= DATEADD(HOUR, -@HoursCached, GETDATE()))
BEGIN
	DECLARE @doc AS INT
	DECLARE @xdoc AS nvarchar(max)
	
	SELECT @xdoc = CAST(blob AS nvarchar(max)) FROM util_blob WHERE [guid] = @guid

	EXEC sp_xml_preparedocument @doc OUTPUT, @xdoc
	SELECT * FROM OPENXML(@doc, N'/root/Attendance') WITH (Ordering INT, Campus VARCHAR(30), RealDate DATETIME, [Date] VARCHAR(30), HeadCount INT) ORDER BY [RealDate] ASC,[Ordering] ASC
	EXEC sp_xml_removedocument @doc

	RETURN
END

--
-- Start with Victorville
--
SELECT @Loop = 0, @StartDate = @WeekStartDate, @EndDate = @WeekEndDate

WHILE @Loop < @PastWeekends
BEGIN
	SET @HeadCount = dbo.cust_hdc_fn_victorville_headcount(@StartDate, @EndDate)
	INSERT INTO @Results VALUES (1, 'Victorville', DATEADD(dd, 1, @StartDate), LEFT(DATENAME(M, DATEADD(dd, 1, @StartDate)), 3) + ' ' + CAST(DAY(DATEADD(dd, 1, @StartDate)) AS VARCHAR(2)) , @HeadCount)
	SELECT @Loop = @Loop + 1, @StartDate = DATEADD(WEEK, -1, @StartDate), @EndDate = DATEADD(WEEK, -1, @EndDate)
END


--
-- Next Apple Valley
--
SELECT @Loop = 0, @StartDate = @WeekStartDate, @EndDate = @WeekEndDate

WHILE @Loop < @PastWeekends
BEGIN
	SET @HeadCount = dbo.cust_hdc_fn_applevalley_headcount(@StartDate, @EndDate)
	INSERT INTO @Results VALUES (2, 'Apple Valley', DATEADD(dd, 1, @StartDate), LEFT(DATENAME(M, DATEADD(dd, 1, @StartDate)), 3) + ' ' + CAST(DAY(DATEADD(dd, 1, @StartDate)) AS VARCHAR(2)) , @HeadCount)
	SELECT @Loop = @Loop + 1, @StartDate = DATEADD(WEEK, -1, @StartDate), @EndDate = DATEADD(WEEK, -1, @EndDate)
END

--
-- Next Phelan
--
SELECT @Loop = 0, @StartDate = @WeekStartDate, @EndDate = @WeekEndDate

WHILE @Loop < @PastWeekends
BEGIN
	SET @HeadCount = dbo.cust_hdc_fn_phelan_headcount(@StartDate, @EndDate)
	INSERT INTO @Results VALUES (3, 'Phelan', DATEADD(dd, 1, @StartDate), LEFT(DATENAME(M, DATEADD(dd, 1, @StartDate)), 3) + ' ' + CAST(DAY(DATEADD(dd, 1, @StartDate)) AS VARCHAR(2)) , @HeadCount)
	SELECT @Loop = @Loop + 1, @StartDate = DATEADD(WEEK, -1, @StartDate), @EndDate = DATEADD(WEEK, -1, @EndDate)
END

--
-- Save in cache
--
BEGIN TRY
	BEGIN TRANSACTION
		IF NOT EXISTS (SELECT * FROM util_blob WHERE [guid] = @guid)
		BEGIN
			INSERT INTO util_blob ([guid], date_created, date_modified, created_by, modified_by, organization_id, blob)
				VALUES (@guid, GETDATE(), GETDATE(), 'Script', 'Script', 1,
						CAST((SELECT * FROM @Results ORDER BY [Ordering] ASC,[RealDate] ASC FOR XML RAW ('Attendance'), ROOT) AS varbinary(max)))
		END ELSE BEGIN
			UPDATE util_blob SET
				 date_modified = GETDATE()
				,modified_by = 'Script'
				,blob = CAST((SELECT * FROM @Results ORDER BY [Ordering] ASC,[RealDate] ASC FOR XML RAW ('Attendance'), ROOT) AS varbinary(max))
				WHERE [guid] = @guid
		END
	COMMIT TRANSACTION
END TRY
BEGIN CATCH
END CATCH

SELECT * FROM @Results ORDER BY [RealDate] ASC,[Ordering] ASC
END


GO
```