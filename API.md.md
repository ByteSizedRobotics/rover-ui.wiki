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

### Update Detection Scores

`PATCH /api/detections/[id]`

Update the area score and/or depth score for a specific detection.

#### Request Parameters

- `areaScore` (integer, optional): The updated area score for the detection.
- `depthScore` (integer, optional): The updated depth score for the detection.

#### Response

- `200 OK`: Detection scores successfully updated.
  - Example Response Body:

    ```json
    {
        "id": 1,
        "imageId": 1,
        "bbox": "(100,150,200,250)",
        "confidence": 0.92,
        "areaScore": 85,
        "depthScore": 90,
        "falsePositive": false,
    }
    ```

- `400 Bad Request`: Missing required fields or invalid data.
- `404 Not Found`: Detection not found.
- `500 Internal Server Error`: An error occurred on the server.

#### Example Request

Example using `curl`:

```bash
curl -X PATCH http://localhost:5173/api/detections/1 \
    -H "Content-Type: application/json" \
    -d '{
        "areaScore": 85,
        "depthScore": 90,

        "falsePositive": 1
    }'
```

#### Notes

- Ensure that the detection ID provided in the URL exists in the database.
- The `areaScore` and `depthScore` should be integer values between 0 and 100.
- `falsePositive` should be an integer value of either 0 (false) or 1 (true).
- You can update as many valid fields as you want in a single request.
- It's not possible to update other fields (like `imageId`, `confidence`, or `bbox`) using this endpoint.
