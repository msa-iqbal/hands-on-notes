# Geolocation API

The **Geolocation API** allows web applications to access a user's geographical location through the browser.

It can provide information such as:

* Latitude.
* Longitude.
* Accuracy.
* Altitude.
* Heading.
* Speed.
* Timestamp.

The API is commonly used in mapping applications, navigation systems, location-based services, delivery platforms, weather applications, and nearby-place discovery.

The main interface is:

```javascript
navigator.geolocation
```

The browser controls access to location information and generally requires the user to grant permission before a website can retrieve it.

# 🗁 What Is Geolocation?

Geolocation is the process of determining the geographical position of a device.

A browser may use different sources to estimate the device's location, including:

* GPS.
* Wi-Fi networks.
* Cellular network information.
* IP address information.
* Other device and operating system location services.

The available accuracy depends on the device, environment, operating system, and location provider.

For example:

* GPS can provide relatively precise outdoor positioning.
* Wi-Fi positioning can help estimate indoor locations.
* IP-based positioning usually provides less precise results.

The Geolocation API provides a standardized interface without requiring the application to implement these positioning technologies itself.

# 🗁 Browser Requirements

The Geolocation API requires a secure context.

Supported environments generally include:

* HTTPS websites.
* Local development environments such as `localhost`.

Check whether geolocation is available:

```javascript
if ("geolocation" in navigator) {
  console.log("Geolocation is supported.");
} else {
  console.log("Geolocation is not supported.");
}
```

Access can also be restricted by browser permissions and Permissions Policy.

# 🗁 Getting the Current Position

Use `getCurrentPosition()` to request the device's current geographical position.

```javascript
navigator.geolocation.getCurrentPosition(
  position => {
    console.log(position);
  },
  error => {
    console.error(error);
  }
);
```

The method accepts three arguments:

| Argument | Purpose |
| --- | --- |
| `successCallback` | Executes when the position is successfully retrieved |
| `errorCallback` | Executes when location retrieval fails |
| `options` | Optional configuration for location retrieval |

The success and error callbacks are asynchronous.

# 🗁 Reading Position Coordinates

The success callback receives a `GeolocationPosition` object.

Its `coords` property contains the geographical coordinates.

```javascript
navigator.geolocation.getCurrentPosition(position => {
  const latitude = position.coords.latitude;
  const longitude = position.coords.longitude;

  console.log("Latitude:", latitude);
  console.log("Longitude:", longitude);
});
```

Example output:

```text
Latitude: 23.8103
Longitude: 90.4125
```

These values represent a geographical coordinate pair.

* Latitude identifies the north-south position.
* Longitude identifies the east-west position.

Coordinates can be used with mapping services and geographical calculations.

# 🗁 GeolocationPosition Object

The `GeolocationPosition` object represents a successfully retrieved location.

Important properties:

| Property | Description |
| --- | --- |
| `coords` | Contains geographical coordinate information |
| `timestamp` | Time when the position was obtained |

Example:

```javascript
navigator.geolocation.getCurrentPosition(position => {
  console.log(position.coords);
  console.log(position.timestamp);
});
```

The timestamp is expressed as milliseconds since the Unix epoch.

# 🗁 GeolocationCoordinates Object

The `coords` property contains a `GeolocationCoordinates` object.

Important properties:

| Property | Description |
| --- | --- |
| `latitude` | Latitude in decimal degrees |
| `longitude` | Longitude in decimal degrees |
| `accuracy` | Estimated horizontal accuracy in meters |
| `altitude` | Altitude in meters, or `null` when unavailable |
| `altitudeAccuracy` | Estimated altitude accuracy in meters, or `null` |
| `heading` | Direction of travel in degrees, or `null` |
| `speed` | Speed in meters per second, or `null` |

Example:

```javascript
navigator.geolocation.getCurrentPosition(position => {
  const {
    latitude,
    longitude,
    accuracy,
    altitude,
    altitudeAccuracy,
    heading,
    speed
  } = position.coords;

  console.log({
    latitude,
    longitude,
    accuracy,
    altitude,
    altitudeAccuracy,
    heading,
    speed
  });
});
```

Some properties may be `null` when the browser cannot provide the corresponding information.

# 🗁 Understanding Accuracy

The `accuracy` property represents the estimated accuracy of the latitude and longitude coordinates.

It is expressed in meters.

For example:

```javascript
navigator.geolocation.getCurrentPosition(position => {
  console.log(
    `Accuracy: ${position.coords.accuracy} meters`
  );
});
```

An accuracy of 20 meters indicates that the reported horizontal position is estimated to be within approximately 20 meters of the actual position, with a 95% confidence level.

Lower values generally indicate better accuracy.

# 🗁 Geolocation Options

The Geolocation API supports configuration through a `PositionOptions` object.

```javascript
navigator.geolocation.getCurrentPosition(
  position => {
    console.log(position.coords);
  },
  error => {
    console.error(error);
  },
  {
    enableHighAccuracy: true,
    timeout: 10000,
    maximumAge: 0
  }
);
```

Important options:

| Option | Description |
| --- | --- |
| `enableHighAccuracy` | Requests a more accurate position when possible |
| `timeout` | Maximum time allowed to obtain a position |
| `maximumAge` | Maximum acceptable age of a cached position |

# 🗁 Enable High Accuracy

The `enableHighAccuracy` option requests more accurate positioning when supported.

```javascript
navigator.geolocation.getCurrentPosition(
  position => {
    console.log(position.coords);
  },
  error => {
    console.error(error);
  },
  {
    enableHighAccuracy: true
  }
);
```

When enabled, the browser may use more precise location sources such as GPS.

However, this can increase:

* Battery consumption.
* Location retrieval time.
* Device resource usage.

High accuracy is a request, not a guarantee.

# 🗁 Timeout

The `timeout` option specifies the maximum time allowed to obtain a position.

```javascript
navigator.geolocation.getCurrentPosition(
  position => {
    console.log(position.coords);
  },
  error => {
    console.error(error);
  },
  {
    timeout: 5000
  }
);
```

The value is expressed in milliseconds.

If the browser cannot obtain a position within the allowed time, the error callback receives a `TIMEOUT` error.

A timeout of `5000` means the application allows approximately five seconds for the positioning operation.

# 🗁 Maximum Age

The `maximumAge` option controls whether a cached position can be reused.

```javascript
navigator.geolocation.getCurrentPosition(
  position => {
    console.log(position.coords);
  },
  error => {
    console.error(error);
  },
  {
    maximumAge: 60000
  }
);
```

The value is expressed in milliseconds.

For example:

* `0`: Request a fresh position rather than accepting a cached position.
* `30000`: Accept a cached position up to 30 seconds old.
* `60000`: Accept a cached position up to one minute old.
* `Infinity`: Accept any available cached position regardless of age.

A cached position can improve response time and reduce unnecessary location requests.

# 🗁 Watching Position Changes

Use `watchPosition()` to continuously monitor location changes.

```javascript
const watchId = navigator.geolocation.watchPosition(
  position => {
    console.log(position.coords.latitude);
    console.log(position.coords.longitude);
  },
  error => {
    console.error(error);
  }
);
```

The browser invokes the success callback when a new position becomes available.

This is useful for:

* Navigation applications.
* Live delivery tracking.
* Location-based monitoring.
* Moving vehicle tracking.
* Fitness and activity applications.

The callback may run multiple times as the device's position changes.

# 🗁 Stopping Position Tracking

`watchPosition()` returns an identifier that can be used to stop tracking.

Use `clearWatch()` to stop receiving location updates.

```javascript
const watchId = navigator.geolocation.watchPosition(
  position => {
    console.log(position.coords);
  }
);

// Stop tracking
navigator.geolocation.clearWatch(watchId);
```

Always stop tracking when it is no longer required.

For example, an application should stop location monitoring when a user ends a navigation session or leaves a tracking feature.

# 🗁 One-Time Location vs Continuous Tracking

The Geolocation API provides two main methods.

| Method | Behavior | Typical use |
| --- | --- | --- |
| `getCurrentPosition()` | Retrieves one position | Finding nearby places |
| `watchPosition()` | Monitors position updates | Navigation and live tracking |

Use `getCurrentPosition()` when the application only needs the user's current location.

Use `watchPosition()` when location changes are important to the application's functionality.

# 🗁 Handling Geolocation Errors

The error callback receives a `GeolocationPositionError` object.

Important error codes:

| Constant | Code | Description |
| --- | ---: | --- |
| `PERMISSION_DENIED` | 1 | The user or browser denied location access |
| `POSITION_UNAVAILABLE` | 2 | The device could not determine its position |
| `TIMEOUT` | 3 | The location request exceeded its timeout |

Example:

```javascript
function handleLocationError(error) {
  switch (error.code) {
    case error.PERMISSION_DENIED:
      console.error("Location permission was denied.");
      break;

    case error.POSITION_UNAVAILABLE:
      console.error("Location information is unavailable.");
      break;

    case error.TIMEOUT:
      console.error("Location request timed out.");
      break;

    default:
      console.error("An unknown location error occurred.");
  }
}
```

The error object also provides a `message` property.

```javascript
navigator.geolocation.getCurrentPosition(
  position => {
    console.log(position.coords);
  },
  error => {
    console.error(error.message);
  }
);
```

# 🗁 Checking Geolocation Permission

The Permissions API can be used to inspect the current geolocation permission state.

```javascript
async function checkLocationPermission() {
  try {
    const result = await navigator.permissions.query({
      name: "geolocation"
    });

    console.log(result.state);
  } catch (error) {
    console.error("Permission query failed:", error);
  }
}
```

Possible states:

| State | Meaning |
| --- | --- |
| `granted` | Location access is permitted |
| `denied` | Location access is blocked |
| `prompt` | Permission may be requested |

You can also monitor permission changes:

```javascript
async function monitorLocationPermission() {
  const permission = await navigator.permissions.query({
    name: "geolocation"
  });

  permission.addEventListener("change", () => {
    console.log("Permission state:", permission.state);
  });
}
```

Permission behavior can differ across browsers.

Checking permission does not retrieve a location or guarantee that the next request will succeed.

# 🗁 Displaying Location on a Map

The returned coordinates can be used with mapping libraries or external map services.

For example, generate an OpenStreetMap URL:

```javascript
navigator.geolocation.getCurrentPosition(position => {
  const { latitude, longitude } = position.coords;

  const mapUrl =
    `https://www.openstreetmap.org/?mlat=${latitude}&mlon=${longitude}`;

  window.open(mapUrl, "_blank");
});
```

You can also integrate coordinates with mapping libraries such as Leaflet.

Example using Leaflet:

```javascript
navigator.geolocation.getCurrentPosition(position => {
  const { latitude, longitude } = position.coords;

  const map = L.map("map").setView(
    [latitude, longitude],
    15
  );

  L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution: "&copy; OpenStreetMap contributors"
  }).addTo(map);

  L.marker([latitude, longitude])
    .addTo(map)
    .bindPopup("Your current location")
    .openPopup();
});
```

This example assumes Leaflet and its map container have already been included in the page.

# 🗁 Complete Geolocation Example

The following example demonstrates:

* Requesting the current position.
* Displaying latitude and longitude.
* Showing accuracy.
* Handling errors.
* Monitoring location changes.
* Stopping location tracking.

HTML:

```html
<div>
  <button id="getLocation">
    Get Current Location
  </button>

  <button id="startTracking">
    Start Tracking
  </button>

  <button id="stopTracking" disabled>
    Stop Tracking
  </button>
</div>

<p id="status">Location not requested.</p>

<pre id="output"></pre>
```

JavaScript:

```javascript
const getLocationButton = document.querySelector("#getLocation");
const startTrackingButton = document.querySelector("#startTracking");
const stopTrackingButton = document.querySelector("#stopTracking");

const status = document.querySelector("#status");
const output = document.querySelector("#output");

let watchId = null;

function displayPosition(position) {
  const {
    latitude,
    longitude,
    accuracy,
    altitude,
    speed,
    heading
  } = position.coords;

  const data = {
    latitude,
    longitude,
    accuracy,
    altitude,
    speed,
    heading,
    timestamp: new Date(position.timestamp).toISOString()
  };

  output.textContent = JSON.stringify(data, null, 2);
  status.textContent = "Location retrieved successfully.";
}

function handleError(error) {
  switch (error.code) {
    case error.PERMISSION_DENIED:
      status.textContent = "Location permission denied.";
      break;

    case error.POSITION_UNAVAILABLE:
      status.textContent = "Location information unavailable.";
      break;

    case error.TIMEOUT:
      status.textContent = "Location request timed out.";
      break;

    default:
      status.textContent = "An unknown error occurred.";
  }
}

function getCurrentLocation() {
  if (!navigator.geolocation) {
    status.textContent = "Geolocation is not supported.";
    return;
  }

  navigator.geolocation.getCurrentPosition(
    displayPosition,
    handleError,
    {
      enableHighAccuracy: true,
      timeout: 10000,
      maximumAge: 0
    }
  );
}

function startTracking() {
  if (!navigator.geolocation) {
    status.textContent = "Geolocation is not supported.";
    return;
  }

  if (watchId !== null) {
    return;
  }

  watchId = navigator.geolocation.watchPosition(
    displayPosition,
    handleError,
    {
      enableHighAccuracy: true,
      timeout: 10000,
      maximumAge: 5000
    }
  );

  startTrackingButton.disabled = true;
  stopTrackingButton.disabled = false;

  status.textContent = "Tracking location...";
}

function stopTracking() {
  if (watchId === null) {
    return;
  }

  navigator.geolocation.clearWatch(watchId);

  watchId = null;

  startTrackingButton.disabled = false;
  stopTrackingButton.disabled = true;

  status.textContent = "Location tracking stopped.";
}

getLocationButton.addEventListener("click", getCurrentLocation);
startTrackingButton.addEventListener("click", startTracking);
stopTrackingButton.addEventListener("click", stopTracking);
```

# 🗁 Security and Privacy

Location information is sensitive because it can reveal a user's movements, home, workplace, and daily routines.

Follow these practices:

* Request location only when the feature needs it.
* Explain why location access is required.
* Request permission through a meaningful user interaction.
* Avoid continuous tracking when a one-time position is sufficient.
* Stop tracking when the feature is no longer active.
* Avoid exposing precise coordinates unnecessarily.
* Transmit location information only to intended services.
* Use HTTPS for location-dependent applications.
* Handle denied permissions gracefully.
* Avoid storing location history without a clear purpose.

The browser permission model gives users control over location access, but applications must also manage the collected data responsibly.

# 🗁 Permissions Policy

The `geolocation` Permissions Policy controls whether a document is allowed to use the Geolocation API.

A server can disable geolocation through an HTTP response header:

```http
Permissions-Policy: geolocation=()
```

An embedded application may be granted access through an iframe:

```html
<iframe
  src="https://example.com"
  allow="geolocation">
</iframe>
```

The effective policy depends on the parent document's policy and iframe configuration.

Even when Permissions Policy allows geolocation, the browser's user permission requirements still apply.

# 🗁 Browser Compatibility

The Geolocation API is supported by modern major browsers.

However, actual location availability and accuracy depend on:

* Browser implementation.
* Operating system location services.
* GPS availability.
* Wi-Fi and cellular positioning.
* Device hardware.
* User permission settings.
* Network connectivity.

Mobile devices commonly provide more precise location information because they may have GPS hardware and integrated location services.

Desktop devices may rely more heavily on Wi-Fi or IP-based positioning.

Always handle unavailable location information and permission failures.

# 🗁 Production Best Practices

* Check for `navigator.geolocation` before using it.
* Use `getCurrentPosition()` for one-time requests.
* Use `watchPosition()` only when continuous tracking is necessary.
* Configure `timeout` according to the application's requirements.
* Choose an appropriate `maximumAge` to reuse acceptable cached positions.
* Enable high accuracy only when the application needs it.
* Handle all three standard geolocation error codes.
* Stop tracking with `clearWatch()`.
* Treat coordinates as sensitive information.
* Avoid assuming that high accuracy guarantees GPS-level precision.
* Test on desktop and mobile devices.
* Provide useful alternatives when location access is unavailable.

# 🗁 Summary

The Geolocation API provides browser applications with access to geographical position information.

Its primary methods are:

* `getCurrentPosition()` for retrieving a single position.
* `watchPosition()` for monitoring location changes.
* `clearWatch()` for stopping location monitoring.

The returned position contains coordinates, accuracy information, and optional movement-related data.

Geolocation is especially useful for maps, navigation, delivery tracking, and location-aware applications. Its implementation should prioritize permission handling, accuracy requirements, resource management, and user privacy.
