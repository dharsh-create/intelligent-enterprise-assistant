# Intelligent Enterprise Assistant

AI-powered chatbot designed to enhance organizational efficiency by assisting employees with HR, IT support, and company-related queries. This project is part of the SIH1706 hackathon.

## Project Overview
The chatbot uses natural language processing (NLP) to understand and respond to employee queries. It can also process uploaded documents to extract summaries or relevant keywords, enabling quick information retrieval.

Key capabilities include:
- Handling HR, IT, and company event queries.
- Processing documents (PDFs) for summaries and keywords.
- Two-Factor Authentication (2FA) via email for secure access.
- Filtering inappropriate language in queries.
- Supporting multiple concurrent users (demo supports 5+ users).

## Tech Stack
- **Backend:** Python, FastAPI
- **Frontend:** HTML, CSS, JavaScript
- **NLP & Document Processing:** HuggingFace Transformers (optional), PyPDF2
- **Authentication:** Email OTP via Python SMTP

## How It Works
1. Employees log in using their email; OTP verification ensures secure access.
2. Queries entered in the chatbot are processed and matched to a knowledge base.
3. Uploaded documents are analyzed to extract summaries or keywords.
4. All responses are filtered for bad language and returned in <5 seconds.

## Project Structure
intelligent-enterprise-assistant/
├── backend/ # FastAPI backend files
├── frontend/ # HTML/JS frontend
├── data/ # Sample FAQ, bad words, sample PDF
├── models/ # Optional NLP models
├── README.md
└── LICENSE

## Future Work
- Integrate transformer-based NLP for improved query understanding.
- Replace placeholder OTP with real email service.
- Deploy backend and frontend on cloud platforms.
- Enhance document processing capabilities for larger files.
- Improve UI/UX for a better user experience.

## License
MIT License
