### Transforming complex migration data into an interactive, mobile-first public story.

**Submitted by:**  Andrea José Mendoza Castañeda

**Context:** Sendas Technical Exercise 2

**Live Prototype:** See index.html

---

## 1. Context & Problem

Migration is one of the most urgent social dynamics shaping Honduras. While researchers produce rigorous reports on flows and demographics, this data often sits in dense tables inaccessible to the average citizen.

**The Challenge:** How do we turn complex migration data into a simple, emotional, and viral story that everyday Hondurans can explore to understand how these numbers affect their daily lives?

**The Constraint:**

- Many Hondurans access the internet solely via mobile data.
- Information consumption is driven by visual platforms (Facebook/TikTok/WhatsApp).
- Technical literacy varies significantly across the target audience.

Keeping these constraints in mind, the proposed solution must:

- Transform a migration dataset into an accessible, guided story
- Prioritize mobile access, low data usage, and clarity
- Help people connect national migration patterns to their municipality
- Introduce an AI explainer who simplifies concepts on demand
- Balance depth with simplicity for a non-technical audience

## 2. The Concept

**"Mi Municipio en Movimiento"** is a scroll-driven, map-based web experience. It moves from a national overview down to a personalized look at the user’s specific municipality, connecting abstract statistics to local reality.

### Key Features

1. **Onboarding:** A jargon-free hook ("How do people move from your town to the world?").
2. **Scrollytelling:** A guided narrative that reveals data step-by-step to prevent cognitive overload.
3. **Localization:** Users select their specific municipality (e.g., Choloma, Danlí) to see data relevant to *them*. If we want a lasting impact, it’s vital users understand that the data presented affects them directly. 
4. **Visual Abstraction:** Replacing complex GIS maps with simplified flow animations (curved lines) to represent volume and direction.
5. **Sendy (AI Companion):** A friendly chatbot offering on-demand explanations of terms (e.g., "Remittances") in local, plain Spanish. Sendy should be able to accurately mimic the tone, voice and accents of the region (in this case Honduras, e.g using “vos” instead of “tú”) to help users feel familiar with their companion and raise their trust when using it.

## 3. Design & Reasoning

*We prioritized clarity and emotional connection over raw data density.*

### Visual Strategy

- **Mobile-First:** The UI is designed strictly for vertical scrolling on small screens.
- **Color Psychology:**
    - **Civic Blue (`#1e88e5`):** Establishes trust and institutional seriousness.
    - **Human Orange (`#ff7043`):** Highlights the human element (migration flows) and economic activity (remittances).
- **Visuals over Text:** We use bar charts and flow lines instead of tables.

### "Sendy" AI Integration Strategy

Sendy addresses the **literacy gap**. Instead of a static FAQ, Sendy acts as a tutor.

- **Phase 1 (Prototype):** Implemented as a static decision-tree bot (JSON-based) to demonstrate the UX without infrastructure costs.
- **Phase 2 (Production):** Would utilize a self-hosted, quantized LLM (e.g., Mistral 7B or LLaMA 3 8B Instruct) via AWS SageMaker or ECS. This allows for context-aware answers in Honduran Spanish while maintaining data privacy and cost control.

## 4. Technical Architecture

### Prototype Stack (Current Submission)

- **Single-File HTML/CSS/JS:** Chosen for maximum portability and ease of review.
- **CSS Variables:** Used for consistent theming and dark-mode readiness.
- **Mock Data:** Embedded JSON structures simulating API responses.

### Production Stack (Proposed)

We’re aiming for an architecture that balances low cost, high accessibility, easy maintenance and realistic deployment for a small civic-tech team

- **Frontend:** React + Vite (for component modularity). React is fast to prototype, has excellent support for for maps, charts, and PWAs, and it works seamlessly on mobile.
- **PWA (Progressive Web App):** Critical for the Honduran context. Allows offline access, home-screen installation, and resilience on spotty 3G connections. Users can “add it to home screen” like a native app.
- **Hosting:** AWS Amplify (low cost, built-in CI/CD, native support for static apps).
    - Approximate cost (varies by usage):
        - Storage + CDN bandwidth + build minutes
        - Typical early-stage cost: $1–$5 per month
        - With moderate traffic: $5–$15 per month
        
        This makes it affordable for a civic-tech project.
        
- **Animation:** Framer Motion (UI) + GreenSock/GSAP (Complex map flow animations).

## 5. Trade-Offs & Decisions

| Decision | Trade-Off | Reasoning |
| --- | --- | --- |
| **Static Mock Data** | vs. Live API | Ensures the prototype is stable and demonstrates the *story* without backend dependencies during the design phase. |
| **Simplified "Flow" Maps** | vs. GIS/Leaflet | Professional mapping libraries (Leaflet/Mapbox) are heavy on mobile data. CSS/SVG animations convey the *trend* with a fraction of the bandwidth. |
| **"Sendy" as a Chatbot** | vs. Long Explainer Text | People skip long text. A chat interface feels familiar (like WhatsApp) and invites active inquiry. |
| **Bilingual Toggle** | vs. Spanish Only | While the primary audience is local, a toggle serves international NGOs and cooperation agencies funding migration research. |
| Simple, straight forward data | vs. thorough, complex numbers and explanations | Clarity over completeness. Keeping in mind that the primary audience for this project in the general Honduran population, we must strip data from technical jargon or literary noise that might confuse the average user. |
| Self hosted AI model | vs. traditional third party provider (such as OpenAI, Gemini, Anthropology) | Balances privacy with affordability. If the data bring handled is sensitive, a self hosted AI managed internally guarantees data protection and confidentiality. |

## 6. Reflection & Reasoning

### What I Prioritized

- **Mobile access:** The design is strictly vertical and touch-friendly, acknowledging that most Hondurans access the web via smartphones.
- **Simplicity:** Removing cognitive load by revealing insights one step at a time.
- **Everyday-life explanations:** Connecting abstract numbers to tangible impacts (jobs, prices, family).
- **Emotional connection:** Using flow lines and personalized data to make the user feel "seen."
- **Shareability:** Creating "hero moments" (like the municipality card) that serve as social currency.
- **Low-cost hosting:** Architecture designed for static hosting (Amplify/Netlify) to keep civic-tech costs near zero.

### What I Intentionally Left Out

- **Detailed socioeconomic modeling:** Prioritized the *story* over granular academic density.
- **Heavy charts:** Avoided complex D3 dashboards that are hard to read on small screens.
- **Advanced LLM guardrails:** In a real product, Sendy would need strict prompt engineering; for now, she is a decision tree.
- **"Choose your own story" complexity:** Kept the narrative linear to guide the user, rather than overwhelming them with open-ended exploration. If the audience was younger, this option could be explored, and even go hand in hand with gamified learning.

### Where AI Helps

- **Generate mock data:** Creating realistic datasets for municipalities to test the UI.
- **Summaries:** drafting concise, plain-language explanations for complex economic terms.
- **UX text:** Refining the tone to ensure it sounds natural and empathetic (localizing to Honduran Spanish).
- **Prototyping:** Rapidly iterating on code structures (HTML/CSS) to visualize concepts faster.

### What I’d Add With More Time

- **Animation**: A core goal of this prototype is to turn complex migration data into a story people actually want to interact with, particularly on mobile devices. Animation plays a key role in guiding attention, creating emotional connection, and making the experience feel “alive” without overwhelming users or exceeding performance constraints typical in Honduras. The animation strategy should focus on lightweight, high-impact interactions that load fast, feel smooth on low-end Android phones, and elevate storytelling.
- **Time-series comparisons:** Animating how migration flows have changed over the last decade.
- **Side-by-side municipality insights:** Allowing users to compare their town with a neighbor.
- **“Share this story” card generator:** Using HTML Canvas to auto-generate an image for WhatsApp/Instagram Stories.
- **Full integration of Sendy’s LLM:** Connecting to a hosted LLaMA model for dynamic Q&A.
- **Map-based storytelling with animations:** Using GreenSock (GSAP) for high-performance SVG path animations on the map.
- **Real-life stories:** Integrating audio or text snippets from actual migrants to ground the data in humanity.

---

*This concept attempts to bridge the gap between rigorous research and public understanding, using technology that is mobile-first, human-centered, and grounded in the realities of Honduras. By combining clear visuals with a friendly AI companion, the experience becomes something people will not only understand… but want to share.*

--- 

**Author’s Note:** As Matt may have shared, I am currently recovering from a car accident that required surgery on my right arm and leg. While I am slowly regaining mobility, typing remains physically challenging. Please note that I utilized AI tools during this evaluation primarily as an assistive technology for typing, editing, and coding. The strategic reasoning and concepts are my own, but AI assisted in the manual execution.