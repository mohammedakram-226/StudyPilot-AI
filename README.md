# StudyPilot AI

StudyPilot AI is an AI-powered study and exam preparation assistant built with Python, Jupyter Notebook, Gradio, OpenAI API, and PyMuPDF.

The project allows users to upload a lecture file in PDF or TXT format, extract its text, and generate an exam-focused study pack.

The study pack includes:

- Lecture summary
- Key exam points
- Multiple-choice questions
- True/False questions
- Scenario-based questions
- Answers and short explanations
- Streaming AI responses in the Gradio interface

---

## Project File

The main project code is inside:

```text
StudyPilot.ipynb
```

---

## Features

- Upload PDF lecture files
- Upload TXT lecture files
- Extract text from PDF using PyMuPDF
- Generate an exam-focused summary
- Extract important key points
- Generate multiple-choice questions
- Generate True/False questions
- Generate scenario-based exam questions
- Show answers under each question
- Add short explanations for answers
- Stream responses gradually instead of waiting for the full result
- Simple interactive Gradio interface

---

## Tech Stack

- Python
- Jupyter Notebook
- Gradio
- OpenAI API
- PyMuPDF
- python-dotenv

---

## Project Structure

```text
StudyPilot-AI/
│
├── StudyPilot.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── .env.example
```

---

## Requirements

Before running this project, make sure you have:

- Python 3.10 or later
- Jupyter Notebook or VS Code with the Jupyter extension
- OpenAI API key
- Git installed on your machine

---

## Installation and Setup

### 1. Clone the Repository

Replace `YOUR_USERNAME` with your GitHub username:

```bash
git clone https://github.com/YOUR_USERNAME/StudyPilot-AI.git
```

Then enter the project folder:

```bash
cd StudyPilot-AI
```

Example:

```bash
git clone https://github.com/mohammedakram122005/StudyPilot-AI.git
cd StudyPilot-AI
```

---

### 2. Create a Virtual Environment

On Windows:

```bash
python -m venv venv
```

Activate the virtual environment:

```bash
venv\Scripts\activate
```

On macOS/Linux:

```bash
python3 -m venv venv
```

Activate the virtual environment:

```bash
source venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Create the `.env` File

Copy the example environment file.

On Windows:

```bash
copy .env.example .env
```

On macOS/Linux:

```bash
cp .env.example .env
```

Then open the `.env` file and replace:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

with your real OpenAI API key.

Example:

```env
OPENAI_API_KEY=sk-your-real-api-key-here
```

Important: do not upload your real `.env` file to GitHub.

---

### 5. Open the Notebook

If you use VS Code, open the project folder:

```bash
code .
```

Then open:

```text
StudyPilot.ipynb
```

Select the Python kernel from your virtual environment.

If the kernel does not appear, run:

```bash
python -m ipykernel install --user --name=studypilot-ai --display-name "Python (StudyPilot AI)"
```

Then go back to the notebook and select:

```text
Python (StudyPilot AI)
```

---

### 6. Run the Notebook

Run all notebook cells from top to bottom.

The final cell should run the Gradio app:

```python
demo.launch()
```

If the default Gradio port is already in use, use another port:

```python
demo.launch(server_port=7861)
```

or:

```python
demo.launch(server_port=7862)
```

After running the final cell, Gradio will show a local URL like:

```text
http://127.0.0.1:7860
```

Open the link in your browser.

---

## How to Use

1. Run all notebook cells.
2. Open the Gradio local link.
3. Upload a PDF or TXT lecture file.
4. Choose the number of questions:
   - MCQ questions
   - True/False questions
   - Scenario-based questions
5. Click **Generate Study Pack**.
6. View the generated outputs in the tabs:
   - Summary
   - Key Points
   - MCQ Questions
   - True/False Questions
   - Scenario Questions

---

## Environment Variables

This project uses a `.env` file to store the OpenAI API key.

Create a `.env` file with:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

The `.env` file is ignored by Git using `.gitignore`.

Use `.env.example` as a template.

---

## Important Notes

### Do Not Upload Your API Key

Never upload your real `.env` file to GitHub.

If you accidentally upload your API key, delete it from GitHub immediately and generate a new API key.

---

### PDF Support

This version extracts text from normal PDF files.

If the PDF is scanned as images, the text may not be extracted correctly because this version does not include OCR.

OCR support can be added in a future version.

---

### Text Limit

The project limits the lecture text before sending it to the AI model.

Current setting:

```python
MAX_CHARS = 18000
```

This helps:

- Reduce API cost
- Avoid sending very large prompts
- Keep the response focused
- Reduce the chance of context limit errors

You can change this value inside `StudyPilot.ipynb`.

---

## Files You May Need to Edit

### 1. Repository Clone Link

In this README, replace:

```text
https://github.com/YOUR_USERNAME/StudyPilot-AI.git
```

with your real GitHub repository link.

Example:

```text
https://github.com/mohammedakram122005/StudyPilot-AI.git
```

---

### 2. Model Name

Inside `StudyPilot.ipynb`, you can change:

```python
MODEL_NAME = "gpt-4.1-mini"
```

Use another available model if needed.

---

### 3. Maximum Text Length

Inside `StudyPilot.ipynb`, you can change:

```python
MAX_CHARS = 18000
```

Increase it if you want to send more lecture content.

Decrease it if you want to reduce cost.

---

### 4. Gradio Port

If the app does not open because the port is busy, change:

```python
demo.launch()
```

to:

```python
demo.launch(server_port=7861)
```

or:

```python
demo.launch(server_port=7862)
```

---

## Future Improvements

Possible improvements for future versions:

- Add interactive quiz mode
- Save quiz results in SQLite
- Track wrong answers
- Detect weak topics
- Generate flashcards
- Add RAG for large PDF files
- Add OCR support for scanned PDFs
- Export generated questions to PDF
- Export generated questions to Word
- Add user study history
- Add login system
- Add multiple lecture management

---

## Author

Developed by Mohammed.

---

## License

This project is for educational and learning purposes.