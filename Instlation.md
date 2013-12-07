Installation is easy.

**Install plugin in Moodle**
a) Download sword_upload with git to .../moodle/repository directory
b) Go to Site Administration/Notifications and install the plugin
c) Configure the plugin

**Adjust Dspace**
a) Enable SWORD
b) Add the following lines to sword-swap-ingest.xsl
       <xsl:if test="./@epdcx:propertyURI='http://purl.org/dc/terms/rights'">
                <dim:field mdschema="dc" element="rights">
                        <xsl:value-of select="epdcx:valueString"/>
                </dim:field>
        </xsl:if>

        <xsl:if test="./@epdcx:propertyURI='http://purl.org/dc/elements/1.1/description'">
                <dim:field mdschema="dc" element="description">
                        <xsl:value-of select="epdcx:valueString"/>
                </dim:field>
        </xsl:if>

        <xsl:if test="./@epdcx:propertyURI='http://purl.org/dc/terms/type'">
                <dim:field mdschema="dc" element="type">
                        <xsl:value-of select="epdcx:valueString"/>
                </dim:field>
        </xsl:if>

        <xsl:if test="./@epdcx:propertyURI='http://purl.org/dc/elements/1.1/subject'">
                <dim:field mdschema="dc" element="subject">
                        <xsl:value-of select="epdcx:valueString"/>



 