# Earnings Q&A Application Backend

A simple REST API server that provides earnings call Q&A content for major insurance and financial services companies.

## Overview

This backend application serves financial earnings-related questions and answers for investor research and information purposes. It currently includes data for four major insurance companies: Allstate, Progressive, MetLife, and Prudential.

## Features

- RESTful API endpoints for accessing earnings Q&A data
- Support for retrieving all companies' data or specific company data
- Search functionality for finding specific Q&A pairs
- Case-insensitive company name matching
- Lightweight and easy to deploy

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js v5.1.0
- **Language:** JavaScript (ES6)
- **Configuration:** dotenv

## Prerequisites

- Node.js (v14 or higher recommended)
- npm (Node Package Manager)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd earnings-qa-app
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
# .env file is already included with default port
PORT=3000
```

## Running the Server

Start the server using:

```bash
npm start
```

Or directly with Node:

```bash
node server.js
```

The server will start on the port specified in `.env` file (default: 3000) or fall back to port 3003.

```
Server running on http://localhost:3000
```

## API Endpoints

### 1. Get All Companies' Q&A Data

**Endpoint:** `GET /api/companies/questions`

**Description:** Returns earnings Q&A data for all companies.

**Response Example:**
```json
[
  {
    "company": "Allstate Corporation",
    "ticker": "ALL",
    "earnings_date": "2025-05-08",
    "questions_answers": {
      "What were the key highlights...": "Our key highlights...",
      ...
    }
  },
  ...
]
```

### 2. Get Specific Company's Q&A Data

**Endpoint:** `GET /api/:company/questions`

**Description:** Returns earnings Q&A data for a specific company.

**Parameters:**
- `company` (path parameter) - Company name (case-insensitive)

**Example Request:**
```bash
curl http://localhost:3000/api/Allstate/questions
```

**Response Example:**
```json
{
  "company": "Allstate Corporation",
  "ticker": "ALL",
  "earnings_date": "2025-05-08",
  "questions_answers": {
    "What were the key highlights...": "Our key highlights...",
    ...
  }
}
```

**Error Response (404):**
```json
{
  "error": "Company not found"
}
```

### 3. Search for Specific Q&A

**Endpoint:** `POST /api/question`

**Description:** Search for a specific question and return its answer.

**Request Body:**
```json
{
  "company": "Allstate",
  "question": "key highlights"
}
```

**Example Request:**
```bash
curl -X POST http://localhost:3000/api/question \
  -H "Content-Type: application/json" \
  -d '{"company":"Allstate","question":"key highlights"}'
```

**Response Example:**
```json
{
  "company": "Allstate Corporation",
  "question": "What were the key highlights of Allstate's Q1 2025 financial performance?",
  "answer": "Our key highlights for Q1 2025 include..."
}
```

**Error Responses:**
- Company not found (404):
```json
{
  "error": "Company not found"
}
```
- Question not found (404):
```json
{
  "error": "Question not found"
}
```

## Available Companies

The API currently includes data for the following companies:

| Company | Ticker | Earnings Date | Q&A Count |
|---------|--------|---------------|-----------|
| Allstate Corporation | ALL | 2025-05-08 | 5 |
| Progressive Corporation | PGR | 2025-05-10 | 5 |
| MetLife, Inc. | MET | 2025-04-30 | 5 |
| Prudential Financial, Inc. | PRU | 2025-05-05 | 5 |

## Project Structure

```
earnings-qa-app/
├── server.js           # Main Express application with all routes
├── data.json           # Static data file (currently unused)
├── package.json        # Project metadata and dependencies
├── package-lock.json   # Locked dependency versions
├── .env                # Environment variables
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Data Structure

Each company's data follows this structure:

```javascript
{
  company: "Company Name",
  ticker: "TICKER",
  earnings_date: "YYYY-MM-DD",
  questions_answers: [
    {
      question: "Question text?",
      answer: "Answer text..."
    },
    ...
  ]
}
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Server port number | 3003 |

## Development

The application uses a simple architecture with all logic contained in `server.js`. Data is hardcoded within the application for simplicity.

### Making Changes

1. Modify the code in `server.js`
2. Restart the server to see changes
3. Test endpoints using curl or Postman

## Future Improvements

- [ ] Add database integration for persistent data storage
- [ ] Implement authentication and authorization
- [ ] Add input validation and sanitization
- [ ] Create comprehensive test suite
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Implement rate limiting
- [ ] Add logging and monitoring
- [ ] Support for more companies and data sources
- [ ] Add pagination for large datasets
- [ ] Implement caching strategy
- [ ] Add Docker support for containerization

## License

ISC

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Contact

For questions or feedback, please open an issue in the repository.
