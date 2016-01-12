###MTF XML REFACTOR PROCESS


**1.  Overview**.  This process is retained for purposes of verification, testing and maintenance.  It is not necessary for implementers to repeat the effort.

   a. The NormalizedSimpleTypes.xsd file was created using a variety of methods which analyze and compare Regular Expressions. This required subjective decisions which may be adjusted. The XSLT scripts to accomplish this are in the USMTF/XSLT/Normalization/work directory.

  b The XSLT scripts to generate the normalized simpleTypes are located in the USMTF/XSLT/Normalization directory. Data products are located in the USMTF/XSD/Normalized/work directory.

   c The Strings.xsl, Numerics.xsl, and Enumerations.xsl scripts can be executed in any order. Results are written to the USMTF/XSD/Normalized directory.

   d. The GoE_Fields.xsl script consolidates the Strings.xsd, Integers.xsd, Decimals.xsd and Enumerations.xsd files into the GoE_field.xsd document which is stored in the USMTF/XSD/GoE_Schema directory.

   e. Sets Re-factor. Sets extend the BaseSetType in order to add the security attribute group at the set level. Because fields types are now also extended, they do not need to be extended in the Sets Schema, but can be directly referenced or typed. Because nillable elements cannot be referenced, they are extended.

 *  f. Segments Re-factor. Segments are extracted from messages to provide the opportunity for re-use. A new Complex Type, SegmentBaseType, is included to insert ICM security attribute group and for further Segment level extension.

 *  g. Messages Re-factor

1.  Element Name Changes. One of the goals for the re-factor was to minimize impact on current XML Instance documents. In the case of General Text and Heading Information fields the proposed change adds field names which are specific to the required content and eliminate the need to distinguish XML nodes by appending numbers.

1. General Text Re-factor.  This only applies to USMTF.  It was implemented in order to include fixed required values in the TextIdentification field using XML extension.  This eliminates all rules specifying these values since they are verified by XML validation.  This reduces the size of the XML Schema and reduces the additional rules implementation requirement.

* 3. Heading Information Re-factor

* 4. Message Identification

1. * This proposed change adds fixed values to the Message XML Schema in order to allow validation of Standard, MessageTextFormatIdentifier, and VersionOfMessageFormat using XML validation instead of requiring rules.

* 2. Resources

1. *        a. Details

1. *           1. These are documents created by human analysis of database and XML Schema nodes in order to eliminate duplication at the global levels of XML Schema, normalize XML Schema types, and make other changes to annotations and naming.

1. *           2. Original products have been created as spreadsheets. XSLT is used to convert XML versions of these spreadsheets to XML for further XSLT processing as part of the re-factor. The conversion XSLT are dependent on Microsoft XML export from Excel but can be adjusted to accomodate any XML format for spreadsheets. Conversion of Spreadsheets to XML is not included in this process.

1. *           3. All analysis and proposed changes has been conducted using USMTF. No process has been conducted for NATO MTF. USMTF changes are applied to NATO MTF where matches occur. USMTF required changes are due to naming conflicts at the global level. Normalization changes are design recommendations which pertain to re-use of fields. Of note, NATO MTF does not require naming de-confliction changes.

1. *           4. These changes are subjective and subject to approval by standards bodies. Adjustments to these files will propagate into the final refactored XML Schema.

1. *           5. Because these documents are derived from restricted data sources they cannot be made publicly available.

1. *        b. File Organization

1. *          (1) The public file structure can be downloaded from https://github.com/mil-oss/MTFXML as a .zip file and extracted. Symbolic links must be added as indicated. Only required directories are included. Generated files are in bold face.

1. *          (2) Public File Organization

1. * MTFXML
1. *    USMTF
1. *      XSD
1. *        Baseline_Schema
1. *           composites.xsd
1. *           fields.xsd
1. *           messages.xsd
1. *           sets.xsd
1. *           IC-ISM-v2.xsd
1. *       Deconflicted
1. *           M2014-10-C0-F Segment Deconfliction.xlsx
1. *           M201503C0VF-Set Deconfliction.xlsx
1. *           Segment_DeconflictionEXCEL.xml
1. *           Segment_Name_Changes.xml
1. *           Set_DeconflictionEXCEL.xml
1. *           Set_Name_Changes.xml
1. *       GoE_Schema
1. *           SeparateMessages - This directory is the target for directories for each message with separate XML Schema
1. *           SeparateMessagesUnified - This directory is the target for unified XML Schema for each message
1. *           GoE_fields.xsd
1. *           GoE_messages.xsd
1. *           GoE_segments.xsd
1. *           GoE_sets.xsd
1. *           IC-ISM-v2.xsd
1. *      Normalized
1. *          Decimals.xsd
1. *          Enumerations.xsd
1. *          IC-ISM-v2.xsd
1. *          Integers.xsd
1. *          NormalizedSimpleTypes.xsd
1. *          Strings.xsd
1. *      XSLT
1. *         Deconfliction
1. *            SegmentsSpreadsheetToXML.xsl
1. *            SetsSpreadsheetToXML.xsl
1. *         Normalization

1. * Enumerations.xsl
1. * Numerics.xsl
1. * Strings.xsl
1. * Fields
1. * Messages
1. * Segments
1. * Sets
1. * USMTF_GoE
1. * NATO_MTF
1. * XSD
1. * APP-11C-ch1 (Symbolic Link) -This directory contains source XML Schema
1. * Consolidated
1. * composites.xsd
1. * fields.xsd
1. * messages.xsd
1. * sets.xsd
1. * Messages.  This directory contains directories with separate XML Schema files for every NATO MTF Message.
1. * APP-11C-GoE (Symbolic Link).  This directory contains re-factored XML Schema

1. * SeparateMessages. This directory is the target for directories for each message with separate XML Schema
1. * SeparateMessagesUnified.  This directory This directory is the target for unified XML Schema for each message
1. * natomtf_goe_fields.xsd
1. * natomtf_goe_messages.xsd
1. * natomtf_goe_segments.xsd
1. * natomtf_goe_sets.xsd
1. * Normalized (Symbolic Link)
1. * Decimals.xsd
1. * Enumerations.xsd
1. * Integers.xsd
1. * NormalizedSimpleTypes.xsd
1. * Strings.xsd
1. * XSLT
1. * APP-11C-ch1
1. * ConsolidateComposites.xsl
1. * ConsolidateFields.xsl
1. * ConsolidateMessages.xsl
1. * ConsolidateSets.xsl
1. * MessageList.xsl
1. * APP-11C-GoE
1. * NATO_GoE_Fields.xsl
1. * NATO_GoE_Messages.xsl
1. * NATO_GoE_Segments.xsl
1. * NATO_GoE_Sets.xsl
1. * Normalization
1. * Enumerations.xsl
1. * Numerics.xsl
1. * Strings.xsl
1. * c. Proposed Changes
1. * 1. Deconfliction
1. * (a) Set Name De-confliction
1. * (1) Spreadsheet - MTFXML/USMTF/XSD/Deconflicted/M201503C0VF-Set Deconfliction.xlsx
1. * (2) XML Export - MTFXML/USMTF/XSD/Deconflicted/Set_DeconflictionEXCEL.xml
1. * (2) Conversion XSLT - MTFXML/USMTF/XSLT/Deconfliction/SetsSpreadsheetToXML.xsl
1. * (3) XML Resource - MTFXML/USMTF/XSD/Deconfliction/Set_Name_Changes.xml
1. *                    MTFXML/NATO_MTF/XSD/Deconfliction/Set_Name_Changes.xml
1. * (b) Segment Name De-confliction
1. * (1) Spreadsheet - MTFXML/USMTF/XSD/Deconflicted/M2014-10-C0-F Segment Deconfliction.xlsx
1. * (2) Conversion XSLT - MTFXML/USMTF/XSLT/Deconfliction/SegmentsSpreadsheetToXML.xsl

1. * 2. Normalization

1. * (a) Field Normalization proposal is a result of detailed analysis which was not automated. This process is not covered in this guidance. The source proposal and results are provided in spreadsheet and XML Schema form. The NormalizedSimpleTypes.xsd XML Schema is used to generate separate files for XSD SimpleTypes which are then used to generate the fields.xsd XML Schema. US and NATO normalizations are largely aligned but there are differences based on content.

1. * (b) Proposed Field Name Changes Spreadsheet

1. * MTFXML/USMTF/XSD/Normalized/USMC_Proposed_Field_Name_Changes.csv

1. * (c) Proposed SimpleType Normalizations

1. * USMTF

1. *  MTFXML/USMTF/XSD/Normalized/NormalizedSimpleTypes.xsd

1. * NATO MTF

1. * MTFXML/NATO_MTF/XSD/Normalized/NormalizedSimpleTypes.xsd

1. * 3. XSLT Processing

1. * (a) All XSLT files use XSLT 2.0 xsl:document and xsl:result-document elements to specify inputs and outputs instead of requiring that these links be specified at processing time.

1. * (b) To process XSLT using and IDE or command line it is necessary to designate the main named template. This is uniformly named "main" in every XSLT.

1. * (c) XML Schema, XML resources, and results are all programmed to remain in directories which are defined as symbolic links in order to ensure that restricted information is not included in the project. It is important to retain this design.

1. * (d) All processes need to be executed in the specified order because each XSLT is designed to consume results of prior XSLT.

1. * 3. Refactored USMTF XML Schema Generation

1. * a. Generate Changes XML

1. * (1) Run XSLT: MTFXML/USMTF/XSLT/Deconfliction/SegmentsSpreadsheetToXML.xsl

1. * (2) Run XSLT: MTFXML/USMTF/XSLT/Deconfliction/SetsSpreadsheetToXML.xsl

1. * b.

1. * (1) Run XSLT: MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_fields.xsl

1. * (2) Run XSLT: MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_sets.xsl

1. * (3) Run XSLT: MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_segments.xsl

1. * (4) Run XSLT: MTFXML/NATO_MTF/XSLT/APP-11C-GoE/NATO_GoE_messages.xsl

1. * 4. Refactored NATO XML Schema Generation

1. * (1) Run XSLT: MTFXML/USMTF/XSLT/USMTF_GoE/GoE_Fields.xsl

1. * (2) Run XSLT: MTFXML/USMTF/XSLT/USMTF_GoE/GoE_Fields.xsl

1. * (3) Run XSLT: MTFXML/USMTF/XSLT/USMTF_GoE/GoE_Fields.xsl

1. * (4) Run XSLT: MTFXML/USMTF/XSLT/USMTF_GoE/GoE_Fields.xsl