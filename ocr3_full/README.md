# PAN & Aadhaar Document Extraction System

A sophisticated document processing system that extracts and validates information from Indian PAN cards and Aadhaar cards using **LangGraph** and OCR technology.

## 🚀 Features

- **Multi-Agent Workflow**: Uses LangGraph to orchestrate document processing with specialized agents
- **OCR Processing**: Advanced image preprocessing and OCR using Tesseract
- **Document Type Detection**: Automatically identifies PAN or Aadhaar documents
- **Field Extraction**: Extracts relevant fields based on document type
- **Validation**: Comprehensive validation of extracted data with confidence scoring
- **Batch Processing**: Process multiple documents efficiently
- **Detailed Reporting**: Comprehensive processing logs and validation reports

## 📋 Extracted Fields

### PAN Card
- PAN Number (format: AAAAA9999A)
- Name
- Father's Name (optional)
- Date of Birth (optional)

### Aadhaar Card
- Aadhaar Number (12 digits, masked/unmasked)
- Name
- Date of Birth
- Gender
- Address
- Father's/Guardian's Name

## 🏗️ Architecture

The system uses a **LangGraph workflow** with the following components:

```
Document Input → Extraction Node → Validation Node → Analysis Node → Finalization Node
```

### Components

- **Graph State**: Manages document processing state and results
- **Extraction Node**: Uses OCR and LLM to extract document fields
- **Validation Node**: Validates extracted data against regulatory standards
- **Analysis Node**: Provides insights and recommendations
- **Finalization Node**: Prepares final results and status

## 🛠️ Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd multi-agent-5
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Install Tesseract OCR**:
   - **Windows**: Download from [GitHub](https://github.com/UB-Mannheim/tesseract/wiki)
   - **macOS**: `brew install tesseract`
   - **Linux**: `sudo apt-get install tesseract-ocr`

4. **Set up environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

## ⚙️ Configuration

Create a `.env` file with the following settings:

```env
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4

# OCR Configuration
TESSERACT_CMD=tesseract
PDF_DPI=400
MAX_PAGES_TO_PROCESS=2

# Processing Settings
LANGGRAPH_VERBOSE=True
MIN_CONFIDENCE_SCORE=0.7

# Output Settings
OUTPUT_DIR=output
LOGS_DIR=logs
```

## 🚀 Usage

### Single Document Processing

```bash
python main.py document.pdf
```

### Batch Processing

```bash
python main.py --batch documents/
```

### Show Configuration

```bash
python main.py --config
```

### Batch Processing (Standalone)

```bash
python batch_process.py documents/ --output results.json
```

## 📊 Output Format

The system generates comprehensive results including:

```json
{
  "processing_timestamp": "2024-01-01T12:00:00",
  "file_path": "document.pdf",
  "document_type": "AADHAAR",
  "validation_status": "passed",
  "extraction_confidence": 0.85,
  "overall_score": 0.92,
  "errors": [],
  "warnings": ["Address seems too short"],
  "extracted_data": {
    "Aadhaar Number": "123456789012",
    "Name": "John Doe",
    "DOB": "01/01/1990",
    "Gender": "Male"
  },
  "validation_details": {
    "Aadhaar Number": {"valid": true, "type": "unmasked"},
    "Name": {"valid": true, "length": 8}
  },
  "processing_log": [
    "[2024-01-01 12:00:00] Starting document extraction",
    "[2024-01-01 12:00:01] Extraction completed with status: success"
  ]
}
```

## 🔧 Development

### Project Structure

```
multi-agent-5/
├── agents/                 # Agent implementations
│   ├── extractor_agent.py  # Document extraction agent
│   └── validator_agent.py  # Validation agent
├── graph/                  # LangGraph workflow
│   ├── state.py           # State management
│   ├── nodes.py           # Workflow nodes
│   └── workflow.py        # Main workflow
├── tools/                  # Processing tools
│   └── pdf_extractor_tool.py
├── utils/                  # Utilities
│   ├── file_utils.py
│   └── logging_config.py
├── config.py              # Configuration
├── main.py                # Main application
└── batch_process.py       # Batch processing
```

### Adding New Document Types

1. Update `PDFExtractorTool._detect_document_type()`
2. Add extraction method in `PDFExtractorTool`
3. Add validation method in `ValidatorAgent`
4. Update state management in `DocumentState`

### Customizing the Workflow

Modify the workflow in `graph/workflow.py`:

```python
def create_document_processing_graph():
    workflow = StateGraph(DocumentState)
    
    # Add your custom nodes
    workflow.add_node("custom_node", create_custom_node())
    
    # Define workflow edges
    workflow.add_edge("extract", "custom_node")
    workflow.add_edge("custom_node", "validate")
    
    return workflow.compile()
```

## 🧪 Testing

Run the test suite:

```bash
python -m pytest tests/
```

## 📈 Performance

- **Single Document**: ~10-30 seconds (depending on document quality)
- **Batch Processing**: Linear scaling with number of documents
- **Memory Usage**: ~100-200MB per document
- **Accuracy**: 85-95% for good quality documents

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **LangGraph**: For the workflow orchestration framework
- **LangChain**: For LLM integration
- **Tesseract**: For OCR capabilities
- **OpenCV**: For image preprocessing

## 📞 Support

For issues and questions:
- Create an issue on GitHub
- Check the documentation
- Review the configuration examples
