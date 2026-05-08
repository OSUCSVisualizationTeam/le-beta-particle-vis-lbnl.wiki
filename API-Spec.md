_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# API Spec

## Configuration Service
Centralized REST API for managing system parameters.

### `GET /config/{namespace}/{key}`
-   **Purpose:** Retrieve a specific configuration value.
-   **Example:** `GET /config/gui/default_colormap`
-   **Response:** `{"value": "viridis", "version": 12}`

### `PUT /config/{namespace}/{key}`
-   **Purpose:** Update a configuration value (triggers validation and Redis notification).
-   **Request:** `{"value": 1.5}`
-   **Response:** `{"status": "committed", "version": 13}`

## Model & Training Data Management
Internal API for the "Human-in-the-loop" workflow.

### classification_socket - `ipc:///tmp/EPCClassification.ipc`
- **Purpose:** Takes an input cluster JSON from the file_processing or frontend and stores it in the database.
- **Requests:** 
       Storage of Cluster:
       {"Model": str,
        "Clusters": list[
          {
           "data": np.ndarray,
           "hdu_id": int,
           "bounding_box": BoundingBox,
           "sigmaX": float,
           "sigmaY": float,
           "total_energy": float,
           "total_pixels": int,
           "fits_id": int,
           "classification": string
          }]

- **Response**
    Classification of Clusters:
    {"result": "success", 
               "classifications":
               list[{
                  "results": list[{
                                 "cluster_id": int,
                                 "model": str,
                                 "score": {
                                    "particle_type": str(ENUM),
                                    "confidence": float,
                                 }       
                       }],
                  "total": int,
                  "failed": int}
    {"result": "failure", "cluster_id": None, "error": str}

## Event Persistence Service
Internal ZMQ endpoints for cluster and fits file storage and retrieval.

### cluster_socket - `ipc:///tmp/EPCCluster.ipc`
- **Purpose:** Takes an input cluster JSON from the file_processing or frontend and stores it in the database.
- **Requests:** 
       Storage of Cluster:
       {"Action": "Storage",
        "data": np.ndarray,
        "hdu_id": int,
        "bounding_box": BoundingBox,
        "sigmaX": float,
        "sigmaY": float,
        "total_energy": float,
        "total_pixels": int,
        "fits_id": int,
        "classification": string}

       Retrieval of Cluster/s (Will take values for these and return clusters that match from database):
       {"Action": "Retrieval",
        "cluster_id": int, 
        "data": np.ndarray,
        "hdu_id": int,
        "date": {"start": datetime, "end": datetime},
        "bounding_box": BoundingBox,
        "sigmaX": float,
        "sigmaY": float,
        "total_energy": float,
        "total_pixels": int,
        "fits_id": int,
        "classification": string,
        "filename": string,
        "date": datetime}

       Classification of cluster:
       {"Action": "UpdateClassification",
        "cluster_id": int, 
        "classification": string}

- **Response**
    Storage of Cluster:
    {"result": "success", "cluster_id": int}
    {"result": "failure", "cluster_id": None, "error": str}

    Retrieval of Cluster:
    {"result": "success", "clusters": [Cluster objects]}
    {"result": "failure", "clusters": None, "error": str}

    Classification of Cluster:
    {"result": "success", "updated": int}
    {"result": "failure", "error": str}

### fits_socket - `ipc:///tmp/EPCFits.ipc`
- **Purpose:** Takes an input .fits JSON from the file_processing or frontend and stores it in the database.
- **Requests:** 
       Storage of fits:
       {"Action": "Storage",
        "filename": str,
        "date": datetime,
        "minimum": float,
        "maximum": float,
        "exposure_time": datetime}

       Retrieval of fits (Will take values for these and return fits details that match from database):
       {"Action": "Retrieval",
        "fits_id": int,
        "filename": str,
        "date": {"start": datetime, "end": datetime},
        "minimum": float,
        "maximum": float,
        "exposure_time": datetime}

       Retrieval of clusters (Will take values for these and return all clusters that are in the matched fits files):
       {"Action": Clusters",
        "fits_id": int,
        "filename": str,
        "date": {"start": datetime, "end": datetime},
        "minimum": float,
        "maximum": float,
        "exposure_time": datetime}

- **Response**
    Storage of fits:
    {"result": "success", "fits_id": int}
    {"result": "failure", "fits_id": None, "error": str}

    Retrieval of fits:
    {"result": "success", "fits": [fits objects]}
    {"result": "failure", "fits": None, "error": str}

    Retrieval of clusters from fits file:
    {"result": "success", "clusters": [Cluster objects]}
    {"result": "failure", "clusters": None, "error": str}

### command_socket - `ipc:///tmp/EPCCommand.ipc`
- **Purpose:** Takes input commands to start, stop, or kill the service.
- **Requests:** 
       Kill server: {"Command": "Kill"}

       Stop (pause) server: {"Command": "Stop"}

       Start (resume) server: {"Command": "Start"}

- **Response**
       Kill server: EPS Stops

       Stop (pause) server: {"Action": "Server stopped"}

       Start (resume) server: {"Action": "Server started"}
