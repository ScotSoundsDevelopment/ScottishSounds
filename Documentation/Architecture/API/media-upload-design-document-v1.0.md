
### Purpose
This workflows is to allow volunteer Scottish Speakers to upload video recordings associated with enunciation of a word to become part of the exercise collection for the Scottish Sounds platform. Uploads will be possible by speakers that receive the link.

### Request Flow

1. The speaker visits the upload link where they are met with the upload form
2. The form sends the word to the API. The API creates a Cosmos entry setting its status to `uploading`
3. The API generates a SAS upload URL for one blob and returns it to the form
4. The browser uploads the video directly to Blob Storage with that URL
5. The form sends an upload confirmation to the API once the upload is completed. The API checks the blob exists and sets the relative entry's status to `submitted`.

###### User flow diagram
![[mermaid-diagram-2026-12-15-162844.png]]
###### Sequence diagram
![[mermaid-diagram-2026-12-15-162955.png]]

### API Routes

##### POST /api/v1/media/upload
* Request: {word, contributorEmail}. Validate it is not an empty string, trim and cap its length to 255 characters.
* Generate blobName avoiding using the user input
* Generate SAS URL
* Create Cosmos item `{id, title: word, blobName, status: "uploading", contributorEmail}` 
* Response: `201 {id, uploadUrl}`
##### POST /api/v1/media/upload/:id/confirm
* Look up the item at id, Check blob exists in storage
* Set `status` to `submitted`. Return 404 or 409 if item or blob are missing.

### Data (Cosmos item)

`id, title, blobName, status, contributorEmail`

### Security considerations
* Opted for using User delegation SAS: the API signs with a key from Entra, using a Managed Identity on the App Service or `DefaultAzureCredential` locally. No account key or connection string used.
* Scope: SAS URL for one blob, create and write only, HTTPS only, expiry set to about 20 minutes.
* Server-chosen blob name: the user shouldn't pick the file name or loaction.
* Container set to private: only readable using a read SAS. Storage CORS must allow `PUT` and `x-ms-blob-type` as header from the site origin.
* Role: Identities set as Storage Blob Data Contributor for the managed identity and developers accounts.

### Frontend: UploadForm component
This component contains the `word` text input, `contributorEmail` and consent declaration check box and a file picker with `accept="video/mp4"` and a submit button.

##### On Submit
1. `POST /api/v1/media/upload` and read res `id` and `uploadUrl`
2. `PUT` the file to `uploadUrl` with headers `x-ms-blob-type: BlockBlob` and `Content-Type: video/mp4`
3. `POST /api/v1/media/upload/:id/confirm`
4. Show a success message or error if any step fails


