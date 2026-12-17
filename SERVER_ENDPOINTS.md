# Legacy Server Endpoint References

The following strings were found in the preliminary APK inspection:

```text
47.90.43.92:8080/picotrans/request
54.224.166.129:8080/picoai/events
```

## Verification status

These are **references embedded in the APK**, not confirmed working services. Their current availability, ownership, protocol, and relationship to the SABALA SL-100 have not been independently verified.

## Safe investigation checklist

- Determine whether the IP addresses are still assigned to the same service.
- Review historical DNS / certificate / domain clues where legally available.
- Do not attempt to access systems without authorization.
- Do not submit real user credentials, tokens, Wi-Fi passwords, or personal information.
- If endpoints are unavailable, investigate whether request/response formats can be reconstructed from the APK and authorized device-side observations.
- Document evidence, timestamps, tools, and confidence level for each conclusion.

A replacement backend should only be considered after the device protocol and required services are better understood.
