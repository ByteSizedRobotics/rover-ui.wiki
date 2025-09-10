# API Reference

Table of Contents

- [Images `/api/images`](#images-apiimages)
- [Detections `/api/detections`](#detections-apidetections)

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

## Detections `/api/detections`

### Create Detection

`POST /api/detections`

Create a new detection associated with an image. Will return the ID of the created detection.

#### Request Parameters

- `image_id` (integer, required): The ID of the image to associate with the detection.
- `bbox` (array, required): The bounding box for the detection in the format [x_min, y_min, x_max, y_max].
- `confidence` (float, required): The confidence score for the detection.
- `area_score` (integer, optional): The area score for the detection.
- `depth_score` (integer, optional): The depth score for the detection.
- `false_positive` (boolean, optional): Whether the detection is a false positive.

#### Response

- `201 Created`: Detection successfully created. Returns the ID of the created detection.
  - Example Response Body:

    ```json
    {
        "detection_id": 1
    }
    ```

- `400 Bad Request`: Missing required fields or invalid data.
- `500 Internal Server Error`: An error occurred on the server.

#### Example Request

Example using `curl`:

```bash
curl -X POST http://localhost:5173/api/detections \
    -H "Content-Type: application/json" \
    -d '{
    "image_id": 1,
    "confidence": 0.92,
    "bbox": [100, 150, 200, 250]
    }'
```

#### Notes

- Ensure that the `image_id` provided exists in the database.
- The `bbox` should be an array of four numbers representing the coordinates of the bounding box.
- The `confidence` should be a float value between 0 and 1.
- Optional fields can be omitted if not applicable.
