# Release Task List

- [ ] **Triage All Issues**
  - [ ] Manual review and correction of all issues
  - [ ] Automated triage of all issues
  - [ ] Review and validation of updates encoding for update records
  - [ ] Add labels to issues
  - [ ] Approve, deny, hold for processing, or request curator reviews
  - [ ] Assign issues to the correct project column

- [ ] **Release Candidates Identified**
  - [ ] Conduct secondary review of all issues
  - [ ] Extract release metadata for all issues in Ready for Sign-off/Metadata QA project column
  - [ ] Run pre-release tests on extracted metadata
  - [ ] Update issues based on pre-release tests
    - [ ] Correct issue metadata
    - [ ] Add any necessary comments
    - [ ] Update column assignment in project
    - [ ] Close duplicate record issues
  - [ ] Re-extract metadata once all issues have been updated/corrected

- [ ] **Create Records**
  - [ ] Run post-creation tests on records
    - [ ] New records
      - [ ] Check JSON integrity
      - [ ] Check for duplicate values
      - [ ] Check for leading/trailing spaces
      - [ ] Check for unprintable characters
      - [ ] Check for in-release duplicates
      - [ ] Check for production duplicates
      - [ ] Check for duplicate external IDs
      - [ ] Check for IDs on production
      - [ ] Perform bulk create in validation mode
    - [ ] Update records
      - [ ] Check JSON integrity
      - [ ] Check for duplicate values
      - [ ] Check for leading/trailing spaces
      - [ ] Check for unprintable characters
      - [ ] Perform bulk update in validation mode
  - [ ] Update issues based on post-creation tests
    - [ ] Correct issue metadata
    - [ ] Add any necessary comments
    - [ ] Update column assignment in project
    - [ ] Close duplicate record issues
  - [ ] Re-extract metadata once all issues have been updated/corrected
  - [ ] Create records with re-extracted/updated metadata

- [ ] **Pre-release prep**
  - [ ] Create milestone and add all release issues to milestone
  - [ ] Commit records to `ror-updates` release branch
  - [ ] Create and validate relationships file
  - [ ] Commit relationships file to `ror-updates` release branch

- [ ] **Pre-Release Actions**
  - [ ] Validate without relationships
  - [ ] Create relationships
  - [ ] Update labels in related records
  - [ ] Update addresses
  - [ ] Update last modified (set to release date)
  - [ ] Validate files with relationships

- [ ] **Release Notes**
  - [ ] Create release notes
    - [ ] Add as draft pre-publication

- [ ] **Publish Release**
  - [ ] Follow release instructions in `ror-records`
  - [ ] Merge `ror-updates` release branch to main
  - [ ] Publish release notes

- [ ] **Post-Release**
  - [ ] Update release issues with ROR IDs and close
  - [ ] Move to Done (Released on Production) project column
  - [ ] Close milestone

# Overview: Description of tasks

The following are the steps required to process issues and prepare them for release, including triage, metadata extraction, tests, record creation, and pre and post release activities.

# Triage All Issues

## Manual Review and Correction of All Issues

Metadata in each issue should be reviewed and corrected to conform with ROR’s [metadata policies](https://github.com/ror-community/ror-updates/wiki/ROR-Metadata-Policies) and issue formatting. All metadata in issues is user submitted and may be partial, incorrect, or otherwise in need of refinement. 

Metadata from issues is extracted programmatically to create new and updated records. Although the metadata undergoes additional review at time of extraction, having it correctly represented in the issues in initial triage is important to reduce the time and overall work needed to prepare the release.

### Triaging New Records


#### Formatting

Remove any extraneous text from the issue that is populated as a result of the form submission. Update any repeating fields to separate their values with semicolons vs. other forms of punctuation. For example, if a new record request has three aliases submitted, they should be represented in the aliases field as follows: 

        alias_1; alias_2; alias_3

All name values should additionally be appended with an asterisk and the name of their language or the ISO 639-1 language code for each instance of a name. Refer to the [LOC standard](https://www.loc.gov/standards/iso639-2/php/English_list.php) for identifying language codes. For example, if a record had both a Spanish and Japanese label, it would be represented in the labels field as follows: 

        Spanish_label*es; Japanese_label*Japanese

Prefer use of the language code over language name. Language names have to be mapped to their language codes programatically on the basis of an exact name match, and so can create errors in release prep if tagged incorrectly (e.g. where a typo is made in the language name, such as `Ukranian` vs. the correct `Ukrainian`). 


#### Name
Verify that the organization name provided in the `name` field corresponds to that for the organization and tag the corresponding language on the name. Refer to the [LOC standard](https://www.loc.gov/standards/iso639-2/php/English_list.php) for identifying language codes. This can be determined by checking the organization's site for title information or the name included in the copyright statement. Except where otherwise indicated in the request, assign to the name value the name in the language used by the organization on their site. If the name used by the organization is rendered in a non-Latin character script, add the non-Latin character value as a label in the request. If any other names appear on the organization's site outside the title or copyright sections, add these to the aliases field. 

Company names are additionally appended with their country name in parentheses to disambiguate national-level manifestations, e.g.: 

`Company Name (United States)`

If record is for the headquarters, additionally include the form without the country in the labels.

#### Status

All issues/records have the status active, unless otherwise indicated in the request. If a request indicates that is for an inactive organization or you are otherwise creating, add an additional status field to the issue with the corresponding inactive status, e.g.: 

`Status: inactive`


#### Website

Verify that the organization's site resolves and the value provided is for the organization. Do not include links where the the provided value is for another organization, but in some way references the one submitted in the request. 

#### Domain

Verify that any domain values provided occur on the organization's site. If no domain value was provided, determine if one can be inferred from the link or the organization's site. The domain should generally be referenced in the email address for the organization, but note that if the organization is hosted on a sub-domain page, the email address domain may be that for the parent-level page. Do not assign these value to the organization if their site is hosted on a sub-domain page.


#### Link to publications

Verify that the links provided resolve and demonstrate use of the organization's name in affiliation usage or funding acknowledgements


#### Organization type

Verify that the type provided is correct for the organization. Refer to the types section of ROR's [metadata policies](https://github.com/ror-community/ror-updates/wiki/ROR-Metadata-Policies#types) and the [Guidance for evaluating common organization types](https://github.com/ror-community/ror-updates/wiki/Curator-Evaluation-Workflow:-New-Records#guidance-for-evaluating-common-organization-types) if any clarification is needed.

#### Wikipedia page

Verify that the Wikipedia page is that for the organization. Prefer the page in the language used by the organization, unless another page is more detailed or complete. Use the standard site vs. mobile page. Remove the Wikipedia link if the provided page is a sub-heading or section of another page.

#### External Identifiers

Verify that all external identifiers provided belong to the organization by checking their corresponding site or API entries: 

- Wikidata: https://wikidata.org
- ISNI: https://isni.oclc.org
- Funder ID: https://api.crossref.org/funders/{funder_id}  

Remove any URL formatting from the identifiers. For ISNI identifiers, format as four digits/characters, separated by an individual space, e.g. `0000 0005 1090 3649
`

#### Aliases, labels, and acronyms

Verify that the aliases, labels, and acronyms provided occur on the organization's site or are included in affiliation usage. Pay attention to the assignment of name values in the request and reassign to the correct fields as needed. Add languages for all. Refer to the [LOC standard](https://www.loc.gov/standards/iso639-2/php/English_list.php) for identifying language codes. 

#### Relationships

Relationships should be represented in the relationships field using the following pattern: ror_id (relationship_type). There is no need to separate repeating instances of the relationships with semicolons, but each must be followed by the relationship type value in order to be extracted. For example, record for which three relationships needed to be added would be coded in the relationships field as follows:

        https://ror.org/000000001 (parent) https://ror.org/000000002 (child) https://ror.org/000000003 (related)

For assigning the correct relationship type, refer to the [relationship types](https://github.com/ror-community/ror-updates/wiki/ROR-Metadata-Policies#relationship-types) section of ROR metadata polcies

Where names of organizations are used instead of their ROR IDs, search and determine whether the organization exists in ROR. If the organization does not exist in ROR and appears to be otherwise in scope, create a new record request for the missing organization. Tag the relationship with the issue number in either the new record request or original issue referencing the relationships, e.g.:

`#12345 (child)`

Note the relationship between the new records in your personal notes document for the release. 

#### City and Country

Verify that the city and country indicated in the request are correct for the organization. Check that the locations indicated are used on the organization's site or in other authoritative sources.

#### Geonames

The Geonames ID will typically not be provided in the request and needs to be returned using the automated triage process or by searching the [Geonames site](https://geonames.org). If a values is provided, confirm that it corresponds to the value indicated in the request.

#### Year established

Confirm via the organization's site.

#### How will a ROR ID for this organization be used? and Other information about this request

Review these fields for any comments that may impact the metadata or curation of the request.


### Triaging Update Records

#### Formatting

Remove any extraneous text from the issue that is populated as a result of the form submission.

#### Name and ROR ID

Verify that the ROR ID provided is for the organization indicated in the request. The name value may differ from the `ror_display` value, but so long as it is otherwise correct for the organization, this does not need to be changed.

#### Which part of the record needs to be changed?

Review for a general framing in triaging the update. These values do not need to be changed, unless so inaccurate or unclear that they impede understanding of the request.

#### Which part of the record needs to be changed?

Begin by carefully reviewing the request and comparing them to the existing record to identify the specific changes requested. Next, consider whether any additional metadata might need updating as a consequence of the request. For example, changing an organization's name might also require updating its acronyms, aliases, or labels. Similarly, a request to update only the URL might reveal that the organization name is also out of date.  Throughout this process, refer to ROR's [metadata polices](https://github.com/ror-community/ror-updates/wiki/ROR-Metadata-Policies) to ensure all changes align with them. 

Identify if any of the requested changes that are inconsistent with ROR's curation policies and flag them in a comment. The most common example of this for updates are requests to remove "unofficial names" from a record. ROR faciliates the matching of variant names to their primary or official forms by inclusion of aliases on its records, so these should not be removed. If requested, explain this to the requestor in a comment and link to our [blog post on name metadata](https://ror.org/blog/2022-08-31-name-metadata-in-ror/).

Additionally assess whether the proposed changes could impact other records. If other records are affected, file new issues to reflect these changes.


### Encoding updates

Updates to records are encoded with a special syntax that describes the changes. This encoding is generated by the automated triaging, but must be validated by the curation lead and can alternately be supplied by them alone. This encoding begins with an "Update:" field, changes to specified fields separated by vertical bars (|), and terminated with a "$". Each change has one of three possible types that can be combined with a value: add, delete, and replace, followed by the name of the field as it exists in the schema, two equals signs ("=="), and then the value to be changed.

"Add" and "delete" will add or delete the corresponding values from a repeating field, while "replace" will replace whatever data exists in a field with that being supplied. "Replace" should be used to update non-repeating fields or to wipe all data in a repeating field and replace it with the values being supplied.

An additional type, delete_field can be appended to a field to remove all data in the field (i.e. render it empty).

When adding or deleting name values, they must be appended with an asterisk and the ISO 639-1 language code for each instance. Refer to the [LOC standard](https://www.loc.gov/standards/iso639-2/php/code_list.php) when assigning.

Fields are categorized as either non-repeating or repeating. Non-repeating fields can only be replaced:
- Non-repeating fields: 'status', 'established', 'grid.preferred', 'isni.preferred',  'wikidata.preferred',
- Repeating fields:  'acronym', 'alias', 'label', 'ror_display', 'types', 'domains', 'geonames', 'fundref.all', 'fundref.preferred', 'grid.all',  'isni.all',  'wikidata.all', 'website', 'wikipedia'

Updates to fields not included in this above list will be ignored on extraction.

Special considerations apply when making changes to certain fields:

1. ror_display: If changed, update both the ror_display and the record's labels. Add the original name as an alias, as appropriate.
2. locations: Encode and location changes using geonames.replace=={Geonames ID}.
3. external IDs: Add to both preferred and all fields if not existing; add to all field if existing; replace preferred and add to all if asserting a new preferred value.

Example:
If we wanted to change an organization's name, delete an alias, remove the Wikipedia URL, add a label, and add a new preferred ISNI, it would be coded as follows:
```Update: ror_display.replace==New Name*en | label.delete==Old Name*en | alias.add==Old Name*en | label.add==New Name*en | isni.preferred.replace==ISNI_ID | isni.all.add==ISNI_ID | wikipedia.delete_field$```

## Automated Triage of All Issues

## Review and Validation of Updates Encoding for Update Records


## Add Labels to Issues


## Approve, Deny, Hold for Processing, or Request Curator Reviews


## Assign Issues to the Correct Project Column


# Release Candidates Identified

## Conduct Secondary Review of All Issues


## Extract Release Metadata for All Issues in Ready for Sign-off/Metadata QA Project Column


## Run Pre-Release Tests on Extracted Metadata


## Update Issues Based on Pre-Release Tests


### Correct Issue Metadata


### Add Any Necessary Comments


### Update Column Assignment in Project


### Close Duplicate Record Issues


## Re-Extract Metadata Once All Issues Have Been Updated/Corrected


# Create Records


## Run Post-Creation Tests on Records


### New Records
Test new records for:
- JSON integrity
- Duplicate values
- Leading/trailing spaces
- Unprintable characters
- In-release duplicates
- Production duplicates
- Duplicate external IDs
- IDs already in production
- Perform bulk creation in validation mode to ensure everything is correctly set up.

### Update Records
For records that have been updated, check:
- JSON integrity
- Duplicate values
- Leading/trailing spaces
- Unprintable characters
- Perform bulk updates in validation mode to verify changes are correctly applied.

## Update Issues Based on Post-Creation Tests


### Correct Issue Metadata


### Add Any Necessary Comments


### Update Column Assignment in Project


### Close Duplicate Record Issues


## Re-Extract Metadata Once All Issues Have Been Updated/Corrected


## Create Records with Re-Extracted/Updated Metadata


# Pre-release prep

## Create Milestone and Add All Release Issues to Milestone


## Commit Records to `ror-updates` Release Branch


## Create and Validate Relationships File


## Commit Relationships File to `ror-updates` Release Branch


## Pre-Release Actions


### Validate Without Relationships


### Create Relationships


### Update Labels in Related Records


### Update Addresses


### Update Last Modified (Set to Release Date)


### Validate Files with Relationships


## Create Release Notes


### Add as Draft Pre-Publication

