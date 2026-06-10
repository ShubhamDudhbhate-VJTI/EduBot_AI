# 📘 EduBot AI — System & Technical Documentation

Welcome to the technical documentation for **EduBot AI**. This guide provides an in-depth breakdown of the architecture, frontend interface design, conversation workflow, custom configurations, and deployment strategies of this intelligent educational assistant.

---

## 📋 Table of Contents
1. [System Overview & Objectives](#-system-overview--objectives)
2. [Technical Architecture](#-technical-architecture)
3. [Conversational Workflow (Backend Logic)](#-conversational-workflow-backend-logic)
4. [Frontend Design & Glassmorphism System](#-frontend-design--glassmorphism-system)
5. [Configuration & Customization Guide](#-configuration--customization-guide)
6. [Deployment & Embedding Guide](#-deployment--embedding-guide)
7. [Future Enhancements](#-future-enhancements)

---

## 🧠 System Overview & Objectives

**EduBot AI** is an intelligent educational companion designed to act as a 24/7 personalized tutor and academic advisor. It aims to solve the problem of delayed student support, resource discovery friction, and passive learning by introducing:

- **Instant FAQ Resolution**: Immediate answers to questions regarding schedules, syllabus, policies, and exams.
- **Interactive Concept Explanations**: A pedagogical flow that explains complex topics and tests student retention dynamically.
- **Adaptive Guidance**: Recommending educational pathways based on student performance.
- **Sleek Integration**: Bringing the conversational UI directly into the student workflow with a modern, unobtrusive glassmorphic wrapper.

---

## ⚙️ Technical Architecture

The architecture of EduBot AI is designed to separate the conversational engine from the presentation layer, ensuring high performance, ease of customization, and modularity.

```mermaid
graph TD
    A[Student Browser] -->|Interacts with Glassmorphic Container| B[index.html & CSS Wrapper]
    B -->|Hosts Secure Iframe| C[Botpress Webchat Client]
    C -->|API Gateway / WebSockets| D[Botpress Cloud Engine]
    D -->|Executes Workflow Logic| E[Decisions & Intent Nodes]
    D -->|Retrieves FAQ Context| F[Knowledge Bases & Documents]
    D -->|Renders Responses| C
```

### 1. Presentation Layer (Frontend)
- **HTML5 Container**: Serves as the structural wrapper for the chatbot client. It ensures the widget is framed beautifully and is fully responsive.
- **Vanilla CSS3 (Glassmorphic Interface)**: Utilizes modern CSS custom properties (variables), backdrop blur filters (`backdrop-filter`), and absolute layout controls to achieve a premium dark cosmic aesthetic.
- **Fonts & Assets**: Renders with the **Outfit** typography framework via Google Fonts for enhanced legibility.

### 2. Conversational Engine (Backend Middleware)
- **Botpress Cloud (v3.6)**: Manages natural language understanding (NLU), state management, session handling, and message processing.
- **IFrame Integration**: The chatbot is embedded securely using a sandboxed iframe with permissions enabled for:
  - `microphone`: Enabling speech-to-text queries.
  - `geolocation`: Providing localized details or campus directions.

---

## 🔄 Conversational Workflow (Backend Logic)

The conversational flow represents the core pedagogical design of EduBot AI, routing the student through distinct logical phases depending on their academic needs.

### Flow Diagram
Refer to `WorkFlow.png` for a visual overview of the node transitions. Below is the technical breakdown of each block in the diagram:

```mermaid
flowchart TD
    Start([1. Welcome Node]) --> Identification[2. User Identification]
    Identification --> ModeSelect[3. Mode Selection]
    
    ModeSelect -->|Option A: Academic Advising| AdvisingNode[Academic Advising & FAQs]
    ModeSelect -->|Option B: Interactive Learning| ExplainNode[4. Topic Explanation]
    
    AdvisingNode --> EndNode([Evaluation & Routing])
    
    ExplainNode --> QuizNode[5. Interactive Assessment]
    QuizNode -->|Score >= 70%| PassNode[Success & Mastery Check]
    QuizNode -->|Score < 70%| FailNode[Review / Guidance Check]
    
    PassNode --> EndNode
    FailNode -->|Retry| ExplainNode
    FailNode -->|Help Desk| EndNode
    
    EndNode --> Survey[Feedback & Satisfaction Survey]
```

### Detailed Workflow Stages

#### 1. Welcome & Greeting Node (`Start`)
- **Action**: Initiates upon page load. Sends a warm greeting message introducing the bot and its capabilities.
- **UI Element**: Quick reply buttons welcoming the student.

#### 2. User Identification Node (`Identification`)
- **Action**: Gathers contextual details of the student to personalize the session.
- **Data Collected**:
  - Full Name (used to address the student throughout the session).
  - Academic Year / Class (e.g., SE-IT, TE-COMP).
  - Roll Number / Student ID.
- **Purpose**: Helps in session logging and future LMS integrations.

#### 3. Mode Selection Node (`ModeSelect`)
- **Action**: Presents a choice list to define the student's current objective:
  - **Academic Advising**: Frequently Asked Questions, college syllabus queries, exam dates, etc.
  - **Interactive Learning**: Deep-dives into core technical topics.

#### 4. Topic Explanation Node (`ExplainNode`)
- **Action**: Renders the core educational content. Content is structured into digestible paragraphs with code blocks, list cards, and bullet points.
- **Pedagogy**: Encourages active reading by concluding each section with a prompt to check if the student is ready to proceed to the review.

#### 5. Interactive Assessment Node (`QuizNode`)
- **Action**: Initiates a dynamic quiz to evaluate topic comprehension.
- **Format**: Multiple-choice questions (MCQs) or short fill-in-the-blank queries.
- **Scoring System**: Tracks the student's score in real-time. If the performance meets the passing threshold (typically 70%), the student proceeds. Otherwise, the bot offers the choice of re-reviewing the topic or escalating to a human instructor.

#### 6. Evaluation & Routing (`EndNode`)
- **Action**: Collects student feedback (5-star rating or short text comment) and gracefully ends the session or routes unresolved questions to a support queue.

---

## 🎨 Frontend Design & Glassmorphism System

The design system is engineered to look visually stunning, giving the appearance of a premium SaaS application interface rather than a basic web form.

### Modern UI Elements Used

1. **Backdrop Blur (`backdrop-filter`)**: 
   Creates a frosted glass effect by blending the dark background gradient with a semi-transparent card container:
   ```css
   background: rgba(15, 23, 42, 0.6);
   backdrop-filter: blur(20px);
   -webkit-backdrop-filter: blur(20px);
   ```
2. **Radial Cosmic Gradient**:
   The background is configured as a deep radial gradient from slate to deep dark navy, keeping focus on the central chat container.
3. **Double Drop Shadows & Accent Glows**:
   A soft blue/teal glow is projected behind the chat container using a custom CSS drop-shadow:
   ```css
   box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5), 
               0 0 40px rgba(55, 140, 201, 0.15);
   ```
4. **Interactive Hover Animations**:
   Buttons and interactive links feature clean transitions (`transition: all 0.3s ease`) that expand boundaries slightly and intensify glows on hover.

---

## ⚙️ Configuration & Customization Guide

You can easily adjust the visual design or swap out the bot configurations directly inside `index.html`.

### 1. Swapping the Botpress Instance
To connect your own Botpress agent:
1. Copy the Botpress Webchat shareable URL with your custom config from the Botpress Cloud Dashboard.
2. Replace the `src` attribute of the iframe inside your index file:
```html
<iframe 
    class="chat-iframe" 
    src="https://cdn.botpress.cloud/webchat/v3.6/shareable.html?configUrl=YOUR_CUSTOM_CONFIG_URL"
    allow="microphone; geolocation;">
</iframe>
```

### 2. Modifying Design Variables
The interface layout utilizes CSS variable tokens. You can override these variables to change the entire color scheme instantly:
```css
:root {
    /* Background Page Gradient */
    --bg-grad: radial-gradient(circle at top, #0f172a 0%, #020617 100%);
    
    /* Card Border Tone */
    --card-border: rgba(255, 255, 255, 0.08);
    
    /* Optional: Custom Accent Highlights */
    --accent-glow: rgba(55, 140, 201, 0.15);
}
```

---

## 🌐 Deployment & Embedding Guide

### Local Server Setup
While the webpage can run directly by double-clicking `index.html`, we recommend running a lightweight HTTP server to prevent local browser CORS/sandbox limitations when executing iframe calls:

Using Python:
```bash
python -m http.server 8000
```
Then visit: `http://localhost:8000`

### Embedding the Chat Window into an Existing Website
If you want to add the glassmorphic window to a landing page or blog:
1. Place the CSS rules inside your primary stylesheet.
2. Embed the following markup where you want the chat container to appear:
```html
<!-- EduBot AI Integration -->
<div class="edubot-container" style="position: fixed; bottom: 20px; right: 20px; z-index: 9999;">
    <div class="chat-window" style="width: 400px; height: 600px;">
        <iframe 
            class="chat-iframe" 
            src="https://cdn.botpress.cloud/webchat/v3.6/shareable.html?configUrl=https://files.bpcontent.cloud/2026/06/10/05/20260610054855-R0ZU2H04.json"
            allow="microphone; geolocation;">
        </iframe>
    </div>
</div>
```

---

## 🔮 Future Enhancements

The next iterations of EduBot AI can expand on the following areas:
- **📊 Interactive Analytics Dashboard**: Track student learning speeds, common queries, and assessment pass rates.
- **📚 LMS Direct Integrations**: Automatically post quiz grades directly to portals such as Moodle, Canvas, or Blackboard.
- **🗣️ Full Voice Conversation**: Fully implement voice-to-voice interaction utilizing modern Web Speech APIs combined with LLM backend pipelines.
- **🌐 Multi-lingual Support**: Allow students to toggle the bot's language dynamically.
