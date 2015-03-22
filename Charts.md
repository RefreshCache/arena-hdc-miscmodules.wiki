# Charts[&para;](#Charts)

The following charts use the following [XSLT](/projects/hdcmiscmodules/wiki/GoogleChartsXSLT) file (unless otherwise specified) to draw the chart.  The SqlViaXSLT module provides the required settings for what type of chart is displayed.

## Check-in[&para;](#Check-in)

*   Number of children checked-in per-minute. [[Cust_hdc_sp_getCheckinsPerMinute]]

![](/attachments/download/210)

*   Check-ins per kiosk for the previous weekend. [[Cust_hdc_sp_weekend_kiosk_stats]]

![](/attachments/download/211)

## Attendance[&para;](#Attendance)

*   Weekend attendance per campus. [[Cust_hdc_sp_weekendAttendanceStats]] [[/Cust_hdc_sp_weekendAttendanceStats_XSLT]]

![](/attachments/download/212)

## Administration[&para;](#Administration)

*   Logins created by month. [[LoginsCreatedByMonth]]

![](/attachments/download/213)

*   Exception History. [[ExceptionHistory]]

![](/attachments/download/214)

Yes, that chart is correct.  Something happened on that day to cause 7,000 exceptions in the early morning.  Looking at the logs it ended up being the monthly PCI security scan.