# Lumi Privacy Policy

**Last updated:** December 6, 2026

Lumi ("Lumi," "we," "us") is an educational adventure game for children and families developed by FoxForge Studio.

Lumi is designed around local learning, age-appropriate educational activities, offline storytelling, and adult-controlled privacy choices.

This Privacy Policy explains what information Lumi stores, what information may leave your device, how optional play-count reporting works, and how parents and legal guardians can manage or request deletion of information.

---

# Summary for parents and guardians

- Lumi does not require a child to create an account.
- Learning progress and saved adventures are stored locally on the device.
- The core learning experience can operate offline.
- Story videos and offline narration are bundled with the app.
- Lumi does not record children's voices.
- Lumi does not use targeted advertising or cross-app advertising tracking.
- Lumi provides optional, consent-controlled play-count reporting.
- Play-count reporting is disabled until enabled through the Grown-ups area.
- Play-count reporting is not required to access the learning experience.
- Play counts do not include children's names, contact details, individual answers, or complete learning histories.
- Play counts are processed through FoxForge Studio's reporting service hosted on Cloudflare.
- Grouped statistical reports are stored in a private GitHub repository.
- Parents can disable play-count reporting.
- Progress backup and restore are controlled through adult-facing tools.
- Parents and guardians can contact FoxForge Studio with privacy questions or deletion requests.

---

# Information stored locally

## 1. Learning progress

Lumi stores learning and adventure progress locally on the device.

Depending on the learning adventure or curriculum, saved information may include:

- completed learning activities;
- learning activity history;
- completed worlds and missions;
- learning outcomes;
- progress through individual puzzles;
- whether assistance or teaching was provided;
- adventure and story progress;
- rewards and achievements;
- saved checkpoints;
- locally generated adventure identifiers;
- information required to resume an unfinished activity; and
- game settings.

This information is used to provide the learning experience, resume saved adventures, and preserve learning progress.

Lumi does not automatically upload the complete local learning record to FoxForge Studio.

---

## 2. Separate curriculum records

Lumi maintains separate local save records for different learning adventures and curriculum versions, including supported Grade 2 activities.

Earlier learning records are not automatically treated as completed work in a newer curriculum.

Older local progress files may remain available for compatibility and recovery.

---

## 3. Local settings

Lumi may store settings locally, including:

- learning and presentation preferences;
- narration and audio preferences;
- haptic-feedback preferences;
- optional voice-server configuration; and
- play-count reporting permission.

These preferences are used to provide the selected app experience.

---

# Local save storage

## 4. Native progress storage

Lumi stores durable learning progress in the app's private Application Support storage.

The app uses local JSON files to preserve progress.

Lumi validates supported save formats before accepting them.

Local progress files are not automatically transmitted to the play-count reporting service.

---

## 5. Previous saves and recovery

Lumi may retain previous valid copies of local progress files.

These copies help protect learning progress against interrupted writes, incompatible data, or damaged saves.

Separate recovery files may exist for different learning adventures and curriculum versions.

An older recovery copy may remain even after the active learning record changes.

These recovery files remain in local application storage.

---

## 6. Embedded game interface

Lumi uses Apple's WebKit technology to display its bundled learning game.

The app uses a nonpersistent WebKit website data store.

The learning interface is served through a local loopback connection on the device.

This local connection is used to load the app's bundled educational content, scripts, artwork, audio, and videos.

It is not an external website or cloud gameplay service.

The local resource server is restricted to approved bundled files. It does not expose local progress files, private settings, or provider credentials.

The embedded game interface does not permit ordinary navigation to external websites.

---

# Narration, video, and device features

## 7. Offline narration

Lumi includes prerecorded educational narration and story audio.

The app can play bundled narration without an internet connection.

Lumi does not need to record a child's voice to provide the learning experience.

The app's audio implementation is used for playback, not microphone recording or speech recognition.

---

## 8. Story videos and artwork

Educational story videos, artwork, game resources, and other supported media are bundled with the app.

Playing bundled content does not require sending a child's personal information to a remote media service.

---

## 9. Accessibility and device behavior

Lumi may use local device settings and platform features, such as:

- Reduce Motion;
- device orientation;
- screen layout and safe-area information;
- application activity state;
- haptic feedback; and
- local media-playback timing.

These features help Lumi present educational content appropriately.

They are not included in the optional play-count reporting payload.

---

# Optional play-count reporting

## 10. Purpose of play-count reporting

Lumi provides an optional reporting feature that helps FoxForge Studio understand how well its educational activities work.

The reporting feature is intended to help us:

- understand which learning activities are reached;
- identify where adventures are interrupted or not completed;
- evaluate whether children continue after receiving teaching or assistance;
- understand whether story and reward sequences are reached;
- improve puzzle difficulty and educational explanations; and
- improve the learning experience for families.

The reporting feature is used for internal product improvement, not advertising.

Participation is optional and is not required to play Lumi.

---

## 11. Adult-controlled permission

Play-count reporting is disabled until it is enabled through the Grown-ups area.

Parents and legal guardians should review the reporting explanation before enabling this feature.

Only a parent, legal guardian, or other appropriately authorized adult should make this choice.

The app stores the permission locally.

The permission is associated with the configured reporting endpoint. A change to the reporting endpoint requires fresh permission.

Enabling reporting does not upload the complete learning history that was previously saved on the device.

Parents can continue using Lumi without enabling reporting.

---

## 12. Information included in a play-count request

When play-count reporting is enabled, Lumi may send a limited checkpoint record to FoxForge Studio's reporting service.

Each application-level checkpoint record contains four fields:

1. A reporting-format version.
2. The calendar week in which the participating adventure started.
3. A predefined learning or gameplay checkpoint.
4. A randomly generated receipt for that individual checkpoint submission.

The receipt is generated to prevent duplicate counting when a delivery fails and is retried.

It is not a permanent child, account, or device identifier.

The checkpoint payload does not contain the complete local learning record.

---

## 13. Examples of reported checkpoints

Reported checkpoints may indicate that:

- an adventure opening was reached;
- a particular learning world was reached;
- a teaching sequence was shown;
- a puzzle was started;
- a hint was requested;
- a demonstration was presented;
- a puzzle was solved;
- a puzzle was completed with guidance;
- the next activity was reached after a demonstration;
- a story or reward screen was reached;
- a story or reward video began playing;
- a break was reached; or
- an adventure was finished.

Only predefined checkpoint categories are accepted by the app's reporting implementation.

These records help us evaluate educational activity design and understand where participation continues or stops.

---

## 14. Information not included in the checkpoint payload

Lumi does not include the following information in its play-count checkpoint records:

- a child's name;
- a parent's name;
- email addresses;
- telephone numbers;
- postal addresses;
- date of birth;
- photographs;
- microphone recordings;
- camera recordings;
- typed personal messages;
- the child's individual answer text;
- complete learning histories;
- complete progress files;
- precise device location;
- Apple advertising identifiers;
- permanent device identifiers; or
- a persistent child or account identifier.

The reporting receipt identifies a single checkpoint submission for delivery and duplicate prevention.

Ordinary network-request information is handled separately, as described below.

---

## 15. Reporting period and duplicate prevention

For an eligible participating adventure, Lumi can report a predefined checkpoint once.

The local reporting implementation limits the reporting period for an adventure to its first seven days.

The app stores limited local reporting state to prevent the same checkpoint from being counted repeatedly.

If a delivery fails, the app may retry the same submission using the original receipt.

This process does not require a permanent child account or a persistent device identifier.

---

## 16. Offline pending reports

When reporting is enabled but the reporting service is temporarily unavailable, Lumi may retain pending checkpoint submissions locally.

A pending submission is eligible for delivery for no more than:

- 21 days after it is created; or
- 28 days after the Monday beginning its adventure's reporting week;

whichever occurs first.

Expired submissions are discarded during the app's reporting maintenance.

These time limits describe Lumi's local pending-delivery queue, not the independent retention period of network infrastructure or previously generated statistical reports.

The local reporting ledger is designed to be excluded from ordinary device backups.

---

## 17. Disabling play-count reporting

Parents and guardians can disable play-count reporting through the Grown-ups area.

When reporting is disabled, Lumi:

- stops its reporting delivery process;
- cancels active reporting requests where possible;
- clears pending checkpoint submissions;
- clears their associated retry receipts;
- clears the reporting adventure's recorded checkpoint state; and
- removes the locally stored permission to report.

A limited local eligibility flag may remain to prevent an already resumed or restored adventure from being incorrectly counted as a new adventure.

Disabling reporting does not delete the child's locally saved learning progress.

It also does not recall information that has already been received by the reporting service or remove statistics that have already been included in grouped reports.

---

# Play-count reporting providers

## 18. Cloudflare reporting service

FoxForge Studio operates the play-count receiving service using Cloudflare Workers, provided by Cloudflare, Inc.

When reporting is enabled, Lumi sends the limited checkpoint records described above to that service using HTTPS.

The service is used to receive checkpoint submissions, prevent duplicate counting, and prepare statistical totals for internal product improvement.

Cloudflare may process ordinary technical information required to deliver and secure the request, including:

- IP addresses;
- network-routing information;
- request timing;
- technical request headers; and
- security-related information.

These technical network details are separate from the four-field checkpoint payload.

Lumi does not use these network details to create advertising profiles or to identify individual children.

Cloudflare Privacy Policy:

https://www.cloudflare.com/privacypolicy/

---

## 19. Private GitHub statistical reports

FoxForge Studio uses GitHub Actions and a private GitHub repository to generate and retain statistical play-count reports.

The reporting process reads weekly statistical totals and produces grouped reports for internal educational product improvement.

The published reports use disclosure controls, including grouped count ranges and suppression of small groups.

Individual checkpoint receipts and complete event records are not included in the GitHub report files.

Access to these reports is restricted to authorized repository users.

Previously generated grouped reports may remain in the private repository's commit history after the underlying reporting data is no longer available.

The reports are not intended to identify individual children, families, or devices.

GitHub Privacy Statement:

https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement

---

## 20. Reporting data use and retention

FoxForge Studio uses play-count reporting solely for internal educational product improvement and the technical operation and security of the reporting service.

We do not sell play-count information.

We do not use it for targeted advertising, cross-app tracking, or individual child profiling.

Request-level information is to be retained only for as long as reasonably necessary to operate the reporting service, prevent duplicate submissions, address delivery or security issues, and fulfill applicable legal obligations.

Information that is no longer necessary for these purposes is to be deleted securely.

Infrastructure-level security and access records are subject to the applicable provider's configuration and retention practices.

Grouped reports that do not identify individual children may be retained for historical product-improvement analysis.

---

# Optional voice connection

## 21. Adult-configured voice server

Lumi contains optional voice-server connection functionality accessible through the Grown-ups area.

The core learning experience does not require a voice server.

The native configuration defaults to no connected voice server.

An authorized adult may configure a supported HTTPS voice-server address through the adult-facing connection settings.

If a voice server is connected, the app may request:

- basic service availability information; and
- prerecorded or generated narration corresponding to approved, authored narration identifiers.

The native voice-request implementation accepts only approved narration identifiers rather than unrestricted text or a child's recorded voice.

The selected server and its infrastructure may receive ordinary network-request information when contacted.

Parents should use only an authorized and trusted voice-service deployment.

The applicable server's hosting, narration-provider, privacy, and retention disclosures should be reviewed before connecting it.

Lumi does not ask children to provide ElevenLabs or Gemini API keys.

---

## 22. Disconnecting the optional voice service

An adult can disconnect the configured voice server through the Grown-ups connection settings.

The app cancels applicable requests when the configured server changes.

Disconnecting the server allows Lumi to continue using its available offline learning and narration functionality.

Disconnecting does not automatically delete information independently retained by an external server.

---

## 23. Cloud tutoring and AI

The native application contains an optional cloud-tutor capability controlled by the shipped deployment configuration.

Cloud tutoring is disabled by default.

Changing the voice-server address does not independently grant permission to enable cloud tutoring.

This Privacy Policy covers the release configuration in which cloud tutoring remains disabled.

Under that configuration, Lumi does not send children's learning information to Google Gemini for cloud tutoring.

If FoxForge Studio introduces cloud-based tutoring in a future release, we will update this Privacy Policy to identify the information transmitted, the actual providers, the purposes, the retention rules, and the applicable parental permission requirements before enabling that functionality.

---

# Parent-controlled progress backup and restore

## 24. Exporting progress

Lumi provides a progress-export feature through its adult-facing tools.

When an authorized adult chooses to export progress, the app prepares a JSON backup file and presents Apple's system sharing interface.

The exported backup may contain learning progress, saved adventure information, and settings associated with the selected backup.

The temporary export file is created locally.

Lumi attempts to remove the temporary file after the sharing operation is completed or cancelled.

Lumi does not automatically upload the backup to FoxForge Studio.

An adult chooses whether and where to save or share the exported file.

Once a backup is saved or shared outside Lumi, the destination controls that copy.

---

## 25. Importing progress

An authorized adult may select a supported JSON backup through Apple's file-selection interface.

The native import implementation reads only the selected file and limits its size to approximately 2 MB.

The backup is passed to the game's validation process.

The adult must confirm the restore before it is applied by the learning game.

Importing a backup does not automatically upload that backup to the play-count reporting service.

---

## 26. External backup destinations

If a parent saves a progress backup to another app, cloud-storage service, email service, or external file location, that destination processes the file according to its own privacy practices.

Exported backups are not password-protected by Lumi.

Parents should store backups only in trusted locations and avoid sharing children's learning information unnecessarily.

Lumi cannot automatically delete copies stored outside its application container.

---

# Children's privacy

## 27. A learning experience designed for children

Lumi is designed for children and families.

The app does not require a child to provide a name, email address, telephone number, date of birth, or other contact details to access the learning experience.

Lumi does not require children to create online accounts or public profiles.

The core learning experience is available without optional play-count reporting.

We seek to minimize the information processed about children and to use information only for the educational, operational, support, and security purposes described in this policy.

---

## 28. Parental rights and choices

Parents and legal guardians may contact FoxForge Studio to:

- ask what information Lumi processes;
- review applicable information collected from their child;
- request deletion of applicable information;
- withdraw permission for optional collection;
- request that further collection be stopped; or
- raise a concern about children's privacy.

Contact:

support@foxforgestudio.ai

We may request limited information reasonably necessary to verify the requesting adult's authority before acting on a request involving a child's information.

We do not require a child to disclose additional personal information merely to make a privacy request.

The reporting system is designed without permanent child or device identifiers. Consequently, previously aggregated statistics may not be identifiable as belonging to a particular child.

---

## 29. Information received unintentionally

Parents should not send children's sensitive information, photographs, school records, medical information, or other identifying details unless necessary for a legitimate support request.

If we discover that personal information from a child has been collected without a required legal basis or applicable parental permission, we will take appropriate steps to stop the collection and delete the information.

FoxForge Studio will comply with applicable children's privacy requirements, including the Children's Online Privacy Protection Act where applicable.

---

# Advertising, tracking, and accounts

## 30. No advertising profiles

Lumi does not use the play-count reporting feature to build advertising profiles.

Lumi does not sell children's personal information.

Lumi does not use children's learning progress for targeted advertising or cross-app advertising tracking.

---

## 31. No required user account

Lumi does not require a FoxForge Studio account, child profile, or developer-hosted login.

The optional reporting feature does not create a remotely stored individual learning account.

---

## 32. Protected device information

The learning functionality described in this policy does not require access to:

- contacts;
- precise or approximate location;
- camera;
- photo library;
- microphone;
- speech recognition;
- health records; or
- advertising tracking permission.

The native app uses Apple's document-selection and sharing interfaces for adult-initiated progress backup and restore.

---

# Local retention and deletion

## 33. Active learning progress

Learning progress remains locally stored until it is reset, replaced, deleted, or otherwise removed through normal application or operating-system behavior.

Previous curriculum records and local recovery copies may remain when the active learning adventure changes.

---

## 34. Resetting an adventure

Starting a new adventure or resetting progress may change the active learning record.

It is not necessarily a complete deletion of all previous curriculum records, recovery files, settings, or historical reporting information.

---

## 35. Deleting Lumi

Deleting the Lumi app removes information from its active local application container, subject to normal iOS behavior.

This includes active local progress files, local recovery files, native settings, and local reporting records stored inside the app container.

Deleting the app does not automatically remove:

- exported backup files;
- copies retained in operating-system or external backups;
- reports already received by the reporting service;
- independently retained infrastructure records;
- grouped historical statistical reports; or
- support emails previously sent to FoxForge Studio.

Use the contact information below to request assistance with applicable deletion requests.

---

# Security

## 36. Local information protection

Lumi uses Apple's application sandbox and local file-protection mechanisms.

The app uses atomic file writes and validates supported save formats.

These measures help protect learning progress against unauthorized access and accidental corruption.

---

## 37. Network security

Optional external service requests use HTTPS.

The native reporting implementation uses an ephemeral network session without persistent cookie storage, URL cache, or credential storage.

Play-count submissions do not follow redirects.

Optional voice-service requests are restricted to the configured HTTPS service origin.

No information storage or transmission method can be guaranteed to be completely secure.

---

# Apple platform services

Lumi relies on Apple-provided technologies including:

- iOS application storage;
- WebKit;
- audio and video playback;
- accessibility features;
- haptic feedback;
- document selection;
- sharing interfaces; and
- the App Store.

Apple may independently process information as part of providing its platform, backup, security, or App Store services.

Apple Privacy Policy:

https://www.apple.com/legal/privacy/

---

# Support communications

## 38. Voluntary support email

Support communications are optional and are intended for parents, guardians, and other authorized adults.

Lumi does not automatically attach a child's saved learning progress or local backup files to a support email.

If an adult contacts FoxForge Studio at support@foxforgestudio.ai, we receive the information voluntarily provided.

This may include:

- the sender's email address;
- the sender's name, if included;
- the message subject;
- message contents;
- message timestamps;
- attachments deliberately included; and
- technical or gameplay information the sender chooses to describe.

We use support communications to respond to requests, investigate bugs, resolve reported problems, maintain reasonable support history, protect security, prevent abuse, and meet applicable legal obligations.

The support@foxforgestudio.ai mailbox is hosted through Google Workspace / Gmail, provided by Google LLC.

Google processes information needed to route, deliver, store, secure, and filter those messages.

Google Privacy Policy:

https://policies.google.com/privacy

---

## 39. Support retention and deletion

Support emails may be retained while a request is open and for a reasonable period afterward when necessary for follow-up, troubleshooting, security, or legal obligations.

Parents and guardians may request deletion of an applicable support conversation by emailing support@foxforgestudio.ai.

Where reasonably possible, identified information will be deleted from active support records, subject to applicable legal, security, backup, and provider-retention requirements.

Personal information concerning children will not be retained longer than reasonably necessary for the applicable lawful purpose.

---

# Privacy-policy hosting

## 40. GitHub Pages

This Privacy Policy is hosted using GitHub Pages, operated by GitHub, Inc.

Visiting this webpage is separate from playing Lumi.

GitHub logs visitors' IP addresses for security purposes.

Lumi does not upload local learning progress or progress backup files to this privacy-policy webpage.

GitHub Privacy Statement:

https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement

---

# Third-party protection

FoxForge Studio uses service providers for the limited purposes described in this Privacy Policy.

These include Cloudflare for optional play-count reporting, GitHub for private grouped reports and privacy-policy hosting, Google Workspace / Gmail for voluntary support communications, and Apple for platform services.

We require service providers processing user information on our behalf to provide the **same or equal protection of user data** described in this Privacy Policy and required by Apple's App Review Guidelines.

We do not authorize our reporting providers to use children's learning information for targeted advertising or individual child profiling.

---

# Your privacy choices

Parents and guardians can:

- use Lumi without creating an account;
- use the core learning experience offline;
- leave play-count reporting disabled;
- enable optional play-count reporting;
- withdraw reporting permission;
- disconnect an optional voice server;
- control supported local settings;
- export or restore progress through adult-facing tools;
- choose where exported backups are stored;
- delete the app to remove active local information; and
- contact FoxForge Studio to review or request deletion of applicable information.

A child's ability to use the core educational experience does not depend on participating in optional play-count reporting.

---

# Changes to this policy

We may update this Privacy Policy when Lumi's features, providers, information-processing practices, or applicable legal requirements change.

Material changes affecting children's information will be disclosed, and additional parental permission will be obtained where required.

The **Last updated** date above reflects the latest revision.

---

# Contact

For privacy questions, parental requests, or support regarding Lumi, contact:

**FoxForge Studio**

**Email:** [support@foxforgestudio.ai](mailto:support@foxforgestudio.ai)

**Website:** https://foxforgestudio.ai/
