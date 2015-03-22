Your function can be as complex or as simple as you want. If you want to just count kiosk check-in numbers, you can do so by looking at the last block. Our Victorville campus has 3 communities that meet over the weekend. Each one has a head-count entered into the occurrence. We use that in conjunction with the kiosk numbers (only used for kids) to get a fairly accurate overall count.

```sql
CREATE FUNCTION [dbo].[cust_hdc_fn_victorville_headcount]
(
	@WeekStartDate AS DATETIME,
	@WeekEndDate AS DATETIME
)
RETURNS INT
BEGIN
	DECLARE @Count AS INT
	DECLARE @HeadCount AS INT

	--
	-- Classic Attendance
	--
	SET @HeadCount = 0
	SELECT @Count = co.head_count FROM core_occurrence AS co LEFT JOIN core_profile_occurrence AS cpo ON cpo.occurrence_id = co.occurrence_id WHERE co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND cpo.profile_id = 110
	IF @Count = 0
		SET @HeadCount = @HeadCount + (SELECT COUNT(coa.occurrence_attendance_id) FROM core_occurrence_attendance AS coa JOIN core_occurrence AS co ON co.occurrence_id = coa.occurrence_id WHERE coa.attended = 1	AND co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND co.occurrence_id IN (SELECT occurrence_id FROM core_profile_occurrence WHERE profile_id = 110))
	ELSE
		SET @HeadCount = @HeadCount + @Count

	--
	-- Harbor Attendance
	--
	SELECT @Count = co.head_count FROM core_occurrence AS co LEFT JOIN core_profile_occurrence AS cpo ON cpo.occurrence_id = co.occurrence_id WHERE co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND cpo.profile_id = 770
	IF @Count = 0
		SET @HeadCount = @HeadCount + (SELECT COUNT(coa.occurrence_attendance_id) FROM core_occurrence_attendance AS coa JOIN core_occurrence AS co ON co.occurrence_id = coa.occurrence_id WHERE coa.attended = 1	AND co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND co.occurrence_id IN (SELECT occurrence_id FROM core_profile_occurrence WHERE profile_id = 770))
	ELSE
		SET @HeadCount = @HeadCount + @Count

	--
	-- Seven Attendance
	--
	SELECT @Count = co.head_count FROM core_occurrence AS co LEFT JOIN core_profile_occurrence AS cpo ON cpo.occurrence_id = co.occurrence_id WHERE co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND cpo.profile_id = 243
	IF @Count = 0
		SET @HeadCount = @HeadCount + (SELECT COUNT(coa.occurrence_attendance_id) FROM core_occurrence_attendance AS coa JOIN core_occurrence AS co ON co.occurrence_id = coa.occurrence_id WHERE coa.attended = 1	AND co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND co.occurrence_id IN (SELECT occurrence_id FROM core_profile_occurrence WHERE profile_id = 243))
	ELSE
		SET @HeadCount = @HeadCount + @Count

	--
	-- Victorville Kids Check-in
	--
	SET @HeadCount = @HeadCount + (SELECT COUNT(coa.occurrence_attendance_id) FROM core_occurrence_attendance AS coa JOIN core_occurrence AS co ON co.occurrence_id = coa.occurrence_id LEFT OUTER JOIN orgn_location AS ol ON ol.location_id = co.location_id
			WHERE coa.attended = 1 AND co.occurrence_start_time BETWEEN @WeekStartDate AND @WeekEndDate AND ol.campus_luid = 1)

	RETURN @HeadCount
END

GO
```