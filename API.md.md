# API Reference

Table of Contents

- [Images `/api/images`](#images-apiimages)

## Images `/api/images`

### Create Image

`POST /api/images`

Create a new image with upload. Image currently saved at `/uploads` directory. Will return the ID of the created image.

#### Request Parameters

- `image` (file, required): The image file to upload.

#### Response

- `201 Created`: Image successfully created. Returns the ID of the created image.
  - Example Response Body:

    ```json
    {
        "image_id": 1
    }
    }
    ```

- `400 Bad Request`: Missing required fields.
- `500 Internal Server Error`: An error occurred on the server.

#### Example Request

Example using `curl`:

```bash
curl -X POST http://localhost:5173/api/images \
    -F "image=@/home/syeadz/Downloads/cat.jpeg"
```

#### Notes

There is currently an issue with cross-site form submissions. It has been turned off for now, but would be required for production.
