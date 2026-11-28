# STRATO-EYE: Engineering Specification (TRL 2)

## 1. Chassis & Thermodynamics
- Internal air ballonets regulate internal pressure during diurnal thermal cycles (-65C to +20C) without stressing the outer geodesic carbon-titanium icosahedron.
- 6-axis wire-rope and silicone-elastomer spider mounts isolate compute boards from rotor harmonics and stratospheric wind shear.

## 2. Low-Density Propulsion & GNSS-Denied Navigation
- Buoyancy provides 100% lift; pulsed large-diameter coaxial rotors engage only for geofence corrections (~5% duty cycle).
- Altitude-shift navigation rides opposing stratospheric wind layers to hold station.
- Zenith celestial star tracker + nadir Visual-Inertial Odometry (VIO) eliminate GPS/GNSS dependency.

## 3. Distributed Edge Vision & Cognitive Loop
- 8 commercial NPU nodes perform local object/change detection, transmitting only compact JSON event vectors.
- Local SLM (2B-7B) dynamically scales context window (4096 -> 1024 -> 256 tokens) based on battery SoC and thermal state.