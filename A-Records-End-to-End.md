# User Stories

## User's experience (updating info):
1. See A-Record info populate the OrgInfo form
2. Add information to the form
3. Hit "Submit"

## User's experience (exporting info):
1. Preview information on export page
2. Hit "Export"
3. See formatted file

# Pipelines
## Populating Info into form
1. OrgInfo.svelte asks MainAPI (via preload.js) to run getContactInfo()
2. getContactInfo() (preload.js) asks MainAPI (main.js) to expose in Main World a new promise, delivering contact info
3. event 'get contact info' (main.js) asks aRecordController for createFormDataObj()
4. createFormDataObj() (a_record_controller.js) asks a_record.js to readARecord()
5. readARecord() asks findMostRecentARecord() for the most recent record
6. readARecord() reads file
7. readARecord() returns file contents
8. createFormDataObj() returns hash with only the important information (might be unnecessary?)
9. 'get contact info' replies to event with 'contact info delivered' and hash
10. getContactInfo() resolves promise with contactInfo
11. OrgInfo.svelte assigns the result ^ to local variable contactFormData
11. 

