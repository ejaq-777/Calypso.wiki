# Before

### Windows
<img width="394" height="560" alt="image" src="https://github.com/user-attachments/assets/b053b1ae-9b83-4c1f-a7df-8b0f3c713172" />

Windows: Windows allows users to remove certain file properties, including potentially personal information. However, users have to go into the file properties and find the removal options themselves. Our app aims to make it easier to see potentially sensitive metadata before sharing an image.

### ExifTool
(click to watch video)

[![ExifTool Tutorial](https://img.youtube.com/vi/6jt_Qia8E64/0.jpg)](https://www.youtube.com/watch?v=6jt_Qia8E64)

ExifTool: ExifTool provides a way to view and modify image metadata through commands. This is useful for people familiar with command-line tools, but our goal is to provide a simpler interface for users who don't have that experience.

### Batch Metadata Editor Software

<img width="700" height="592" alt="image" src="https://github.com/user-attachments/assets/34c33698-78d6-47e5-9eb8-0745305f6378" />

Batch Metadata Editor: The example shows options for modifying metadata such as timestamps and geotags across multiple images. This helps us understand what kinds of controls users may need and gives us ideas for future batch-processing features.

# After

### With Metadata Privacy Manager, users will be able to:

- Privacy Safety Scan: Upload a JPEG image and view its metadata, including location, timestamps, and device information when available.
- Privacy Warning: See potentially sensitive information highlighted so they know what personal details might be exposed.
- Selective Metadata Removal: Choose which metadata fields they want to remove before sharing an image.
- Safe Export: Save a cleaned copy of the image without changing the original.

This will make it easier for users to check and manage their image metadata without needing to use multiple tools or understand complicated commands.
## Feature 1: Proposed Acceptance and Verification Plan

This section expands the inspection and privacy-warning requirements into observable checks. It is a planning proposal; implementation and test execution are not yet complete.

### Scope and Dependencies



## Feature 1: Proposed Acceptance and Verification Plan

This section expands the inspection and privacy-warning requirements into observable checks. It is a planning proposal; implementation and test execution are not yet complete.

### Scope and Dependencies

Feature 1 covers uploading, validating, inspecting, and displaying JPEG/JPG metadata with privacy warnings. Selective removal and cleaned-copy export are separate features.

- #13: Select a JPEG/JPG image.
- #14: Validate the selected file.
- #15: Extract supported metadata.
- #16: Identify potentially sensitive fields.
- #17: Display metadata and privacy warnings.
- #18: Verify the integrated workflow.

### Acceptance Scenarios

| ID | Given / When | Expected result | Related issues |
|---|---|---|---|
| AC-01 | A valid JPEG contains supported GPS coordinates | Extract and display the coordinates, flagging that they may reveal the capture location | #15, #16, #17 |
| AC-02 | A valid JPEG contains capture timestamps | Display and flag the timestamps with an explanation that they may reveal when the photo was taken | #15, #16, #17 |
| AC-03 | A valid JPEG contains camera/device details | Display and flag the available details as potentially privacy-relevant | #15, #16, #17 |
| AC-04 | A valid JPEG contains no supported metadata | Show “No supported metadata found” without an error | #15, #16, #17 |
| AC-05 | Supported metadata exists, but none matches the agreed sensitive-field rules | Display the available metadata and indicate that no supported sensitive fields were detected | #16, #17 |
| AC-06 | Some supported fields are absent | Process the available fields without inventing values or requiring missing fields | #15, #16, #17 |
| AC-07 | The selected file is unsupported or corrupt | Show a clear validation error without presenting it as a successful metadata scan | #13, #14 |
| AC-08 | An image completes the inspection workflow | Leave the original image unchanged | #13–#18 |

### Privacy Warning Examples

- Location: “This field may reveal where the photo was taken.”
- Capture time: “This field may reveal when the photo was taken.”
- Device information: “This field may reveal details about the camera or device used.”

A warning identifies a potential disclosure; it does not prove that a person can be identified. No detected sensitive fields does not guarantee that an image is safe to share, because visible image content is outside this scan.

### Decisions to Confirm Before Implementation

- Exact supported metadata tags and sensitive-field rules.
- Shared metadata and warning format between #15, #16, and #17.
- How unreadable or partially extracted metadata is reported.

### Verification Status

All scenarios above are planned and have not been executed. Results and evidence should be recorded under #18 when implementation is available.