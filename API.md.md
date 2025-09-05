# API Reference

Table of Contents

- [Potholes `/api/potholes`](#potholes-apipotholes)

## Potholes `/api/potholes`

### Create Pothole Report

`POST /api/potholes`

Create a new pothole report with image upload. Image currently saved at `/uploads` directory.

#### Request Parameters

- `image` (file, required): The image file of the pothole.
- `pathId` (integer, required): The ID of the path where the pothole is located.
- `latitude` (float, required): The latitude of the pothole location.
- `longitude` (float, required): The longitude of the pothole location.
- `severity` (integer, required): The severity level of the pothole (1-5).

#### Example Request

Example using `curl`:

```bash
curl -X POST http://localhost:5173/api/potholes \
    -F "image=@/home/syeadz/Downloads/cat.jpeg" \
    -F "pathId=1" \
    -F "latitude=45.4215" \
    -F "longitude=-75.6972" \
    -F "severity=2"
```

#### Notes

There is currently an issue with cross-site form submissions. It has been turned off for now, but would be required for production.
