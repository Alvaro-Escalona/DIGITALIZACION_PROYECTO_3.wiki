# 📓 Development Log: The Transversor Journey

This DevLog tracks the evolution of **Transversor** from its conceptualization to its final deployment.

---

### 📅 March 25, 2026: Concept and Core Scripting
**Milestone:** Initial prototype of the translation engine.
* **The Idea:** I wanted to create a tool that didn't just extract text, but actually returned a document ready for professional use.
* **The Stack:** Started testing `PyMuPDF` for extraction. It proved to be the fastest library compared to `PyPDF2`.
* **Challenge:** The raw text extraction was losing all paragraph spacing. I spent the day refining the extraction logic to preserve at least the basic structure of the text blocks.

### 📅 March 30, 2026: The "Docker Wall"
**Milestone:** Attempting containerization.
* **Objective:** Wrap the Python script in a Docker container to ensure portability.
* **The Struggle:** I spent several days battling `Dockerfile` configurations. The image size was ballooning to over 1GB, and I faced persistent issues with library dependencies between the OS-level PDF tools and Python.
* **The Lesson:** I realized that for a web-based utility tool, a traditional containerized backend might be overkill for the initial MVP.

### 📅 April 5, 2026: Pivoting to Gradio & Hugging Face
**Milestone:** Re-imagining the User Interface.
* **The Shift:** I decided to ditch the complex backend-frontend split and move to **Gradio**. This allowed me to focus 100% on the translation logic while having a clean web UI.
* **Deployment:** Integrated the project with **Hugging Face Spaces**, which simplified the CI/CD process significantly.

### 📅 April 12, 2026: Tackling API Constraints
**Milestone:** Handling the 5,000-character wall.
* **The Problem:** The free translation engine would crash or return empty strings when a PDF was too long.
* **The Solution:** I implemented a "chunking" logic. Instead of sending the whole document at once, the script now iterates through pages and translates them in manageable blocks.
* **Refinement:** Added error handling to notify the user when a document exceeds the stability threshold of the free version.

### 📅 April 18, 2026: Multi-Format Architecture
**Milestone:** Implementing .docx and .pdf exports.
* **DOCX:** Integrated `python-docx`. The main challenge here was mapping the plain text back into a document that didn't look like a raw notepad file.
* **PDF:** Integrated `fpdf2`. This was tricky because the library would crash with specific UTF-8 characters from the translation. I implemented a `latin-1` encoding "ignore" filter to ensure the export never fails, even with complex symbols.

### 📅 April 24, 2026: Professionalization & UI Polish
**Milestone:** Centering the UI and final Documentation.
* **UX Design:** Centered the Gradio layout and added status messages to guide the user through the upload-translation-download cycle.
* **Final Touch:** Completed the Wiki, README, and Contributing guides to bring the project to an open-source standard.

---
## 🏁 Final Reflection
Building Transversor wasn't just about Python scripting; it was about **architectural decision-making**. Moving away from Docker to a more agile deployment on Hugging Face was the turning point that allowed this project to go live.