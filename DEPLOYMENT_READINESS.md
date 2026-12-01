# ClinicalNotesAI live video and facial feedback implementation

The published ClinicalNotesAI Site is a static, fictional-data preview. It cannot become a real EHR by switching on a camera or adding an API key. The local FastAPI project has a two-tab WebRTC demo, but its signaling, access control, and network setup are not suitable for remote clinical sessions.

## Selected integration

- **Video:** Amazon Chime SDK meetings, using its browser SDK and server-issued attendee join information. At $0.0017 per attendee-minute, a two-person 50-minute session is about $0.17 for the media service before hosting and other usage. The therapist and client need individual authenticated identities. The backend must authorize each participant for one scheduled encounter before creating a meeting or attendee. Use an AWS role with least privilege; never expose AWS credentials in browser code.
- **Facial observation:** Self-host Google's MediaPipe Face Landmarker runtime and model in the app's approved environment. `face-cues.mjs` consumes a connected *remote* video element with explicit consent, runs in the therapist's browser, and displays blendshape-derived movement cues such as smile movement or brow lowering. It stops and clears output when consent is withdrawn, the call ends, or the remote track disappears. It does not identify a person, record frames, or infer a client's internal emotion.
- **Text analysis:** The existing note and transcript sentiment prototype remains separate. Transcript capture needs its own consent, processing, retention, and clinician review path. No video frame or facial cue belongs in the clinical record by default.

Research does not support treating a facial configuration as a diagnostic indication of a specific emotion. The interface should present movement cues for clinician discussion, never a confident claim that a client is angry, depressed, or at risk.

## Work requiring account and deployment setup

1. The practice opens an appropriate AWS account, accepts the AWS Business Associate Addendum in AWS Artifact, and confirms the exact services and region used are HIPAA eligible. Amazon Chime SDK is listed as HIPAA eligible; the agreement and shared security responsibilities still need review. Enable billing alerts and a budget before creating meetings.
2. Choose an application host, identity provider, database, key service, logging, and backup service whose exact configurations and agreements have been reviewed for ePHI. The current static Site and local demo have no production authorization or audit controls.
3. Add therapist and client authentication, MFA where appropriate, encounter-based room authorization, expiring video tokens, rate limits, room lifecycle, revocation, and access audit events. Store secrets only in the deployment secret manager.
4. Vendor the pinned MediaPipe package, WASM runtime, and Face Landmarker model onto the approved host. Do not load executable code or model assets from a third-party CDN during a patient call. Document license, version, integrity, provenance, and update process.
5. Add a distinct, recorded opt-in for facial observation from the client. Enable the model only after the remote participant's video track and consent are active. Provide a visible stop control and an immediate teardown on disconnect or consent withdrawal.
6. Validate video connections across separate networks and devices, camera permissions, mute/unpublish, reconnection, no-face/multiple-face conditions, model load failure, low light, performance, accessibility, and consent revocation. Evaluate false positives and demographic performance with clinical and privacy reviewers before enabling it in care.
7. Complete the system risk analysis, policies, training, incident response, retention, access review, and independent security assessment before entering real patient information.

## Integration contract

After an authorized encounter starts, the server creates or reuses an Amazon Chime SDK meeting and creates a distinct attendee for each authorized participant. It returns meeting and attendee join data only to that participant. The browser connects with the Chime SDK, binds the remote participant's video tile to an HTML video element, and clears it on disconnect. A separate consent state starts `startFaceCues({video, consented, modelUrl, wasmUrl, vision, onUpdate})`. The returned stop function is called on track removal, room disconnect, consent withdrawal, or page exit. The UI displays only movement cue labels and clears them on stop; no frame, identity embedding, or output is transmitted to the server.

## Current gate

The AWS account and BAA, approved production host, and authenticated encounter workflow are not available in this workspace. A real patient call cannot be deployed from the static preview today. The Site remains a fictional-data demonstration.
