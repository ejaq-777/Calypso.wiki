# Use Case Diagrams

## Original Use Case Diagram

<img width="652" height="700" alt="image" src="https://github.com/user-attachments/assets/df52c3a9-c5f4-4d3f-bc02-70cf4eea7dc6" />

## Users
* Anonymous online content creators
* Global journalists
* Tourists

## Goals
* View meta data of image:
  * Allows users to upload a JPEG image and view information stored in its metadata, such as location, timestamps, and device details.
* View privacy warnings about image's meta data:
  * Shows users a warning when potentially sensitive metadata is detected, helping them identify information they might not want to share.
* Delete image metadata:
  * Allows users to remove selected supported metadata fields, such as GPS coordinates, and save a cleaned copy without changing the original image.
* Edit image metadata:
  * Allows users to change the values of supported metadata fields.* Bulk edit image meta data (presets):
  * Allows users to apply metadata changes to multiple images instead of editing each image individually. This is planned for a later release.

## Revised Use Case Diagram Sprint 1
<img width="1050" height="700" alt="Calypso Release Use Case Diagram" src="https://github.com/user-attachments/assets/bb37ca7c-5808-4aa2-86e1-3e701100a6f0" />

- **Release 1 (Sprint 1):** Implemented the Home/Scan interface, navigation between screens, sample JPEG results display, and privacy warnings. Actual JPEG uploading and metadata extraction are not yet functional.

- **Release 2 (Planned):** Editing and deleting image metadata remain future functionality.

- **Release 3 (Planned):** Bulk metadata editing remains a future enhancement.

**Related Feature:** [[Feature #1 – JPEG Metadata Inspection](https://github.com/ejaq-777/Calypso/issues/1)]

# Feature List

## Feature 1: JPEG Metadata Inspection (Current Feature)

- Allows users to upload JPEG images, scan their metadata, and view information such as GPS location, timestamps, and device details. The system highlights potentially sensitive information and provides privacy warnings so users can make informed decisions before sharing their images.

## Selective Metadata Removal (Planned Feature)

- Allows users to select and remove sensitive metadata fields, such as GPS coordinates, timestamps, or device information, while preserving the original image.

## Export Sanitized JPEG (Planned Feature)

- Allows users to download a cleaned copy of their JPEG image after removing sensitive metadata, without modifying the original file.

## Browser Privacy Check Integration (Future Feature)

- A future enhancement that would integrate Calypso with a web browser, allowing users to check and manage image metadata before uploading images online.

# Consolidated Storyboard – Feature 1: JPEG Metadata Inspection

- User Goal: Allow users to examine the metadata attached to their JPEG images and identify potentially sensitive information before sharing photos online.

## Before Using Calypso

- Users may upload photographs or screenshots online without realizing that JPEG files can contain hidden metadata, such as GPS coordinates, timestamps, and device information. This information could unintentionally expose personal details.

## After Using Calypso

- Launch Application: The user opens Calypso to inspect an image before posting it online.

- Upload Image: The user selects a JPEG image using the application's file upload interface.

- Scan Image: The user clicks the "Scan" button, prompting Calypso to extract the image's metadata.

- Display Metadata: Calypso displays the extracted metadata, including available location information, timestamps, and device details.

- Privacy Warnings: If potentially sensitive metadata is detected, Calypso highlights the information and displays a warning explaining the potential privacy risk.

- User Decision: The user reviews the scan results and decides whether to share the image or address the sensitive metadata before uploading it online.

## Consolidated Storyboard Diagram

<img width="800" height="600" alt="JPEG Metadata Privacy Storyboard" src="https://github.com/user-attachments/assets/a3591412-c5cd-41d5-8e22-1e42591b3cec" />

## Revised Consolidated Storyboard (Sprint 1)

<img width="1000" height="2236" alt="Calypso_Sprint1_Revised_Storyboard" src="https://github.com/user-attachments/assets/81021dae-5a57-4202-805e-d26061cb2f07" />

# System Architecture (Feature 1: JPEG Metadata Inspection)

```mermaid
flowchart TD
    A["User"] --> B["Calypso User Interface"]
    B --> C["JPEG File Upload"]
    C --> D["File Validation"]
    D --> E["Metadata Extraction"]
    E --> F["Sensitive Metadata Detection"]
    F --> G["Metadata and Privacy Warning Display"]
    G --> B
```

## Architecture Overview

- **User Interface:** Allows users to upload JPEG images and review inspection results.

- **File Validation:** Checks whether the selected file is a supported JPEG.

- **Metadata Extraction:** Retrieves available metadata, such as timestamps, GPS coordinates, and device information.

- **Sensitive Metadata Detection:** Identifies metadata fields that could expose personal information.

- **Results Display:** Presents the extracted metadata and privacy warnings to the user.

# Implementation Summary

The Calypso Sprint 1 MVP uses React, TypeScript, and Vite to demonstrate the application's graphical user interface and navigation between screens.

- src/App.tsx: Implements the homepage, including the Calypso logo, JPEG upload interface design, and Scan Image button that navigates to the results screen.

- src/Navigation.tsx: Implements the navigation/results page, displaying three sample JPEG files, color-coded metadata warning indicators, and buttons that open the detailed warnings page.

- src/Warnings.tsx: Implements the detailed privacy warnings interface, displaying explanations of potential risks associated with location, timestamps, and device information.

- src/Router.tsx: Manages navigation between the homepage, results/navigation page, and warnings page using React state.

- src/main.tsx: Serves as the application's entry point and initializes the React interface.

- src/App.css: Provides styling for the application's main interface components.

- src/index.css: Defines global styling used throughout the application.

## Development Challenges (Sprint 1)

During Sprint 1, our team encountered several challenges while developing the Calypso MVP.

- **GitHub Collaboration:** Some team members were unfamiliar with Git commands and collaborative development. We learned to use GitHub Desktop, commits, and pull requests to organize changes and avoid overwriting teammates' work. Team members had varying levels of experience with React, TypeScript, and Vite. Learning how to organize components and connect the application's screens required additional time.

- **Time Management and Coordination:** Coordinating everyone's schedules and dividing implementation responsibilities proved challenging. The team worked toward establishing clearer responsibilities and completing the interface for Sprint 1.

## Sprint 2
Yusuf:
Implemented multiple file drag and drop
Helped with file validation
Diagrams on warning page and jpeg file upload