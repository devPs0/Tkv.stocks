# Instructions to Run Tkv.stocks (Stock Predictor)

## Prerequisites
- Docker and Docker Connect installed on your system.

## Steps
1. **Open the Project**: Navigate to the root folder of the project (`Tkv.stocks`).
2. **Environment Variables**: The project expects a `.env` file. It already contains one. If missing, copy `.env.example` to `.env`.
   ```bash
   cp .env.example .env
   ```
3. **Run with Docker Compose**: Build and start the services using Docker Compose:
   ```bash
   docker-compose up --build -d
   ```
4. **Access the Application Services**:
   - **Backend API**: `http://localhost:5001`
   - **PostgreSQL Database**: Exposed locally on port `5433`
     - Username: `postgres`
     - Password: `postgres`
     - Database: `stockdb`
   - **Redis**: Exposed locally on port `6380`
5. **API Endpoints to Test**:
   - Health Check: `GET http://localhost:5001/health`
   - Fetch prices for a ticker: `GET http://localhost:5001/fetch/<symbol>` (e.g., `RELIANCE.NS`)
   - List Holdings: `GET http://localhost:5001/holdings`
   - Upload Holdings via CSV: `POST http://localhost:5001/upload-groww`
6. **Stop the Application**:
   When you are finished, stop the containers by running:
   ```bash
   docker-compose down
   ```
