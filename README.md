# TraderX Reference Data Service

![DEV Only Warning](https://badgen.net/badge/warning/not-for-production/red) ![Local Dev Machine Supported](http://badgen.net/badge/local-dev/supported/green)

A standalone Node.js/NestJS REST service that provides stock ticker symbol reference data from S&P 500 companies. This service was extracted from the TraderX sample trading application to run independently.

## Features

- RESTful API for stock reference data
- S&P 500 companies dataset (505+ securities)
- OpenAPI/Swagger documentation
- Health check endpoint
- Docker support for containerized deployment

## Prerequisites

- Node.js (version 16 or higher)
- npm package manager
- Docker (optional, for containerized deployment)

## Configuration

The service can be configured using the following environment variables:

| Environment Variable Name    | Default Value | Description |
| --------------------------- | ------------- | ----------- |
| REFERENCE_DATA_SERVICE_PORT | 18085         | Port number for the service |
| REFERENCE_DATA_HOSTNAME     | 0.0.0.0       | Hostname/IP to bind to |

## Installation

```bash
$ npm install
```

## Running the Service

### Local Development

```bash
# Install dependencies
$ npm install

# Start the service
$ npm run start

# Development mode with file watching
$ npm run start:dev

# Production mode
$ npm run start:prod
```

### Docker Deployment

```bash
# Build and start with Docker Compose
$ docker-compose up --build

# Or build and run manually
$ docker build -t reference-data-service .
$ docker run -p 18085:18085 reference-data-service
```

## API Endpoints

Once the service is running (default: http://localhost:18085), the following endpoints are available:

### REST API
- **GET /stocks** - Returns all securities in the S&P 500 dataset
- **GET /stocks/{ticker}** - Returns specific security by ticker symbol (e.g., AAPL, MSFT)
- **GET /health** - Health check endpoint

### Documentation
- **GET /api** - Interactive OpenAPI/Swagger documentation

### Example Usage

```bash
# Get all stocks
curl http://localhost:18085/stocks

# Get specific stock by ticker
curl http://localhost:18085/stocks/AAPL

# Health check
curl http://localhost:18085/health
```

## API Response Format

### Stock Object
```json
{
  "ticker": "AAPL",
  "companyName": "Apple Inc."
}
```

### All Stocks Response
```json
[
  {
    "ticker": "AAPL",
    "companyName": "Apple Inc."
  },
  {
    "ticker": "MSFT", 
    "companyName": "Microsoft Corporation"
  }
]
```

## Data Source

The service uses S&P 500 company data from a CSV file located at `./data/s-and-p-500-companies.csv`. This dataset includes:
- Stock ticker symbols
- Company names
- Additional metadata (SEC filings, GICS sectors, headquarters, etc.)

The CSV data was sourced from [Wikipedia's List of S&P 500 companies](https://en.wikipedia.org/wiki/List_of_S%26P_500_companies#S&P_500_component_stocks).

## Development and Testing

### Running Tests
```bash
# Unit tests
$ npm run test

# End-to-end tests
$ npm run test:e2e

# Test coverage
$ npm run test:cov
```

### Mock Service (Optional)
For testing purposes, you can run a mock service using Prism:

```bash
# Install Prism CLI globally
npm install -g @stoplight/prism-cli

# Run mock service
prism mock openapi.yaml --port 18085 --cors
```

## License

Apache-2.0
