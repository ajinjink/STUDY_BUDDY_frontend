# StudyBuddy

StudyBuddy is an interactive web platform designed to help users create and practice with self-generated quiz sets. Whether you're studying for an exam, learning a new subject, or simply want to test your knowledge, StudyBuddy provides an efficient and intelligent way to enhance your learning experience.

## Features

### Self-Created Quiz Sets
- Create your own personalized quiz sets with multiple question types:
  - 단답형 (Short Answer): Brief, precise answers
  - 서술형 (Essay): Detailed explanations and descriptions
  - OX형 (True/False): Simple true or false questions (not yet implemented)
  - 객관식 (Multiple Choice): Select from multiple options (not yet implemented)
- Upload JSON files to create quiz sets quickly instead of typing everything manually
- Edit existing quiz sets - modify questions, answers, and quiz settings
- Maintain private sets or share them publicly with the community
- Set quiz metadata including title, subject, textbook reference, and visibility

### AI-Powered Grading
- Advanced Gemini AI integration for intelligent answer assessment
- Forgiving grading that accounts for typos and alternate correct answers
- Instant feedback with detailed explanations for both correct and incorrect answers
- Smart evaluation that considers context and alternative phrasings

### Comprehensive Dashboard
- View and manage all your created quiz sets
- Browse recent quiz attempts and continue learning where you left off
- Discover popular quiz sets from your department and university
- Access shared quiz sets from other users
- Search functionality to find specific quiz sets by keyword, school, department, or subject

### Intuitive Quiz Interface
- Clean, distraction-free quiz-taking experience with keyboard navigation
- Submit answers using Enter key for faster completion
- Immediate AI-powered feedback after each question
- Review mode for incorrect answers to reinforce learning
- Randomized question order to prevent memorization patterns
- Progress tracking throughout quiz sessions

### Quiz Sharing & Discovery
- Share quiz sets with specific users via unique share links
- Browse public quiz sets created by the community
- Filter quiz sets by university, department, and subject
- View quiz statistics including attempt counts and popularity ratings

## Pages

### Landing Page (/)
![website main page](assets/main-1.png)
![website main page](assets/main-2.png)
- Introduction to StudyBuddy and its key features
- Quick access to login/signup for new users
- Overview of the platform's capabilities
- Public-only access (redirects to dashboard if logged in)

### Authentication Pages

#### Signup Page (/signup)
![website signup page](assets/signup.png)
- User registration with username, email, password, university, and department
- Form validation and secure account creation
- Automatic redirect to dashboard upon successful registration

#### Login Page (/login)
![website signin page](assets/signin.png)
- Secure user authentication
- Session management with JWT tokens
- Remember user login state across browser sessions

### Dashboard Page (/dashboard)
![website dashboard page](assets/dashboard.png)
- **Continue Learning Section**: Recently attempted quiz sets for quick access
- **Department Popular Quiz Sets**: Trending quiz sets from your university department
- **Popular Quiz Sets**: Most attempted quiz sets across the entire platform
- Quick access to quiz creation with prominent "퀴즈셋 생성" button
- Search functionality to find quiz sets by keywords
- Horizontal scrolling cards for easy browsing

### Quiz Creation Page (/create-quiz)
![website quiz creation page](assets/create-1.png)
![website quiz creation page](assets/create-2.png)
- **Manual Creation Mode**:
  - Add questions one by one with rich text input
  - Support for multiline questions and detailed answers
  - Dynamic question addition and removal
- **JSON Upload Mode**:
  - Bulk import questions from structured JSON files
  - Format validation and error handling
  - Preview imported questions before saving
- **Quiz Configuration**:
  - Title, subject, and optional textbook reference
  - Question type selection (short answer, essay, true/false, multiple choice)
  - Privacy settings (public/private)
- Form validation and user feedback
- Cancel functionality with confirmation

### Quiz Edit Page (/edit/:id)
![website quiz edit page](assets/edit.png)
- Modify existing quiz sets while preserving question IDs
- Update quiz metadata (title, visibility, type)
- Add, edit, or remove individual questions
- Maintain question numbering and structure
- Save changes with confirmation and navigation back to quiz detail

### Quiz Detail Page (/quiz/:id)
![website quiz detail page](assets/detail.png)
- **Quiz Information Display**:
  - Title, creator, subject, and question count
  - Star ratings and attempt statistics
  - University and department information
- **Quiz Management Actions** (for quiz owners):
![website quiz detail page share](assets/share.png)
  - Edit quiz button leading to edit page
  - Delete quiz with confirmation dialog
  - Share quiz functionality with modal interface
- **Quiz Session Initiation**:
  - Start quiz button that increments attempt counter
  - Seamless transition to interactive quiz session

### Quiz Session Interface (QuizSession Component)
![website quiz session](assets/session-1.png)
![website quiz session](assets/session-2.png)
![website quiz session](assets/session-3.png)
![website quiz session](assets/session-4.png)
![website quiz session](assets/session-5.png)
- **Interactive Quiz Taking**:
  - Full-screen, distraction-free interface
  - Question-by-question progression with answer input
  - Real-time answer submission and AI evaluation
  - Immediate feedback with explanations
- **Smart Features**:
  - Keyboard navigation (Enter to submit/continue)
  - Auto-progression for correct answers
  - Manual progression control for reviewing feedback
- **Results and Review**:
  - Final score display with detailed breakdown
  - Option to retry incorrect questions only
  - Navigation back to dashboard or quiz detail

### Quiz List Page (/quizzes)
- **Browse Public Quiz Sets**: Grid view of all available public quiz sets
- **Advanced Filtering**: Filter by university, department, or search keywords
- **Search Results**: Dedicated search result display with result counts
- **Pagination**: Navigate through large collections of quiz sets
- **Quiz Cards**: Display title, subject, creator, and attempt statistics
- Click-through navigation to individual quiz detail pages

### User Profile Page (/profile)
![website profile session](assets/profile.png)
- **Profile Management Sidebar**:
  - User information display (name, university, department, email)
  - Navigation between different profile sections
- **My Quiz Sets Tab**:
  - Grid view of personally created quiz sets
  - Quick access to edit or attempt own quizzes
  - Creation date and attempt statistics
- **Shared Quiz Sets Tab**:
  - View quiz sets shared by other users
  - Access shared content with full functionality
- **Account Settings Tab**:
  - Edit personal information (username, university, department)
  - Account deletion functionality with confirmation
- **Quiz Management**:
  - Last attempt date tracking
  - Privacy status indicators
  - Direct navigation to quiz detail pages

## Technical Architecture

### Frontend Technology Stack
- **React 18** with TypeScript for type-safe development
- **React Router** for client-side navigation and protected routes
- **Tailwind CSS** for responsive, utility-first styling
- **Lucide React** for consistent iconography
- **Lodash** for utility functions (shuffle, etc.)
- **Context API** for authentication state management

### Authentication & Security
- JWT-based authentication with automatic token refresh
- Protected routes that redirect unauthorized users
- Public-only routes for landing/auth pages
- Secure API communication with interceptors

### State Management
- React Context for global authentication state
- Local component state for UI interactions
- API-first architecture with centralized data fetching

### User Experience Features
- Loading states and error handling throughout the application
- Responsive design optimized for desktop and mobile devices
- Keyboard shortcuts for power users (Enter key navigation)
- Smooth transitions and hover effects
- Toast notifications and confirmation dialogs

## Backend
- **Nest.js** - Scalable Node.js framework with TypeScript support
- **PostgreSQL** - Robust relational database for data persistence
- **Google Cloud Platform (GCP)** - Cloud hosting and AI services integration
- **Gemini AI** - Advanced natural language processing for answer evaluation

Please refer to the [StudyBuddy Backend](https://github.com/ajinjink/STUDY_BUDDY_backend) for more details.