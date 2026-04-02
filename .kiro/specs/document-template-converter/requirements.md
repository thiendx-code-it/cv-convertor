# Requirements Document

## Introduction

The Document Template Converter is a Windows portable application that enables users to upload various document formats (PDF, TXT, DOCX, MD, etc.) and convert them to a standardized DOCX output using predefined Jinja2 templates. The application supports single file conversion as well as batch processing of multiple files or entire folders. It integrates with Azure OpenAI to intelligently extract and transform content, providing a flexible document standardization solution.

## Glossary

- **Application**: The Document Template Converter Windows portable executable
- **User**: The person operating the Application
- **Source_Document**: Any uploaded file in supported formats (PDF, TXT, DOCX, MD, etc.)
- **Batch_Processing**: The operation of converting multiple Source_Documents sequentially using the same Template
- **Template**: A DOCX file containing Jinja2 syntax placeholders for content insertion
- **Azure_OpenAI_Service**: Microsoft Azure's OpenAI API service used for content extraction and transformation
- **Output_Document**: The generated DOCX file produced by applying the Template to Source_Document content
- **Configuration**: Azure OpenAI connection settings including endpoint, API key, and model parameters
- **Windows_Credential_Manager**: Windows built-in secure credential storage system used to store the Azure OpenAI API key

## Requirements

### Requirement 1: File and Folder Selection Support

**User Story:** As a user, I want to select single files, multiple files, or entire folders, so that I can convert documents individually or in batch mode.

#### Acceptance Criteria

1. THE Application SHALL accept PDF files as Source_Documents
2. THE Application SHALL accept TXT files as Source_Documents
3. THE Application SHALL accept DOCX files as Source_Documents
4. THE Application SHALL accept MD files as Source_Documents
5. THE Application SHALL provide a control for selecting a single Source_Document
6. THE Application SHALL provide a control for selecting multiple Source_Documents simultaneously
7. THE Application SHALL provide a control for selecting a folder containing Source_Documents
8. WHEN a User selects a folder, THE Application SHALL scan the folder for all supported file formats
9. WHEN a User selects a folder, THE Application SHALL include all valid Source_Documents from the folder
10. WHEN files are selected, THE Application SHALL validate each file format
11. IF an unsupported file format is encountered, THEN THE Application SHALL skip the file and log a warning
12. WHEN valid Source_Documents are selected, THE Application SHALL display the count and total size of selected files
13. THE Application SHALL display a list of all selected Source_Documents with their file names

### Requirement 2: Template Management

**User Story:** As a user, I want to use multiple predefined templates or upload my own custom DOCX templates with Jinja2 syntax including nested loops, so that I can standardize document output formatting with flexibility and support complex hierarchical data structures.

#### Acceptance Criteria

1. THE Application SHALL provide multiple predefined DOCX Templates containing Jinja2 syntax
2. THE Application SHALL display a list of all available predefined Templates
3. THE Application SHALL allow Users to select any predefined Template from the list
4. THE Application SHALL provide a control for Users to upload custom DOCX files as Templates
5. WHEN a User uploads a custom Template, THE Application SHALL add it to the available Templates list
6. THE Application SHALL load DOCX files containing Jinja2 syntax as Templates
7. THE Application SHALL parse Jinja2 placeholders within Template files
8. THE Application SHALL parse nested Jinja2 loop structures within Template files
9. WHEN a Template contains nested loops, THE Application SHALL identify the hierarchical relationship between loop variables
10. WHEN a Template is loaded, THE Application SHALL validate Jinja2 syntax
11. IF a Template contains invalid Jinja2 syntax, THEN THE Application SHALL display an error message with syntax details
12. THE Application SHALL display the currently selected Template name
13. THE Application SHALL persist custom uploaded Templates in the application directory
14. THE Application SHALL allow Users to remove custom uploaded Templates from the list

### Requirement 3: Azure OpenAI Integration

**User Story:** As a user, I want to configure Azure OpenAI credentials, so that the application can use AI to extract and transform document content.

#### Acceptance Criteria

1. THE Application SHALL provide a configuration interface for Azure OpenAI settings
2. THE Application SHALL accept Azure OpenAI endpoint URL as Configuration
3. THE Application SHALL accept Azure OpenAI API key as Configuration
4. THE Application SHALL accept Azure OpenAI deployment name as Configuration
5. THE Application SHALL accept Azure OpenAI model version as Configuration
6. THE Application SHALL store the Azure OpenAI API key securely in Windows Credential Manager
7. THE Application SHALL store non-sensitive Configuration (endpoint, deployment name, model version) in local JSON files
8. WHEN Configuration is saved, THE Application SHALL validate connectivity to Azure_OpenAI_Service
9. IF Azure_OpenAI_Service connectivity fails, THEN THE Application SHALL display an error message with connection details

### Requirement 4: Content Extraction and Transformation

**User Story:** As a user, I want the application to dynamically extract Jinja2 variable keys from templates including nested loops and use AI to extract matching hierarchical content from my documents, so that the content can be intelligently mapped to any template structure with complex nested data.

#### Acceptance Criteria

1. WHEN a Template is selected, THE Application SHALL extract all Jinja2 variable keys from the Template
2. THE Application SHALL identify all Jinja2 placeholders including variables, loops, and conditionals
3. THE Application SHALL identify nested loop structures and their hierarchical relationships
4. THE Application SHALL build a JSON model structure based on the extracted Jinja2 keys
5. WHEN nested loops are detected, THE Application SHALL build a JSON model structure with nested arrays and objects matching the loop hierarchy
6. WHEN a Source_Document is provided, THE Application SHALL extract text content from the file
7. THE Application SHALL send extracted content to Azure_OpenAI_Service along with the JSON model structure
8. THE Application SHALL instruct Azure_OpenAI_Service to populate the JSON model structure with content from the Source_Document
9. WHEN nested data structures are present in the JSON model, THE Application SHALL instruct Azure_OpenAI_Service to populate nested arrays and objects appropriately
10. WHEN Azure_OpenAI_Service returns structured data, THE Application SHALL validate the data matches the expected JSON model
11. THE Application SHALL validate that nested arrays and objects in the returned data match the nested loop structure
12. THE Application SHALL map the structured data to Jinja2 placeholders in the Template
13. IF content extraction fails, THEN THE Application SHALL display an error message and allow retry
14. THE Application SHALL display extraction progress to the User
15. FOR ALL custom uploaded Templates, THE Application SHALL dynamically adapt the JSON model structure based on the Template's Jinja2 keys including nested loops

### Requirement 5: Document Conversion

**User Story:** As a user, I want to convert my uploaded documents to the template format, so that I can generate standardized output documents.

#### Acceptance Criteria

1. WHEN one or more Source_Documents and a Template are selected, THE Application SHALL enable the conversion action
2. WHEN conversion is initiated, THE Application SHALL render the Template with extracted content for each Source_Document
3. THE Application SHALL generate an Output_Document in DOCX format for each Source_Document
4. THE Application SHALL preserve Template formatting in each Output_Document
5. WHEN conversion completes, THE Application SHALL display a success message
6. IF conversion fails for any Source_Document, THEN THE Application SHALL display an error message with failure details for that file
7. WHEN converting a single Source_Document, THE Application SHALL allow Users to specify the Output_Document file name and location
8. WHEN converting multiple Source_Documents, THE Application SHALL allow Users to specify an output folder location
9. WHEN converting multiple Source_Documents, THE Application SHALL generate Output_Document file names based on Source_Document names

### Requirement 6: Windows Portable Application

**User Story:** As a user, I want a portable Windows application, so that I can run it without installation on any Windows machine.

#### Acceptance Criteria

1. THE Application SHALL run on Windows 10 and later versions
2. THE Application SHALL execute without requiring installation
3. THE Application SHALL store all Configuration and Templates in the application directory
4. THE Application SHALL not require administrator privileges to run
5. THE Application SHALL be distributed as a single executable or self-contained folder
6. WHEN the Application starts, THE Application SHALL initialize within 5 seconds on standard hardware

### Requirement 7: User Interface

**User Story:** As a user, I want an intuitive interface, so that I can easily upload files, configure settings, and perform conversions.

#### Acceptance Criteria

1. THE Application SHALL provide a graphical user interface
2. THE Application SHALL display file selection controls for single file, multiple files, and folder selection
3. THE Application SHALL display a list view showing all selected Source_Documents
4. THE Application SHALL display Template selection controls
5. THE Application SHALL display Azure OpenAI Configuration controls
6. THE Application SHALL display a conversion button
7. THE Application SHALL display conversion status and progress for both single and batch operations
8. WHEN an operation is in progress, THE Application SHALL disable conflicting actions
9. THE Application SHALL display all error messages in a user-readable format
10. WHEN batch processing is active, THE Application SHALL display a cancel button

### Requirement 8: Batch Processing

**User Story:** As a user, I want to process multiple documents in batch mode, so that I can efficiently convert many files without manual intervention for each one.

#### Acceptance Criteria

1. WHEN multiple Source_Documents are selected, THE Application SHALL process them sequentially
2. THE Application SHALL display batch processing progress showing current file and overall completion percentage
3. WHEN processing multiple Source_Documents, THE Application SHALL continue processing remaining files if one file fails
4. THE Application SHALL display a summary report after batch processing showing successful and failed conversions
5. THE Application SHALL allow Users to cancel batch processing at any time
6. WHEN batch processing is cancelled, THE Application SHALL complete the current file conversion and stop processing remaining files
7. FOR ALL successfully converted files in a batch, THE Application SHALL generate Output_Documents with unique names in the specified output folder
8. THE Application SHALL log each file conversion result during batch processing

### Requirement 9: Error Handling and Logging

**User Story:** As a user, I want clear error messages and logs, so that I can troubleshoot issues when conversions fail.

#### Acceptance Criteria

1. WHEN an error occurs, THE Application SHALL display a descriptive error message to the User
2. THE Application SHALL log all errors to a local log file
3. THE Application SHALL log Azure_OpenAI_Service API calls and responses
4. THE Application SHALL log file operations and conversion steps
5. THE Application SHALL store log files in the application directory
6. WHEN a critical error occurs, THE Application SHALL remain stable and allow the User to retry or exit gracefully
7. WHEN batch processing encounters errors, THE Application SHALL log each error with the associated Source_Document file name

### Requirement 10: AI-Assisted Template Creation

**User Story:** As a user, I want to upload a sample DOCX file and have the application suggest Jinja2 variable keys based on the content, so that I can easily create custom templates without manually identifying all the placeholders.

#### Acceptance Criteria

1. THE Application SHALL provide a control for uploading a sample DOCX file for template creation
2. WHEN a User uploads a sample DOCX file, THE Application SHALL extract text content from the file
3. THE Application SHALL send the extracted content to Azure_OpenAI_Service for analysis
4. THE Application SHALL instruct Azure_OpenAI_Service to identify patterns, sections, lists, and nested structures in the content
5. THE Application SHALL instruct Azure_OpenAI_Service to suggest appropriate Jinja2 variable keys based on the identified content structure
6. WHEN Azure_OpenAI_Service returns suggestions, THE Application SHALL display the suggested Jinja2 variable keys to the User
7. THE Application SHALL display suggested keys organized by content sections and hierarchical structure
8. THE Application SHALL allow Users to review the suggested Jinja2 variable keys
9. THE Application SHALL allow Users to modify suggested Jinja2 variable key names
10. THE Application SHALL allow Users to remove suggested Jinja2 variable keys
11. THE Application SHALL allow Users to add additional Jinja2 variable keys manually
12. WHEN the User accepts the suggestions, THE Application SHALL generate a new DOCX Template file
13. THE Application SHALL insert the accepted Jinja2 placeholders into the appropriate locations in the generated Template
14. WHEN nested structures are identified, THE Application SHALL generate nested Jinja2 loop syntax in the Template
15. THE Application SHALL allow Users to specify the output file name and location for the generated Template
16. WHEN the Template is generated, THE Application SHALL add it to the available Templates list
17. THE Application SHALL validate that the generated Template contains valid Jinja2 syntax
18. IF template generation fails, THEN THE Application SHALL display an error message with failure details
19. THE Application SHALL display template creation progress to the User
