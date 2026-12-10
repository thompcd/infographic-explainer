# Cloud backend examples

These images come from the original project, [ericblue/visual-explainer-skill](https://github.com/ericblue/visual-explainer-skill), by Eric Blue. They were made with OpenAI and Gemini, **not** on a Tiiny. For Tiiny results see [benchmarks.md](benchmarks.md).

### Whiteboard — How DNS Resolution Works

Hand-drawn, colorful, educator-style — like walking into a classroom with an amazing whiteboard illustration.

<img src="../examples/01-whiteboard-dns/visual-explainer-1.png" width="600" alt="Whiteboard: DNS Resolution">

### Infographic — The Foundations of Machine Learning

Clean, structured, publication-quality — numbered sections, flat-design icons, cohesive color palettes.

<img src="../examples/02-infographic-ml/visual-explainer-1.png" width="400" alt="Infographic: Machine Learning">

### Whiteboard (Sketch) — How Git Branching Works

Rougher hand-drawn feel with `--draw-level sketch` — casual, playful, like a developer sketching during standup.

<img src="../examples/03-sketch-git/visual-explainer-1.png" width="600" alt="Sketch: Git Branching">

### Diagram — Kubernetes Pod Networking

Precise, technical, well-labeled architecture diagram with `--complexity detailed` — layered layout with color-coded legend.

<img src="../examples/04-diagram-k8s/visual-explainer-1.png" width="500" alt="Diagram: K8s Networking">

### Multi-Frame — OAuth2 Authorization Code Flow

Progressive build-up with `--mode multi-frame` — 3 frames that introduce actors, show the flow, then present the complete picture.

<p>
<img src="../examples/05-multiframe-oauth/visual-explainer-1.png" width="320" alt="OAuth Frame 1: The Setup">
<img src="../examples/05-multiframe-oauth/visual-explainer-2.png" width="320" alt="OAuth Frame 2: The Authorization Dance">
<img src="../examples/05-multiframe-oauth/visual-explainer-3.png" width="320" alt="OAuth Frame 3: The Complete Picture">
</p>

### Presentation — Microservices Architecture

Bold, minimal, conference-keynote quality — dark background with strong visual hierarchy and layered architecture.

<img src="../examples/06-microservices-arch/visual-explainer-1.png" width="600" alt="Presentation: Microservices">

### Mind Map — Object-Oriented Programming

Vibrant, colorful, radial mind map — organic branches, bold colors, visual icons for each concept.

<img src="../examples/07-mindmap-oop/visual-explainer-1.png" width="600" alt="Mindmap: OOP">

### Mind Map (Structured) — Project Management Methodologies

Clean, data-oriented, XMind-style — muted colors, category tags, metadata badges, professional layout.

<img src="../examples/08-mindmap-structured-pm/visual-explainer-1.png" width="600" alt="Mindmap Structured: PM">

### Mermaid → Infographic — API Request Lifecycle

Convert a Mermaid flowchart into a polished infographic with `--from mermaid`. All nodes, edges, and labels are extracted and transformed.

<img src="../examples/09-mermaid-flowchart-infographic/visual-explainer-1.png" width="400" alt="Mermaid Flowchart to Infographic">

<details>
<summary>Source Mermaid</summary>

```mermaid
flowchart TD
    A[User Request] --> B{Authentication}
    B -->|Valid Token| C[API Gateway]
    B -->|Invalid| D[401 Unauthorized]
    C --> E{Rate Limit Check}
    E -->|Under Limit| F[Route to Service]
    E -->|Over Limit| G[429 Too Many Requests]
    F --> H[User Service]
    F --> I[Order Service]
    F --> J[Payment Service]
    H --> K[(Users DB)]
    I --> L[(Orders DB)]
    J --> M[(Payments DB)]
    H --> N[Response Builder]
    I --> N
    J --> N
    N --> O[JSON Response]
    O --> P[Client]
```
</details>

### Mermaid → Whiteboard — Login Authentication Flow

Convert a Mermaid sequence diagram into a vibrant whiteboard sketch with `--from mermaid`. Actors become illustrated characters, messages become hand-drawn arrows.

<img src="../examples/10-mermaid-sequence-whiteboard/visual-explainer-1.png" width="600" alt="Mermaid Sequence to Whiteboard">

<details>
<summary>Source Mermaid</summary>

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server
    participant DB as Database
    participant C as Cache

    U->>B: Fill login form
    B->>S: POST /api/login {email, password}
    S->>DB: SELECT user WHERE email=?
    DB-->>S: User record
    S->>S: Verify bcrypt hash
    alt Password valid
        S->>S: Generate JWT token
        S->>C: Store session {userId, token}
        C-->>S: OK
        S-->>B: 200 {token, user}
        B->>B: Store token in localStorage
        B-->>U: Redirect to dashboard
    else Password invalid
        S-->>B: 401 Invalid credentials
        B-->>U: Show error message
    end
```
</details>

### Backend Comparison — How a CPU Executes an Instruction

Same topic, same style, same prompt — rendered by both backends for comparison.

| OpenAI (gpt-image-1.5) | Gemini (Nano Banana 2) |
|---|---|
| <img src="../examples/11-backend-comparison/openai-cpu-whiteboard.png" width="400" alt="OpenAI: CPU Instruction Cycle"> | <img src="../examples/11-backend-comparison/gemini-cpu-whiteboard.png" width="400" alt="Gemini: CPU Instruction Cycle"> |

| | OpenAI | Gemini |
|---|---|---|
| **Dimensions** | 1536x1024 (exact) | 1024x1024 (ignores size request) |
| **Text clarity** | Clean, all legible | Clean, all legible |
| **Style fidelity** | Polished whiteboard texture, subtle details | Bolder colors, stronger section borders |
| **Size control** | Honors exact dimensions | Always produces square output |
| **Cost** | ~$0.29/image | Free tier available |

Both backends produce quality results from the same prompt. OpenAI gives more control over dimensions and a more refined aesthetic. Gemini is solid and has a free tier but doesn't respect size parameters.

### Mockup — Admin Dashboard (Desktop)

Polished, Figma-quality UI wireframe with `--style mockup --device desktop` — browser chrome, sidebar navigation, stats cards, charts, and data table.

<img src="../examples/12-mockup-dashboard/visual-explainer-1.png" width="600" alt="Mockup: Admin Dashboard">

The mockup style supports three device frames (`--device mobile|desktop|tablet`) and three fidelity levels via `--draw-level`:
- **sketch** — hand-drawn wireframe, great for brainstorming and design sprints
- **normal** — mid-fidelity, clean enough to share with stakeholders
- **polished** — Figma/Sketch-quality, pixel-perfect precision for design reviews

Use cases: rapid wireframing from PRDs, brainstorming UI layouts, visualizing modernized interfaces for existing code, stakeholder alignment before opening Figma.

