# PavePredict – Pothole Detection Web Dashboard

PavePredict is an AI and IoT-based pothole detection project developed for the Shell Innovation Programme. It combines computer vision, motion sensing and smartphone geolocation to identify road defects and present detection records through a web-based monitoring interface.

This repository focuses on the web component and its integration with the Raspberry Pi detection device through Supabase. The project aims to support road condition monitoring and provide useful information for road maintenance planning.

## Key Features

- Browser-based GPS location tracking using a smartphone.
- Cloud-based storage for pothole detection records and captured images.
- Web dashboard for displaying detection images and associated event information.
- Integration with a Raspberry Pi running a YOLOv8n pothole detection model.
- Motion sensing using an ADXL345 accelerometer to support detection verification.
- Session-based association of location data with detection events.

## Technologies Used

| Component | Technology |
| --- | --- |
| Web interface | HTML, CSS, JavaScript |
| Location tracking | Browser Geolocation API |
| Cloud database | Supabase (PostgreSQL) |
| Image storage | Supabase Storage |
| Communication | HTTP/HTTPS, Supabase REST API, JSON |
| AI and image processing | Python, YOLOv8n, OpenCV |
| Edge processing | Raspberry Pi |
| Camera | ESP32-CAM (MJPEG stream) |
| Motion sensor | ADXL345 accelerometer |
| Web hosting | GitHub Pages (intended hosting platform) |

## System Architecture

```mermaid
flowchart TD
    Camera["ESP32-CAM"] -->|"MJPEG stream over Wi-Fi"| Pi["Raspberry Pi - YOLOv8n and OpenCV"]
    Sensor["ADXL345 Accelerometer"] -->|"Motion readings"| Pi
    Phone["Smartphone Geolocation"] -->|"HTTPS POST - GPS data"| Locations[("Supabase - phone_locations")]
    Locations -->|"Retrieve recent location"| Pi
    Pi -->|"Upload detection image"| Storage["Supabase Storage"]
    Pi -->|"Upload detection metadata"| Events[("Supabase - pothole_events")]
    Events -->|"Retrieve event records"| Web["PavePredict Web Dashboard"]
    Storage -->|"Retrieve images"| Web
```

The web dashboard and Raspberry Pi communicate indirectly through Supabase rather than requiring the dashboard to connect to the device's local IP address. The ESP32-CAM and Raspberry Pi communicate over a local network, such as a smartphone hotspot. The cloud-facing components require internet connectivity.

## How the System Communicates

### 1. Smartphone to Supabase

The location-tracking webpage uses the browser Geolocation API to obtain the smartphone's current coordinates. With location permission granted, the phone sends location updates to Supabase approximately every two seconds in the documented prototype.

The location data is sent using an HTTP POST request to the Supabase REST endpoint:

```text
POST /rest/v1/phone_locations
```

Example JSON payload (illustrative values):

```json
{
  "session_id": "demo-session",
  "latitude": 5.9804,
  "longitude": 116.0735,
  "accuracy_m": 10.0,
  "speed_mps": 4.2
}
```

The session identifier allows the detection device to associate its events with the corresponding smartphone location updates. Browser geolocation requires user permission and a secure context (HTTPS or localhost).

### 2. ESP32-CAM and ADXL345 to Raspberry Pi

The ESP32-CAM provides a live MJPEG video stream over Wi-Fi. The Raspberry Pi processes video frames using OpenCV and the YOLOv8n model to identify potential potholes.

The ADXL345 provides acceleration measurements that can support verification of road surface irregularities. This sensor measures acceleration, not gyroscope data.

### 3. Raspberry Pi to Supabase

When the detection device identifies a pothole, the documented integration design is to:

1. Obtain the latest suitable location record for the active session.
2. Capture and encode a detection image.
3. Upload the image to Supabase Storage.
4. Insert a detection event into the `pothole_events` table, including the detection timestamp, confidence, location and image reference.

The database and storage layer acts as the communication bridge between the detection hardware and the website.

### 4. Supabase to Web Dashboard

The dashboard retrieves pothole event records from Supabase and uses the stored image reference to display the corresponding detection image. The documented dashboard design periodically refreshes its event gallery so that new records can appear without manually reloading the entire page.

The dashboard can be hosted as a static website, allowing users to view detection records without being connected to the same local Wi-Fi network as the Raspberry Pi, provided the cloud access policies permit it.

## Database Overview

The following fields describe the documented integration contract. Check the current Supabase schema before deploying or modifying the application.

### `phone_locations`

| Field | Description |
| --- | --- |
| `session_id` | Identifier linking location updates to a detection session |
| `latitude` | GPS latitude |
| `longitude` | GPS longitude |
| `accuracy_m` | Estimated location accuracy in metres |
| `speed_mps` | Travel speed in metres per second, when available |
| `created_at` | Location record timestamp |

### `pothole_events`

| Field | Description |
| --- | --- |
| `event_id` | Unique detection event identifier |
| `session_id` | Associated detection session |
| `status` | Detection or verification status |
| `detected_at` | Detection timestamp |
| `confidence` | Model confidence score |
| `latitude`, `longitude` | Associated GPS coordinates |
| `location_accuracy_m` | Estimated GPS accuracy |
| `image_url` | Reference to the captured detection image |
| `model_name` | AI model used for detection |

Supabase Storage holds captured images separately from the event metadata.

## Getting Started

1. Clone this web repository.
2. Configure the web application with the Supabase project URL and its browser-safe publishable (or legacy anon) key. Use the configuration mechanism in the source files.
3. Ensure the required database tables, storage bucket and access policies are configured in Supabase.
4. Start the Raspberry Pi detection application separately and configure it to use the correct camera stream and Supabase project.
5. Open the location-tracking webpage over HTTPS, allow location access and ensure the smartphone and detection device use the same session identifier.
6. Open the web dashboard to view available detection records.

For static hosting, publish the web files through GitHub Pages or another HTTPS-enabled static hosting service.

## Security and Privacy

- Never commit a Supabase secret or service-role key, Wi-Fi password or other private credentials to this repository.
- Configure Row Level Security (RLS) and storage policies to limit access to authorised operations. A publishable or anon key is not an access-control mechanism on its own.
- Restrict precise GPS records and captured images to authorised users where possible. For a public demonstration, use sanitised or sample data instead of exposing private routes or identifiable road users.
- Obtain location permission before collecting smartphone GPS data.

## My Contribution

I assisted students with the development of PavePredict for the Shell Innovation Programme, focusing on the integration of software, AI-based pothole detection, IoT hardware and cloud-connected web monitoring.

## Project Note

PavePredict is a prototype intended for demonstration and exploration of AI-assisted road monitoring, not a certified road inspection system. This README describes the documented integration design; actual deployment settings, schema details and feature availability may vary with the current implementation.
