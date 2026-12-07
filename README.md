# Online-Examination-System---Virtual-Keyboard.
Designing responsive react based timer countdown to auto submit the test online. This repository consist HTML, CSS and JavaScript file to learn how to login in Government exams while preparing to clear popular exams like SSC - CGL, UGC-NET, GATE and integrating timer as well as virtual keyboard to teach enter the correct login credential to test.
# Images of Screenshots from folder.
<img width="1450" height="898" alt="Screenshot 2026-12-07 201859" src="https://github.com/user-attachments/assets/ef4198a0-ae8b-4d19-aa5d-1f36dd701dc6" />
<img width="574" height="865" alt="Screenshot 2026-12-07 202655" src="https://github.com/user-attachments/assets/525862a7-36ed-4155-8866-056b03798892" />

<img width="567" height="576" alt="Screenshot 2026-12-07 202552" src="https://github.com/user-attachments/assets/55f7125d-1a8e-4d84-95e7-c5c8153a3eb0" />

<img width="1450" height="898" alt="Screenshot 2026-12-07 201859" src="https://github.com/user-attachments/assets/06e4f7b8-8292-4b05-834d-abed2a5debb8" />

# 📝 Smart Online Examination System with Virtual Keyboard (MERN Stack)

A web-based online examination platform built on the **MERN stack** (MongoDB, Express.js, React, Node.js).
Students take timed exams in the browser and type their answers using a built-in **on-screen virtual keyboard**,
which makes the system usable on touch devices, kiosks and shared lab computers, and gives examiners more control
over how answers are entered.
https://chatgpt.com/s/i_6b16c4fa05648191991c0ac96c0f44b6

> 🚧 **Status:** Planning / design phase. This README describes the target architecture and features.
> Code will be developed step by step following the [Roadmap](#-roadmap).

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Key Features](#-key-features)
3. [Technology Stack](#-technology-stack)
4. [System Architecture](#-system-architecture)
5. [Process Diagrams](#-process-diagrams)
6. [Database Design](#-database-design)
7. [API Design](#-api-design)
8. [Virtual Keyboard Module](#-virtual-keyboard-module)
9. [Project Structure](#-project-structure)
10. [Getting Started](#-getting-started)
11. [Environment Variables](#-environment-variables)
12. [Security Considerations](#-security-considerations)
13. [Roadmap](#-roadmap)
14. [Contributing](#-contributing)
15. [License](#-license)

---

## 📖 Overview

Traditional paper exams are slow to set, conduct and grade. This project digitizes the full exam lifecycle:

- **Admins** manage users and the platform.
- **Examiners / Teachers** create question banks and exams, then review results.
- **Students** log in, attempt timed exams, and see their scores.

The distinguishing feature is the **Virtual Keyboard**: a React component that replaces (or supplements) the
physical keyboard during an exam. It supports multiple layouts, optional key-order randomization, and can be
configured per exam.

---

## ✨ Key Features

### 👨‍🎓 Student
- Register / login with JWT-based authentication
- See assigned and upcoming exams
- Attempt exams with a live countdown timer
- Answer MCQs by clicking, and text answers using the **on-screen virtual keyboard**
- Auto-save answers and **auto-submit** when time runs out
- View results and answer review (if enabled by the examiner)

### 👩‍🏫 Examiner / Teacher
- Create and manage a **question bank** (MCQ, true/false, short answer)
- Build exams: choose questions, duration, schedule, marks, negative marking
- Configure keyboard mode per exam (virtual only, virtual + physical, layout, randomized keys)
- View student submissions, scores and basic analytics
- Export results (CSV)

### 🛠️ Admin
- Manage users and roles
- Approve examiner accounts
- Monitor platform activity

### ⌨️ Virtual Keyboard
- QWERTY layout plus numeric and symbol pages
- Shift / Caps Lock, Backspace, Space, Enter
- Optional **randomized key layout** to reduce shoulder-surfing
- Optional **block physical keyboard** input during the exam
- Works with mouse and touch screens

### 🔒 Exam Integrity (basic)
- Tab / window focus-loss detection and logging
- Right-click, copy and paste restrictions during exams
- Server-side timer validation (the client timer is never trusted alone)

---

## 🧰 Technology Stack

| Layer          | Technology                                              | Purpose                                   |
|----------------|---------------------------------------------------------|-------------------------------------------|
| Frontend       | **React** (Vite), React Router, Context API / Redux Toolkit | UI, routing, state management         |
| Styling        | Tailwind CSS (or Material UI)                           | Responsive design                         |
| Backend        | **Node.js**, **Express.js**                             | REST API, business logic                  |
| Database       | **MongoDB** with **Mongoose**                           | Data storage and schemas                  |
| Auth           | JSON Web Tokens (JWT), bcrypt                           | Authentication and password hashing       |
| Validation     | Joi / Zod, express-validator                            | Request validation                        |
| HTTP Client    | Axios                                                   | Frontend ↔ API communication              |
| Testing        | Jest, React Testing Library, Supertest                  | Unit and API tests                        |
| Dev Tools      | ESLint, Prettier, Nodemon, Postman                      | Code quality and API testing              |
| Deployment     | Render / Railway (API), Vercel / Netlify (UI), MongoDB Atlas | Hosting                              |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Client["Browser - React App"]
        UI["Pages and Components"]
        VK["Virtual Keyboard Component"]
        ST["State: Auth, Exam, Timer"]
        UI --- VK
        UI --- ST
    end

    subgraph Server["Node.js + Express API"]
        MW["Middleware: CORS, JWT Auth, Role Guard, Validation"]
        RT["Routes"]
        CT["Controllers"]
        SV["Services: Exam, Scoring, Timer"]
        MW --> RT --> CT --> SV
    end

    subgraph DB["MongoDB Atlas"]
        U[("users")]
        Q[("questions")]
        E[("exams")]
        S[("submissions")]
    end

    Client -- "HTTPS / REST (JSON + JWT)" --> Server
    SV -- "Mongoose ODM" --> DB
```

**Pattern:** MVC-style backend (Routes → Controllers → Services → Models) with a component-based React frontend.

---

## 🔄 Process Diagrams

### 1. Overall User Flow

```mermaid
flowchart TD
    A([Start]) --> B{Registered?}
    B -- No --> C[Register]
    C --> D[Login]
    B -- Yes --> D
    D --> E{Role}
    E -- Admin --> F[Admin Dashboard]
    E -- Examiner --> G[Examiner Dashboard]
    E -- Student --> H[Student Dashboard]

    F --> F1[Manage Users and Roles]

    G --> G1[Create Questions]
    G1 --> G2[Create and Schedule Exam]
    G2 --> G3[Configure Keyboard Mode]
    G3 --> G4[View Results and Analytics]

    H --> H1[View Available Exams]
    H1 --> H2[Start Exam]
    H2 --> H3[Answer Questions with Virtual Keyboard]
    H3 --> H4[Submit or Auto-Submit]
    H4 --> H5[View Result]
```

### 2. Exam Attempt Flow (Student)

```mermaid
sequenceDiagram
    actor S as Student
    participant R as React App
    participant VK as Virtual Keyboard
    participant API as Express API
    participant DB as MongoDB

    S->>R: Click "Start Exam"
    R->>API: POST /api/exams/:id/start (JWT)
    API->>DB: Validate schedule, create submission (startedAt)
    DB-->>API: Submission created
    API-->>R: Questions + endTime + keyboard config
    R->>R: Start countdown timer

    loop For each question
        S->>VK: Tap keys to type answer
        VK-->>R: Update answer state
        R->>API: PATCH /api/submissions/:id/answer (auto-save)
        API->>DB: Save answer
    end

    alt Student clicks Submit
        S->>R: Submit exam
    else Timer reaches zero
        R->>R: Auto-submit
    end

    R->>API: POST /api/submissions/:id/submit
    API->>API: Check server time vs endTime
    API->>DB: Evaluate MCQs, store score and status
    API-->>R: Result summary
    R-->>S: Show score
```

### 3. Authentication Flow

```mermaid
flowchart LR
    A[Login Form] --> B["POST /api/auth/login"]
    B --> C{Valid credentials?}
    C -- No --> D[Return 401 error]
    C -- Yes --> E[Generate JWT]
    E --> F[Return token and user role]
    F --> G[Store token in memory or httpOnly cookie]
    G --> H[Attach token to each API request]
    H --> I{Auth + Role middleware}
    I -- Pass --> J[Access protected route]
    I -- Fail --> K[Return 401 or 403]
```

### 4. Virtual Keyboard Data Flow

```mermaid
flowchart TD
    A[Exam config from API] --> B{Keyboard mode}
    B -- Virtual only --> C[Block physical keydown events]
    B -- Virtual + physical --> D[Allow both inputs]
    C --> E[Render Virtual Keyboard]
    D --> E
    E --> F{Randomize layout?}
    F -- Yes --> G[Shuffle key positions]
    F -- No --> H[Standard QWERTY]
    G --> I[User taps a key]
    H --> I
    I --> J[onKeyPress handler]
    J --> K[Update answer text in state]
    K --> L[Debounced auto-save to API]
```

### 5. Examiner Workflow

```mermaid
flowchart LR
    A[Add Questions to Bank] --> B[Create Exam]
    B --> C[Select Questions]
    C --> D[Set Duration, Schedule, Marks]
    D --> E[Set Keyboard Options]
    E --> F[Publish Exam]
    F --> G[Students Attempt]
    G --> H[Auto-grade MCQs]
    H --> I[Review Text Answers]
    I --> J[Publish Results and Export CSV]
```

---

## 🗄️ Database Design

### Entity Relationship

```mermaid
erDiagram
    USER ||--o{ EXAM : creates
    USER ||--o{ SUBMISSION : attempts
    EXAM ||--o{ SUBMISSION : receives
    EXAM }o--o{ QUESTION : includes
    USER ||--o{ QUESTION : authors

    USER {
        ObjectId _id
        string name
        string email
        string passwordHash
        string role
        date createdAt
    }
    QUESTION {
        ObjectId _id
        string text
        string type
        array options
        string correctAnswer
        number marks
        ObjectId createdBy
    }
    EXAM {
        ObjectId _id
        string title
        number durationMinutes
        date startTime
        date endTime
        array questions
        object keyboardConfig
        boolean isPublished
        ObjectId createdBy
    }
    SUBMISSION {
        ObjectId _id
        ObjectId exam
        ObjectId student
        array answers
        date startedAt
        date submittedAt
        number score
        string status
    }
```

### Example Mongoose Schemas (planned)

```js
// Exam.keyboardConfig
keyboardConfig: {
  mode: { type: String, enum: ["virtual-only", "both"], default: "both" },
  layout: { type: String, enum: ["qwerty", "numeric", "custom"], default: "qwerty" },
  randomize: { type: Boolean, default: false }
}

// Submission.answers[]
answers: [{
  question: { type: ObjectId, ref: "Question" },
  response: String,
  isCorrect: Boolean,
  marksAwarded: Number
}]
```

---

## 🔌 API Design

Base URL: `/api`

| Method | Endpoint                          | Access          | Description                          |
|--------|-----------------------------------|-----------------|--------------------------------------|
| POST   | `/auth/register`                  | Public          | Register a new user                  |
| POST   | `/auth/login`                     | Public          | Login and receive JWT                |
| GET    | `/auth/me`                        | Authenticated   | Get current user                     |
| GET    | `/users`                          | Admin           | List users                           |
| PATCH  | `/users/:id/role`                 | Admin           | Update a user's role                 |
| POST   | `/questions`                      | Examiner        | Create a question                    |
| GET    | `/questions`                      | Examiner        | List own questions                   |
| PUT    | `/questions/:id`                  | Examiner        | Update a question                    |
| DELETE | `/questions/:id`                  | Examiner        | Delete a question                    |
| POST   | `/exams`                          | Examiner        | Create an exam                       |
| GET    | `/exams`                          | Authenticated   | List exams (filtered by role)        |
| GET    | `/exams/:id`                      | Authenticated   | Get exam details                     |
| PATCH  | `/exams/:id/publish`              | Examiner        | Publish or unpublish an exam         |
| POST   | `/exams/:id/start`                | Student         | Start an attempt                     |
| PATCH  | `/submissions/:id/answer`         | Student         | Auto-save an answer                  |
| POST   | `/submissions/:id/submit`         | Student         | Submit the exam                      |
| GET    | `/submissions/my`                 | Student         | Student's own results                |
| GET    | `/exams/:id/results`              | Examiner        | All results for an exam              |
| GET    | `/exams/:id/results/export`       | Examiner        | Download results as CSV              |

---

## ⌨️ Virtual Keyboard Module

A reusable React component, designed to be independent of the exam logic.

```jsx
<VirtualKeyboard
  layout="qwerty"            // "qwerty" | "numeric" | "custom"
  randomize={false}          // shuffle key positions
  onKeyPress={(key) => {}}   // called for every key
  onBackspace={() => {}}
  onEnter={() => {}}
/>
```

**How it works**
1. The exam's `keyboardConfig` is fetched along with the questions.
2. If mode is `virtual-only`, a `keydown` listener blocks physical typing in the answer field.
3. Each key press updates the controlled answer value in React state.
4. Answers are debounced and auto-saved to the server.

**Planned enhancements:** multi-language layouts, special characters for maths, accessibility
(ARIA labels, focus handling), and haptic or sound feedback on mobile.

---

## 📁 Project Structure

```
Online-Examination-System---Virtual-Keyboard/
│
├── client/                         # React frontend
│   ├── public/
│   └── src/
│       ├── api/                    # Axios instance and API calls
│       ├── components/
│       │   ├── VirtualKeyboard/    # Keyboard component and layouts
│       │   ├── Timer/
│       │   ├── QuestionCard/
│       │   └── common/
│       ├── context/                # Auth and Exam providers
│       ├── hooks/                  # useTimer, useFocusMonitor, etc.
│       ├── pages/
│       │   ├── auth/               # Login, Register
│       │   ├── student/            # Dashboard, ExamPage, Result
│       │   ├── examiner/           # QuestionBank, CreateExam, Results
│       │   └── admin/              # Users
│       ├── routes/                 # ProtectedRoute, role-based routing
│       ├── App.jsx
│       └── main.jsx
│
├── server/                         # Node + Express backend
│   ├── src/
│   │   ├── config/                 # DB connection, env
│   │   ├── controllers/
│   │   ├── middleware/             # auth, roles, errorHandler, validate
│   │   ├── models/                 # User, Question, Exam, Submission
│   │   ├── routes/
│   │   ├── services/               # scoring, exam logic
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   └── tests/
│
├── docs/                           # Diagrams and screenshots
├── .gitignore
├── package.json                    # Optional root scripts (concurrently)
└── README.md
```

---

## 🚀 Getting Started

> These steps apply once the code is added.

### Prerequisites
- Node.js v18 or later
- npm or yarn
- MongoDB (local) or a free MongoDB Atlas cluster
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/SVGuser/Online-Examination-System---Virtual-Keyboard..git
cd Online-Examination-System---Virtual-Keyboard.

# 2. Install backend dependencies
cd server
npm install

# 3. Install frontend dependencies
cd ../client
npm install
```

### Run in development

```bash
# Terminal 1 - API (http://localhost:5000)
cd server
npm run dev

# Terminal 2 - React app (http://localhost:5173)
cd client
npm run dev
```

### Run tests

```bash
cd server && npm test
cd client && npm test
```

---

## 🔐 Environment Variables

**`server/.env`**

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/online_exam
JWT_SECRET=replace_with_a_long_random_string
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173
```

**`client/.env`**

```env
VITE_API_URL=http://localhost:5000/api
```

> ⚠️ Never commit `.env` files. Add them to `.gitignore`.

---

## 🛡️ Security Considerations

- Hash passwords with **bcrypt**; never store plain text
- Verify the **JWT** on every protected route and enforce **role-based access**
- Validate and sanitize all input (Joi / Zod) and prevent NoSQL injection
- Use **helmet**, **CORS** with a fixed origin, and **rate limiting** on auth routes
- Never send correct answers to the client before submission
- Enforce the exam deadline on the **server**, not only in the browser
- Randomize question and option order per student (planned)

---

## 🗺️ Roadmap

- [ ] **Phase 1 - Setup:** repo structure, ESLint/Prettier, MongoDB connection
- [ ] **Phase 2 - Auth:** register, login, JWT, role-based middleware
- [ ] **Phase 3 - Question bank & exam CRUD** for examiners
- [ ] **Phase 4 - Student exam flow:** start, timer, auto-save, submit, auto-grade
- [ ] **Phase 5 - Virtual Keyboard component** with layouts and randomization
- [ ] **Phase 6 - Results & analytics:** score views, CSV export
- [ ] **Phase 7 - Integrity features:** focus detection, copy/paste restriction
- [ ] **Phase 8 - Testing, deployment, documentation**

**Future ideas:** webcam proctoring, descriptive-answer grading, multi-language keyboards,
question randomization, email notifications, dark mode.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## 👤 Author

**SVGuser**, [GitHub Profile](https://github.com/SVGuser)
