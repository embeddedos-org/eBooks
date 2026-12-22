# Media Framework

**Status:** core component

The first-class media stack for capture and processing — essential for Physical AI, where vision and audio are primary sensors.

## Role

* Capture and route audio/video for the World Model and AI Control Plane
* Provide a consistent pipeline across hardware via the HAL media abstraction

## Key facts

* Built on GStreamer + PipeWire
* Abstracts V4L2 / ALSA / DRM so pipelines are portable across SoCs
