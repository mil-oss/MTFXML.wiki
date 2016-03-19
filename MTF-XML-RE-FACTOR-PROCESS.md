<span>1.&nbsp;&nbsp;</span><span><u>Overview</u>.&nbsp;&nbsp;</span><span>This process is retained for purposes of verification, testing and maintenance.  It is not necessary for implementers to repeat the effort. This is a work in progress so it is recommended to refresh project files from https://github.com/mil-oss/MTFXML before execution.</span>

<span>&nbsp;&nbsp;&nbsp;a.&nbsp;&nbsp;</span><span>The NormalizedSimpleTypes.xsd file was created using a variety of methods which analyze and compare Regular Expressions. This required subjective decisions which may be adjusted.  The XSLT scripts to accomplish this are in the USMTF/XSLT/Normalization/work directory.</span>

<span>&nbsp;&nbsp;&nbsp;b.&nbsp;</span><span>The Strings.xsl, Numerics.xsl, and Enumerations.xsl scripts can be executed in any order. Results are written to the USMTF/XSD/Normalized directory.</span>

<span>&nbsp;c.&nbsp;</span><span>The XSLT scripts to generate the normalized simpleTypes are located in the USMTF/XSLT/Normalization directory.</span>

<span>&nbsp;d.&nbsp;</span><span>The GoE_Fields.xsl script consolidates the Strings.xsd, Integers.xsd, Decimals.xsd and Enumerations.xsd files into the GoE_field.xsd document which is stored in the USMTF/XSD/GoE_Schema directory.</span>

<span>&nbsp;&nbsp;&nbsp;e.&nbsp;&nbsp;</span><span><u>Sets Re-factor</u>.</span><span>Sets extend the BaseSetType in order to add the security attribute group at the set level.Because fields types are now also extended, they do not need to be extended in the Sets Schema, but can be directly referenced or typed.Because nillable elements cannot be referenced, they are extended.</span>

<span>&nbsp;&nbsp;&nbsp;f.&nbsp;&nbsp;</span><span><u>Segments Re-factor</u>.&nbsp;&nbsp;</span><span>Segments are extracted from messages to provide the opportunity for re-use.  A new Complex Type, SegmentBaseType, is included to insert ICM security attribute group and for further Segment level extension.</span>

<span>&nbsp;&nbsp;&nbsp;g.&nbsp;&nbsp;</span><u>Messages Re-factor</u>

<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(1)&nbsp;&nbsp;</span><span><u>Element Name Changes</u>.&nbsp;&nbsp;&nbsp;</span><span>One of the goals for the re-factor was to minimize impact on current XML Instance documents.In the case of General Text and Heading Information fields the proposed change adds field names which are specific to the required content and eliminate the need to distinguish XML nodes by appending numbers.</span>

<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(2)&nbsp;&nbsp;&nbsp;</span><span><u>General Text Re-factor</u>.&nbsp;&nbsp;&nbsp;</span><span>This only applies to USMTF.It was implemented in order to include fixed required values in the TextIdentification field using XML extension.This eliminates all rules specifying these values since they are verified by XML validation.This reduces the size of the XML Schema and reduces the additional rules implementation requirement.</span>

<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span><u>Heading Information Re-factor</u>.</span>

<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(4)&nbsp;&nbsp;&nbsp;&nbsp;</span><span><u>Message Identification</u>.&nbsp;&nbsp;</span><span>This proposed change adds fixed values to the Message XML Schema in order to allow validation of Standard, MessageTextFormatIdentifier, and VersionOfMessageFormat using XML validation instead of requiring rules.</span>

<span>2.&nbsp;&nbsp;</span><u>Resources</u>

<span>&nbsp;&nbsp;a.</span><span>&nbsp;&nbsp;Details</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(1)&nbsp;&nbsp;</span><span>These are documents created by human analysis of database and XML Schema nodes in order to eliminate duplication at the global levels of XML Schema,  normalize XML Schema types, and make other changes to annotations and naming.</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(2)&nbsp;&nbsp;</span><span>Original products have been created as spreadsheets.  XSLT is used to convert XML versions of these spreadsheets to XML for further XSLT processing as part of the re-factor.  The conversion XSLT are dependent on Microsoft XML export from Excel but can be adjusted to accomodate any XML format for spreadsheets.  Conversion of Spreadsheets to XML is not included in this process.</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(3)&nbsp;&nbsp;</span><span>All analysis and proposed changes has been conducted using USMTF.  No process has been conducted for NATO MTF.  USMTF changes are applied to NATO MTF where matches occur.  USMTF required changes are due to naming conflicts at the global level.  Normalization changes are design recommendations which pertain to re-use of fields.</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(4)&nbsp;&nbsp;</span><span>These changes are subjective and subject to approval by standards bodies.  Adjustments to these files will propagate into the final refactored XML Schema.</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(5)&nbsp;&nbsp;</span><span>Because these documents are derived from restricted data sources they cannot be made publicly available.</span>

&nbsp;&nbsp;<span>b.</span><span>&nbsp;&nbsp;&nbsp;&nbsp;File Organization</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(1)&nbsp;&nbsp;</span><span>The public files can be downloaded from https://github.com/mil-oss/MTFXML as a .zip file and extracted.  Symbolic links must be added as indicated.  Only required directories are included.  Generated files are indicated with **.  Linked resources can be downloaded by authorized users in the XML-MTF Refactor Project/Refactor_Resources directory in the Contribution Library of the DISA USMTF site at: https://disa.deps.mil/ext/cop/jintaccs/USMTF.&nbsp;&nbsp; NATO resources are posted in the RPS area of the MTF CaT page at https://nhqc3s.hq.nato.int. </span>  

&nbsp;&nbsp;&nbsp;&nbsp;<span>(2)&nbsp;&nbsp;</span><span>Public File Organization</span>
<pre>
	|--NATO_MTF
		|-- XSD
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/NATO_MTF/XSD/APP-11C-ch1/?root=mtfxml&system=exsy1002">APP-11C-ch1</a></i></b>
				|-- Consolidated
					|-- **composites.xsd**
					|-- **fields.xsd**
					|-- **messages.xsd**
					|-- **sets.xsd**
				|-- Messages - NATO MTF Source XML Schema 
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/NATO_MTF/XSD/APP-11C-GoE/?root=mtfxml&system=exsy1002">APP-11C-GoE</a></i></b>
				|-- **SeparateMessages**: Target for directories for separate XML Schema
				|-- **SeparateMessagesUnified**: Target for unified XML Schema
					|-- **natomtf_goe_fields.xsd**
					|-- **natomtf_goe_messages.xsd**
					|-- **natomtf_goe_segments.xsd**
					|-- **natomtf_goe_sets.xsd**
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/NATO_MTF/XSD/Deconflicted/?root=mtfxml&system=exsy1002">Deconflicted</a></i></b>
				|-- **Segment_Name_Changes.xml** - copy from USMTF
				|-- **Set_Name_Changes.xml** - copy from USMTF
			|-- Normalized (Symbolic Link)
<b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/NATO_MTF/XSD/Normalized/?root=mtfxml&system=exsy1002">Normalized</a></i></b>
				|-- Decimals.xsd
				|-- Enumerations.xsd
				|-- Integers.xsd
				|-- NormalizedSimpleTypes.xsd
				|-- Strings.xsd
		|-- XSLT
			|-- APP-11C-ch1
				|-- ConsolidateComposites.xsl
				|-- ConsolidateFields.xsl
				|-- ConsolidateMessages.xsl
				|-- ConsolidateSets.xsl
				|-- MessageList.xsl
			|-- APP-11C-GoE
				|-- NATO_GoE_Fields.xsl
				|-- NATO_GoE_Messages.xsl
				|-- NATO_GoE_Segments.xsl
				|-- NATO_GoE_Sets.xsl
			|-- Normalization
				|-- Enumerations.xsl
				|-- Numerics.xsl
				|-- Strings.xsl

	|-- USMTF
		|-- XSD
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/USMTF/XSD/Baseline_Schema/?root=mtfxml&system=exsy1002">Baseline_Schema</a></i></b>
				|-- composites.xsd
				|-- fields.xsd
				|-- messages.xsd
				|-- sets.xsd
				|-- IC-ISM-v2.xsd
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/USMTF/XSD/Deconflicted/?root=mtfxml&system=exsy1002">Deconflicted</a></i></b>
				|-- M2014-10-C0-F Segment Deconfliction.xlsx
				|-- M201503C0VF-Set Deconfliction.xlsx
				|-- Segment_DeconflictionEXCEL.xml
				|-- **Segment_Name_Changes.xml**
				|-- Set_DeconflictionEXCEL.xml
				|-- **Set_Name_Changes.xml**
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/USMTF/XSD/GoE_Schema/?root=mtfxml&system=exsy1002">GoE_Schema</a></i></b>
				|-- **SeparateMessages**: Target for directories for separate XML Schema
				|-- **SeparateMessagesUnified**: Target for unified XML Schema
				|-- **GoE_fields.xsd**
				|-- **GoE_messages.xsd**
				|-- **GoE_segments.xsd**
				|-- **GoE_sets.xsd**
				|-- IC-ISM-v2.xsd
			|-- <b><i><a href="https://software.forge.mil/integration/viewvc/viewvc.cgi/USMTF/XSD/Normalized/?root=mtfxml&system=exsy1002">Normalized</a></i></b>
				|-- Decimals.xsd
				|-- Enumerations.xsd
				|-- IC-ISM-v2.xsd
				|-- Integers.xsd
				|-- NormalizedSimpleTypes.xsd
				|-- Strings.xsd
		|-- XSLT
			|-- Deconfliction
				|-- SegmentsSpreadsheetToXML.xsl
				|-- SetsSpreadsheetToXML.xsl
			|-- Normalization
				|-- Enumerations.xsl
				|-- Numerics.xsl
				|-- Strings.xsl
			|-- USMTF_GoE
				|-- GoE_fields.xsl
				|-- GoE_messages.xsl
				|-- GoE_segments.xsl
				|-- GoE_sets.xsl
</pre>

&nbsp;<span>c.&nbsp;&nbsp;</span><span>Proposed Changes</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(1)&nbsp;&nbsp;</span><span>Deconfliction</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(a)&nbsp;&nbsp;</span><span>Set Name De-confliction</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>1</u>.&nbsp;&nbsp;</span><span><u>Spreadsheet</u>: &nbsp;&nbsp;M201503C0VF-Set Deconfliction.xlsx</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>2</u>.&nbsp;&nbsp;</span><span><u>XML Export</u>:&nbsp;&nbsp;Set_DeconflictionEXCEL.xml</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>3</u>.&nbsp;&nbsp;</span><span><u>Conversion XSLT</u>:&nbsp;&nbsp;SetsSpreadsheetToXML.xsl</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>4</u>.&nbsp;&nbsp;</span><span><u>XML Resource</u>:&nbsp;&nbsp;Set_Name_Changes.xml</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(b)&nbsp;&nbsp;</span><span>Segment Name De-confliction</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>1</u>.&nbsp;&nbsp;</span><span><u>Spreadsheet</u>:&nbsp;&nbsp;</span><span>M2014-10-C0-FSegmentDeconfliction.xlsx</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>2</u>.&nbsp;&nbsp;</span><span><u>Conversion XSLT</u>:&nbsp;&nbsp;</span>SegmentsSpreadsheetToXML.xsl</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>3</u>.&nbsp;&nbsp;</span><span><u>XML Resource</u>.</span>&nbsp;&nbsp;<span>Segment_Name_Changes.xml</span>

&nbsp;&nbsp;&nbsp;&nbsp;<span>(2)&nbsp;&nbsp;</span><span>Normalization</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(a)&nbsp;&nbsp;</span><span>Field Normalization proposal is a result of detailed analysis which was not automated.  This process is not covered in this guidance.  The source proposal and results are provided in spreadsheet and XML Schema form.  The NormalizedSimpleTypes.xsd XML Schema is used to generate separate files for XSD SimpleTypes which are then used to generate the fields.xsd XML Schema.  US and NATO normalizations are largely aligned but there are differences based on content.</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(b)&nbsp;&nbsp;</span><span>Proposed SimpleType Normalizations: </span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>1</u>.&nbsp;&nbsp;</span><span><u>USMTF</u>: &nbsp;&nbsp;XSD/Normalized/NormalizedSimpleTypes.xsd</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span><u>2</u>.&nbsp;&nbsp;</span><span><u>NATO MTF</u>:  &nbsp;&nbsp;NATO_NormalizedSimpleTypes.xsd</span>

<span>3.&nbsp;&nbsp;</span><u>XSLT Processing</u>

&nbsp;&nbsp;&nbsp;&nbsp;<span>a.</span>&nbsp;&nbsp;<span>All XSLT files use XSLT 2.0 xsl:document and xsl:result-document elements to specify inputs and outputs instead of requiring that these links be specified at processing time.</span>
      
&nbsp;&nbsp;&nbsp;&nbsp;<span>b.</span>&nbsp;&nbsp;<span>To process XSLT using and IDE or command line it is necessary to designate the main named template.  This is uniformly named "main" in every XSLT.</span>
      
&nbsp;&nbsp;&nbsp;&nbsp;<span>c.</span>&nbsp;&nbsp;<span>XML Schema, XML resources, and results are all programmed to remain in directories which are defined as symbolic links in order to ensure that restricted information is not included in the project.  It is important to retain this design.</span>
      
&nbsp;&nbsp;&nbsp;&nbsp;<span>d.</span>&nbsp;&nbsp;<span>All processes need to be executed in the specified order because each XSLT is designed to consume results of prior XSLT.</span>
      
<span>4.</span>&nbsp;&nbsp;<u>Refactored USMTF XML Schema Generation</u>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>a.</span>&nbsp;&nbsp;<span>Generate Changes XML</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(1)&nbsp;&nbsp;</span><span>Run XSLT: Deconfliction/SegmentsSpreadsheetToXML.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(2)&nbsp;&nbsp;</span><span>Run XSLT: Deconfliction/SetsSpreadsheetToXML.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>b.</span>&nbsp;&nbsp;<span>Generate Re-Factor XML Schema</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(1)&nbsp;&nbsp;</span>&nbsp;&nbsp;<span>Run XSLT:&nbsp;&nbsp; XSLT/USMTF_GoE/GoE_fields.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(2)&nbsp;&nbsp;</span><span>Run XSLT: &nbsp;&nbsp;XSLT/USMTF_GoE/GoE_sets.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(3)&nbsp;&nbsp;</span><span>Run XSLT: &nbsp;&nbsp;XSLT/USMTF_GoE/GoE_segments.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(4)&nbsp;&nbsp;</span><span>Run XSLT: &nbsp;&nbsp;XSLT/USMTF_GoE/GoE_messages.xsl</span> 

<span>5.&nbsp;&nbsp;</span><u>Refactored NATO XML Schema Generation</u> 

&nbsp;&nbsp;&nbsp;&nbsp;<span>a.</span>&nbsp;&nbsp;<span>Consolidate Source XSLT</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(1)&nbsp;&nbsp;</span>&nbsp;&nbsp;<span>Run XSLT:&nbsp;&nbsp; APP-11C-ch1/MessageList.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(2)&nbsp;&nbsp;</span>&nbsp;&nbsp;<span>Run XSLT:&nbsp;&nbsp; APP-11C-ch1/ConsolidateFields.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(3)&nbsp;&nbsp;</span><span>Run XSLT: &nbsp;&nbsp;APP-11C-ch1/ConsolidateComposites.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(4)&nbsp;&nbsp;</span><span>Run XSLT: &nbsp;&nbsp;APP-11C-ch1/ConsolidateSets.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>(5)&nbsp;&nbsp;</span><span>Run XSLT: &nbsp;&nbsp;APP-11C-ch1/ConsolidateMessages.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;<span>a.</span>&nbsp;&nbsp;<span>Run XSLT: &nbsp;&nbsp;MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_Fields.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;<span>b.</span>&nbsp;&nbsp;<span>Run XSLT: &nbsp;&nbsp;MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_Sets.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;<span>c.</span>&nbsp;&nbsp;<span>Run XSLT: &nbsp;&nbsp;MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_Segments.xsl</span> 

&nbsp;&nbsp;&nbsp;&nbsp;<span>d.</span>&nbsp;&nbsp;<span>Run XSLT: &nbsp;&nbsp;MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_Messages.xsl</span>