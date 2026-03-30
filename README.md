#BLH Systems

BLH Systems is a modular, scalable, and user-friendly web-based business management system for managing compliance, training, ICT assets, certifications, and office administration.
Built with the PERN stack: PostgreSQL, Express, React, Node.js.

Table of Contents
Project Structure
Cloning the Repository
Branch Workflow
Environment Variables (.env)
Running the Backend
Running the Frontend
Pushing Changes
Code Guidelines
Project Structure


blh-systems/
│
├── backend/          # Node + Express APIs
├── frontend/         # React frontend
├── docs/             # Documentation
├── .gitignore
├── README.md
└── package.json
Cloning the Repository

Clone the repository using HTTPS:

git clone https://github.com/BrianZiro/blh-systems.git
cd blh-systems

Check out the branches:

git fetch
git branch -a
Branch Workflow

We are using three main branches:

Branch	Purpose
main	Production-ready code
backend	All backend development (Node + Express APIs)
frontend	All frontend development (React app)

Rules:
Always branch off backend or frontend for features:
git checkout backend
git pull origin backend
git checkout -b feature/compliance-api
Push feature branch to origin:
git add .
git commit -m "Add compliance API"
git push origin feature/compliance-api
Open Pull Requests to backend or frontend.
Merge into main only after review.
Environment Variables (.env)

Both backend and frontend require environment variables.

Backend (backend/.env):

PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/blh_systems
JWT_SECRET=your_secret_key
AWS_BUCKET_NAME=your_bucket
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret

Frontend (frontend/.env):

VITE_API_URL=http://localhost:5000/api

Important:

Never commit .env to GitHub.
Use .env.example as a template. Copy it to .env and fill values.
Running the Backend

Navigate to backend folder:
cd backend
Install dependencies:
npm install
Start development server:
npm run dev

Server will run at http://localhost:5000

Running the Frontend
Navigate to frontend folder:
cd frontend
Install dependencies:
npm install
Start React app:
npm run dev

App will run at http://localhost:5173 (Vite default)

Pushing Changes
Checkout the correct branch:
git checkout backend
# or
git checkout frontend
Pull latest changes:
git pull origin backend
Add changes:
git add .
Commit:
git commit -m "Brief description of changes"
Push:
git push origin feature/your-branch
Open Pull Request to merge into backend or frontend.
Code Guidelines
Use ESLint for consistent code style.
Commit messages: feature/<name> or fix/<name>.
Keep branches small and focused.
All new features must have tests in tests/.
