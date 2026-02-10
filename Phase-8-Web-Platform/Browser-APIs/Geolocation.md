# Geolocation API

## Overview

The Geolocation API allows web apps to access the user's geographic location. It requires explicit **user permission** and works only in **secure contexts** (HTTPS).

> [!warning]
> Always explain **why** you need location access before requesting it. Unexpected permission prompts have very low acceptance rates.

---

## `getCurrentPosition()`

Get the user's current location once.

```typescript
function getLocation(): Promise<GeolocationPosition> {
  return new Promise((resolve, reject) => {
    if (!navigator.geolocation) {
      reject(new Error('Geolocation not supported'));
      return;
    }

    navigator.geolocation.getCurrentPosition(resolve, reject, {
      enableHighAccuracy: true,
      timeout: 10000,        // Max wait time (ms)
      maximumAge: 60000,     // Accept cached position up to 60s old
    });
  });
}

// Usage
try {
  const position = await getLocation();
  console.log({
    latitude: position.coords.latitude,
    longitude: position.coords.longitude,
    accuracy: position.coords.accuracy,        // meters
    altitude: position.coords.altitude,        // meters (may be null)
    altitudeAccuracy: position.coords.altitudeAccuracy,
    heading: position.coords.heading,          // degrees (may be null)
    speed: position.coords.speed,              // m/s (may be null)
    timestamp: position.timestamp,
  });
} catch (error) {
  handleGeolocationError(error as GeolocationPositionError);
}
```

---

## `watchPosition()` — Continuous Tracking

```typescript
let watchId: number;

function startTracking(
  onPosition: (pos: GeolocationPosition) => void,
  onError: (err: GeolocationPositionError) => void
): number {
  watchId = navigator.geolocation.watchPosition(onPosition, onError, {
    enableHighAccuracy: true,
    timeout: 15000,
    maximumAge: 0, // Always get fresh position
  });

  return watchId;
}

function stopTracking() {
  if (watchId !== undefined) {
    navigator.geolocation.clearWatch(watchId);
  }
}
```

---

## Error Handling

```typescript
function handleGeolocationError(error: GeolocationPositionError) {
  switch (error.code) {
    case error.PERMISSION_DENIED:
      console.error('User denied location access');
      // Show instructions to enable in browser settings
      break;
    case error.POSITION_UNAVAILABLE:
      console.error('Location information unavailable');
      // GPS/network location not available
      break;
    case error.TIMEOUT:
      console.error('Location request timed out');
      // Try again with lower accuracy
      break;
  }
}
```

---

## Options

| Option              | Description                          | Default  |
| ------------------- | ------------------------------------ | -------- |
| `enableHighAccuracy`| Use GPS (slower, more battery)       | `false`  |
| `timeout`           | Max time to wait (ms)                | Infinity |
| `maximumAge`        | Max age of cached position (ms)      | `0`      |

```typescript
// Quick, less accurate (Wi-Fi/Cell tower)
const quickOptions: PositionOptions = {
  enableHighAccuracy: false,
  timeout: 5000,
  maximumAge: 300000, // Accept 5-minute-old cache
};

// Precise, slower (GPS)
const preciseOptions: PositionOptions = {
  enableHighAccuracy: true,
  timeout: 15000,
  maximumAge: 0,
};
```

> [!tip]
> Use `enableHighAccuracy: false` when you only need city-level precision (e.g., weather). Use `true` only for navigation or precise location features.

---

## React Hook

```tsx
import { useState, useEffect, useCallback } from 'react';

interface GeolocationState {
  position: GeolocationPosition | null;
  error: GeolocationPositionError | null;
  loading: boolean;
}

function useGeolocation(options?: PositionOptions) {
  const [state, setState] = useState<GeolocationState>({
    position: null,
    error: null,
    loading: false,
  });

  const getPosition = useCallback(() => {
    if (!navigator.geolocation) {
      setState((prev) => ({
        ...prev,
        error: { code: 2, message: 'Not supported' } as GeolocationPositionError,
      }));
      return;
    }

    setState((prev) => ({ ...prev, loading: true }));

    navigator.geolocation.getCurrentPosition(
      (position) => setState({ position, error: null, loading: false }),
      (error) => setState({ position: null, error, loading: false }),
      options
    );
  }, [options]);

  return { ...state, getPosition };
}

// Usage
function LocationButton() {
  const { position, error, loading, getPosition } = useGeolocation({
    enableHighAccuracy: false,
    timeout: 10000,
  });

  return (
    <div>
      <button onClick={getPosition} disabled={loading}>
        {loading ? 'Getting location...' : 'Get My Location'}
      </button>

      {position && (
        <p>
          Lat: {position.coords.latitude.toFixed(4)},
          Lng: {position.coords.longitude.toFixed(4)}
        </p>
      )}

      {error && <p className="error">{error.message}</p>}
    </div>
  );
}
```

### Watch Position Hook

```tsx
function useWatchPosition(options?: PositionOptions) {
  const [position, setPosition] = useState<GeolocationPosition | null>(null);
  const [error, setError] = useState<GeolocationPositionError | null>(null);

  useEffect(() => {
    if (!navigator.geolocation) return;

    const watchId = navigator.geolocation.watchPosition(
      setPosition,
      setError,
      options
    );

    return () => navigator.geolocation.clearWatch(watchId);
  }, [options]);

  return { position, error };
}
```

---

## Privacy Considerations

- Always tell users **why** you need their location
- Request location only **on user action** (not on page load)
- Provide a **manual alternative** (enter city/zip)
- **Don't store** precise locations unless necessary
- Use the **minimum accuracy** needed for your feature
- Allow users to **revoke** location sharing at any time

```tsx
// Good UX: Explain before requesting
function LocationPrompt({ onAllow }: { onAllow: () => void }) {
  return (
    <div className="location-prompt">
      <h3>Enable location?</h3>
      <p>We use your location to show nearby restaurants. Your location is never stored.</p>
      <button onClick={onAllow}>Allow Location</button>
      <button>Enter Manually</button>
    </div>
  );
}
```

---

## Key Takeaways

- Geolocation requires **HTTPS** and **user permission**
- Use `getCurrentPosition()` for one-time, `watchPosition()` for continuous
- `enableHighAccuracy: true` uses GPS (slower, more battery)
- Always handle all three error types: denied, unavailable, timeout
- Explain why you need location before requesting — improves acceptance rates
- Provide manual input as a fallback for denied/unavailable locations
