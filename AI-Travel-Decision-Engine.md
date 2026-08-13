# **AI Travel Decision Engine (TDE) — Capstone MVP Proposal**

## **1. MVP Objective**
Build an **AI-powered multi-agent Travel Decision Engine** that compares **2–3 user-selected travel destinations** and recommends the **best option** based on cost, weather suitability, experience value, logistics complexity, and user preferences.

The system produces a **complete Travel Decision Report** with:
- destination comparison  
- transport comparison  
- cost breakdown  
- weather suitability  
- risk assessment  
- itinerary  
- final recommendation  

This MVP demonstrates **RAG, agentic AI, LangGraph, structured data, MCP, FastAPI, multimodal reasoning**, and **workflow automation**.

---

# **2. Exact MVP Scope (Crystal Clear)**

## **User Inputs (Controlled & Simple)**
- Starting location  
- Budget range  
- Travel dates  
- Comfort vs adventure preference  
- Preferred climate  
- Preferred terrain  
- 2–3 candidate destinations (user-provided)

---

## **Core AI Components (5 Agents + 1 Planner)**

### **1. Destination Intelligence Agent**
- Uses RAG to retrieve:  
  - attractions  
  - food highlights  
  - cultural notes  
  - safety advisories  
- Scores each destination on:  
  - scenery  
  - culture  
  - food  
  - accessibility  
  - safety  

### **2. Weather Suitability Agent**
- Uses static weather datasets (monthly averages)  
- Scores:  
  - temperature  
  - rainfall  
  - visibility  
  - humidity  
  - storm probability  
- Explains impact on:  
  - sightseeing  
  - photography  
  - trekking  
  - beaches  

### **3. Transport Comparison Agent**
- Compares:  
  - flight  
  - train  
  - car  
  - motorcycle  
- Uses synthetic cost tables + static distances  
- Scores:  
  - cost  
  - comfort  
  - scenic value  
  - fatigue  
  - flexibility  

### **4. Cost Intelligence Agent**
- Computes:  
  - transport cost  
  - accommodation tiers  
  - food cost  
  - activities  
  - emergency buffer  
- Produces:  
  - minimum cost  
  - expected cost  
  - premium cost  

### **5. Itinerary Agent**
- Generates a **3–5 day itinerary** for each destination:  
  - morning / afternoon / evening plan  
  - attractions  
  - food recommendations  
  - estimated spend  

### **6. Decision Engine (Planner Agent)**
- Combines all scores  
- Computes a **Travel Suitability Score**  
- Recommends the best destination  
- Provides justification  
- Generates a final Travel Decision Report  

---

# **3. RAG Scope (Controlled & Feasible)**

### **RAG Knowledge Base Includes:**
- 10–15 destination guides (PDF/text)  
- attractions lists  
- food recommendations  
- safety advisories  
- packing lists  
- photography tips  
- terrain descriptions  

### **Vector DB**
- LanceDB or FAISS  
- Chunking + metadata tags (destination, category)

---

# **4. MCP Scope (Optional but impressive)**

### **MCP Integrations**
- **Calendar MCP** → read user’s travel dates  
- **File System MCP** → save final report as a text file  

No external travel APIs required.

---

# **5. Data Sources (Fully Feasible)**

### **Static / Synthetic Data**
- weather dataset (monthly averages)  
- cost tables (flights, hotels, food, activities)  
- distances between major cities  
- transport cost multipliers  
- risk scores (static)  

### **RAG Data**
- curated PDFs/text files  
- scraped or manually created destination summaries  

No real-time APIs needed.

---

# **6. System Architecture (High-Level)**

### **Frontend**
- Streamlit UI  
  - input form  
  - comparison visualizations  
  - final report display  

### **Backend**
- FastAPI  
  - endpoints for agents  
  - orchestrator endpoint  

### **AI Layer**
- LangGraph or CrewAI  
  - multi-agent workflow  
  - planner agent  
  - state management  

### **Storage**
- LanceDB / FAISS (vector DB)  
- JSON/CSV (structured datasets)

---

# **7. Multi-Agent Workflow (Simplified)**

1. **Planner Agent** receives user inputs  
2. Sends tasks to:  
   - Destination Intelligence Agent  
   - Weather Agent  
   - Transport Agent  
   - Cost Agent  
   - Itinerary Agent  
3. Collects outputs  
4. Computes Travel Suitability Score  
5. Generates final recommendation  
6. Produces Travel Decision Report  
7. MCP saves report (optional)

---

# **8. MVP Deliverables**

### **Technical Deliverables**
- FastAPI backend  
- Streamlit UI  
- LangGraph multi-agent workflow  
- RAG pipeline  
- Vector DB  
- Structured datasets  
- MCP integration  
- Final Travel Decision Report  

### **Demo Deliverables**
- Compare **Nepal vs Vietnam vs Thailand**  
- Show:  
  - cost comparison  
  - weather suitability  
  - transport comparison  
  - itinerary  
  - final recommendation  

---

# **9. What’s *Not* Included (Intentionally Out of Scope)**

❌ live weather APIs  
❌ flight/hotel APIs  
❌ real-time traffic  
❌ global destination search  
❌ road closure feeds  
❌ dynamic pricing  
❌ full travel OS  

This keeps the MVP feasible.

---

# **10. Why This MVP Will Impress Judges**
- Demonstrates **every major AI engineering skill**  
- Produces a **complete, polished output**  
- Highly relatable and visually appealing  
- Shows **multi-agent orchestration**  
- Shows **RAG retrieval**  
- Shows **structured reasoning**  
- Shows **MCP integration**  
- Looks like a **real product**, not a toy demo  

This is the strongest possible scoped version of Idea 2.

---

If you want, I can now create:

- **Architecture diagram**  
- **Agent definitions**  
- **RAG dataset plan**  
- **Execution plan (week-by-week)**  
- **Pitch deck outline**  
- **Demo script**  

Just tell me which one you want next.