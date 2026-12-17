# SABALA SL-100 Revival Project
### Restoring a discontinued smart speaker and its Oi Sofia assistant

We are looking for developers, reverse engineers, and technology enthusiasts interested in bringing the **SABALA SL-100 / BX100** smart speaker back to life.

The goal is to restore its original smart functionality, including internet connectivity and the **Oi Sofia voice assistant**.

## 1. Project Background

The SABALA SL-100 originally depended on an Android application and online services to provide its smart features.

Unfortunately, the original application and its associated server infrastructure are no longer functioning as intended.

As a result, most of the speaker's smart features have become inaccessible.

Rather than abandoning this device, we want to investigate every technically viable way to restore it.

## 2. Important Discovery: Internet Connection Successfully Tested

During our investigation, we managed to use a separate test application that successfully connected the SABALA SL-100 to the internet.

However, after establishing the connection, the process requests verification from the original server.

This verification cannot currently be completed because the original server appears to have been discontinued or become unavailable.

This discovery is particularly important because it demonstrates that the speaker's internet connection process can still work.

The remaining challenge appears to involve server-side verification, authentication, or other backend services.

## 3. Available Files and Applications

We still have access to the following materials:

- Original SABALA Android application, version 1.2.3.
- Test APKs used during the recovery investigation.
- Preliminary APK analysis findings.
- Technical identifiers and references discovered inside the original application.

**The test APKs are available for developers who want to investigate how the successful internet connection was achieved.**

These applications have not yet been independently documented or validated by other developers. Their behavior and compatibility should be examined.

The original application can potentially be located through a Google search for:

**SABALA 1.2.3**

## 4. Preliminary Android Application Analysis

During the initial APK investigation, we identified the following components and references:

```text
BXDevice
DeviceControl
GetDevices
DEVICE_AUTH_CODE
DEVICE_TYPE_BOX
CHECK_DEVICE
ACCESS_TOKEN
refreshToken
libSoundAutentication_jni.so
```

These identifiers suggest the presence of device control, authentication, and communication mechanisms worth investigating.

## 5. Previous Server References

The original APK contains references to the following endpoints:

```text
47.90.43.92:8080/picotrans/request
54.224.166.129:8080/picoai/events
```

Their current status and exact purpose have not yet been verified.

### Possible AWS Infrastructure

During our research, we also found indications that the original cloud infrastructure may have relied on Amazon Web Services (AWS).

Some of the architecture and service concepts appeared similar to those used by voice-assistant platforms such as Amazon Alexa.

However, we have not confirmed that SABALA used Alexa's infrastructure or the same backend services.

This remains an important research lead.

## 6. Why the Investigation Was Paused

I am the person who initiated this recovery project, but I am not an experienced programmer.

I managed to obtain access to a free cloud-service plan for only three days.

Unfortunately, this was not enough time to investigate the infrastructure in depth.

Due to my limited financial resources, I could not continue using paid cloud services or explore the infrastructure further.

That is why I am now looking for experienced developers who might be willing to continue this investigation collaboratively.

## 7. Current Device Behavior

The following behavior has been observed:

- The speaker powers on normally.
- It recognizes the "Oi Sofia" wake phrase.
- It reports problems connecting to the original online services.
- The configuration button activates setup mode.
- An orange LED flashes during configuration.
- The original application's registration process reports that email addresses are already registered.
- Login attempts eventually time out.

The separate test application has demonstrated that internet connectivity is possible, but full server verification remains unresolved.

## 8. What We Want to Achieve

We welcome any technically viable recovery approach.

Our objectives include:

1. Investigating the test APKs and reproducing the successful internet connection.
2. Understanding the original server-verification process.
3. Reverse engineering the original Android application.
4. Identifying the communication protocols used by the speaker.
5. Investigating the original AWS-related infrastructure.
6. Determining whether the original backend can be recovered.
7. Developing a compatible alternative backend if necessary.
8. Restoring the original Oi Sofia assistant functionality.
9. Preserving the original hardware whenever possible.

We are not restricted to a single recovery method. Any solution that brings the speaker's original smart capabilities back is welcome.

## 9. Looking for Collaborators

We are particularly interested in hearing from people experienced in:

- Android reverse engineering.
- APK analysis and modification.
- IoT communication protocols.
- AWS and cloud infrastructure.
- Backend and API development.
- Embedded systems.
- Firmware analysis.
- Voice assistant integration.

We can provide the original application, test APKs, and preliminary investigation findings to help interested developers understand the project.

## 10. Final Message

The SABALA SL-100 still has potential.

We have already made progress, including successfully connecting the speaker to the internet using a test application.

What we need now is someone with the technical experience to investigate the missing server verification and determine how to restore the remaining smart features.

**This project is about preserving an older device and bringing its original capabilities back instead of letting it become obsolete.**

Any technical contribution, investigation, suggestion, or collaboration is greatly appreciated.

Thank you for your interest in the SABALA SL-100 Revival Project!
