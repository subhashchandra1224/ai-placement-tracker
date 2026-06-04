# AI-Powered Internship & Placement Tracking System

> An intelligent, full-stack web platform designed to streamline internship and placement workflows for academic institutions using Natural Language Processing for skill-matching and recommendations.

## 📌 Overview
Managing campus placements and internships can be a massive administrative bottleneck. This platform solves that problem by bridging the gap between students, administrators, and potential employers. By leveraging AI-based resume parsing, the system automatically extracts skills and intelligently matches candidates with suitable job opportunities, ensuring an efficient and transparent hiring workflow.

## ✨ Key Features
- **Smart Resume Parsing:** Utilizes NLP techniques to automatically extract student skills, experience, and educational background from uploaded resumes.
- **AI Recommendation Engine:** Ranks and suggests relevant internship/job opportunities to students based on an automated skill-matching algorithm.
- **Application Tracking Dashboard:** A centralized, intuitive interface for students to track application statuses and for administrators to monitor overall placement metrics.
- **Role-Based Access Control:** Secure portals tailored specifically for students and administrators to manage their respective workflows.

## 💻 Technology Stack
- **Frontend:** React.js, HTML5, CSS3
- **Backend:** Node.js, Express.js
- **Database / Auth:** Supabase (PostgreSQL)
- **AI / Data Science:** Natural Language Processing (NLP), Python (for parsing logic)
- **Other Tools:** GitHub, VS Code

## 🏗️ Architecture & Flow
1. **Student Registration:** Students upload their resumes to the platform.
2. **Data Extraction:** The backend NLP module parses the document and extracts key skills.
3. **Job Matching:** The recommendation module queries the Supabase database to match student skills against active job descriptions.
4. **Dashboard Updates:** Students view ranked job recommendations and track their applications in real-time.

## 🚀 Installation and Setup
Follow these steps to run the project locally.

### Prerequisites
- Node.js installed on your machine.
- A Supabase account and project setup.
- Python (if the NLP module runs as a separate microservice/script).

### Steps
```bash
# 1. Clone the repository
git clone https://github.com/subhashchandra1224/ai-placement-tracker.git

# 2. Navigate to the project directory
cd ai-placement-tracker

# 3. Install backend dependencies
cd backend
npm install

# 4. Install frontend dependencies
cd ../frontend
npm install

# 5. Set up Environment Variables
# Create a .env file in both frontend and backend directories and add your Supabase keys.
# (e.g., SUPABASE_URL=your_url, SUPABASE_ANON_KEY=your_key)

# 6. Start the development servers
# In the backend folder:
npm run dev
# In the frontend folder:
npm start
```

## 🔮 Future Enhancements
- [ ] Integrate real-time email notifications for application status updates.
- [ ] Enhance the NLP model to recognize semantic similarities between different skill terminologies.
- [ ] Implement an analytics dashboard for administrators to generate placement reports.

---
*Developed by [Subhash Kundurthy](https://github.com/subhashchandra1224)*
