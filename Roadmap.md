Features for future minor releases:

 * [ ] Implement Web UI plugin information: `/webui`
 * [ ] Obtain URLs to image previews: `/dic2png`
 * Other Dicoogle settings:
    - [x] DICOM Query/Retrieve (set port,autostart): `/management/settings/dicom/query`
    - [x] DICOM Storage (set port,autostart): `/management/settings/dicom/storage`
    - [ ] Remote DICOM Storage Servers: `/management/settings/storage/dicom`

Features for future major releases:

 * [ ] Standardize Dicoogle error type
 * [x] Allow generic data in `request` to be passed as the request body
 * Categorize methods into namespaces.
     * [x] DICOM Storage (`storage`)
     * [x] DICOM Query/Retrieve (`queryRetrieve`)
     * [x] Tasks (`tasks`)
     * [ ] Others under review
 * [ ] Improve authentication handling: auto-login? session expiration handlers?