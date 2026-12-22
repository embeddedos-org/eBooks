# World Model & Sensor Fusion

**Repo:** `eos-world` · **Status:** core component

The shared, structured understanding of the physical environment that the Intelligence Domain reasons over. It fuses raw sensor streams into a coherent model other components can query.

## Role

* Ingest and time-align sensor data (vision, depth, IMU, audio, custom)
* Maintain a queryable model of objects, geometry and state
* Serve the AI Control Plane with situational awareness

## Key facts

* Sits in the Intelligence Domain
* Media and sensor capture rides on the common media abstraction (V4L2 / ALSA / DRM, GStreamer + PipeWire)
