    <?xml version="1.0"?>

    <xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
        <xsl:output method="html"/>
        <xsl:param name="ControlID"></xsl:param>
        <xsl:param name="ChartType">ColumnChart</xsl:param>
        <xsl:param name="Title">Chart</xsl:param>
        <xsl:template match="//sql">
          <xsl:text disable-output-escaping="yes"><![CDATA[
    <script type="text/javascript" src="https://www.google.com/jsapi"></script>
    <script type="text/javascript">
        google.load("visualization", "1", {packages:["corechart", "gauge"]});

        google.setOnLoadCallback(]]></xsl:text><xsl:value-of select="$ControlID" /><xsl:text disable-output-escaping="yes"><![CDATA[_drawChart);
          function ]]></xsl:text><xsl:value-of select="$ControlID" /><xsl:text disable-output-escaping="yes"><![CDATA[_drawChart() {
            var data = google.visualization.arrayToDataTable([
    ]]></xsl:text>
                <xsl:text disable-output-escaping="yes">[</xsl:text>
                <xsl:for-each select="fields/field">
                    <xsl:text disable-output-escaping="yes">'</xsl:text>
                    <xsl:value-of select="." />
                    <xsl:text disable-output-escaping="yes">'</xsl:text>
                    <xsl:if test="position()&lt;last()">
                        <xsl:text disable-output-escaping="yes">,</xsl:text>
                    </xsl:if>
                </xsl:for-each>
                <xsl:text disable-output-escaping="yes">],</xsl:text>

                <xsl:for-each select="rows/row">
                    <xsl:text disable-output-escaping="yes">[</xsl:text>
                    <xsl:for-each select="*">
                        <xsl:if test="string(number(.))='NaN'">
                            <xsl:text disable-output-escaping="yes">'</xsl:text>
                        </xsl:if>
                        <xsl:value-of select="." />
                        <xsl:if test="string(number(.))='NaN'">
                            <xsl:text disable-output-escaping="yes">'</xsl:text>
                        </xsl:if>
                        <xsl:if test="position()&lt;last()">
                            <xsl:text disable-output-escaping="yes">,</xsl:text>
                        </xsl:if>
                    </xsl:for-each>
                    <xsl:text disable-output-escaping="yes">]</xsl:text>
                    <xsl:if test="position()&lt;last()">
                        <xsl:text disable-output-escaping="yes">,</xsl:text>
                    </xsl:if>
                </xsl:for-each>
          <xsl:text disable-output-escaping="yes"><![CDATA[
            ]);

            var options = {
              title: "]]></xsl:text><xsl:value-of select="$Title" /><xsl:text disable-output-escaping="yes"><![CDATA[" 
            };

            var chart = new google.visualization.]]></xsl:text><xsl:value-of select="$ChartType" /><xsl:text disable-output-escaping="yes"><![CDATA[(document.getElementById(']]></xsl:text><xsl:value-of select="$ControlID" /><xsl:text disable-output-escaping="yes"><![CDATA[_chart_div'));
            chart.draw(data, options);
          }
    </script>
    ]]></xsl:text>
            <div style="width: 900px; height: 500px;">
                <xsl:attribute name="id"><xsl:value-of select="$ControlID" /><xsl:text disable-output-escaping="yes">_chart_div</xsl:text></xsl:attribute>
            </div>
        </xsl:template>
    </xsl:stylesheet>
