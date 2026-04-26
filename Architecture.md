# Technical Architecture 🏗️

Transversor is built on a modular Python stack designed for speed and reliability. Below is the breakdown of the processing pipeline.

## ⚙️ The Processing Pipeline

1. **Input Layer (Gradio)**: The user uploads a `.pdf` file. Gradio handles the temporary file storage and passes the file path to our core function.
2. **Extraction Layer (PyMuPDF)**: We use `fitz` to open the document and iterate through each page, extracting raw text while filtering out empty blocks.
3. **Translation Layer (Deep Translator)**: 
   - The text is sent to the Google Translator engine.
   - **Current Logic**: Due to free API constraints, segments are processed in blocks (0-5000 characters).
4. **Output Generation**:
   - **Word**: `python-docx` creates a new document object, adds headers, and injects the translated text.
   - **PDF**: `fpdf2` generates a standard PDF file, ensuring character encoding (Latin-1) is handled correctly.

## 🛠️ Tech Stack
* **UI**: [Gradio](https://gradio.app/)
* **PDF Parsing**: [PyMuPDF](https://pymupdf.readthedocs.io/)
* **Translation**: [Deep Translator](https://github.com/nidhaloff/deep-translator)
* **Document Creation**: `python-docx` & `fpdf2`