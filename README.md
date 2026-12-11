
# GymAppAI — AI-Powered Fitness Application

GymAppAI is a mobile-first Progressive Web Application (PWA) designed for workout management, nutrition tracking, fitness analytics, and AI-powered coaching.

The project explores the integration of Large Language Models (LLMs), cloud-based data management, interactive data visualization, and gamification within a fitness application.

## Live Demo

[Launch GymAppAI](https://gym-app-ai-snowy.vercel.app/)

---

## Key Features

### AI-Powered Fitness Coach

Powered by Groq API and Llama 3.3 70B.

- Personalized workout plans based on user goals, available equipment, and fitness experience.
- Performance analysis using recent workout history.
- Training plateau detection and recommendations for progressive overload or deload periods.
- Personalized daily fitness goals.
- AI-assisted nutrition and macronutrient estimation.

### Workout Management

- Workout logging and exercise tracking.
- Drop set and AMRAP training support.
- Manual set configuration.
- Floating rest timer with notifications.
- Experience points (XP), progression levels, ranks, and achievement badges.

### Nutrition Tracking

- Daily calorie and macronutrient tracking.
- Meal logging.
- AI-assisted nutritional value estimation from natural language input.
- Daily nutrition summaries integrated into the dashboard.

### Fitness Analytics

- Weekly training volume visualization.
- Exercise-specific strength progression charts.
- Interactive muscle group distribution radar charts.
- Body measurement tracking.
- Before-and-after progress photo management.

### Progressive Web Application

- Mobile-first responsive interface.
- Installable on supported mobile devices.
- Firebase-based cloud synchronization.
- Local data storage support.
- Customizable themes and reward-based personalization.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript, Vite |
| Styling | CSS, Glassmorphism |
| Artificial Intelligence | Groq API, Llama 3.3 70B |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Local Storage | Web Storage API |
| Backend | Vercel Edge Functions |
| Data Visualization | Recharts |
| Animations | Framer Motion, Canvas Confetti |
| Icons | Lucide React |
| Deployment | Vercel |

---

## System Architecture

The application integrates a React-based frontend with Firebase services and a server-side AI API layer.

```mermaid
flowchart TD
    A[User] --> B[React PWA]
    B --> C[Firebase Authentication]
    B --> D[Cloud Firestore]
    B --> E[LocalStorage]
    B --> F[Vercel API Endpoint]
    F --> G[Firebase ID Token Validation]
    G --> H[Groq API]
    H --> I[Llama 3.3 70B]
```

### AI Integration Workflow

1. The user submits a request through the application.
2. The frontend sends the request to the server-side API endpoint.
3. The endpoint validates the user's Firebase authentication token.
4. The validated request is forwarded to the Groq API.
5. The generated response is returned to the application.

This architecture is designed to separate AI service credentials from client-side application code.

---

## Getting Started

### Prerequisites

- Node.js
- npm
- Git
- Firebase project
- Groq API account for AI functionality

### 1. Clone the Repository

```bash
git clone https://github.com/YukselTerlemezoglu/GymAppAI.git
cd GymAppAI
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and configure the following variables:

```env
VITE_ADMIN_PASSWORD="your_admin_password"

# Firebase Configuration
VITE_FIREBASE_API_KEY="your_api_key"
VITE_FIREBASE_AUTH_DOMAIN="your_auth_domain"
VITE_FIREBASE_PROJECT_ID="your_project_id"
VITE_FIREBASE_STORAGE_BUCKET="your_storage_bucket"
VITE_FIREBASE_MESSAGING_SENDER_ID="your_sender_id"
VITE_FIREBASE_APP_ID="your_app_id"
```

The Groq API key must be configured as a server-side environment variable in Vercel rather than exposed through the frontend.

See [Backend Deployment Documentation](docs/BACKEND_DEPLOY.md) for additional configuration details.

### 4. Start the Development Server

```bash
npm run dev
```

Open the following address in your browser:

```text
http://localhost:5173
```

The frontend development server can be started locally. AI functionality also requires access to the configured backend API.

---

## Security and Privacy

The project includes the following security-related mechanisms:

- Server-side management of Groq API credentials.
- Firebase ID token validation for AI API requests.
- Per-user rate limiting of 10 requests per minute.
- Firebase Authentication for user account management.
- LocalStorage support for locally stored application data.
- Separation of frontend configuration and server-side AI credentials.

Client-side environment variables prefixed with `VITE_` are publicly accessible in the compiled application. They must not contain production secrets or be relied upon as a secure authorization mechanism.

Production deployments should use appropriate server-side authorization, Firebase Security Rules, and secure credential management.

---

## Technical Focus

This project demonstrates practical experience with:

- LLM-powered application development.
- External API integration.
- Component-based frontend development.
- Authentication and cloud database integration.
- Server-side API endpoints.
- Data visualization.
- Progressive Web Application development.
- Cloud deployment and environment configuration.
- Mobile-first user interface design.

---

## Limitations

AI-generated fitness recommendations and nutritional estimates may contain inaccuracies. The application is intended for general fitness assistance and is not a substitute for professional medical, nutritional, or fitness advice.

---

## License

This project is licensed under the MIT License.

---

## Author

**Yüksel Terlemezoğlu**

Computer Engineering Student at Yozgat Bozok University.

Interested in Artificial Intelligence, Backend Development, and Software Engineering.

- [GitHub](https://github.com/YukselTerlemezoglu)
- [LinkedIn](https://www.linkedin.com/in/yukselt/)
