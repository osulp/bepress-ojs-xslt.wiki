### Metadata Mapping

This table shows the fields included in the original use case's metadata export from Digital Commons and the destination OJS 3.1 fields to which they are mapped. Objects with document type “full_issue” became OJS Issues, and all other document types were migrated as OJS Submissions. See the example metadata in the CSV, `bepress_metadata_sample.csv`.

| Bepress Field | OJS XPath - Submissions |	OJS XPath - Issues | Notes |
| ----- | ----- | ----- | ----- |
| title | //article/title | //issue/issue_identification/title | |
| keywords | //article/keywords | //issue/description | XSLT expects comma delimiter |
| disciplines | //article/disciplines | //issue/description | XSLT expects semicolon delimiter |
| document_type | //article/@section_ref | _na_ | a specified document_type designates an OJS Issue; this can be updated in the local_data.xml file |
| doi | //article/id[@type="doi"] | //issue/id[@type="doi"] | OJS DOI Plugin must be enabled before importing, otherwise DOI is not saved upon import | 
| volnum | _na_ | //issue/issue_identification/volume | OJS requires an integer | 
| issnum | _na_	| //issue/issue_identification/number | | 
| fpage | //article/pages | _na_ | concatenated with `lpage` value |
| lpage | //article/pages | _na_ | concatenated with `fpage` value |
| distribution_license	| //article/licenseUrl | _na_ | must be a URL with no additional text |
| abstract | //article/abstract | //issue/description | if abstract text has HTML then see Added Fields below |
| comments | _na_ | _na_ | unpredictable values; field was used for author bios in original dataset, see Added Fields below |
| fulltext_url | //article/submission_file/href/@src | _na_ | field included but blank in original dataset - values added during cleanup |
| peer_reviewed	| _na_ | _na_ | no appropriate mapping destination |
| publication_date | //article/@date_published | //issue/date_published //issue/issue_identification/year | REQUIRED for all records; OJS requires YYYY-MM-DD format |
| rights | //article/copyrightYear //article/copyrightHolder | _na_ | XSLT expects "© YYYY Name" pattern |
| license_statement | _na_ | _na_ | field included but blank in original dataset |
| filename | _na_ | _na_ |  |
| erratum | _na_ | _na_ | no appropriate mapping destination |	
| publisher | _na_ | _na_ | no appropriate mapping destination; data is included in OJS journal configuration |	
| issn | _na_ | _na_ | no appropriate mapping destination; data is included in OJS journal configuration |
| journal_id | _na_ | _na_ | no appropriate mapping destination; data is included in OJS journal configuration |	
| author1_fname | //article/authors/author/givenname | _na_ | applies to additional author numbers (author2_fname, author3_fname, etc.); all included authors must have fname |
| author1_mname	| //article/authors/author/givenname | _na_ | concatenated with `_fname`; applies to additional author numbers |
| author1_lname | //article/authors/author/familyname	| _na_ | applies to additional author numbers; all included authors must have lname |
| author1_suffix | _na_ | _na_ | no appropriate mapping destination |	
| author1_email | //article/authors/author/email | _na_ | applies to additional author numbers |
| author1_institution | //article/authors/author/affiliation | _na_ | applies to additional author numbers; all included authors must have institution |
| calc_url | //article/id[@type="public"] | _na_ | XSLT parses URL for substring after the {journal_id} and replaces `/` with `_`; the result is used in new URL path |
| context_key | _na_ | _na_ | Digital Commons system field |
| issue	| _na_ | //issue/id[@type="public"] | XSLT parses for issue ID from field value. expected format is `{journal_id}/{vol#}/{iss#}`. field is also used to group issue contents and name output files |
| ctmtime | _na_ | _na_ | Digital Commons system field |

#### General Notes 

Because there are not many descriptive metadata elements available for Issues in OJS, multiple Bepress fields are compiled into the OJS `issue/description` element. For ease of reading, HTML markup is used to add headings and whitespace.  

### Added Fields

The following fields should or may be added to the exported data, and are included in the XSLT. See the example metadata in `bepress_metadata_sample.csv`.

- __abstract_cdata__: Use to preserve HTML markup in abstract text. Maps to `article/abstract` or `issue/description`. Optional; XSLT will use the abstract field if abstract_cdata is not present, but ignore abstract if abstract_cdata is present. For values in the abstract_cdata field, concatenate the string `<![CDATA[` + text of abstract field + the string `]]>`. 
    - Google Sheets formula: `=IF(NOT(K2=""),CONCATENATE("<![CDATA[",K2,"]]>"),"")` where K is the "abstract" column 
- __author1_bio, author2_bio, etc__: Use for biographical information associated with respective authors. Maps to `article/authors/author/biography`. Optional. In original project dataset, this information was found in the comments field and cut/pasted to an authorX_bio column. 
- __author1_bio_cdata, author2_bio_cdata, etc__: If HTML markup is present in the `author1_bio` field text, use `author1_bio_cdata` etc. as in `abstract_cdata` above. Optional.

### Omitted Fields

The following fields are listed in Bepress' [Digital Commons documentation](https://bepress.com/reference_guide_dc/batch-upload-export-revise/) as "Common Fields for Batch Upload and Revise," but were not included in the original project's exported data. Lacking sample data, these have not been mapped to the OJS Native XML Schema. 

* author1_is_corporate
* acknowledgments
* create_openurl
* custom_citation
* degree_name
* degree_type
* department
* embargo_date 
* identifier
* latitude
* longitude
* multimedia_url
* multimedia_format
* season
* subject_area
