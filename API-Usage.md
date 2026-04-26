# 🔌 API Usage & Integration

Transversor leverages powerful translation engines to provide accurate and fast results. This section explains how the application interacts with external translation services and how the data is handled.

## 🛠 Integrated Translation Engine
The core of our translation logic is powered by the **`deep-translator`** library, which acts as a bridge between Transversor and global translation APIs.

* **Primary Service:** Google Translate API (via `deep-translator`).
* **Methodology:** The software sends text fragments to the API and receives the translated strings in real-time.
* **Supported Languages:** Currently supporting English, Spanish, French, Italian, Portuguese, German, and Chinese.

## 📑 Data Flow Strategy
To ensure stability and bypass API rate limits, Transversor implements the following logic:

1.  **Text Extraction:** Documents are parsed using `PyMuPDF`.
2.  **Chunking:** The extracted text is divided into manageable chunks to respect API character limits.
3.  **Asynchronous Requests:** The app handles translation requests without freezing the GUI.
4.  **Reconstruction:** Translated fragments are reassembled into the final PDF or DOCX format.

## 🔒 Security & Limits
* **No API Keys Required:** By using the standard `deep-translator` implementation, users don't need to configure personal API keys, making the tool "plug-and-play".
* **Privacy:** Text is sent encrypted via HTTPS to the translation providers. No data is stored on external servers by Transversor.
* **Rate Limiting:** If you process thousands of pages in a single hour, the provider might temporarily throttle requests. We recommend using the **Batch Processing** feature for large folders.

## 🚀 Example of Internal Call
For developers looking to extend this, the internal call structure looks like this:

```python
from deep_translator import GoogleTranslator

# Internal logic example used in Transversor
translated_text = GoogleTranslator(source='auto', target='en').translate(text_block)