---
name: doc-image-extractor
description: Extracting images from .docx, .xlsx, .pptx and their subsequent visual analysis.
---
# Skill: Image Extractor (doc-image-extractor)

Secret trick: modern office format files (.docx, .xlsx) are simply ZIP archives. You can extract images from them without special Python libraries!

## Extraction Instructions:
1. Create a temporary directory: `mkdir temp_media_extract`
2. Extract only media files using the `unzip` console command:
   - For .docx: `unzip -j "filename.docx" "word/media/*" -d temp_media_extract/`
   - For .xlsx: `unzip -j "filename.xlsx" "xl/media/*" -d temp_media_extract/`
3. List the extracted files (usually image1.png, image2.jpeg, etc.).
4. Using your Vision capabilities (file reading tool), analyze the extracted images one by one.
5. Link the found images (charts, screenshots, mockups) to the document text, if possible.
6. IMPORTANT: After completing the work and providing the response to the user, make sure to delete the temporary folder `temp_media_extract` to keep the project clean.
