# Recovery Goals and Proposed Work Plan

## Main objective

Restore as much of the original SABALA SL-100 / BX100 smart-speaker functionality as technically and legally possible, especially internet connectivity and the Oi Sofia assistant.

## Work packages

### 1. Preserve and identify
- Obtain the original SABALA 1.2.3 APK from a trustworthy source.
- Verify package metadata, signature, and SHA-256 hash.
- Record speaker model and hardware revision.

### 2. Understand the Android app
- Map app components and native libraries.
- Identify device discovery, pairing, authentication, and provisioning flows.
- Document API formats and error handling.

### 3. Understand the speaker
- Determine how the speaker receives Wi-Fi credentials.
- Identify local communication protocols.
- Establish which functions run locally and which depend on cloud services.

### 4. Assess backend options
- Check whether original services are recoverable or still operated.
- If not, assess the feasibility of a compatible backend.
- Identify any dependencies on proprietary voice-assistant services.

### 5. Restore and validate
- Explore an adapted app or alternative client.
- Test on hardware with owner authorization.
- Document which functions work, partially work, or remain unavailable.

## Important limitation

A replacement app alone may not restore the speaker if essential cloud services, firmware functionality, authentication keys, or proprietary assistant services are unavailable. Feasibility must be established through investigation rather than assumed.
