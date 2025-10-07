# GEMINI.md - Product Requirements Document (PRD) for "Stash App" 📚✨

## 1. Introduction

| Attribute | Detail |
| :--- | :--- |
| **Product Name** | Stash App |
| **Product Goal** | A personal, intelligent web-based link aggregator that saves and organizes web content, automatically generating concise summaries and relevant tags to improve personal knowledge management and future reference. |
| **Target User** | Individuals who frequently save articles, research papers, recipes, or documentation and need an efficient, intelligent way to organize and retrieve them. |
| **Core Value** | Saves time and cognitive load by automating content processing (summaries and tags) and providing a powerful, searchable personal library. |

***

## 2. Functional Requirements (Features)

### 2.1 User Authentication & Security

| Requirement ID | Description |
| :--- | :--- |
| **FR-AUTH-001** | **User Signup:** Allow users to sign up using a standard email/password combination. |
| **FR-AUTH-002** | **User Sign-in/Sign-out:** Provide secure login/logout functionality. |
| **FR-AUTH-003** | **Google OAuth:** Implement seamless Google Single Sign-On (SSO) for easy account creation and access. |
| **FR-AUTH-004** | **Data Isolation:** Ensure that each user's saved links and content are strictly private and isolated from other users. |

### 2.2 Link Aggregation & Storage

| Requirement ID | Description |
| :--- | :--- |
| **FR-SAVE-001** | **URL Submission:** Provide a mechanism (input field) for users to paste and submit a URL to be saved. |
| **FR-SAVE-002** | **Metadata Extraction:** Upon submission, the system must automatically extract the article's title, publication date (if available), and the canonical URL. |
| **FR-SAVE-003** | **Intelligent Categorization:** Allow users to manually assign categories. The system will also **suggest categories** based on content analysis, which the user can approve or override. |
| **FR-SAVE-004** | **Content Scraping:** The system must be able to securely fetch and extract the primary text content (article body) from the saved URL, excluding extraneous elements (ads, navigation). |
| **FR-SAVE-005** | **Duplicate Link Detection:** If a submitted URL already exists in the user's stash, the system shall notify the user and prevent a duplicate entry. |
| **FR-SAVE-006** | **Notes and Annotations:** Allow users to add their own free-text notes to a saved link. |

### 2.3 Intelligent Content Processing (NLP)

| Requirement ID | Description |
| :--- | :--- |
| **FR-AI-001** | **Summary Generation:** Automatically generate a **Concise Summary** (approx. 3-5 sentences) of the extracted article content. |
| **FR-AI-002** | **Tag Generation:** Automatically generate a list of **Relevant Tags** (keywords) based on the content. |
| **FR-AI-003** | **Read Status:** Automatically mark a link as "Unprocessed" while the summary/tag generation is running, and "Ready" upon completion. |
| **FR-AI-004** | **Related Content Suggestions:** When viewing an item, the system shall suggest other similar or related articles from the user's own stash. |
| **FR-AI-005** | **Smart Collections:** The system will dynamically create collections of related content based on recurring themes and tags in the user's library. |

### 2.4 Retrieval & Search

| Requirement ID | Description |
| :--- | :--- |
| **FR-RET-001** | **List View:** Display all saved links in a clean list, showing the Title, Category, Summary, and Tags. |
| **FR-RET-002** | **Full-Text Search:** Allow users to perform a search across the original URL, Title, Summary, and the full extracted text content. |
| **FR-RET-003** | **Filtering:** Provide filters based on **Category** and **Tags**. |
| **FR-RET-004** | **Distraction-Free Reader Mode:** Provide a clean, minimalist "reader view" of the scraped article text, free of ads and site navigation. |

***

## 3. Technology Stack & Architecture

### 3.1 Backend & Data Layer

| Component | Technology / Service | Rationale |
| :--- | :--- | :--- |
| **Database (Primary)** | **Google Cloud Firestore (NoSQL Document Database)** | Ideal for storing link metadata, categories, and **variable text content (summaries, tags)**. Its schema-less nature is flexible for link-based data, and it offers **serverless scalability** which is suitable for a user-based application. |
| **Content Storage (Full Text)** | **Google Cloud Storage (Object Storage)** or **Vector Database** (e.g., integrated with **Cloud SQL for PostgreSQL** using pgvector) | The large, unstructured body of the scraped article text is best kept separate from the primary DB. Cloud Storage is cost-effective for static text, while a Vector DB would be optimal for highly efficient **semantic search** across the content. |
| **User Authentication** | **Firebase Authentication** or **Google Identity Platform** | Fully managed service supporting email/password and Google OAuth, meeting the core requirements (FR-AUTH-001, 003). |
| **Application Server** | **Cloud Run (Serverless Container)** | Provides a fully managed environment that is excellent for running containerized web scrapers and the resource-intensive NLP/AI tasks, scaling down to zero when idle. |
| **NLP/AI Engine** | **Vertex AI (e.g., PaLM or Gemini APIs)** | Used for the core intelligence features (FR-AI-001, FR-AI-002) - generating the concise summary and relevant tags from the scraped text. |

### 3.2 Frontend (Client-Side)

| Component | Responsibility |
| :--- | :--- |
| **User Interface (UI)** | Display the list of saved links, filters, and search bar. Present the automatically generated **summary and tags** clearly. |
| **User Interaction** | Handle user input for URL submission and category selection. Manage sign-up/sign-in forms and button states. |
| **API Communication** | Make authenticated calls (via REST/GraphQL) to the Backend API to save links, fetch user content, and execute searches. |

***

## 4. Frontend vs. Backend Requirements Split 🛠️

The application’s intelligence features require a clear separation of duties between the client-facing UI (Frontend) and the server-side logic (Backend).

### Frontend Requirements (UI/UX Layer)

* **Design & Layout:** Display the application's look, feel, navigation, and responsiveness across devices.
* **PWA Functionality:** The application should be an installable Progressive Web App, enabling offline access to cached content.
* **User Forms:** Render the forms for **Sign Up, Sign In, and URL Submission**.
* **Link Display:** Render the list of links, including the URL, the manually set category, the **Summary**, and the **Generated Tags** from the backend.
* **Action Triggers:** Send a request to the backend when a user attempts to **Save Link**, **Sign In/Out**, or **Search/Filter**.
* **Feedback:** Show loading indicators while the backend processes a link (especially for the AI steps), or error/success messages.

### Backend Requirements (Logic & Data Layer)

* **API & Security:** Create and manage RESTful APIs for all CRUD (Create, Read, Update, Delete) operations. Implement **Authorization** checks for all requests.
* **Authentication Logic:** Validate user credentials, manage sessions (FR-AUTH-001, 002), and handle **Google OAuth callbacks** (FR-AUTH-003).
* **Web Scraping:** Execute the code to connect to the submitted URL, safely scrape the primary article content (FR-SAVE-004), and extract metadata (FR-SAVE-002).
* **Data Persistence:** Interact directly with **Cloud Firestore** and **Cloud Storage** to save and retrieve all data (link, user info, categories, summary, tags).
* **AI/NLP Pipeline:** Send the scraped article text to the **Vertex AI API** for **summarization and tag generation** (FR-AI-001, FR-AI-002).
* **Search Engine:** Execute queries against the database to support **Full-Text Search** and complex **Filtering** (FR-RET-002, 003).

***

## 5. Deployment Flow & GCP Best Practices

### 5.1 Guiding Principles
- **Simplicity:** The entire workflow, from development to deployment, should be as simple as possible.
- **Cost-Effectiveness:** Prioritize serverless and managed services to minimize idle costs and operational overhead.
- **Scalability:** Services should automatically scale with user load, including scaling to zero when not in use.

### 5.2 Deployment Architecture

| Component | Service | Configuration & Rationale |
| :--- | :--- | :--- |
| **Region** | **GCP `asia-southeast2`** | All regional services (Cloud Run, Artifact Registry, etc.) will be deployed in the Jakarta region to ensure data residency and low latency for users in the region. |
| **Frontend Hosting** | **Firebase Hosting** | Provides a global CDN, free SSL, and simple deployment for the static frontend assets (HTML, CSS, JS). |
| **Backend Service** | **Cloud Run** | Hosts the containerized backend application. Configured to scale from **0 to 10 instances** in `asia-southeast2`. |
| **CI/CD Pipeline** | **Cloud Build** | Fully managed CI/CD service that automatically builds container images and deploys to Cloud Run and Firebase Hosting upon code commits. |
| **Container Registry**| **Artifact Registry**| A regionalized registry in `asia-southeast2` to securely store and manage the Docker container images. |
| **Infrastructure** | **Terraform** | All GCP resources (projects, APIs, services) will be managed declaratively using Infrastructure as Code (IaC) for consistency and reliability. |
| **Security** | **IAM & Secret Manager**| Access is controlled using the Principle of Least Privilege via IAM roles. API keys and other secrets are stored securely in Secret Manager. |

### 5.3 Automated Deployment Flow (CI/CD)
1. **Commit:** A developer pushes code to a specific branch (e.g., `main`) in a source control repository (e.g., Cloud Source Repositories or GitHub).
2. **Trigger:** The commit automatically triggers a Cloud Build pipeline.
3. **Build & Test:** Cloud Build runs unit tests, builds the frontend static files, and builds a Docker image for the backend application.
4. **Push:** The Docker image is pushed to Artifact Registry in `asia-southeast2`.
5. **Deploy:**
    - The backend service on Cloud Run in `asia-southeast2` is updated with the new container image.
    - The frontend assets are deployed to Firebase Hosting.