# Python and Arduino Home Security System

**ENGI 1020 Introduction to Programming | Two-person team | November to December 2024**  
**Technology:** Python, Arduino, OpenCV, face recognition libraries, Discord, Twilio

> **Outcome:** Built and tested a configurable home-monitoring demonstrator combining sensor triggers, webcam footage and face recognition, video recording, and remote notifications. Major expected-versus-observed tests were documented in the course report.

## Problem

The project began with a course requirement to use at least **two Arduino kit sensors** to solve a practical problem. Our team developed an adaptable home-monitoring demonstrator, combining physical sensors with software logic and remote notifications instead of treating each sensor in isolation.

## Requirements

- Let a user choose which sensors and alert methods to activate.
- Monitor **sound, temperature, and motion**, applying baseline measurements or thresholds as appropriate.
- Trigger local visual or audible outputs, including an LED and buzzer.
- Record video and use facial recognition to distinguish previously enrolled faces from unrecognized faces.
- Send event notifications and video via **Discord**, with optional **Twilio phone calls**.

## Engineering and implementation

I developed the system with a classmate. Python coordinated the Arduino-connected sensing logic, camera, face recognition, and external API services.

Sound monitoring used initial ambient readings to set a baseline, then compared later readings to a threshold. Temperature used a similar approach. The application supported a configurable arming menu, notification options, and camera recording settings.

The camera features used **OpenCV** to capture video and face-recognition libraries to compare facial encodings with a locally stored list of known faces. Unknown faces could be recorded and labeled for later recognition.

## Testing and lessons

The team report records observed outcomes for configuration inputs, sensor activation, video and face recognition, Twilio calling, Discord messages, and local LED and buzzer actions.

Troubleshooting involved asynchronous event-loop coordination, sensor pin selection, Discord bot permissions, and Python list management. This provided practical experience integrating multiple software services and physical inputs in a single program.

## Scope and limitations

This was an **academic prototype**, not an installed or certified security system. The work was shared between two contributors; I do not claim to have independently implemented every component.

## Documentation and privacy

A cleaned demo or selectively redacted report may be shared later. Public releases must exclude API tokens, telephone numbers, biometric face images or encodings, and private notification endpoints.

[Back to portfolio](../README.md)
