# Design Document: Document Template Converter

## Overview

The Document Template Converter is a Windows portable application built with Python that converts various document formats (PDF, TXT, DOCX, MD) into standardized DOCX outputs using Jinja2 templates. The application leverages Azure OpenAI for intelligent content extraction and supports both single-file and batch processing workflows.

### Key Design Goals

1. **Portability**: Single executable Windows application requiring no installation
2. **Flexibility**: Support for predefined and custom user templates with dynamic Jinja2 parsing
3. **Intelligence**: AI-powered content extraction that adapts to template structure
4. **Scalability**: Efficient batch processing of multiple documents
5. **Maintainability**: Modular architecture with clear separation of concerns

### Technology Stack

- **Language**: Python 3.10+
- **GUI Framework**: tkinter (built-in, no external dependencies)
- **Template Engine**: Jinja2
- **Document Processing**: python-docx, pdfplumber, markdown
- **AI Integration**: OpenAI Python SDK (openai package) with custom base_url for Azure endpoint
- **Packaging**: PyInstaller for Windows executable generation
- **Configuration Storage**: JSON files in application directory (non-sensitive data)
- **Secure Credential Storage**: Windows Credential Manager via keyring library
- **Logging**: Python logging module

## Architecture

### High-Level Architecture

The application follows a layered architecture pattern with clear separation between presentation, business logic, and data access layers:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Presentation Layer                            │
│                      (GUI - tkinter based)                           │
└─────────────────────────────────────────────────────────────────────┘
                                  │
┌─────────────────────────────────────────────────────────────────────┐
│                       Application Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Conversion  │  │   Template   │  │    Batch     │              │
│  │  Controller  │  │   Manager    │  │  Processor   │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                                  │
┌─────────────────────────────────────────────────────────────────────┐
│                         Service Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Document   │  │    Jinja2    │  │  Azure AI    │              │
│  │   Extractor  │  │    Parser    │  │   Service    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  ┌──────────────┐  ┌──────────────────────────────────┐            │
│  │  Template    │  │      Template Generator          │            │
│  │  Creation    │  │         Service                  │            │
│  │  Service     │  │                                  │            │
│  └──────────────┘  └──────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────────────┘
                                  │
┌─────────────────────────────────────────────────────────────────────┐
│                      Infrastructure Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │    Config    │  │   File I/O   │  │   Logging    │              │
│  │   Manager    │  │   Handler    │  │   Service    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

**Single File Conversion Flow:**
```
User → GUI → ConversionController → DocumentExtractor → AzureAIService
                                  ↓
                            Jinja2Parser
                                  ↓
                          Template Renderer → Output DOCX
```

**Batch Processing Flow:**
```
User → GUI → BatchProcessor → [For each file] → ConversionController
                                                        ↓
                                                  (same as single)
                                                        ↓
                                              Progress Callback → GUI
```

**AI-Assisted Template Creation Flow:**
```
User → GUI → TemplateCreationDialog → DocumentExtractor → Extract Content
                                              ↓
                                    TemplateCreationService
                                              ↓
                                       AzureAIService (analyze content)
                                              ↓
                                    Display Suggestions → User Review/Edit
                                              ↓
                                    TemplateGeneratorService
                                              ↓
                                    Generate DOCX with Jinja2 → Validate
                                              ↓
                                       TemplateManager (add to list)
```

### Directory Structure

```
document-template-converter/
├── main.py                          # Application entry point
├── gui/
│   ├── __init__.py
│   ├── main_window.py              # Main application window
│   ├── file_selector.py            # File/folder selection widgets
│   ├── template_selector.py        # Template management UI
│   ├── config_dialog.py            # Azure OpenAI configuration dialog
│   ├── progress_dialog.py          # Batch processing progress display
│   └── template_creation_dialog.py # AI-assisted template creation UI
├── controllers/
│   ├── __init__.py
│   ├── conversion_controller.py    # Orchestrates conversion process
│   ├── template_manager.py         # Template CRUD operations
│   └── batch_processor.py          # Batch processing logic
├── services/
│   ├── __init__.py
│   ├── document_extractor.py       # Extract text from various formats
│   ├── jinja2_parser.py            # Parse Jinja2 templates and extract keys
│   ├── azure_ai_service.py         # Azure OpenAI integration
│   ├── docx_renderer.py            # Render Jinja2 templates to DOCX
│   ├── template_creation_service.py # AI-based template suggestion
│   └── template_generator_service.py # Generate DOCX with Jinja2 placeholders
├── infrastructure/
│   ├── __init__.py
│   ├── config_manager.py           # Configuration persistence
│   ├── file_handler.py             # File I/O operations
│   └── logger.py                   # Logging configuration
├── models/
│   ├── __init__.py
│   ├── template.py                 # Template data model
│   ├── document.py                 # Document data model
│   ├── config.py                   # Configuration data model
│   └── template_suggestion.py      # Template suggestion data model
├── templates/                       # Predefined templates directory
│   ├── template1.docx
│   ├── template2.docx
│   └── ...
├── config/                          # Configuration files
│   ├── azure_config.json           # Non-sensitive Azure config (API key in Windows Credential Manager)
│   └── user_templates.json
└── logs/                            # Application logs
    └── app.log
```

## Components and Interfaces

### 1. Presentation Layer Components

#### MainWindow
**Responsibility**: Primary application window and user interaction orchestration

**Interface**:
```python
class MainWindow:
    def __init__(self, root: tk.Tk)
    def show(self) -> None
    def on_file_select(self, files: List[str]) -> None
    def on_folder_select(self, folder: str) -> None
    def on_template_select(self, template_id: str) -> None
    def on_convert_click(self) -> None
    def on_config_click(self) -> None
    def update_status(self, message: str) -> None
    def show_error(self, error: str) -> None
```

#### FileSelectorWidget
**Responsibility**: File and folder selection UI component

**Interface**:
```python
class FileSelectorWidget:
    def __init__(self, parent: tk.Widget, callback: Callable)
    def select_single_file(self) -> Optional[str]
    def select_multiple_files(self) -> List[str]
    def select_folder(self) -> Optional[str]
    def display_selected_files(self, files: List[str]) -> None
    def get_selected_files(self) -> List[str]
```

#### TemplateSelectorWidget
**Responsibility**: Template selection and management UI

**Interface**:
```python
class TemplateSelectorWidget:
    def __init__(self, parent: tk.Widget, template_manager: TemplateManager)
    def refresh_template_list(self) -> None
    def on_template_select(self, template_id: str) -> None
    def on_upload_template(self) -> None
    def on_remove_template(self, template_id: str) -> None
    def get_selected_template(self) -> Optional[Template]
```

#### ConfigDialog
**Responsibility**: Azure OpenAI configuration interface

**Interface**:
```python
class ConfigDialog:
    def __init__(self, parent: tk.Widget, config_manager: ConfigManager)
    def show(self) -> None
    def on_save(self) -> None
    def on_test_connection(self) -> None
    def validate_inputs(self) -> bool
```

#### ProgressDialog
**Responsibility**: Display batch processing progress

**Interface**:
```python
class ProgressDialog:
    def __init__(self, parent: tk.Widget, total_files: int)
    def show(self) -> None
    def update_progress(self, current: int, filename: str, status: str) -> None
    def on_cancel(self) -> None
    def show_summary(self, successful: int, failed: int, errors: List[str]) -> None
```

#### TemplateCreationDialog
**Responsibility**: AI-assisted template creation interface

**Interface**:
```python
class TemplateCreationDialog:
    def __init__(
        self,
        parent: tk.Widget,
        template_creation_service: TemplateCreationService,
        template_generator_service: TemplateGeneratorService,
        template_manager: TemplateManager
    )
    
    def show(self) -> None
    def on_upload_sample(self) -> None
    def on_analyze_content(self) -> None
    def display_suggestions(self, suggestions: TemplateSuggestion) -> None
    def on_modify_key(self, key_id: str, new_name: str) -> None
    def on_remove_key(self, key_id: str) -> None
    def on_add_key(self, key_name: str, location: str) -> None
    def on_generate_template(self) -> None
    def update_progress(self, message: str) -> None
    def show_error(self, error: str) -> None
```

### 2. Application Layer Components

#### ConversionController
**Responsibility**: Orchestrate the document conversion process

**Interface**:
```python
class ConversionController:
    def __init__(
        self,
        document_extractor: DocumentExtractor,
        jinja2_parser: Jinja2Parser,
        azure_ai_service: AzureAIService,
        docx_renderer: DocxRenderer,
        logger: Logger
    )
    
    def convert_document(
        self,
        source_path: str,
        template: Template,
        output_path: str
    ) -> ConversionResult
    
    def _extract_source_content(self, source_path: str) -> str
    def _parse_template_structure(self, template: Template) -> JSONSchema
    def _extract_structured_data(
        self,
        content: str,
        schema: JSONSchema
    ) -> Dict[str, Any]
    def _render_output(
        self,
        template: Template,
        data: Dict[str, Any],
        output_path: str
    ) -> None
```

#### TemplateManager
**Responsibility**: Manage predefined and custom templates

**Interface**:
```python
class TemplateManager:
    def __init__(
        self,
        config_manager: ConfigManager,
        jinja2_parser: Jinja2Parser,
        logger: Logger
    )
    
    def get_all_templates(self) -> List[Template]
    def get_template_by_id(self, template_id: str) -> Optional[Template]
    def add_custom_template(self, file_path: str) -> Template
    def remove_custom_template(self, template_id: str) -> bool
    def validate_template(self, file_path: str) -> ValidationResult
    def load_predefined_templates(self) -> List[Template]
```

#### BatchProcessor
**Responsibility**: Process multiple documents sequentially

**Interface**:
```python
class BatchProcessor:
    def __init__(
        self,
        conversion_controller: ConversionController,
        logger: Logger
    )
    
    def process_batch(
        self,
        source_files: List[str],
        template: Template,
        output_folder: str,
        progress_callback: Callable[[int, str, str], None],
        cancel_token: CancelToken
    ) -> BatchResult
    
    def _generate_output_filename(
        self,
        source_path: str,
        output_folder: str
    ) -> str
```

### 3. Service Layer Components

#### DocumentExtractor
**Responsibility**: Extract text content from various document formats

**Interface**:
```python
class DocumentExtractor:
    def extract_text(self, file_path: str) -> str
    def _extract_from_pdf(self, file_path: str) -> str
    def _extract_from_docx(self, file_path: str) -> str
    def _extract_from_txt(self, file_path: str) -> str
    def _extract_from_md(self, file_path: str) -> str
    def get_supported_formats(self) -> List[str]
```

**Implementation Notes**:
- PDF: Use `pdfplumber` for robust text extraction with layout preservation
- DOCX: Use `python-docx` to extract text from paragraphs and tables
- TXT: Standard file reading with encoding detection
- MD: Read as plain text (Markdown syntax preserved)

#### Jinja2Parser
**Responsibility**: Parse Jinja2 templates and extract variable structure

**Interface**:
```python
class Jinja2Parser:
    def __init__(self)
    
    def parse_template(self, template_path: str) -> TemplateStructure
    def extract_variables(self, template_ast: jinja2.nodes.Template) -> List[str]
    def extract_loops(self, template_ast: jinja2.nodes.Template) -> List[LoopStructure]
    def build_json_schema(self, structure: TemplateStructure) -> JSONSchema
    def validate_jinja2_syntax(self, template_path: str) -> ValidationResult
```

**Key Implementation Details**:
```python
@dataclass
class LoopStructure:
    variable_name: str          # e.g., "items"
    loop_variable: str          # e.g., "item"
    nested_variables: List[str] # e.g., ["item.name", "item.price"]
    nested_loops: List['LoopStructure']  # Recursive for nested loops
    depth: int

@dataclass
class TemplateStructure:
    simple_variables: List[str]  # e.g., ["title", "author"]
    loops: List[LoopStructure]
    conditionals: List[str]

@dataclass
class JSONSchema:
    schema: Dict[str, Any]  # JSON Schema format
```

**Parsing Strategy**:
1. Use `jinja2.Environment.parse()` to get AST
2. Walk AST nodes to identify:
   - `jinja2.nodes.Name` for variables
   - `jinja2.nodes.For` for loops
   - `jinja2.nodes.If` for conditionals
3. Build hierarchical structure for nested loops
4. Generate JSON schema with appropriate types (string, array, object)

#### AzureAIService
**Responsibility**: Integrate with Azure OpenAI for content extraction and template suggestion

**Interface**:
```python
class AzureAIService:
    def __init__(self, config: AzureConfig, logger: Logger)
    
    def extract_structured_content(
        self,
        source_content: str,
        json_schema: JSONSchema
    ) -> Dict[str, Any]
    
    def analyze_for_template_creation(
        self,
        sample_content: str
    ) -> Dict[str, Any]
    
    def test_connection(self) -> bool
    def _build_extraction_prompt(
        self,
        content: str,
        schema: JSONSchema
    ) -> str
    def _build_template_analysis_prompt(
        self,
        content: str
    ) -> str
    def _validate_response(
        self,
        response: Dict[str, Any],
        schema: JSONSchema
    ) -> bool
```

**Prompt Engineering Strategy**:
```
System Prompt:
"You are a document content extraction assistant. Extract information from 
the provided document and structure it according to the given JSON schema. 
For nested arrays, identify all relevant items in the document."

User Prompt:
"Document Content:
{source_content}

JSON Schema:
{json_schema}

Extract and structure the content according to the schema. Return valid JSON only."
```

**API Configuration**:
- Use OpenAI client with custom base_url: `openai.OpenAI(base_url=config.base_url, api_key=config.api_key)`
- Call `client.chat.completions.create(model=config.model, messages=[...])`
- Use JSON mode (`response_format={"type": "json_object"}`)
- Temperature: 0.1 (low for consistency)
- Max tokens: 4000 (configurable)
- Retry logic with exponential backoff

**Implementation Example**:
```python
import openai

class AzureAIService:
    def __init__(self, config: AzureConfig, logger: Logger):
        self.config = config
        self.logger = logger
        self.client = openai.OpenAI(
            base_url=config.base_url,
            api_key=config.api_key
        )
    
    def extract_structured_content(
        self,
        source_content: str,
        json_schema: JSONSchema
    ) -> Dict[str, Any]:
        prompt = self._build_extraction_prompt(source_content, json_schema)
        
        response = self.client.chat.completions.create(
            model=self.config.model,
            messages=[
                {"role": "system", "content": "You are a document content extraction assistant..."},
                {"role": "user", "content": prompt}
            ],
            response_format={"type": "json_object"},
            temperature=self.config.temperature,
            max_tokens=self.config.max_tokens
        )
        
        return json.loads(response.choices[0].message.content)
```

#### DocxRenderer
**Responsibility**: Render Jinja2 templates to DOCX format

**Interface**:
```python
class DocxRenderer:
    def __init__(self, logger: Logger)
    
    def render_template(
        self,
        template_path: str,
        data: Dict[str, Any],
        output_path: str
    ) -> None
    
    def _render_with_jinja2(
        self,
        template_doc: Document,
        data: Dict[str, Any]
    ) -> Document
```

**Implementation Approach**:
Use `docxtpl` library (built on python-docx) which provides:
- Native Jinja2 support in DOCX templates
- Preservation of formatting (fonts, styles, tables)
- Support for nested loops in tables and paragraphs
- Image insertion capabilities

#### TemplateCreationService
**Responsibility**: Analyze document content and suggest Jinja2 variable keys using AI

**Interface**:
```python
class TemplateCreationService:
    def __init__(
        self,
        azure_ai_service: AzureAIService,
        document_extractor: DocumentExtractor,
        logger: Logger
    )
    
    def analyze_sample_document(
        self,
        sample_path: str
    ) -> TemplateSuggestion
    
    def _extract_sample_content(self, sample_path: str) -> str
    def _build_analysis_prompt(self, content: str) -> str
    def _parse_ai_suggestions(
        self,
        ai_response: Dict[str, Any]
    ) -> TemplateSuggestion
```

**Prompt Engineering Strategy**:
```
System Prompt:
"You are a template creation assistant. Analyze document content and suggest 
Jinja2 variable keys that would be appropriate for creating a reusable template. 
Identify patterns, sections, lists, and nested structures. Suggest variable names 
that are descriptive and follow naming conventions."

User Prompt:
"Document Content:
{sample_content}

Analyze this document and suggest:
1. Simple variables for single values (e.g., title, author, date)
2. Loop variables for repeated sections (e.g., items, chapters)
3. Nested loop structures for hierarchical data
4. The location in the document where each variable should be placed

Return suggestions in JSON format with the following structure:
{
  'simple_variables': [
    {'name': 'variable_name', 'location': 'paragraph_index', 'example_value': 'extracted_value'}
  ],
  'loop_structures': [
    {
      'variable_name': 'items',
      'loop_variable': 'item',
      'location': 'paragraph_index',
      'nested_variables': ['item.name', 'item.description'],
      'nested_loops': []
    }
  ]
}"
```

**Implementation Notes**:
- Uses AzureAIService with specialized prompts for template analysis
- Extracts content using DocumentExtractor
- Parses AI response into TemplateSuggestion data model
- Handles errors gracefully with fallback suggestions

#### TemplateGeneratorService
**Responsibility**: Generate DOCX templates with Jinja2 placeholders

**Interface**:
```python
class TemplateGeneratorService:
    def __init__(
        self,
        jinja2_parser: Jinja2Parser,
        logger: Logger
    )
    
    def generate_template(
        self,
        sample_path: str,
        suggestions: TemplateSuggestion,
        output_path: str
    ) -> ValidationResult
    
    def _insert_placeholders(
        self,
        doc: Document,
        suggestions: TemplateSuggestion
    ) -> Document
    
    def _generate_loop_syntax(
        self,
        loop_structure: LoopStructure
    ) -> str
    
    def _validate_generated_template(
        self,
        template_path: str
    ) -> ValidationResult
```

**Implementation Approach**:
1. Load the sample DOCX file using python-docx
2. Iterate through paragraphs and identify insertion points based on suggestion locations
3. Replace content with Jinja2 placeholders:
   - Simple variables: `{{ variable_name }}`
   - Loop structures: `{% for item in items %}...{% endfor %}`
   - Nested loops: Properly nested `{% for %}` blocks
4. Preserve original formatting (fonts, styles, spacing)
5. Save as new DOCX file
6. Validate using Jinja2Parser to ensure syntax is correct

**Placeholder Insertion Strategy**:
- For simple variables: Replace identified text with `{{ variable_name }}`
- For loop structures: 
  - Insert `{% for loop_var in collection %}` before the repeated section
  - Replace variables within the loop with `{{ loop_var.field }}`
  - Insert `{% endfor %}` after the repeated section
- For nested loops: Recursively apply loop insertion for nested structures
- Maintain document structure and formatting throughout

**Example Transformation**:
```
Original Document:
---
Invoice #12345
Date: 2024-01-15

Item: Widget A
Price: $10.00

Item: Widget B
Price: $20.00
---

Generated Template:
---
Invoice #{{ invoice_number }}
Date: {{ invoice_date }}

{% for item in items %}
Item: {{ item.name }}
Price: {{ item.price }}
{% endfor %}
---
```

### 4. Infrastructure Layer Components

#### ConfigManager
**Responsibility**: Persist and retrieve application configuration with secure credential storage

**Interface**:
```python
class ConfigManager:
    def __init__(self, config_dir: str)
    
    def load_azure_config(self) -> Optional[AzureConfig]
    def save_azure_config(self, config: AzureConfig) -> None
    def load_user_templates(self) -> List[str]
    def save_user_templates(self, template_paths: List[str]) -> None
    def get_config_dir(self) -> str
    def _store_api_key_securely(self, api_key: str) -> None
    def _retrieve_api_key_securely(self) -> Optional[str]
    def _delete_api_key_securely(self) -> None
```

**Implementation Notes**:
- Uses Windows Credential Manager via the `keyring` library to securely store the Azure OpenAI API key
- Stores non-sensitive configuration (base_url, model) in JSON files
- API key is stored with service name: `DocumentTemplateConverter_AzureOpenAI`
- API key is stored with username: `api_key`
- The `keyring` library automatically uses Windows Credential Manager on Windows systems
- No custom encryption/decryption logic needed - Windows handles security
- API key is never written to JSON files or logs

#### FileHandler
**Responsibility**: File system operations and validation

**Interface**:
```python
class FileHandler:
    @staticmethod
    def validate_file_format(file_path: str, allowed_formats: List[str]) -> bool
    
    @staticmethod
    def scan_folder(folder_path: str, allowed_formats: List[str]) -> List[str]
    
    @staticmethod
    def get_file_size(file_path: str) -> int
    
    @staticmethod
    def ensure_directory_exists(dir_path: str) -> None
    
    @staticmethod
    def copy_file(source: str, destination: str) -> None
```

#### Logger
**Responsibility**: Application logging configuration and management

**Interface**:
```python
class Logger:
    def __init__(self, log_dir: str, log_level: int = logging.INFO)
    
    def info(self, message: str) -> None
    def warning(self, message: str) -> None
    def error(self, message: str, exc_info: bool = False) -> None
    def debug(self, message: str) -> None
```

**Log Format**:
```
[2024-01-15 10:30:45] [INFO] [ConversionController] Starting conversion for document.pdf
[2024-01-15 10:30:46] [DEBUG] [AzureAIService] Sending request to Azure OpenAI
[2024-01-15 10:30:48] [ERROR] [DocumentExtractor] Failed to extract PDF: Invalid file format
```

## Data Models

### Template
```python
@dataclass
class Template:
    id: str                      # Unique identifier (UUID)
    name: str                    # Display name
    file_path: str              # Path to DOCX template file
    is_predefined: bool         # True for built-in, False for custom
    created_at: datetime
    structure: Optional[TemplateStructure] = None  # Parsed structure
    
    def to_dict(self) -> Dict[str, Any]:
        """Serialize for JSON storage"""
        pass
    
    @classmethod
    def from_dict(cls, data: Dict[str, Any]) -> 'Template':
        """Deserialize from JSON"""
        pass
```

### Document
```python
@dataclass
class Document:
    file_path: str
    file_name: str
    file_format: str            # pdf, docx, txt, md
    file_size: int              # bytes
    content: Optional[str] = None  # Extracted text content
    
    def extract_content(self, extractor: DocumentExtractor) -> None:
        """Extract text content from file"""
        self.content = extractor.extract_text(self.file_path)
```

### AzureConfig
```python
@dataclass
class AzureConfig:
    base_url: str              # OpenAI API base URL (e.g., "https://aiportalapi.stu-platform.live/jpe")
    api_key: str               # API key (stored securely in Windows Credential Manager, not in JSON)
    model: str                 # Model name (e.g., "GPT-4.1")
    max_tokens: int = 4000
    temperature: float = 0.1
    
    def to_dict(self) -> Dict[str, Any]:
        """Serialize for JSON storage (excludes api_key)"""
        return {
            'base_url': self.base_url,
            'model': self.model,
            'max_tokens': self.max_tokens,
            'temperature': self.temperature
        }
    
    @classmethod
    def from_dict(cls, data: Dict[str, Any], api_key: str) -> 'AzureConfig':
        """Deserialize from JSON (api_key retrieved separately from Windows Credential Manager)"""
        return cls(
            base_url=data['base_url'],
            api_key=api_key,
            model=data['model'],
            max_tokens=data.get('max_tokens', 4000),
            temperature=data.get('temperature', 0.1)
        )
    
    def validate(self) -> bool:
        """Validate configuration values"""
        if not self.base_url or not self.api_key or not self.model:
            return False
        if not self.base_url.startswith('https://'):
            return False
        if self.max_tokens <= 0 or self.temperature < 0 or self.temperature > 2:
            return False
        return True
```

**Security Notes**:
- The `api_key` field is never serialized to JSON files
- API key is stored and retrieved exclusively through Windows Credential Manager
- The `to_dict()` method explicitly excludes the API key
- The `from_dict()` method requires the API key to be passed separately after retrieval from secure storage

### ConversionResult
```python
@dataclass
class ConversionResult:
    success: bool
    source_file: str
    output_file: Optional[str]
    error_message: Optional[str] = None
    processing_time: float = 0.0  # seconds
    
    def to_dict(self) -> Dict[str, Any]:
        pass
```

### BatchResult
```python
@dataclass
class BatchResult:
    total_files: int
    successful: int
    failed: int
    results: List[ConversionResult]
    total_time: float           # seconds
    
    def get_failed_files(self) -> List[str]:
        return [r.source_file for r in self.results if not r.success]
    
    def get_error_summary(self) -> List[Tuple[str, str]]:
        """Returns list of (filename, error_message) tuples"""
        return [(r.source_file, r.error_message) 
                for r in self.results if not r.success]
```

### ValidationResult
```python
@dataclass
class ValidationResult:
    is_valid: bool
    errors: List[str]
    warnings: List[str]
    
    def has_errors(self) -> bool:
        return len(self.errors) > 0
```

### CancelToken
```python
class CancelToken:
    def __init__(self):
        self._cancelled = False
    
    def cancel(self) -> None:
        self._cancelled = True
    
    def is_cancelled(self) -> bool:
        return self._cancelled
```

### TemplateSuggestion
```python
@dataclass
class SuggestedVariable:
    name: str                       # Variable name (e.g., "invoice_number")
    location: int                   # Paragraph index in document
    example_value: str              # Example value extracted from sample
    variable_type: str              # "simple", "loop", "nested_loop"

@dataclass
class SuggestedLoopStructure:
    variable_name: str              # Collection name (e.g., "items")
    loop_variable: str              # Loop variable (e.g., "item")
    location: int                   # Paragraph index where loop starts
    nested_variables: List[str]     # Variables within loop (e.g., ["item.name"])
    nested_loops: List['SuggestedLoopStructure']  # Recursive nested loops
    depth: int                      # Nesting depth (0 for top-level)

@dataclass
class TemplateSuggestion:
    sample_file: str                # Path to sample document
    simple_variables: List[SuggestedVariable]
    loop_structures: List[SuggestedLoopStructure]
    created_at: datetime
    
    def get_all_variable_names(self) -> List[str]:
        """Get all variable names (simple + loop variables)"""
        names = [v.name for v in self.simple_variables]
        for loop in self.loop_structures:
            names.append(loop.variable_name)
            names.extend(loop.nested_variables)
        return names
    
    def to_dict(self) -> Dict[str, Any]:
        """Serialize for JSON storage or API response"""
        pass
    
    @classmethod
    def from_dict(cls, data: Dict[str, Any]) -> 'TemplateSuggestion':
        """Deserialize from JSON"""
        pass
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Supported File Format Acceptance

*For any* file with a supported format extension (PDF, TXT, DOCX, MD), the application SHALL accept it as a valid source document.

**Validates: Requirements 1.1, 1.2, 1.3, 1.4**

### Property 2: Folder Scanning Completeness

*For any* folder containing files, when scanned, the application SHALL identify and include all files with supported format extensions.

**Validates: Requirements 1.8, 1.9**

### Property 3: File Format Validation

*For any* list of selected files, the application SHALL validate each file's format against the supported formats list.

**Validates: Requirements 1.10**

### Property 4: Unsupported Format Handling

*For any* file with an unsupported format extension, the application SHALL skip the file and log a warning without failing the operation.

**Validates: Requirements 1.11**

### Property 5: File Selection Metrics

*For any* set of valid source documents, the application SHALL correctly calculate the total count and cumulative size in bytes.

**Validates: Requirements 1.12**

### Property 6: Template List Addition

*For any* valid DOCX template file uploaded by a user, the application SHALL add it to the available templates list and make it selectable.

**Validates: Requirements 2.5**

### Property 7: Template Loading

*For any* DOCX file containing valid Jinja2 syntax, the application SHALL successfully load it as a template.

**Validates: Requirements 2.6**

### Property 8: Jinja2 Variable Extraction

*For any* template containing Jinja2 placeholders (variables, loops, conditionals), the application SHALL extract all placeholder identifiers.

**Validates: Requirements 2.7, 4.1, 4.2**

### Property 9: Nested Loop Structure Identification

*For any* template containing nested Jinja2 loop structures, the application SHALL correctly identify the hierarchical relationships between loop variables and their nesting depth.

**Validates: Requirements 2.8, 2.9, 4.3**

### Property 10: Jinja2 Syntax Validation

*For any* template file loaded, the application SHALL validate the Jinja2 syntax and report any syntax errors.

**Validates: Requirements 2.10**

### Property 11: Invalid Syntax Error Reporting

*For any* template containing invalid Jinja2 syntax, the application SHALL reject the template and provide error details including the syntax issue location.

**Validates: Requirements 2.11**

### Property 12: Template Persistence Round Trip

*For any* custom uploaded template, storing it to the application directory and then retrieving the template list SHALL include the template with its original properties preserved.

**Validates: Requirements 2.13**

### Property 13: Template Removal

*For any* custom uploaded template in the templates list, removing it SHALL result in the template no longer appearing in the available templates list.

**Validates: Requirements 2.14**

### Property 14: Configuration Persistence Round Trip

*For any* valid Azure OpenAI configuration, saving it to local storage and then loading it SHALL return a configuration with all values preserved (with API key securely stored in and retrieved from Windows Credential Manager).

**Validates: Requirements 3.6, 3.7**

### Property 15: API Key Secure Storage Isolation

*For any* Azure OpenAI API key stored by the application, the API key SHALL be stored exclusively in Windows Credential Manager and SHALL NOT appear in any JSON configuration files or log files.

**Validates: Requirements 3.6**

### Property 16: JSON Schema Generation

*For any* template with extracted Jinja2 keys, the application SHALL generate a valid JSON schema structure that includes appropriate types (string, array, object) matching the template structure including nested loops.

**Validates: Requirements 4.4, 4.5**

### Property 17: Document Content Extraction

*For any* source document in a supported format (PDF, TXT, DOCX, MD), the application SHALL extract text content from the file.

**Validates: Requirements 4.6**

### Property 18: AI Service Request Completeness

*For any* content extraction request to Azure OpenAI, the application SHALL include both the extracted document content and the JSON schema structure in the API call.

**Validates: Requirements 4.7**

### Property 18: AI Response Validation

*For any* structured data returned by Azure OpenAI, the application SHALL validate that the data conforms to the expected JSON schema including nested arrays and objects.

**Validates: Requirements 4.10, 4.11**

### Property 19: Data to Template Mapping

*For any* structured data and template combination, the application SHALL correctly map data values to their corresponding Jinja2 placeholders in the template.

**Validates: Requirements 4.12**

### Property 20: Dynamic Schema Adaptation

*For any* custom uploaded template, the application SHALL dynamically generate a JSON model structure that matches the template's specific Jinja2 keys and nested loop structures.

**Validates: Requirements 4.15**

### Property 21: Template Rendering

*For any* source document and template combination, when conversion is initiated, the application SHALL render the template with the extracted content.

**Validates: Requirements 5.2**

### Property 22: DOCX Output Generation

*For any* source document converted, the application SHALL generate an output document in DOCX format.

**Validates: Requirements 5.3**

### Property 23: Template Formatting Preservation

*For any* template with specific formatting (fonts, styles, tables, spacing), the generated output document SHALL preserve the template's formatting.

**Validates: Requirements 5.4**

### Property 24: Batch Output Filename Generation

*For any* set of source documents in batch conversion, the application SHALL generate unique output filenames derived from the source document names, ensuring no filename collisions.

**Validates: Requirements 5.9, 8.7**

### Property 25: Application Directory Storage

*For any* configuration or custom template stored by the application, the file SHALL be located within the application directory structure.

**Validates: Requirements 6.3**

### Property 26: UI State Management During Operations

*For any* operation in progress (conversion, batch processing), the application SHALL disable conflicting actions until the operation completes or is cancelled.

**Validates: Requirements 7.8**

### Property 27: Sequential Batch Processing

*For any* batch of multiple source documents, the application SHALL process them sequentially in the order they were selected.

**Validates: Requirements 8.1**

### Property 28: Batch Error Resilience

*For any* batch processing operation where one file fails, the application SHALL continue processing the remaining files in the batch.

**Validates: Requirements 8.3**

### Property 29: Batch Cancellation Behavior

*For any* batch processing operation that is cancelled, the application SHALL complete the current file conversion and stop processing remaining files without starting new conversions.

**Validates: Requirements 8.6**

### Property 30: Batch Conversion Logging

*For any* file processed in a batch operation, the application SHALL log the conversion result (success or failure) with the filename.

**Validates: Requirements 8.8**

### Property 31: Error Logging

*For any* error that occurs during application operation, the application SHALL write an entry to the log file with error details.

**Validates: Requirements 9.2**

### Property 32: API Call Logging

*For any* Azure OpenAI API call made, the application SHALL log the request and response details (excluding the API key).

**Validates: Requirements 9.3**

### Property 33: File Operation Logging

*For any* file operation (read, write, conversion), the application SHALL log the operation and its outcome.

**Validates: Requirements 9.4**

### Property 34: Log File Location

*For any* log entry written, the log file SHALL be stored in the application directory.

**Validates: Requirements 9.5**

### Property 35: Batch Error Logging with Context

*For any* error encountered during batch processing, the application SHALL log the error with the associated source document filename.

**Validates: Requirements 9.7**

### Property 36: Sample Document Content Extraction

*For any* DOCX file uploaded as a sample for template creation, the application SHALL successfully extract text content from the file.

**Validates: Requirements 10.2**

### Property 37: AI Service Integration for Template Analysis

*For any* extracted sample content, the application SHALL send it to Azure OpenAI Service for analysis.

**Validates: Requirements 10.3**

### Property 38: Template Analysis Prompt Completeness

*For any* template creation request sent to Azure OpenAI, the prompt SHALL include instructions to identify patterns, sections, lists, nested structures AND suggest appropriate Jinja2 variable keys.

**Validates: Requirements 10.4, 10.5**

### Property 39: AI Suggestion Display

*For any* template suggestions returned by Azure OpenAI Service, the application SHALL display all suggested Jinja2 variable keys to the user.

**Validates: Requirements 10.6**

### Property 40: Hierarchical Suggestion Organization

*For any* set of suggestions containing hierarchical structures, the application SHALL display them organized by content sections and hierarchical relationships.

**Validates: Requirements 10.7**

### Property 41: Suggestion Manipulation

*For any* suggestion set displayed to the user, the application SHALL allow users to modify variable names, remove variables, and add new variables.

**Validates: Requirements 10.9, 10.10, 10.11**

### Property 42: Template Generation from Accepted Suggestions

*For any* set of accepted suggestions, the application SHALL generate a new DOCX template file.

**Validates: Requirements 10.12**

### Property 43: Placeholder Insertion Correctness

*For any* accepted suggestions with location information, the application SHALL insert Jinja2 placeholders at the appropriate locations, with nested structures generating properly nested Jinja2 loop syntax.

**Validates: Requirements 10.13, 10.14**

### Property 44: Generated Template List Addition

*For any* successfully generated template, the application SHALL add it to the available templates list.

**Validates: Requirements 10.16**

### Property 45: Generated Template Syntax Validation

*For any* generated template file, the application SHALL validate that it contains valid Jinja2 syntax before adding it to the templates list.

**Validates: Requirements 10.17**

### Property 46: Template Generation Error Reporting

*For any* template generation failure, the application SHALL display an error message with failure details to the user.

**Validates: Requirements 10.18**

### Property 47: Template Creation Progress Display

*For any* template creation operation in progress, the application SHALL display progress updates to the user.

**Validates: Requirements 10.19**

**Validates: Requirements 9.7**

## Security Implementation

### Secure Credential Storage

The application uses Windows Credential Manager to securely store sensitive configuration data, specifically the Azure OpenAI API key.

**Implementation Details**:

**Library**: `keyring` Python library
- Cross-platform credential storage library
- Automatically uses Windows Credential Manager on Windows systems
- Provides a simple, secure API for storing and retrieving credentials

**Storage Configuration**:
- **Service Name**: `DocumentTemplateConverter_AzureOpenAI`
- **Username**: `api_key`
- **Password**: The actual Azure OpenAI API key value

**Security Benefits**:
- API key is encrypted by Windows using DPAPI (Data Protection API)
- API key is protected by Windows user account credentials
- API key is never stored in plain text in files or logs
- API key is isolated from application configuration files
- Windows manages encryption keys and access control

**Implementation Example**:
```python
import keyring

class ConfigManager:
    SERVICE_NAME = "DocumentTemplateConverter_AzureOpenAI"
    API_KEY_USERNAME = "api_key"
    
    def _store_api_key_securely(self, api_key: str) -> None:
        """Store API key in Windows Credential Manager"""
        keyring.set_password(self.SERVICE_NAME, self.API_KEY_USERNAME, api_key)
        self.logger.info("API key stored securely in Windows Credential Manager")
    
    def _retrieve_api_key_securely(self) -> Optional[str]:
        """Retrieve API key from Windows Credential Manager"""
        api_key = keyring.get_password(self.SERVICE_NAME, self.API_KEY_USERNAME)
        if api_key:
            self.logger.info("API key retrieved from Windows Credential Manager")
        else:
            self.logger.warning("No API key found in Windows Credential Manager")
        return api_key
    
    def _delete_api_key_securely(self) -> None:
        """Delete API key from Windows Credential Manager"""
        try:
            keyring.delete_password(self.SERVICE_NAME, self.API_KEY_USERNAME)
            self.logger.info("API key deleted from Windows Credential Manager")
        except keyring.errors.PasswordDeleteError:
            self.logger.warning("No API key to delete in Windows Credential Manager")
    
    def save_azure_config(self, config: AzureConfig) -> None:
        """Save Azure configuration with secure API key storage"""
        # Store API key securely in Windows Credential Manager
        self._store_api_key_securely(config.api_key)
        
        # Store non-sensitive config in JSON (excludes API key)
        config_data = config.to_dict()
        config_path = os.path.join(self.config_dir, 'azure_config.json')
        with open(config_path, 'w') as f:
            json.dump(config_data, f, indent=2)
        
        self.logger.info(f"Azure configuration saved to {config_path}")
    
    def load_azure_config(self) -> Optional[AzureConfig]:
        """Load Azure configuration with secure API key retrieval"""
        config_path = os.path.join(self.config_dir, 'azure_config.json')
        
        if not os.path.exists(config_path):
            self.logger.warning("Azure configuration file not found")
            return None
        
        # Load non-sensitive config from JSON
        with open(config_path, 'r') as f:
            config_data = json.load(f)
        
        # Retrieve API key securely from Windows Credential Manager
        api_key = self._retrieve_api_key_securely()
        
        if not api_key:
            self.logger.error("API key not found in Windows Credential Manager")
            return None
        
        # Construct AzureConfig with retrieved API key
        return AzureConfig.from_dict(config_data, api_key)
```

**Configuration File Structure**:

The `azure_config.json` file contains only non-sensitive data:
```json
{
  "base_url": "https://aiportalapi.stu-platform.live/jpe",
  "model": "GPT-4.1",
  "max_tokens": 4000,
  "temperature": 0.1
}
```

**Security Considerations**:
- The API key is never logged, even in debug mode
- Error messages never include the API key or portions of it
- The API key is only held in memory during active use
- Configuration validation checks for API key presence without exposing its value
- When displaying configuration to users, the API key is masked (e.g., "sk-****...****")

**User Experience**:
- Users configure the API key once through the configuration dialog
- The application automatically retrieves the API key when needed
- If the API key is missing or invalid, users are prompted to reconfigure
- Users can update the API key at any time through the configuration dialog
- Deleting the application does not automatically remove the credential from Windows Credential Manager (users should clear it manually if desired)

## Error Handling

### Error Categories

The application handles errors across multiple categories:

1. **File System Errors**
   - File not found
   - Permission denied
   - Disk space exhausted
   - Invalid file format
   - Corrupted files

2. **Template Errors**
   - Invalid Jinja2 syntax
   - Missing required template elements
   - Template file corruption
   - Unsupported template features

3. **Azure OpenAI Errors**
   - Connection timeout
   - Authentication failure
   - Rate limiting (429 errors)
   - Invalid API response
   - Service unavailable (5xx errors)

4. **Conversion Errors**
   - Content extraction failure
   - Schema validation failure
   - Rendering errors
   - Output file write failure

5. **Configuration Errors**
   - Missing required configuration
   - Invalid configuration values
   - Configuration file corruption
   - Missing or invalid API key in Windows Credential Manager
   - Windows Credential Manager access errors

### Error Handling Strategy

**Graceful Degradation**:
- Single file failures in batch processing do not stop the entire batch
- Application remains responsive during errors
- User can retry failed operations without restarting

**Error Recovery**:
- Automatic retry with exponential backoff for transient Azure OpenAI errors (rate limits, timeouts)
- Maximum 3 retry attempts for API calls
- Clear error messages guide users to resolution

**Error Logging**:
- All errors logged with timestamp, context, and stack trace
- Separate log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Log rotation to prevent disk space issues (max 10MB per file, keep 5 files)

**User Feedback**:
- Error messages displayed in plain language
- Technical details available in expandable sections
- Suggested actions for common errors

### Error Handling Implementation

```python
class ErrorHandler:
    def __init__(self, logger: Logger):
        self.logger = logger
    
    def handle_file_error(self, error: Exception, file_path: str) -> ErrorResult:
        """Handle file system related errors"""
        self.logger.error(f"File error for {file_path}: {str(error)}", exc_info=True)
        
        if isinstance(error, FileNotFoundError):
            return ErrorResult(
                category="file_system",
                message=f"File not found: {file_path}",
                user_message="The selected file could not be found. It may have been moved or deleted.",
                recoverable=False
            )
        elif isinstance(error, PermissionError):
            return ErrorResult(
                category="file_system",
                message=f"Permission denied: {file_path}",
                user_message="Cannot access the file. Check file permissions.",
                recoverable=False
            )
        # ... handle other file errors
    
    def handle_azure_error(
        self,
        error: Exception,
        retry_count: int = 0
    ) -> ErrorResult:
        """Handle Azure OpenAI API errors with retry logic"""
        self.logger.error(f"Azure API error (attempt {retry_count + 1}): {str(error)}")
        
        if isinstance(error, openai.RateLimitError):
            if retry_count < 3:
                wait_time = 2 ** retry_count  # Exponential backoff
                return ErrorResult(
                    category="azure_api",
                    message="Rate limit exceeded",
                    user_message=f"API rate limit reached. Retrying in {wait_time} seconds...",
                    recoverable=True,
                    retry_after=wait_time
                )
        # ... handle other Azure errors
    
    def handle_template_error(self, error: Exception, template_path: str) -> ErrorResult:
        """Handle template parsing and validation errors"""
        # ... implementation
    
    def handle_conversion_error(
        self,
        error: Exception,
        source_file: str,
        template: Template
    ) -> ErrorResult:
        """Handle document conversion errors"""
        # ... implementation
```

### Critical Error Handling

For critical errors that prevent application operation:
- Display error dialog with details
- Save application state if possible
- Offer options: Retry, Reset Configuration, Exit
- Ensure no data corruption occurs

## Testing Strategy

### Dual Testing Approach

The application will employ both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific file format examples (valid PDF, corrupted DOCX, etc.)
- Edge cases (empty files, very large files, special characters in filenames)
- Error conditions (network failures, invalid configurations)
- Integration between components (GUI to controller, controller to services)

**Property-Based Tests**: Verify universal properties across all inputs
- File format validation across randomly generated filenames
- Template parsing with randomly generated Jinja2 structures
- Batch processing with random file sets
- Configuration persistence with random valid configurations

### Property-Based Testing Configuration

**Framework**: Use `hypothesis` library for Python property-based testing

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test references its design document property
- Tag format: `# Feature: document-template-converter, Property {number}: {property_text}`

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st
import pytest

# Feature: document-template-converter, Property 1: Supported File Format Acceptance
@given(st.sampled_from(['pdf', 'txt', 'docx', 'md']))
def test_supported_format_acceptance(file_extension):
    """For any file with a supported format extension, 
    the application SHALL accept it as valid."""
    file_handler = FileHandler()
    test_file = f"test_document.{file_extension}"
    
    result = file_handler.validate_file_format(
        test_file,
        allowed_formats=['pdf', 'txt', 'docx', 'md']
    )
    
    assert result is True

# Feature: document-template-converter, Property 8: Jinja2 Variable Extraction
@given(st.lists(st.text(min_size=1, max_size=20, alphabet=st.characters(
    whitelist_categories=('Lu', 'Ll'), min_codepoint=65, max_codepoint=122
)), min_size=1, max_size=10))
def test_jinja2_variable_extraction(variable_names):
    """For any template containing Jinja2 placeholders,
    the application SHALL extract all placeholder identifiers."""
    # Generate template with random variables
    template_content = " ".join([f"{{{{ {var} }}}}" for var in variable_names])
    
    parser = Jinja2Parser()
    structure = parser.parse_template_string(template_content)
    
    extracted_vars = structure.simple_variables
    assert set(extracted_vars) == set(variable_names)

# Feature: document-template-converter, Property 36: Sample Document Content Extraction
@given(st.text(min_size=10, max_size=1000))
def test_sample_document_extraction(sample_content):
    """For any DOCX file uploaded as a sample for template creation,
    the application SHALL successfully extract text content."""
    # Create temporary DOCX with sample content
    temp_doc = create_temp_docx(sample_content)
    
    extractor = DocumentExtractor()
    extracted = extractor.extract_text(temp_doc)
    
    assert extracted == sample_content
    cleanup_temp_file(temp_doc)

# Feature: document-template-converter, Property 45: Generated Template Syntax Validation
@given(st.lists(st.text(min_size=1, max_size=20, alphabet=st.characters(
    whitelist_categories=('Lu', 'Ll'), min_codepoint=65, max_codepoint=122
)), min_size=1, max_size=10))
def test_generated_template_validation(variable_names):
    """For any generated template file, the application SHALL validate
    that it contains valid Jinja2 syntax."""
    # Create suggestions with random variable names
    suggestions = create_test_suggestions(variable_names)
    
    generator = TemplateGeneratorService(Jinja2Parser(), Logger())
    temp_output = create_temp_path()
    
    result = generator.generate_template(
        sample_path=get_test_sample(),
        suggestions=suggestions,
        output_path=temp_output
    )
    
    assert result.is_valid
    assert len(result.errors) == 0
    cleanup_temp_file(temp_output)
```

### Unit Testing Strategy

**Test Organization**:
```
tests/
├── unit/
│   ├── test_document_extractor.py
│   ├── test_jinja2_parser.py
│   ├── test_azure_ai_service.py
│   ├── test_docx_renderer.py
│   ├── test_template_manager.py
│   ├── test_batch_processor.py
│   ├── test_config_manager.py
│   ├── test_template_creation_service.py
│   └── test_template_generator_service.py
├── integration/
│   ├── test_conversion_flow.py
│   ├── test_batch_processing.py
│   ├── test_template_upload.py
│   └── test_template_creation_flow.py
├── property/
│   ├── test_file_handling_properties.py
│   ├── test_template_properties.py
│   ├── test_conversion_properties.py
│   ├── test_batch_properties.py
│   └── test_template_creation_properties.py
└── fixtures/
    ├── sample_documents/
    ├── sample_templates/
    └── mock_responses/
```

**Key Unit Test Areas**:

1. **Document Extraction Tests**
   - Extract text from valid PDF, DOCX, TXT, MD files
   - Handle corrupted files gracefully
   - Handle empty files
   - Handle files with special characters and encodings

2. **Jinja2 Parser Tests**
   - Parse simple variables
   - Parse single-level loops
   - Parse nested loops (2-3 levels deep)
   - Parse conditionals
   - Detect invalid syntax
   - Generate correct JSON schemas

3. **Azure AI Service Tests**
   - Mock API responses for successful extraction
   - Handle rate limiting with retry
   - Handle authentication errors
   - Handle malformed responses
   - Validate response against schema

4. **Template Rendering Tests**
   - Render simple templates
   - Render templates with loops
   - Render templates with nested loops
   - Preserve formatting (fonts, styles, tables)
   - Handle missing data gracefully

5. **Batch Processing Tests**
   - Process multiple files successfully
   - Continue on single file failure
   - Handle cancellation correctly
   - Generate unique output filenames
   - Log all operations

6. **Configuration Manager Tests**
   - Save and load Azure configuration with secure API key storage
   - Store API key in Windows Credential Manager
   - Retrieve API key from Windows Credential Manager
   - Delete API key from Windows Credential Manager
   - Handle missing API key gracefully
   - Verify API key is never written to JSON files
   - Verify API key is never logged
   - Save and load user templates list
   - Handle corrupted configuration files

7. **Template Creation Service Tests**
   - Extract content from sample DOCX files
   - Build correct analysis prompts for AI service
   - Parse AI suggestions into TemplateSuggestion model
   - Handle AI service errors gracefully
   - Identify simple variables correctly
   - Identify loop structures correctly
   - Identify nested loop structures correctly

8. **Template Generator Service Tests**
   - Generate DOCX templates with simple Jinja2 placeholders
   - Generate templates with loop structures
   - Generate templates with nested loop structures
   - Insert placeholders at correct locations
   - Preserve original document formatting
   - Validate generated template syntax
   - Handle generation errors gracefully

### Integration Testing

**End-to-End Conversion Flow**:
1. Load template
2. Select source document
3. Extract content
4. Call Azure OpenAI (mocked)
5. Validate response
6. Render output
7. Verify output file exists and is valid DOCX

**Batch Processing Flow**:
1. Select multiple documents
2. Select template
3. Start batch processing
4. Verify sequential processing
5. Verify error handling for failed files
6. Verify all successful outputs generated
7. Verify summary report accuracy

**AI-Assisted Template Creation Flow**:
1. Upload sample DOCX file
2. Extract content from sample
3. Send to Azure OpenAI for analysis (mocked)
4. Receive and display suggestions
5. User modifies/removes/adds suggestions (simulated)
6. Generate template with Jinja2 placeholders
7. Validate generated template syntax
8. Add to templates list
9. Verify template is available for use

### Test Data Management

**Fixtures**:
- Sample documents in all supported formats
- Sample templates with various Jinja2 structures
- Mock Azure OpenAI responses
- Configuration files for testing

**Test Data Generation**:
- Use `hypothesis` strategies for property tests
- Generate random but valid Jinja2 templates
- Generate random document content
- Generate random file structures for folder scanning

### Mocking Strategy

**Azure OpenAI Service**:
- Mock all API calls in unit and integration tests
- Use recorded responses for realistic testing
- Test both successful and error responses

**File System**:
- Use temporary directories for file operations
- Clean up after each test
- Mock file system errors for error handling tests

**GUI Components**:
- Test business logic separately from GUI
- Use dependency injection for testability
- Mock user interactions for integration tests

### Test Coverage Goals

- **Line Coverage**: Minimum 80%
- **Branch Coverage**: Minimum 75%
- **Property Test Coverage**: All 47 correctness properties implemented
- **Critical Path Coverage**: 100% (conversion flow, batch processing, template creation, error handling)

### Continuous Testing

**Pre-commit Hooks**:
- Run unit tests
- Run linting (pylint, mypy)
- Check code formatting (black)

**CI/CD Pipeline**:
- Run full test suite on every commit
- Run property tests with extended iterations (1000+) nightly
- Generate coverage reports
- Fail build on coverage regression

### Performance Testing

While not part of the correctness properties, performance testing should include:
- Conversion time for various document sizes
- Batch processing throughput
- Memory usage during large file processing
- Application startup time
- Azure OpenAI API response times

**Performance Benchmarks**:
- Single file conversion: < 30 seconds (excluding AI processing time)
- Batch processing: < 5 seconds overhead per file
- Application startup: < 5 seconds
- Memory usage: < 500MB for typical workloads

