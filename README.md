# HMCTS Task Manager

## Tech Stack
Backend: Java, Spring Boot, JPA, H2
Frontend: React (Vite)

## How to run backend
cd backend
mvn spring-boot:run

## How to run frontend
cd frontend
npm install
npm run dev

## API Endpoints
POST /api/tasks
GET /api/tasks
GET /api/tasks/{id}
PUT /api/tasks/{id}/status?status=DONE
DELETE /api/tasks/{id}
