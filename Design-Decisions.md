Initially, I planned to use ExifTool to edit metadata embedded directly within image files. While ExifTool works well for JPEGs and some other formats, it does not provide consistent support across all image types. Given that the photo album project needs to handle a variety of image formats, this approach proved limiting.

To overcome this, I chose a non-destructive, format-independent method: storing custom, searchable metadata in a separate database. This approach offers several advantages:

- **Format Independence**: Unlike embedded metadata, the database solution works uniformly across all image formats, ensuring compatibility without additional format-specific handling.
- **Non-Destructive**: The original image files remain untouched, preserving their integrity and preventing accidental corruption.
- **Searchability**: Metadata stored in a structured database can be efficiently queried, enabling fast filtering and retrieval.
- **Bulk Editing**: Updating metadata for multiple images becomes significantly easier when managed through a central system.
- **Structural Flexibility**: A custom database allows for evolving metadata schemas, supporting future changes without affecting existing data or image files.

This decision supports scalability, maintainability, and user convenience—key goals for the project.

## Performance considerations
Although performance was not a primary design goal, practical steps were taken to ensure the application remains responsive when working with large collections of photos. Images are loaded at reduced resolution to conserve memory and speed up rendering. Additionally, pagination was implemented to avoid loading all images at once, which could otherwise cause the application to become sluggish or unresponsive when browsing folders containing hundreds or thousands of files. These optimisations allow the application to remain lightweight while handling real-world datasets efficiently.

These performance decisions were made to ensure the application remains responsive without introducing architectural complexity. They align with the broader design trade-offs: prioritising simplicity, clarity, and ease of use over scalability or cloud-based features.
