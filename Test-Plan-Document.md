… (önceki tüm içerik korunmuştur) …

## SCM.FUP.01 — Handle Follow-Up Prompt
- **Purpose:** Test context management with follow-up prompts  
- **Requirements:** 3.1.4.5  
- **Priority:** High  
- **Estimated Time Needed:** 4 Minutes  
- **Dependency:** None  
- **Setup:** HTML includes user profile and password management  
- **Procedure:**  
  - [A01] User enters: *"How do I change my email?"*  
  - [V01] Chatbot responds with correct steps  
  - [A02] User follows with: *"What if I forgot my password?"*  
  - [V02] Chatbot understands context and provides password reset steps  
- **Cleanup:** None  

## SCM.MUL.01 — Multi-Turn Conversation with Context
- **Purpose:** Verify chatbot retains context for multiple exchanges  
- **Requirements:** 3.1.4.5  
- **Priority:** Medium  
- **Estimated Time Needed:** 4 Minutes  
- **Dependency:** None  
- **Setup:** Simulate 3-question user session  
- **Procedure:**  
  - [A01] User: *"How do I create a report?"*  
  - [V01] Chatbot replies  
  - [A02] User: *"How can I export it?"*  
  - [V02] Chatbot continues from same context  
  - [A03] User: *"Can I email it too?"*  
  - [V03] Chatbot delivers cohesive answer integrating all 3 prompts  
- **Cleanup:** None  

---

**End of Document** ✅

