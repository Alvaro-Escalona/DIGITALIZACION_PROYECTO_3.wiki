# 📓 Extended Development Log: The Full Chronicles of Transversor

This log provides an in-depth look at the 30-day technical journey of building, failing, and eventually launching Transversor.

---

### 📅 March 25, 2026: The Spark and the MVP
**Objective:** Proof of Concept (PoC).
* **The Concept:** I noticed that most free translators lose the file format or require expensive subscriptions for PDF-to-Word translation. I aimed to build a bridge between `PyMuPDF` and `Deep Translator`.
* **Technical Setup:** Created the initial repository structure. My first script was a simple CLI (Command Line Interface) tool.
* **The "Eureka" Moment:** When I successfully translated a single page of an academic paper and printed it to the console. The logic worked, but the user experience was non-existent.

### 📅 March 28, 2026: Deep Dive into PDF Parsing
**Objective:** Refining text extraction.
* **Problem:** PDF is a "visual" format, not a "text" format. Extracting text often results in words being stuck together or lines breaking mid-sentence.
* **Research:** Spent the day reading the `PyMuPDF` documentation. I experimented with `get_text("blocks")` vs `get_text("text")`. 
* **Implementation:** Developed a cleaning function to remove "ghost" characters and fix encoding artifacts that were causing the translator to return "???" symbols.

### 📅 March 30, 2026: The Docker Nightmare
**Objective:** Creating a professional deployment environment.
* **The Plan:** Use a `python:3.9-slim` base image to containerize the app.
* **The Reality:** I hit a wall with library dependencies. `PyMuPDF` required specific C++ libraries that were missing in the slim image. 
* **Errors encountered:** `libGL.so.1: cannot open shared object file`.
* **The Struggle:** I spent 48 hours trying to optimize the `Dockerfile` to keep it under 500MB while installing `libgl1-mesa-glx`. It was a cycle of "Build -> Fail -> Debug".
* **Strategic Pivot:** I realized that for a student/portfolio project, the time spent debugging infrastructure was taking away from feature development. I decided to pivot to Hugging Face Spaces for a more managed environment.

### 📅 April 5, 2026: The UI Revolution (Gradio)
**Objective:** Building a web interface without the CSS headaches.
* **Choice:** Evaluated Streamlit vs Gradio. Chose **Gradio** because of its native support for "File" components and its seamless integration with Hugging Face.
* **First Draft:** The first UI was ugly—just a button and a text box.
* **UX Improvement:** I started grouping components into `gr.Column` and `gr.Row` to create a logical flow: Upload (Left) -> Download (Right).

### 📅 April 10, 2026: API Limits and Logic Refactoring
**Milestone:** Handling real-world document sizes.
* **The Crash:** Tried to translate a 20-page document. The app timed out and the API returned a `422 Unprocessable Entity` error.
* **The Fix:** I had to re-write the core `translate_pdf` function. Instead of a single string, I implemented a list-based buffer.
* **The Logic:** 1. Extract text page by page.
    2. Check if the cumulative character count exceeds 4,500 (safety margin).
    3. If so, trigger the translation and clear the buffer.
    4. Append the result to the final document.

### 📅 April 15, 2026: The Format War (.docx vs .pdf)
**Objective:** Reliable file generation.
* **Word Integration:** `python-docx` was straightforward, but I had to learn how to handle "Document Objects" to prevent the file from being corrupted if the translation was empty.
* **PDF Challenges:** `fpdf2` is powerful but very strict with fonts. I spent a whole day dealing with `UnicodeEncodeError`.
* **Workaround:** Since I couldn't bundle custom TTF fonts easily in the first version, I implemented a robust `latin-1` encoding cleaner: `text.encode('latin-1', 'ignore').decode('latin-1')`. This ensures the app never crashes, prioritizing stability over complex symbols.

### 📅 April 20, 2026: Security and Performance
**Objective:** Polishing the backend.
* **File Cleanup:** Realized that every translation was leaving a file on the server. I added logic to ensure filenames are overwritten or managed by Gradio's temporary directory to avoid memory leaks.
* **Performance:** Optimized the loop to avoid redundant calls to the translator, reducing the processing time by approximately 30%.

### 📅 April 25, 2026: Final Polish and Documentation
**Objective:** Releasing to the public.
* **Final UI Fixes:** Added the "Soft" theme to Gradio for a more modern look.
* **Documentation:** Wrote the README and Wiki. I wanted the documentation to be as good as the code, following the standards of professional projects like **Aphra**.
* **Launch:** Successfully pushed the final version to Hugging Face.

---
## 💡 Lessons Learned
1. **Infrastructure is hard:** Docker is amazing but can be a rabbit hole. Knowing when to use a managed service (Hugging Face) is a key architectural skill.
2. **Encoding is the silent killer:** When working with international languages, character encoding will always be the most common source of bugs.
3. **User Feedback:** Even a simple "Processing..." status bar improves the user's perception of speed significantly.