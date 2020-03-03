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

svelte =A> preload =B> main =C> controller =D> model =E> file =F> (Then work your way back out)
### transformation A looks like (in .svelte file)
MainAPI.myFunction().then(result => javascript_to_put_in_html)

### transformation B looks like (in preload.js)
const {contextBridge, ipcRenderer} = require('electron')
`contextBridge.exposeInMainWorld('MainAPI', {`
  `myFunction() {`
    `return new Promise((resolve, _reject) => {`
      `ipcRenderer.once('here is the data', `
      `(_event, result) => resolve(result));`
      `ipcRenderer.send('please get data', {});`
    `}`
  `}`
`})`

### transformation C looks like (in main.js)
ipcMain.on('please get data', (event, _data) => {
  Controller
    .functionToGetData()
    .then(result => event.reply('here is the data', result));

## Updating Info from form
1. on form submission, OrgInfo.svelte runs save()
2. save() (OrgInfo.svelte) askes MainAPI to run saveContactInfo(contactFormData) (preload.js)
3. saveContactInfo(data) returns new promise, waiting for event reply 'contact info saved', sending message 'save contact info'
4. event 'save contact info' asks aRecordController to run updateARecord(data) (a_record_controller)
5. updateARecord(hash) asks ARecord to readARecord()
6. readARecord() (a_record.js) asks findMostRecentARecord() for the most recent record
7. readARecord() reads file
8. readARecord() returns file contents
9. updateARecord(data) then changes each property of the file hash, for each property of the data hash.
10. updataARecord(data) asks ARecord to saveARecord(data)
11. saveARecord(data) JSON.stringifies the data
12. saveArecord(data) writes a new file, with the current time in the file name (to combat JSON caching)
13. saveARecord(data) returns the record as JSON (not used)
14. updateARecord(data) returns the data
15. event 'save contact info' replies 'contact info saved'
16. saveContactInfo resolves