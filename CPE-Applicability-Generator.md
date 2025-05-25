# CPE Applicability Generator

The CPE Applicability Generator is made up of multiple distinct components that enable various capabilities to assist with CPE related vulnerability enrichment. 

## Completion Tracker  
The completion tracker is a visual indicator that informs the user of how many rows are present for the vulnerability record and context about those rows. When a user collapses or expands a row using the Expand/Collapse Row Action button, the completion tracker will visually update to reflect the current state of the rows on the page.  
   - Progress Bar  
       When a user collapses or expands a row using the Expand/Collapse Row Action button, the progress bar will visually indicate the percent of rows that have been collapsed.
   - Rows Summary  
      When a user collapses or expands a row using the Expand/Collapse Row Action button, the Rows Summary data will update to reflect the total count of rows completed in addition to breakdowns of the relevant rows for each source identified. Should a user mark a row as "Skipped" that choice will be indicated as well.  
## Row Actions  
Within each row of the main table on the left side are various action buttons that users can use to interact with the UI to hide rows that have been reviewed, inspect configuration JSON specific to the row or toggle special features relevant to JSON generation.  
   - Expand/Collapse Row Button  
      When clicked, this action will open a selection menu where the user must assert if the row is being collapsed due to being "Completed" or "Skipped". Once a choice is made, the row will collapse and the button will update to reflect the decision made. Clicking the button again will remove the selection and expand the row content again. Regardless of if a row is marked as "Completed" or "Skipped", the Completion Tracker will update the total progress. 
   - Show/Hide Consolidated JSON Button  
      By default this button is disabled. Once a selection is made within the row's CPE Suggestion table, the button will become enabled and display relevant summary data about the selections and generated content. Clicking this button will expand a hidden area containing the generated configuration JSON relevant to the row. Clicking the button again will hide the generated configuration content. If the section is open and no selections are made for the relevant row, "No CPE Base String(s) selected" will display.
   - Enable/Disable version:update Generation Button  
      When detected, a Row Action button will be available for users to enable or disable JSON generation logic to break out data found in the source material versions array so that content relevant to the Update attribute of the CPE match string is split from the Versions attribute per CPE 2.3 normative guidelines.  
## Row Details
Within each row of the main table on the left side, below the Row Actions, is a table of information about the row content. This data is primarily just to provide context about the row, but is also relevant for various troubleshooting needs. While most of this table is straightforward, the Platform Entry Notifications contains a great deal of information through badges and tool-tips.
   - Data Resource
      Can be `CVEAPI` or `NVDAPI` based on which resource the data was gathered.
   - Source ID
      Information about the source entity that contributed the information to the Data Resource. A name is displayed, but a tool-tip is included that provides additional data about the source such as other source identifiers and known contact information.
   - Source Role
      Can be `CNA`, `ADP`, or `NVD` based on where the data was extracted. 
   - Platform Entry Notifications
      The Platform Entry Notifications section displays various badges to provide information about potential issues or characteristics of the platform data. Each badge includes tool-tip information providing additional details about the specific issue or data characteristic. These badges are organized by priority level:  

      - Danger Level Badges (Red)
         - **CVE Affects No Versions** - Indicates no version information is detected
         - **git versionType** (with ranges) - Critical issue where CPE Range Matching Logic doesn't support git versionTypes with version ranges

      - Warning Level Badges (Yellow)
         - **Duplicate Entries Detected** - Shows where duplicate data exists in other rows
         - **git versionType** (without ranges) - Indicates git versionType is used (not recommended for CPE Ranges)
         - **Wildcard Patterns** - Version data contains wildcard patterns requiring special handling
         - **Has Version Changes** - Indicates versions contain change history information

      - Source Data Concern Badges (Purple)
         - **Platforms Data Concern** - Unexpected platforms data detected
         - **Versions Data Concern** - Version formatting issues found
         - **CPEs Array Data Concern** - CPEs array contains formatting issues
         - **Vendor: N/A** - Vendor field contains "n/a" which prevents proper CPE matching
         - **Product: N/A** - Product field contains "n/a" which prevents proper CPE matching
         - **Source to CPE Attribute Curation** - Indicates values were modified during processing

      - Info Level Badges (Blue)
         - **CVE Affects Version Range(s)** - Shows platform uses version ranges
         - **CVE Affects Version(s) Exact** - Shows platform uses exact versions
         - **CVE Affects Version(s) Exact and Range(s)** - Shows platform uses both exact and ranged versions
         - **NVD Configuration** - Platform uses NVD Configuration format
         - **CVE Affected CPES Data** - Shows count of CPEs from affected entry

      - Standard Badges (Gray)
         - **CPE Base String Searches** - Displays the CPE base strings used for searches


   - Versions Array Data Types
      Depending on the type of information present within the CVE List affected array, one or more rows will populate with relevant information. Supported properties are `vendor`, `product`, `repo`, `collectionURL`, `packageName`, `platforms`, `modules`, `programFiles` and `programRoutines`
   - Raw Platform Data
      A JSON snippet of the relevant affected array entry for the row. While this can be useful for context about the row data, this is primarily to assist with bug reporting and troubleshooting. 

---

## Provenance Assistance

The Provenance Assistance feature provides source validation context through several specialized card types:  

**Description Cards**  

   - Description(s) - Provides a list of all descriptions (all languages) relevant to the vulnerability  

**Tagged Reference Cards**  

   - Patch - Links to vulnerability fixes and patches  
   - Mitigation - References to workarounds and mitigation strategies  
   - Product - Links to affected product information  
   - Issue-tracking - Bug reports and issue tracker references  

**Repository Card**  

   - Repository - Direct link to source code repositories related to the affected platform  

**Collection URL Card**  

   - Collection URL Only - Link to package collection information  
   - Combined with Package Name - Package-specific collection URL  

**WordPress Platform**  

   - Maintainer Profile - Links to WordPress plugin maintainer profiles  
   - Plugin Tracking (Product) - Direct link to WordPress plugin code base  
   - Plugin Changelog (Product) - Links to plugin version history  
   - Plugin Tracking (Package Name) - Alternative plugin tracking links using package name  
   - Plugin Changelog (Package) - Alternative changelog links using package name  
   
   Each card provides contextual information through tooltips, uses a consistent visual design, and automatically collapses when matching CPEs are found to maintain interface focus.  

---

## Custom CPE Builder

The Custom CPE Builder is a specialized component of the Analysis Tools suite that enables users to manually create properly formatted Common Platform Enumeration (CPE) strings when automatic suggestions are insufficient or fail. It provides a user-friendly interface for constructing CPE 2.3 format strings that correctly identify vulnerable software, hardware, or operating systems.

## Core Functionality

### CPE String Construction

The builder provides a structured form interface for creating CPE 2.3 strings with fields for:

_NOTE: User should not input CPE 2.3 encodings, the tool does this for you. Review the Real-time preview to ensure the proper string is created._
- **Part Type**: Selection between Application (a), Operating System (o), or Hardware (h)
- **Vendor**: The manufacturer or developer of the product
- **Product**: The specific product name
- **Target Software**: The software environment where the component runs
- **Target Hardware**: The hardware environment where the component runs
- **Other**: Additional classification information

### Real-time Preview

As users input data, the tool automatically:
- Displays a real-time preview of the generated CPE string
- Properly formats components according to CPE 2.3 specification
- Shows the complete string in the format: `cpe:2.3:part:vendor:product:*:*:*:*:*:target-sw:target-hw:other`

### **Apply Custom CPE**:
   - Newly created CPEs appear in the selection table of CPE Suggestions
   - Custom CPE selections can be toggled for inclusion in JSON generation

This feature significantly enhances the tool's flexibility by allowing users to create CPE Base Strings when primary automated systems fail to identify the appropriate CPE Base Strings.

---

## CPE Suggestions

### What is the CPE Suggestion Feature?
The CPE Suggestion feature is an intelligent component of the CVE Analysis Tool that automatically recommends potential Common Platform Enumeration (CPE) strings for each vulnerability you're analyzing. CPEs are standardized identifiers that precisely describe affected products, including their vendor, product name, version information, and other characteristics.

### Why It Matters
When analyzing a vulnerability, determining exactly which systems and software are affected is critical. Manually creating these CPE strings requires deep knowledge of the CPE format and can be time-consuming. The CPE Suggestion feature does this heavy lifting for you by:

Analyzing the vulnerability description and metadata
Identifying mentioned products and vendors
Suggesting the most relevant CPE strings in standardized format
Ranking them in order of likely relevance

### How the "Top 10" Suggestions Are Generated
For each affected platform in a vulnerability, the tool shows you the 10 most relevant CPE suggestions. Here's how these are sourced and ranked:

Initial Data Collection: The tool extracts product and vendor names from:

- The vulnerability description
- The official "affected" field in the CVE record
- Any platform-specific details in the vulnerability

NVD Database Queries: For other products, the tool queries the National Vulnerability Database API to find matching CPE records.

Intelligent Ranking: The suggestions are sorted based on:

- Exact matches between the mentioned product name and CPE product name
- Similarity scores between the mentioned vendor and the CPE vendor
- Historical accuracy for similar vulnerabilities
- Special priority given to common platforms
- Selection Process: After ranking all possible matches, the system selects only the top 10 most relevant suggestions to display in the table, balancing comprehensiveness with usability.
