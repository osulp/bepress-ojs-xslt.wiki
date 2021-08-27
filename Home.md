This project originated with Oregon State University's migration of the Oregon Library Association Quarterly journal from Bepress Digital Commons to Open Journal Systems version 3.1.4 in late 2019/early 2020. 

The overview of the workflow is as follows:

- Export metadata from Digital Commons to spreadsheet format
- Clean and enhance spreadsheet metadata
- Convert from spreadsheet format to flat XML with Python script
- Convert from flat XML to OJS Native XML with XSLT
- Import XML to OJS using the Native XML Plugin
- Fetch article galley files remotely from Digital Commons 
- Upload issue galley files manually post-import

![workflow chart showing journal content moving from Digital Commons to OJS](https://github.com/osulp/bepress-ojs-xslt/blob/main/assets/bepress_to_ojs_workflow.png)

View the [metadata mapping](https://github.com/osulp/bepress-ojs-xslt/wiki/Metadata-Mapping) from Digital Commons to OJS for details.