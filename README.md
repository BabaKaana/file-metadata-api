# File Metadata Microservice

A simple API service that analyzes uploaded files and returns their metadata.

## API Endpoint

**POST** `/api/fileanalyse`

Upload a file to receive its name, type, and size in bytes.

### Request

-   **Content-Type:** `multipart/form-data`
-   **Body:** Must include a file upload field with the name `upfile`.

### Response

Returns a JSON object containing the file's metadata.

```json
{
    "name": "example.txt",
    "type": "text/plain",
    "size": 1234
}
```

### Error Response

If no file is uploaded, the API returns an error:

```json
{
    "error": "No file uploaded"
}
```

## How to Use

1.  Ensure your HTML form uses `enctype="multipart/form-data"` and has an input with `name="upfile"`.
2.  Send a **POST** request to `/api/fileanalyse` with the file attached in the `upfile` field.
3.  The service will respond with the file's original name, MIME type, and size in bytes.

## Built With

-   Node.js
-   Express.js
-   Multer middleware for file handling