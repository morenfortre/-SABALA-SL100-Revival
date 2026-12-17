# SABALA SL-100 Revival Project

**Project goal:** investigate ways to restore the original smart functionality of the SABALA SL-100 / BX100 speaker and its Oi Sofia voice assistant.

This repository is a community handoff package for developers interested in Android reverse engineering, IoT protocols, legacy backend analysis, and software preservation.

## Current status

This is an investigation in progress. The findings below are preliminary and should be independently verified. No working replacement backend, recovered original server, or fully functional modified APK has been completed.

## Device and application

- Speaker: SABALA SL-100 (also referred to as SABALA BX100)
- Voice assistant: Oi Sofia
- Original Android app: SABALA
- App version identified in our investigation: 1.2.3
- Approximate APK size previously observed: 11.6 MB

The discontinued APK may be discoverable through a web search for **SABALA 1.2.3**. Add the APK to this repository only if you have the right to redistribute it. Otherwise, share its source location privately with collaborators or document its checksum and provenance.

## Observed behavior reported during testing

- The speaker powers on.
- It recognizes the wake phrase “Oi Sofia”.
- It reports trouble connecting to the internet.
- The setup button initiates a configuration mode and an orange LED flashes.
- The old app's registration flow reports that email addresses are already registered.
- Login attempts time out.

These are user-reported observations, not independently reproduced by outside contributors.

## Initial APK-analysis leads

The following identifiers and components were found during preliminary APK inspection:

- `BXDevice`
- `DeviceControl`
- `GetDevices`
- `DEVICE_AUTH_CODE`
- `DEVICE_TYPE_BOX`
- `CHECK_DEVICE`
- `ACCESS_TOKEN`
- `refreshToken`
- `libSoundAutentication_jni.so`

The APK also contained references to these legacy-looking endpoints:

- `47.90.43.92:8080/picotrans/request`
- `54.224.166.129:8080/picoai/events`

**Important:** their current status, ownership, purpose, and whether they are still reachable have not been verified. Do not send credentials, personal data, or device secrets to these endpoints.

## What help is needed

We welcome any lawful and technically viable recovery approach, including:

1. Static and dynamic analysis of the original Android APK.
2. Understanding the device discovery, pairing, authentication, and Wi-Fi provisioning protocols.
3. Determining whether the original backend still exists or can be restored.
4. Designing a compatible replacement backend, if feasible.
5. Determining whether the speaker firmware needs changes, and whether those changes are possible without hardware modification.
6. Rebuilding or adapting an Android application to communicate with the speaker.
7. Assessing which original Oi Sofia features can realistically be restored.

The preference is to preserve the original hardware and avoid physical modifications where possible.

## Repository contents

- `APK_ANALYSIS.md` — preliminary application findings.
- `SERVER_ENDPOINTS.md` — endpoint references and verification checklist.
- `DEVICE_TESTS.md` — reported device behavior and test notes.
- `RECOVERY_GOALS.md` — proposed technical work plan.
- `CONTRIBUTING.md` — how interested developers can help.

## Contact / collaboration

This project is seeking technically experienced collaborators. Please open an issue or discussion with:
- your relevant experience;
- the recovery approach you would investigate;
- any additional logs or evidence needed.

Please do not upload private credentials, account tokens, personal information, or copyrighted APKs unless redistribution is authorized.
