# Prism Connect Device API

The Prism Connect Device API provides a standard interface to allow instruments / devices to connect to the Prism cloud service via HTTP GET/POST requests over HTTPS.

# Versioning

The Prism Connect Device API adheres to the [SemVer](http://semver.org/) standard to provide stability to clients integrating with the API.

All urls in the Prism Connect Device API include the API major version. The base of all urls of version 1 of the API is `https://connect.prism.com/v1/`.

The major version number will be incremented after backward incompatible changes are introduced to the API. A deprecation period will be provided to allow clients to transition from old versions of the API to newer ones.

# Authentication

To authenticate to the API, your API key must be included in the HTTP Authorization header. The key should be prefixed by the string literal `Token`, with whitespace separating the two strings. Only access via HTTPS is allowed.

For example:

```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/"
```

Where `<key>` is to be replaced with your API key. Requests that fail to authenticate will receive a HTTP 401 Unauthorized response.

Keep your key private!

# Errors

The Prism API uses the following [HTTP standard](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) error response status codes:

| Status Code | Meaning |
|------------|---------|
| 400        | Bad Request -- The request was invalid or cannot be otherwise served. An accompanying error message will explain further |
| 401        | Unauthorized -- Your API key is wrong |
| 403        | Forbidden -- The request is understood, but it has been refused or access is not allowed. | 
| 404        | Not Found -- The URI requested resource does not exist. | 
| 500        | Internal Server Error -- Something is wrong with our stack. Please try again later. |
| 504        | Gateway Timeout -- Something is wrong with our stack. Please try again later. |

The body of all 4** error responses will be a JSON dictionary describing the error. For example, the body of a 403 Forbidden error response might be:

```json
{
    "error_status_code": 403,
    "error_messages": [
        "you do not have permission to access the requested resource"
    ]
}
```

The body of 5** error responses will vary and should not be relied on to match any given format.

# Sections of the API

The API is broken down into two classes of endpoints.

| Base URL      | Description | Details |
|---------------|-------------| ------- |
| `/`           | API Root | [API Root](#api-root) |
| `/accounts/`  | Object API | [Objects](#object-api) |

# API Root

Accessing the root of the API, `/`, will return an object describing the current state of the API.

### Properties

| Name         | Type   | Description       |
|--------------|--------|-------------------|
| accounts_url | string | Permalink to list of accessible Accounts. |
| version      | string | The current version of the API. API versioning follows the [SemVer](http://semver.org/) standard. |

#### Example: retrieve current state of the api

```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/"
```

```json
{
    "accounts_url": "https://connect.prism.com/v1/accounts/",
    "version": "1.0.0+2016-08-17.1.bc0da20"
}
```

# Object API

## Overview

| URL                                         | Description | Details |
|---------------------------------------------|-------------| ------- |
| `/accounts/`                                | List of all Accounts your API key provides access to. | [Accounts](#accounts) |
| `/accounts/:account_id/`                    | Details of a specific Account. | [Accounts](#accounts) |
| `/accounts/:account_id/instruments/`              | List of all Instruments for a specific Account. | [Instruments](#instruments) |

## Accounts

#### Endpoints

| URL                      | Description | HTTP |
|--------------------------|--------------------|------|
| `/accounts/`             | List of all Accounts your API key provides access to. | GET |
| `/accounts/:account_id/` | Details of a specific Account. | GET|

### Responses

Either an array of Account objects, or a single Account object. Each Account object has the following properties:

| Name        | Type    | Description |
|-------------|---------|-------------|
| id          | integer | A unique identifier over all Account resources. |
| name        | string  | The human-readable name. |
| instruments_url   | string  | Permalink of list of Instruments for the Account. |
| url         | string  | Permalink for the Account. Also functions as a unique identifier over all resources, regardless of type. |

#### Example: list accounts

```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/"
```

```json
[
    {
        "id": 1,
        "name": "Project Runway",
        "instruments_url": "https://connect.prism.com/v1/accounts/1/instruments/",
        "url": "https://connect.prism.com/v1/accounts/1/"
    }
]
```

## Instruments

#### Endpoints

| URL                                     | Description | HTTP |
|-----------------------------------------|-------------|-----|
| `/accounts/:account_id/instruments/`          | Register a Instrument to a specific account. | POST |
| `/accounts/:account_id/instruments/`          | List an array of all registered Instruments for a specific Account. | GET |
| `/accounts/:account_id/instruments/:instrument_id/` | Details of a specific Instrument. | GET |

### Instrument register

Creates a Instrument with configuration and metadata published identifying capabilities of this Instrument. Each Instrument object has the following properties:

| Name              | Type    | Description |
|-------------------|---------|-------------|
| **name** | string | The human-readable name. |
| **instrument_type** | string | Type of instrument, `camera`, `router`, `mobile_device`, etc |
| configuration | json object | [Configuration](#configuration) |
| metadata | json object | [Metadata](#metadata)  |
| external_id | string (max. 64 chars) | string identifier provided by the integrator.  |
| external_device_id | string (max. 64 chars) | string identifier provided by the integrator. |


##### Configuration
Basic details of a instrument. The following are `keys` that can be used for publishing configuration details.

| Name              | Type    | Description |
|-------------------|---------|-------------|
| unique_id | string | The human-readable name. |
| platform | string | Platform name of Prism software running on Instrument |
| release_version | string | Version string of Prism software running on Instrument |
| firmware | string | Firmware name running on Instrument|
| firmware_version | string | Version string of the instrument firmware |
| private_ip | string | Valid ipv4 or ipv6 address |
| public_ip | string | Valid ipv4 or ipv6 address |
| host | string | Human-readable name that corresponds to the address of a device connected to a network|
| mac_address | string | Valid MAC address |
| physical_address | json object | `keys` can be `country_code`, `country_name`, `city`, `zip_code` |
| geo_location | json object | `keys` can be `latitude`, `longitude` |
| timezone | string | Standard IANA timezone |

##### Metadata
Additional details of a instrument. The following are some reserved `keys` that can be used. Custom keys-value pairs can be included here as well.

| Name              | Type    | Description |
|-------------------|---------|-------------|
| manufacturer |string | Instrument manufacturer|
| model | string | Instrument model |
| width | int | Width of imagery from Instrument |
| height | int | Height of imagery from Instrument |
| framerate | int | Framerate of imagery from Instrument |
| cpu_info | json object | Details about the processor running on Instrument |
| disk_info |json object | Details of disk information based on file system |
| memory_info |json object  |  Details of memory on the Instrument |

#### Responses

* Http 201 : Instrument registration completed successfully
* Http 400 : Instrument registration returned with errors

#### Example: retrieve details for a Instrument

```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/"
```

```json
{
    "name" : "Shop Entry Camera",
    "instrument_type": "Camera",
    "configuration": {
        "unique_id": "234",
        "platform": "Axis-S2L",
        "release_version": "2.8.0",
        "firmware": "Ambarella",
        "firmware_version": "1.2.0",
        "private_ip": "10.0.1.110",
        "physical_address": {
                "country_code": "US",
                "city": "SF"
            },
        "geo_location": {
                "latitude": 37.776,
                "logitude": -122.413
            },
        "timezone" : "US/Pacific"
    },
    "metadata": {
            "manufacturer": "ambarella",
            "model": "23432",
            "height": 720,
            "width": 1280,
            "frame_rate": 3,
            "cpu_info": { 
                   "model_name": "Intel(R) Core(TM)2 Quad CPU",
                   "cache size": 2048
             }
        }
}
```

## Instrument Data
Defines what type of data and formats are accepted by the service

#### Endpoints

| URL                                     | Description | HTTP | |
|-----------------------------------------|-------------|-----|-----|
| `/accounts/:account_id/instruments/:instrument_id/data/images/`          | Supports image uploads. | POST | [Image Upload](#image-upload) |
| `/accounts/:account_id/instruments/:instrument_id/data/videos/`          | Supports video uploads. | POST | [Video Upload](#video-upload) |
| `/accounts/:account_id/instruments/:instrument_id/data/time-series/`| Supports upload of time-series data | POST | [Time-series Upload](#time-series-upload) |

The data endpoints support upload of certain type JSON data, binary data, or media. The specific characteristics of the data you can upload are specified in the sub sections. The endpoint supports multi-part form upload which allows for file transfer along with metadata that describes it.

#### Generic Format

| Name               | Format  | Description |
|--------------------|---------|-------------|
| key               | string  | Reserved keys are: `BACKGROUND`, `TAPESTRY`, `LIVETILE`, `LIVELOOP`,`FLIPBOOK`, `VIDEO`, `EVENT`, `COUNT`, `OBJECT_POSITIONS`, `TAG` |
| timestamp  | ISO datetime as string  | UTC datetime |
| event_timestamp  | ISO datetime as string  | UTC datetime that corresponds to the Event that the artifact is associated with |
| data              | file/JSON object  | File or JSON blob. Validation is done based on the key/content-type of upload |
| type               | string  | Additional clarifier for some key(s) - (see `TAPESTRY` and `EVENT`)  |
| update             | string  | Additional clarifier for some key(s) - (see `COUNT')  |

####  Image Upload
For Image upload, data is an image file.   
There are three **reserved** Types of Image Upload: `BACKGROUND`, `TAPESTRY`, `LIVETILE`   
The supported formats are `.jpg`, `.jpeg`, `.png`, `.gif`

##### Example Background upload 
```json
{
    "key" : "BACKGROUND",
    "timestamp": "2016-08-17T00:00:00",
    "data": "<image_file>.png"
}
```

##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/images/"
     -F "key=BACKGROUND"
     -F "timestamp=2016-08-17T00:00:00"
     -F "data=@/path/to/image.png;type=image/png"
```

##### Example Tapestry upload 
The **event_timestamp** signifies which Event this image is associated with.    
The **type** indicates the association of the Image, only when `key is TAPESTRY`. Reserved keywords are: `SUMMARY_PORTRAIT`, `SUMMARY_LANDSCAPE`, `SCRUB_PORTRAIT`, `SCRUB_LANDSCAPE`.   
Default type is `SUMMARY_PORTRAIT`

```json
{
    "key" : "TAPESTRY",
    "event_timestamp": "2016-08-17T00:00:00",
    "data": "<image_file>.png",
    "type": "SUMMARY_PORTRAIT"
}
```

##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/images/"
     -F "key=TAPESTRY"
     -F "event_timestamp=2016-08-17T00:00:00"
     -F "data=@/path/to/image.png;type=image/png"
     -F "type=SUMMARY_PORTRAIT"
```

##### Example LiveTile upload 
The **event_timestamp** signifies which Event this image is associated with. 
```json
{
    "key" : "LIVETILE",
    "event_timestamp": "2016-08-17T00:00:00",
    "data": "<image_file>.png"
}
```

##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/images/"
     -F "key=LIVETILE"
     -F "event_timestamp=2016-08-17T00:00:00"
     -F "data=@/path/to/image.png;type=image/png"
```


####  Video Upload
For Video upload, data is a video file.
There are three **reserved** Types of Video Upload: `VIDEO`, `LIVELOOP`, `FLIPBOOK`
The supported formats are `.mp4`, `.h264`

##### Example video upload
```json
{
    "key" : "VIDEO",
    "start_timestamp": "2016-08-17T00:00:00",
    "stop_timestamp": "2016-08-17T00:00:00",
    "data": "<video_file>.mp4"
}
```

##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/videos/"
     -F "key=VIDEO"
     -F "start_timestamp=2016-08-17T00:00:00"
     -F "stop_timestamp=2016-08-17T00:00:00"
     -F "data=@/path/to/video.mp4;type=video/mp4"
```

##### Example Liveloop upload
```json
{
    "key" : "LIVELOOP",
    "start_timestamp": "2016-08-17T00:00:00",
    "stop_timestamp": "2016-08-17T00:00:00",
    "data": "<video_file>.mp4"
}
```

##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/videos/"
     -F "key=LIVELOOP"
     -F "start_timestamp=2016-08-17T00:00:00"
     -F "stop_timestamp=2016-08-17T00:00:00"
     -F "data=@/path/to/video.mp4;type=video/mp4"
```

#### Time-series Upload
For Time-series upload, data is a JSON blob. The main difference here is that the timestamps that correspond to the time-series data being uploaded is within the JSON blob.
There are three **reserved** Types of Time-series Upload: `COUNT`, `EVENT`, `TAG`, `TRACK`

##### Example Count upload 

The **update** key indicates whether the count should update to existing count (or creates a new one if new).
Default is True. An update value of False will replace the existing count.

```json
{
	"key": "COUNT",
        "update": "True",
	"data": [
		{
			"timestamp": "2016-08-17T00:00:00",
			"value": 80
		},
		  {
			"timestamp": "2016-08-17T00:00:03",
			"value": 100
		},
		  {
			"timestamp": "2016-08-17T00:00:05",
			"value": 120
		},
		  
	]
}
```
##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/data/time-series/"
     -F "key=COUNT"
     -F "timestamp=2016-08-17T00:00:00"
     -F "data=<json_as_string>;type=application/json"
```

##### Example Event upload 

```json
{
	"key": "EVENT",
	"data": [
		{
			"timestamp": "2016-08-17T00:00:00",
		},
		{
			"timestamp": "2016-08-17T00:00:03",
		},
		{
			"timestamp": "2016-08-17T00:00:05",
		},
		  
	]
}
```
##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/data/time-series/"
     -F "key=EVENT"
     -F "timestamp=2016-08-17T00:00:00"
     -F "data=<json_as_string>;type=application/json"
```
##### Example TRACK upload

```json
{
    "key": "TRACK",
    "data": [
        {
            "id": 0,
            "timestamp": "2016-10-21T23:15:31.619",
            "points": [
                [
                    0.0,
                    0.0,
                    13
                ],
                [
                    0.1,
                    0.2,
                    12
                ],
                [
                    0.2,
                    0.4,
                    12
                ]
            ]
        },
        {
            "id": 1,
            "timestamp": "2016-10-21T23:15:31.692",
            "points": [
                [
                    0.0,
                    0.0,
                    12
                ],
                [
                    0.1,
                    0.2,
                    10
                ],
                [
                    0.2,
                    0.4,
                    12
                ]
            ]
        }
    ]
}
```

In the `points` array, each item is an array consisting of three values, `[x, y, td]`. `x` is the x coordinate of the point as a ratio of the image width. `y` is the y coordinate of the point as a ratio of the image height. `td` is the difference in ms between the current point and the previous point. For the first point in the `points` array, the difference is based off of the `timestamp` field for the object.

##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/time-series/"
     -F "key=TRACK"
     -F "timestamp=2016-08-17T00:00:00"
     -F "data=<json_as_string>;type=application/json"
```
##### Example Tag upload 

The **type** indicates the association of the Tag. Reserved keywords are: `EVENT`, `OBJECT_STREAM_INSTANCE`.
Default type is `EVENT`

```json
{
	"key": "TAG",
	"data": [
		{
				"tags": ["dog", "animal"],
				"event_timestamp": "2016-08-17T00:00:00",
				"type": "EVENT"
		},
		{
				"tags": ["dog"],
				"event_timestamp": "2016-08-17T00:00:03",
				"type": "EVENT"
		},
		{
				"tags": ["person"],
				"event_timestamp": "2016-08-17T00:00:05",
				"type": "EVENT"
		},
		  
	]
}
```
##### Example: POST using curl
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/data/time-series/"
     -F "key=TAG"
     -F "timestamp=2016-08-17T00:00:00"
     -F "data=<json_as_string>;type=application/json"
```

## Instrument Cloud Configuration

#### Endpoints

| URL                                     | Description | HTTP |
|-----------------------------------------|-------------| ----- |
| `/accounts/:account_id/instruments/:instrument_id/configuration/` | Cloud configurations for a instrument. | GET |

### Responses

A single JSON object. Each object has the following properties:

| Name             | Type    | Description |
|------------------|---------|-------------|
| log_frequency | integer (seconds) | Specifies how often the logs can be uploaded. |
| echo_time_period  | integer (seconds) | Signifies how often a instrument needs to be ping this endpoint to indicate 'online/active' status. |

#### Example: retrieve details for a zone

```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/configuration/"
```

```json
{
    "log_frequency": 300,
    "echo_time_period": 120
}
```

## Instrument Status and logs

#### Endpoints

| URL                                         | Description | HTTP |
|---------------------------------------------|-------------| ---- |
| `/accounts/:account_id/instruments/:instrument_id/echo/`            | Online/Offline indicator | POST |
| `/accounts/:account_id/instruments/:instrument_id/status/`            | Status of Instrument | GET, POST |
| `/accounts/:account_id/instruments/:instrument_id/log/`            | Logs from Instrument | GET, POST |

##### Echo
An empty POST, at the `echo_time_period`, made to this endpoint will update the timestamp indicating when communication from the instrument was last received. 

##### Status

###### Data payload
The status message will be free-form text, and is envisioned to reflect the last salient status of the instrument.

| Name               | Format  | Description |
|--------------------|---------|-------------|
| status_message             | string  | Human-readable status message |

###### Example: POST to status endpoint
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/status/"
     --data "status_message=Uploading data"
```
###### Responses

| Name               | Format  | Description |
|--------------------|---------|-------------|
| status_message             | string  | Human-readable status message. |
| status             | string  | `OFFLINE` or `ONLINE`|

###### Example: GET to status endpoint
 
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/status/"
```
```json
{
    "status_message" : "Uploading data",
    "status": "ONLINE"
}
```
##### Log

| Name               | Format  | Description |
|--------------------|---------|-------------|
| level               | string  | One of `DEBUG`, `INFO`, `ERROR`, `WARNING`, `FATAL`. |
| timestamp  | ISO datetime as string  | Naive datetime |
| message              | string  | Human-readable log message. |

###### Example: POST to log endpoint
```curl
curl -H "Authorization: Token <key>"
     "https://connect.prism.com/v1/accounts/1/instruments/1/log/"
    --data "level=DEBUG&timestamp=2016-08-17T00:00:00&message=CPU Usage: 80%"
}
```