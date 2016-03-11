Features for future minor releases:

 * [x] Implement DICOM service activation/deactivation
 * [ ] Implement Web UI plugin information: `/webui`
 * [x] Provide TypeScript typings
 * Other Dicoogle settings: 
    - [x] Transfer Options: `/management/settings/transfer`
    - [ ] DICOM Query/Retrieve (set): `/management/settings/dicom/query`
    - [ ] DICOM Storage (set): `/management/settings/dicom/storage`
    - [x] AETitle: `/management/settings/dicom`
    - [ ] Remote DICOM Storage Servers: `/management/settings/storage/dicom`

Features for future major releases:

 * [ ] Standardize Dicoogle error type
 * [ ] Allow generic data in `request` to be passed as the request body
 * [ ] Categorize methods into namespaces. _(under review)_
 * [ ] Improve authentication handling: auto-login? session expiration handlers?