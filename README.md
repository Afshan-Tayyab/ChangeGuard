# ChangeGuard: NLP-Based Semantic Change Detection

## Project Overview

ChangeGuard is an NLP-based document comparison system designed to identify and analyze meaningful changes between two versions of a document. Unlike traditional document comparison tools that mainly highlight added, deleted, or modified words, ChangeGuard focuses on understanding the semantic meaning and context of changes.

The system uses Natural Language Processing (NLP) techniques to analyze sentences, identify important linguistic elements, and detect changes in meaning. It examines elements such as Modality, Negation, Action, Subject, and Object to understand how a modification can affect the overall meaning of a document.

ChangeGuard also uses TF-IDF and Cosine Similarity to match related sentences between the old and updated documents. Based on the detected differences, the system generates context-aware explanations that help users understand what has changed and why the change may be important.

The project is developed using FastAPI for backend processing, spaCy for NLP analysis, scikit-learn for sentence similarity calculations, and HTML, CSS, and JavaScript for the frontend interface.

## How to Run the Project

Follow these steps to run ChangeGuard locally on your system.

**Step 1: Open the Project Folder**

Open PowerShell or the terminal and navigate to the main ChangeGuard project directory.

```powershell
cd ChangeGuard
```

**Step 2: Activate the Virtual Environment**

Activate the Python virtual environment to use the required project dependencies.

```powershell
.\venv\Scripts\Activate.ps1
```

**Step 3: Navigate to the Backend Folder**

Move into the backend directory where the application server is located.

```powershell
cd backend
```

**Step 4: Start the FastAPI Server**

Run the application using Uvicorn with automatic reload enabled.

```powershell
uvicorn main:app --reload
```

Once the server starts successfully, the backend will be available locally. You can access the FastAPI Swagger documentation through:

```text
http://127.0.0.1:8000/docs
```

## Technologies Used

### 1. FastAPI – Backend Framework
FastAPI is used to develop the backend server and handle application requests. It provides API endpoints for document comparison and connects the NLP processing components with the frontend interface.

### 2. spaCy – Natural Language Processing
spaCy is used to process and understand the structure of sentences. It performs tokenization, Part-of-Speech (POS) tagging, and Dependency Parsing to identify important linguistic components such as subjects, actions, objects, and other meaningful elements.

### 3. scikit-learn – TF-IDF Similarity
Scikit-learn is used to calculate sentence similarity using TF-IDF vectorization and Cosine Similarity. This helps the system identify corresponding sentences between the original and updated documents, even when their wording has changed.

### 4. PyMuPDF and python-docx – Document Extraction
PyMuPDF is used to extract text content from PDF documents, while python-docx is used to read and extract content from Word documents. These libraries allow ChangeGuard to process document content before performing semantic analysis.

### 5. HTML, CSS, and JavaScript – Frontend Interface
HTML is used to structure the user interface, CSS is used to design and style the application, and JavaScript handles frontend interactions. Together, they provide an interface for users to upload documents, compare their contents, and view the detected changes.

## Project Features

### 1. Semantic Change Detection
ChangeGuard identifies meaningful changes between two document versions rather than simply comparing individual words. It analyzes important linguistic elements, including:

- **Modality:** Detects changes in words such as may, must, should, and can.
- **Negation:** Identifies changes involving negative expressions such as not and never.
- **Action:** Recognizes modifications in the actions described in sentences.
- **Subject:** Identifies changes in the person, organization, or entity performing an action.
- **Object:** Detects changes in the target or object associated with an action.

### 2. Sentence Matching Using TF-IDF and Cosine Similarity
The system uses TF-IDF vectorization to convert sentences into numerical representations. Cosine Similarity is then applied to measure the similarity between sentences from the original and updated documents.

This approach helps identify related sentences even when their wording is slightly different, allowing the system to perform more meaningful comparisons.

### 3. Context-Aware Impact Explanations
One of the important features of ChangeGuard is its ability to explain the impact of detected changes.

Instead of only highlighting modified words, the system analyzes the surrounding sentence context and identifies how a change affects the original meaning.

For example, changing a sentence from "Students may apply" to "Students must apply" changes the meaning from permission to obligation. ChangeGuard identifies this as a modality change and provides an explanation of its impact.

### 4. Document Comparison
The system compares the content of two document versions, identifies corresponding sentences, and analyzes the differences between them. This helps users understand modifications without manually reading both documents line by line.

### 5. Multiple Document Format Support
ChangeGuard supports text extraction from PDF, DOCX, and TXT documents, allowing users to compare documents in different commonly used formats.

## Working Process

1. **Document Upload:** The user provides the original document and the updated document.
2. **Text Extraction:** The system extracts readable text using PyMuPDF and python-docx.
3. **Sentence Processing:** The extracted content is processed and divided into sentences.
4. **Sentence Matching:** TF-IDF and Cosine Similarity identify related sentences between both versions.
5. **NLP Analysis:** spaCy analyzes linguistic elements such as Subject, Action, Object, Modality, and Negation.
6. **Change Detection:** The system identifies meaningful differences between the original and updated content.
7. **Impact Explanation:** Context-aware explanations are generated to describe the identified changes.
8. **Result Display:** The detected changes and their explanations are presented through the frontend interface.

## Project Objective

The main objective of ChangeGuard is to make document comparison more meaningful, understandable, and context-aware. By combining NLP techniques with sentence similarity methods, the system aims to go beyond traditional word-level comparison and help users understand the actual impact of modifications.

The project demonstrates the practical application of Natural Language Processing, semantic analysis, machine learning techniques, and backend development in solving a real-world document comparison problem.

## Conclusion

ChangeGuard provides an intelligent approach to comparing document versions by focusing on semantic meaning and contextual differences. By integrating FastAPI, spaCy, scikit-learn, PyMuPDF, python-docx, and frontend technologies, the project combines document processing, linguistic analysis, and similarity detection into a single application.

It demonstrates how NLP techniques can be used to identify meaningful changes and generate explanations that make document comparison easier to understand.
