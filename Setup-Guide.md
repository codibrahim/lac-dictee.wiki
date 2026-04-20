# Setup Guide

## System Requirements

- Python 3.11+
- Tesseract OCR with French language pack

### Install Tesseract

macOS:
```bash
brew install tesseract tesseract-lang
```

Ubuntu/Debian:
```bash
sudo apt install tesseract-ocr tesseract-ocr-fra
```

Windows: Download installer from https://github.com/UB-Mannheim/tesseract/wiki

## Installation

1. Clone the repository:
```bash
git clone https://github.com/codibrahim/lac-dictee.git
cd lac-dictee
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. Configure environment:
```bash
cp .env.example .env
# Open .env and add your ANTHROPIC_API_KEY
# Get your key at: https://console.anthropic.com/
```

4. Run the app:
```bash
streamlit run app.py
```

The app opens at http://localhost:8501

## Verify OCR Works

Test that French language pack is installed:
```bash
python -c "import pytesseract; print(pytesseract.get_languages())"
# Should include 'fra' in the output
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Your Anthropic API key |
| `APP_TITLE` | No | App display name (default: LacDictée) |
| `APP_DEBUG` | No | Debug mode (default: false) |
