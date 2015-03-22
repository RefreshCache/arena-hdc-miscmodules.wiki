```xml
<?xml version="1.0"?>

<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
    <xsl:output method="html"/>
    <xsl:template match="//sql">
<!-- <row><Ordering>1</Ordering><Campus>Victorville</Campus><RealDate>1/6/2013 12:00:00 AM</RealDate><Date>Jan 6</Date><HeadCount>5830</HeadCount></row> -->

      <xsl:text disable-output-escaping="yes"><![CDATA[
<style type="text/css">
.ui-tabs .ui-tabs-panel {
  padding: 0px;
}
</style>

<script type="text/javascript" src="https://www.google.com/jsapi"></script>
<script type="text/javascript">
    google.load("visualization", "1", {packages:["corechart", "gauge"]});

    google.setOnLoadCallback(preDrawAttendanceChart);
    function preDrawAttendanceChart() {
      setTimeout(drawAttendanceChart, 1500);
    }
      function drawAttendanceChart() {

        /*** Combined ***/
        var data = google.visualization.arrayToDataTable([
            ['Date', 'Victorville', 'Apple Valley', 'Phelan', 'Total'],
]]></xsl:text>
            <xsl:for-each select="rows/row">
                <xsl:if test="position() = 1">
                    <xsl:text disable-output-escaping="yes">['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>
                <xsl:if test="preceding-sibling::row[1]/Date != Date">
                    <xsl:variable name="Date"><xsl:value-of select="preceding-sibling::row[1]/Date" /></xsl:variable>
                    <xsl:text disable-output-escaping="yes">, </xsl:text>
                    <xsl:copy-of select="sum(//sql/rows/row[Date = $Date]/HeadCount)" />
                    <xsl:text disable-output-escaping="yes">],['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>

                <xsl:value-of select="./HeadCount" />

                <xsl:if test="position()&lt;last() and following-sibling::row[1]/Date = Date">
                    <xsl:text disable-output-escaping="yes">, </xsl:text>
                </xsl:if>
            </xsl:for-each>
            <xsl:if test="1 = 1">
              <xsl:variable name="Date"><xsl:value-of select="rows/row[position() = last()]/Date" /></xsl:variable>
              <xsl:text disable-output-escaping="yes">, </xsl:text>
              <xsl:copy-of select="sum(//sql/rows/row[Date = $Date]/HeadCount)" />
            </xsl:if>
      <xsl:text disable-output-escaping="yes">]<![CDATA[
        ]);
        var formatter = new google.visualization.NumberFormat({'fractionDigits': 0});
        formatter.format(data, 1);
        var options = {
            'legend': {'position': 'top'},
            'chartArea': {'top':20, 'left': 55, 'width': '88%', 'height': 95},
            'hAxis': {'textStyle': {'fontSize': 9}},
            'height': 140,
        };

        var chart = new google.visualization.LineChart(document.getElementById('weekendAttendanceStats_all_div'));
        chart.draw(data, options);

        /*** Victorville ***/
        var data = google.visualization.arrayToDataTable([
            ['Date', 'Victorville'],
]]></xsl:text>
            <xsl:for-each select="rows/row">
                <xsl:if test="position() = 1">
                    <xsl:text disable-output-escaping="yes">['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>
                <xsl:if test="preceding-sibling::row[1]/Date != Date">
                    <xsl:text disable-output-escaping="yes">],['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>

                <xsl:if test="./Campus = 'Victorville'">
                    <xsl:value-of select="./HeadCount" />

                    <xsl:if test="position()&lt;last() and following-sibling::row[1]/Date = Date">
                        <xsl:text disable-output-escaping="yes">, </xsl:text>
                    </xsl:if>
                </xsl:if>
            </xsl:for-each>
      <xsl:text disable-output-escaping="yes">]<![CDATA[
        ]);
        var formatter = new google.visualization.NumberFormat({'fractionDigits': 0});
        formatter.format(data, 1);
        var options = {
            'legend': {'position': 'none'},
            'chartArea': {'top':20, 'left': 55, 'width': '88%', 'height': 95},
            'hAxis': {'textStyle': {'fontSize': 9}},
            'height': 140,
        };

        var chart = new google.visualization.LineChart(document.getElementById('weekendAttendanceStats_vv_div'));
        chart.draw(data, options);

        /*** Apple Valley ***/
        var data = google.visualization.arrayToDataTable([
            ['Date', 'Apple Valley'],
]]></xsl:text>
            <xsl:for-each select="rows/row">
                <xsl:if test="position() = 1">
                    <xsl:text disable-output-escaping="yes">['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>
                <xsl:if test="preceding-sibling::row[1]/Date != Date">
                    <xsl:text disable-output-escaping="yes">],['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>

                <xsl:if test="./Campus = 'Apple Valley'">
                    <xsl:value-of select="./HeadCount" />

                    <xsl:if test="position()&lt;last() and following-sibling::row[1]/Date = Date">
                        <xsl:text disable-output-escaping="yes">, </xsl:text>
                    </xsl:if>
                </xsl:if>
            </xsl:for-each>
      <xsl:text disable-output-escaping="yes">]<![CDATA[
        ]);
        var formatter = new google.visualization.NumberFormat({'fractionDigits': 0});
        formatter.format(data, 1);
        var options = {
            'legend': {'position': 'none'},
            'chartArea': {'top':20, 'left': 55, 'width': '88%', 'height': 95},
            'hAxis': {'textStyle': {'fontSize': 9}},
            'height': 140,
        };

        var chart = new google.visualization.LineChart(document.getElementById('weekendAttendanceStats_av_div'));
        chart.draw(data, options);

        /*** Victorville ***/
        var data = google.visualization.arrayToDataTable([
            ['Date', 'Phelan'],
]]></xsl:text>
            <xsl:for-each select="rows/row">
                <xsl:if test="position() = 1">
                    <xsl:text disable-output-escaping="yes">['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>
                <xsl:if test="preceding-sibling::row[1]/Date != Date">
                    <xsl:text disable-output-escaping="yes">],['</xsl:text>
                    <xsl:value-of select="./Date" />
                    <xsl:text disable-output-escaping="yes">', </xsl:text>
                </xsl:if>

                <xsl:if test="./Campus = 'Phelan'">
                    <xsl:value-of select="./HeadCount" />

                    <xsl:if test="position()&lt;last() and following-sibling::row[1]/Date = Date">
                        <xsl:text disable-output-escaping="yes">, </xsl:text>
                    </xsl:if>
                </xsl:if>
            </xsl:for-each>
      <xsl:text disable-output-escaping="yes">]<![CDATA[
        ]);
        var formatter = new google.visualization.NumberFormat({'fractionDigits': 0});
        formatter.format(data, 1);
        var options = {
            'legend': {'position': 'none'},
            'chartArea': {'top':20, 'left': 55, 'width': '88%', 'height': 95},
            'hAxis': {'textStyle': {'fontSize': 9}},
            'height': 140,
        };

        var chart = new google.visualization.LineChart(document.getElementById('weekendAttendanceStats_ph_div'));
        chart.draw(data, options);

        $('#weekendAttendanceStats_div').tabs();
        $('#weekendAttendanceStats_div ul').css('display', 'block');
      }
</script>
]]></xsl:text>
        <div id="weekendAttendanceStats_div">
            <ul style="display: none;">
                <li><a href="#weekendAttendanceStats_all_div">Combined</a></li>
                <li><a href="#weekendAttendanceStats_vv_div">Victorville</a></li>
                <li><a href="#weekendAttendanceStats_av_div">Apple Valley</a></li>
                <li><a href="#weekendAttendanceStats_ph_div">Phelan</a></li>
            </ul>
            <div id="weekendAttendanceStats_all_div" style="width: 97%;"></div>
            <div id="weekendAttendanceStats_vv_div" style="width: 97%;"></div>
            <div id="weekendAttendanceStats_av_div" style="width: 97%;"></div>
            <div id="weekendAttendanceStats_ph_div" style="width: 97%;"></div>
        </div>
    </xsl:template>
</xsl:stylesheet>
```