# Implementation Plan: Document Template Converter

## Overview

This implementation plan breaks down the Document Template Converter into discrete coding tasks following a layered architecture approach. The application is a Windows portable Python application that converts PDF, TXT, DOCX, and MD files to DOCX using Jinja2 templates with Azure OpenAI integration for intelligent content extraction.

Implementation follows this sequence:
1. Project setup and data models
2. Infrastructure layer (config, file handling, logging)
3. Service layer (document extraction, Jinja2 parsing, AI service, rendering)
4. Application layer (controllers and business logic)
5. Presentation layer (GUI components)
6. Integration and packaging

## Tasks

- [ ] 1. Set up project structure and dependencies
  - Create Python virtual environment (venv) in project root
  - Activate virtual environment
  - Create directory structure (gui/, controllers/, services/, infrastructure/, models/, templates/, config/, logs/)
  - Create requirements.txt with dependencies: tkinter, jinja2, python-docx, pdfplumber, markdown, openai, keyring, docxtpl, hypothesis (for testing)
  - Install dependencies in virtual environment using pip install -r requirements.txt
  - Create main.py entry point with basic application initialization
  - Set up .gitignore for Python project (include venv/)
  - _Requirements: 6.3, 6.5_

- [ ] 2. Implement data models
  - [ ] 2.1 Create Template model
    - Write Template dataclass with id, name, file_path, is_predefined, created_at, structure fields
    - Implement to_dict() and from_dict() serialization methods
    - _Requirements: 2.1, 2.2, 2.13_
  
  - [ ] 2.2 Create Document model
    - Write Document dataclass with file_path, file_name, file_format, file_size, content fields
    - Implement extract_content() method
    - _Requirements: 1.1, 1.2, 1.3, 1.4_
  
  - [ ] 2.3 Create AzureConfig model
    - Write AzureConfig dataclass with base_url, api_key, model, max_tokens, temperature fields
    - Implement to_dict() method that excludes api_key
    - Implement from_dict() method that accepts api_key separately
    - Implement validate() method for configuration validation
    - _Requirements: 3.2, 3.3, 3.4, 3.5, 3.6_
  
  - [ ] 2.4 Create result models
    - Write ConversionResult dataclass with success, source_file, output_file, error_message, processing_time fields
    - Write BatchResult dataclass with total_files, successful, failed, results, total_time fields
    - Write ValidationResult dataclass with is_valid, errors, warnings fields
    - Write CancelToken class with cancel() and is_cancelled() methods
    - _Requirements: 5.5, 5.6, 8.4_
  
  - [ ] 2.5 Create Jinja2 structure models
    - Write LoopStructure dataclass with variable_name, loop_variable, nested_variables, nested_loops, depth fields
    - Write TemplateStructure dataclass with simple_variables, loops, conditionals fields
    - Write JSONSchema dataclass with schema field
    - _Requirements: 2.7, 2.8, 2.9, 4.4_

- [ ] 3. Implement infrastructure layer
  - [ ] 3.1 Create Logger service
    - Write Logger class with __init__, info(), warning(), error(), debug() methods
    - Configure logging to file with rotation (max 10MB, keep 5 files)
    - Set up log format with timestamp, level, component name, and message
    - Create logs directory if it doesn't exist
    - _Requirements: 9.2, 9.3, 9.4, 9.5_
  
  - [ ]* 3.2 Write unit tests for Logger
    - Test log file creation and writing
    - Test log rotation behavior
    - Test different log levels
    - _Requirements: 9.2, 9.4_
  
  - [ ] 3.3 Create FileHandler utility
    - Write FileHandler class with static methods: validate_file_format(), scan_folder(), get_file_size(), ensure_directory_exists(), copy_file()
    - Implement file format validation against allowed extensions
    - Implement recursive folder scanning for supported formats
    - _Requirements: 1.7, 1.8, 1.9, 1.10, 1.11_
  
  - [ ]* 3.4 Write property test for FileHandler
    - **Property 1: Supported File Format Acceptance**
    - **Validates: Requirements 1.1, 1.2, 1.3, 1.4**
  
  - [ ]* 3.5 Write property test for folder scanning
    - **Property 2: Folder Scanning Completeness**
    - **Validates: Requirements 1.8, 1.9**
  
  - [ ]* 3.6 Write unit tests for FileHandler
    - Test file format validation with valid and invalid extensions
    - Test folder scanning with mixed file types
    - Test file size calculation
    - _Requirements: 1.10, 1.11_
  
  - [ ] 3.7 Create ConfigManager service
    - Write ConfigManager class with __init__, load_azure_config(), save_azure_config(), load_user_templates(), save_user_templates() methods
    - Implement _store_api_key_securely() using keyring library with service name "DocumentTemplateConverter_AzureOpenAI"
    - Implement _retrieve_api_key_securely() using keyring library
    - Implement _delete_api_key_securely() using keyring library
    - Ensure API key is never written to JSON files
    - Store non-sensitive config (base_url, model, max_tokens, temperature) in azure_config.json
    - Store user templates list in user_templates.json
    - _Requirements: 3.6, 3.7, 2.13_
  
  - [ ]* 3.8 Write property test for configuration persistence
    - **Property 14: Configuration Persistence Round Trip**
    - **Validates: Requirements 3.6, 3.7**
  
  - [ ]* 3.9 Write property test for API key security
    - **Property 15: API Key Secure Storage Isolation**
    - **Validates: Requirements 3.6**
  
  - [ ]* 3.10 Write unit tests for ConfigManager
    - Test Azure config save and load with Windows Credential Manager
    - Test API key storage and retrieval from Windows Credential Manager
    - Test API key deletion from Windows Credential Manager
    - Verify API key is not in JSON files
    - Test user templates persistence
    - Test handling of missing configuration files
    - _Requirements: 3.6, 3.7, 2.13_

- [ ] 4. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement service layer - Document extraction
  - [ ] 5.1 Create DocumentExtractor service
    - Write DocumentExtractor class with extract_text(), _extract_from_pdf(), _extract_from_docx(), _extract_from_txt(), _extract_from_md(), get_supported_formats() methods
    - Implement PDF extraction using pdfplumber
    - Implement DOCX extraction using python-docx
    - Implement TXT extraction with encoding detection
    - Implement MD extraction as plain text
    - _Requirements: 4.6, 1.1, 1.2, 1.3, 1.4_
  
  - [ ]* 5.2 Write property test for document extraction
    - **Property 17: Document Content Extraction**
    - **Validates: Requirements 4.6**
  
  - [ ]* 5.3 Write unit tests for DocumentExtractor
    - Test extraction from valid PDF, DOCX, TXT, MD files
    - Test handling of corrupted files
    - Test handling of empty files
    - Test handling of files with special characters
    - _Requirements: 4.6, 1.1, 1.2, 1.3, 1.4_

- [ ] 6. Implement service layer - Jinja2 parsing
  - [ ] 6.1 Create Jinja2Parser service
    - Write Jinja2Parser class with parse_template(), extract_variables(), extract_loops(), build_json_schema(), validate_jinja2_syntax() methods
    - Implement AST parsing using jinja2.Environment.parse()
    - Implement variable extraction from jinja2.nodes.Name nodes
    - Implement loop extraction from jinja2.nodes.For nodes with nesting support
    - Implement conditional extraction from jinja2.nodes.If nodes
    - Build hierarchical LoopStructure for nested loops
    - Generate JSON schema with appropriate types (string, array, object)
    - _Requirements: 2.7, 2.8, 2.9, 2.10, 4.1, 4.2, 4.3, 4.4, 4.5_
  
  - [ ]* 6.2 Write property test for Jinja2 variable extraction
    - **Property 8: Jinja2 Variable Extraction**
    - **Validates: Requirements 2.7, 4.1, 4.2**
  
  - [ ]* 6.3 Write property test for nested loop identification
    - **Property 9: Nested Loop Structure Identification**
    - **Validates: Requirements 2.8, 2.9, 4.3**
  
  - [ ]* 6.4 Write property test for JSON schema generation
    - **Property 16: JSON Schema Generation**
    - **Validates: Requirements 4.4, 4.5**
  
  - [ ]* 6.5 Write unit tests for Jinja2Parser
    - Test parsing simple variables
    - Test parsing single-level loops
    - Test parsing nested loops (2-3 levels deep)
    - Test parsing conditionals
    - Test detection of invalid syntax
    - Test JSON schema generation for various structures
    - _Requirements: 2.7, 2.8, 2.9, 2.10, 4.1, 4.2, 4.3, 4.4_

- [ ] 7. Implement service layer - Azure AI integration
  - [ ] 7.1 Create AzureAIService
    - Write AzureAIService class with __init__, extract_structured_content(), test_connection(), _build_extraction_prompt(), _validate_response() methods
    - Initialize OpenAI client with custom base_url from config
    - Implement structured content extraction using chat.completions.create() with JSON mode
    - Build extraction prompt with system and user messages
    - Set temperature to 0.1 for consistency
    - Implement retry logic with exponential backoff for rate limits and timeouts (max 3 retries)
    - Validate response against JSON schema
    - _Requirements: 3.8, 4.7, 4.8, 4.9, 4.10, 4.11_
  
  - [ ]* 7.2 Write property test for AI service request completeness
    - **Property 18: AI Service Request Completeness**
    - **Validates: Requirements 4.7**
  
  - [ ]* 7.3 Write property test for AI response validation
    - **Property 19: AI Response Validation**
    - **Validates: Requirements 4.10, 4.11**
  
  - [ ]* 7.4 Write unit tests for AzureAIService
    - Test successful content extraction with mocked API responses
    - Test rate limiting with retry logic
    - Test authentication errors
    - Test malformed responses
    - Test connection testing
    - _Requirements: 3.8, 3.9, 4.7, 4.10_

- [ ] 8. Implement service layer - DOCX rendering
  - [ ] 8.1 Create DocxRenderer service
    - Write DocxRenderer class with render_template(), _render_with_jinja2() methods
    - Implement template rendering using docxtpl library
    - Preserve formatting (fonts, styles, tables, spacing)
    - Support nested loops in tables and paragraphs
    - _Requirements: 5.2, 5.3, 5.4_
  
  - [ ]* 8.2 Write property test for template rendering
    - **Property 21: Template Rendering**
    - **Validates: Requirements 5.2**
  
  - [ ]* 8.3 Write property test for formatting preservation
    - **Property 23: Template Formatting Preservation**
    - **Validates: Requirements 5.4**
  
  - [ ]* 8.4 Write unit tests for DocxRenderer
    - Test rendering simple templates
    - Test rendering templates with loops
    - Test rendering templates with nested loops
    - Test formatting preservation
    - Test handling of missing data
    - _Requirements: 5.2, 5.3, 5.4_

- [ ] 9. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Implement application layer - Conversion controller
  - [ ] 10.1 Create ConversionController
    - Write ConversionController class with __init__, convert_document(), _extract_source_content(), _parse_template_structure(), _extract_structured_data(), _render_output() methods
    - Orchestrate conversion flow: extract content → parse template → call AI service → validate response → render output
    - Implement error handling for each step
    - Log all operations and errors
    - Return ConversionResult with success status and details
    - _Requirements: 5.1, 5.2, 5.3, 4.12, 4.13, 4.14_
  
  - [ ]* 10.2 Write property test for data to template mapping
    - **Property 20: Data to Template Mapping**
    - **Validates: Requirements 4.12**
  
  - [ ]* 10.3 Write property test for DOCX output generation
    - **Property 22: DOCX Output Generation**
    - **Validates: Requirements 5.3**
  
  - [ ]* 10.4 Write integration tests for ConversionController
    - Test end-to-end conversion flow with mocked AI service
    - Test error handling at each step
    - Test logging of operations
    - _Requirements: 5.1, 5.2, 5.3, 5.5, 5.6_

- [ ] 11. Implement application layer - Template manager
  - [ ] 11.1 Create TemplateManager
    - Write TemplateManager class with __init__, get_all_templates(), get_template_by_id(), add_custom_template(), remove_custom_template(), validate_template(), load_predefined_templates() methods
    - Load predefined templates from templates/ directory on initialization
    - Implement custom template upload with validation
    - Parse template structure using Jinja2Parser
    - Persist custom templates list using ConfigManager
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.10, 2.11, 2.12, 2.13, 2.14, 4.15_
  
  - [ ]* 11.2 Write property test for template list addition
    - **Property 6: Template List Addition**
    - **Validates: Requirements 2.5**
  
  - [ ]* 11.3 Write property test for template loading
    - **Property 7: Template Loading**
    - **Validates: Requirements 2.6**
  
  - [ ]* 11.4 Write property test for Jinja2 syntax validation
    - **Property 10: Jinja2 Syntax Validation**
    - **Validates: Requirements 2.10**
  
  - [ ]* 11.5 Write property test for template persistence
    - **Property 12: Template Persistence Round Trip**
    - **Validates: Requirements 2.13**
  
  - [ ]* 11.6 Write property test for template removal
    - **Property 13: Template Removal**
    - **Validates: Requirements 2.14**
  
  - [ ]* 11.7 Write property test for dynamic schema adaptation
    - **Property 21: Dynamic Schema Adaptation**
    - **Validates: Requirements 4.15**
  
  - [ ]* 11.8 Write unit tests for TemplateManager
    - Test loading predefined templates
    - Test adding custom templates
    - Test removing custom templates
    - Test template validation with valid and invalid Jinja2
    - Test template retrieval by ID
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.10, 2.11, 2.13, 2.14_

- [ ] 12. Implement application layer - Batch processor
  - [ ] 12.1 Create BatchProcessor
    - Write BatchProcessor class with __init__, process_batch(), _generate_output_filename() methods
    - Implement sequential processing of multiple files
    - Call progress_callback for each file with current index, filename, and status
    - Check cancel_token before processing each file
    - Continue processing remaining files if one fails
    - Generate unique output filenames based on source filenames
    - Return BatchResult with summary statistics
    - Log each file conversion result
    - _Requirements: 8.1, 8.2, 8.3, 8.5, 8.6, 8.7, 8.8, 5.9_
  
  - [ ]* 12.2 Write property test for sequential batch processing
    - **Property 27: Sequential Batch Processing**
    - **Validates: Requirements 8.1**
  
  - [ ]* 12.3 Write property test for batch error resilience
    - **Property 28: Batch Error Resilience**
    - **Validates: Requirements 8.3**
  
  - [ ]* 12.4 Write property test for batch cancellation
    - **Property 29: Batch Cancellation Behavior**
    - **Validates: Requirements 8.6**
  
  - [ ]* 12.5 Write property test for batch output filename generation
    - **Property 24: Batch Output Filename Generation**
    - **Validates: Requirements 5.9, 8.7**
  
  - [ ]* 12.6 Write property test for batch logging
    - **Property 30: Batch Conversion Logging**
    - **Validates: Requirements 8.8**
  
  - [ ]* 12.7 Write integration tests for BatchProcessor
    - Test batch processing with multiple files
    - Test error handling with mixed success/failure
    - Test cancellation during batch processing
    - Test progress callback invocation
    - Test output filename generation
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7_

- [ ] 13. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 14. Implement presentation layer - File selector widget
  - [ ] 14.1 Create FileSelectorWidget
    - Write FileSelectorWidget class with __init__, select_single_file(), select_multiple_files(), select_folder(), display_selected_files(), get_selected_files() methods
    - Implement file dialog for single file selection with format filter
    - Implement file dialog for multiple file selection with format filter
    - Implement folder dialog for folder selection
    - Display selected files in a listbox with scrollbar
    - Show file count and total size
    - _Requirements: 1.5, 1.6, 1.7, 1.12, 1.13, 7.2, 7.3_
  
  - [ ]* 14.2 Write unit tests for FileSelectorWidget
    - Test file selection dialogs (mocked)
    - Test file list display
    - Test file count and size calculation
    - _Requirements: 1.5, 1.6, 1.7, 1.12, 1.13_

- [ ] 15. Implement presentation layer - Template selector widget
  - [ ] 15.1 Create TemplateSelectorWidget
    - Write TemplateSelectorWidget class with __init__, refresh_template_list(), on_template_select(), on_upload_template(), on_remove_template(), get_selected_template() methods
    - Display templates in a listbox with predefined and custom sections
    - Implement upload button that calls TemplateManager.add_custom_template()
    - Implement remove button that calls TemplateManager.remove_custom_template()
    - Show selected template name
    - Refresh list after upload or removal
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 2.12, 2.14, 7.4_
  
  - [ ]* 15.2 Write unit tests for TemplateSelectorWidget
    - Test template list display
    - Test template selection
    - Test upload functionality (mocked)
    - Test remove functionality (mocked)
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 2.14_

- [ ] 16. Implement presentation layer - Configuration dialog
  - [ ] 16.1 Create ConfigDialog
    - Write ConfigDialog class with __init__, show(), on_save(), on_test_connection(), validate_inputs() methods
    - Create modal dialog with input fields for base_url, api_key, model, max_tokens, temperature
    - Implement save button that calls ConfigManager.save_azure_config()
    - Implement test connection button that calls AzureAIService.test_connection()
    - Validate inputs before saving (non-empty, valid URL format, valid numeric ranges)
    - Display success or error messages
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.8, 3.9, 7.5_
  
  - [ ]* 16.2 Write unit tests for ConfigDialog
    - Test input validation
    - Test save functionality (mocked)
    - Test connection testing (mocked)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.8_

- [ ] 17. Implement presentation layer - Progress dialog
  - [ ] 17.1 Create ProgressDialog
    - Write ProgressDialog class with __init__, show(), update_progress(), on_cancel(), show_summary() methods
    - Create modal dialog with progress bar, current file label, status label
    - Update progress bar and labels on each file processed
    - Implement cancel button that sets cancel_token
    - Display summary with successful/failed counts and error list
    - _Requirements: 7.7, 8.2, 8.4, 8.5, 8.10_
  
  - [ ]* 17.2 Write unit tests for ProgressDialog
    - Test progress updates
    - Test cancel functionality
    - Test summary display
    - _Requirements: 7.7, 8.2, 8.4, 8.5_

- [ ] 18. Implement presentation layer - Main window
  - [ ] 18.1 Create MainWindow
    - Write MainWindow class with __init__, show(), on_file_select(), on_folder_select(), on_template_select(), on_convert_click(), on_config_click(), update_status(), show_error() methods
    - Create main window layout with FileSelectorWidget, TemplateSelectorWidget, convert button, config button, status bar
    - Wire file selection to FileSelectorWidget callbacks
    - Wire template selection to TemplateSelectorWidget callbacks
    - Implement convert button that calls ConversionController or BatchProcessor based on file count
    - Implement config button that opens ConfigDialog
    - Display status messages and errors in status bar and message boxes
    - Disable convert button during operations
    - Show ProgressDialog for batch operations
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 7.9, 5.1, 5.5, 5.6, 5.7, 5.8_
  
  - [ ]* 18.2 Write integration tests for MainWindow
    - Test file selection flow
    - Test template selection flow
    - Test conversion flow (mocked)
    - Test batch processing flow (mocked)
    - Test configuration flow (mocked)
    - Test error display
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 5.1_

- [ ] 19. Implement main application entry point
  - [ ] 19.1 Create main.py
    - Initialize Logger
    - Initialize ConfigManager
    - Initialize FileHandler
    - Initialize DocumentExtractor
    - Initialize Jinja2Parser
    - Load Azure config from ConfigManager
    - Initialize AzureAIService with config (or show config dialog if missing)
    - Initialize DocxRenderer
    - Initialize ConversionController with all services
    - Initialize TemplateManager
    - Initialize BatchProcessor
    - Create tkinter root window
    - Initialize MainWindow with all controllers
    - Start tkinter main loop
    - Handle application startup errors gracefully
    - _Requirements: 6.1, 6.2, 6.4, 6.6, 7.1_
  
  - [ ]* 19.2 Write integration test for application startup
    - Test application initialization
    - Test handling of missing configuration
    - Test handling of startup errors
    - _Requirements: 6.1, 6.2, 6.4, 6.6_

- [ ] 20. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 21. Create predefined templates
  - [ ] 21.1 Create sample predefined templates
    - Create at least 3 predefined DOCX templates with Jinja2 syntax
    - Include templates with simple variables, single-level loops, and nested loops
    - Save templates in templates/ directory
    - Document template structure and expected data format
    - _Requirements: 2.1_

- [ ] 22. Implement error handling and logging enhancements
  - [ ] 22.1 Add comprehensive error handling
    - Implement ErrorHandler class with handle_file_error(), handle_azure_error(), handle_template_error(), handle_conversion_error() methods
    - Add error handling to all service methods
    - Add error handling to all controller methods
    - Ensure all errors are logged with context
    - Ensure all errors display user-friendly messages
    - _Requirements: 9.1, 9.2, 9.6_
  
  - [ ]* 22.2 Write property tests for error logging
    - **Property 31: Error Logging**
    - **Validates: Requirements 9.2**
  
  - [ ]* 22.3 Write property tests for API call logging
    - **Property 32: API Call Logging**
    - **Validates: Requirements 9.3**
  
  - [ ]* 22.4 Write property tests for file operation logging
    - **Property 33: File Operation Logging**
    - **Validates: Requirements 9.4**
  
  - [ ]* 22.5 Write property tests for log file location
    - **Property 34: Log File Location**
    - **Validates: Requirements 9.5**
  
  - [ ]* 22.6 Write property tests for batch error logging
    - **Property 35: Batch Error Logging with Context**
    - **Validates: Requirements 9.7**
  
  - [ ]* 22.7 Write unit tests for ErrorHandler
    - Test file error handling
    - Test Azure error handling with retry logic
    - Test template error handling
    - Test conversion error handling
    - _Requirements: 9.1, 9.2, 9.6_

- [ ] 23. Packaging and distribution
  - [ ] 23.1 Create PyInstaller configuration
    - Create pyinstaller.spec file for Windows executable
    - Configure to include all dependencies (tkinter, jinja2, python-docx, pdfplumber, markdown, openai, keyring, docxtpl)
    - Configure to include templates/ directory
    - Configure to create config/ and logs/ directories on first run
    - Set application icon and metadata
    - Test executable generation
    - _Requirements: 6.2, 6.5_
  
  - [ ] 23.2 Create distribution package
    - Build Windows executable using PyInstaller
    - Test executable on clean Windows machine
    - Create README with usage instructions
    - Create LICENSE file
    - Package executable with templates/ directory
    - _Requirements: 6.1, 6.2, 6.5_

- [ ] 24. Final integration testing and validation
  - [ ]* 24.1 Run end-to-end integration tests
    - Test complete conversion flow with real files
    - Test batch processing with multiple files
    - Test all error scenarios
    - Test configuration persistence
    - Test template management
    - Verify all requirements are met
    - _Requirements: All_
  
  - [ ] 24.2 Performance testing
    - Test conversion time for various document sizes
    - Test batch processing throughput
    - Test memory usage during large file processing
    - Test application startup time
    - Ensure startup time < 5 seconds
    - _Requirements: 6.6_
  
  - [ ] 24.3 Security validation
    - Verify API key is stored in Windows Credential Manager
    - Verify API key is not in JSON files
    - Verify API key is not in log files
    - Test API key retrieval and deletion
    - _Requirements: 3.6_

- [ ] 25. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- The implementation uses Python 3.10+ with tkinter for GUI
- All development should be done within a Python virtual environment (venv)
- All dependencies should be installed in the virtual environment
- Windows Credential Manager integration via keyring library ensures secure API key storage
- PyInstaller creates a portable Windows executable
- All 35 correctness properties from the design document are covered by property tests
