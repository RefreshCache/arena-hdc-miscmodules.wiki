# Charts[&para;](#Charts)

The following charts use the following [XSLT](/projects/hdcmiscmodules/wiki/GoogleChartsXSLT) file (unless otherwise specified) to draw the chart.  The SqlViaXSLT module provides the required settings for what type of chart is displayed.

## Check-in[&para;](#Check-in)

*   Number of children checked-in per-minute. [[Cust_hdc_sp_getCheckinsPerMinute]]

![](https://raw.githubusercontent.com/RefreshCache/arena-hdc-miscmodules/downloads/misc/NumberOfChildrenCheckedInPerMinute.png)

*   Check-ins per kiosk for the previous weekend. [[Cust_hdc_sp_weekend_kiosk_stats]]

![](https://raw.githubusercontent.com/RefreshCache/arena-hdc-miscmodules/downloads/misc/CheckinsPerKiosk.png)

## Attendance[&para;](#Attendance)

*   Weekend attendance per campus. [[Cust_hdc_sp_weekendAttendanceStats]] [[/Cust_hdc_sp_weekendAttendanceStats_XSLT]]

![](https://raw.githubusercontent.com/RefreshCache/arena-hdc-miscmodules/downloads/misc/WeekendAttendancePerCampus.png)

## Administration[&para;](#Administration)

*   Logins created by month. [[LoginsCreatedByMonth]]

![](https://raw.githubusercontent.com/RefreshCache/arena-hdc-miscmodules/downloads/misc/LoginsCreatedByMonth.png)

*   Exception History. [[ExceptionHistory]]

![](https://raw.githubusercontent.com/RefreshCache/arena-hdc-miscmodules/downloads/misc/ExceptionHistory.png)

Yes, that chart is correct.  Something happened on that day to cause 7,000 exceptions in the early morning.  Looking at the logs it ended up being the monthly PCI security scan.