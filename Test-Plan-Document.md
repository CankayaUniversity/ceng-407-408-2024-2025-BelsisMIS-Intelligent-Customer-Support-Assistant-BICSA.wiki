# ÇANKAYA UNIVERSITY  
## FACULTY OF ENGINEERING  
### COMPUTER ENGINEERING DEPARTMENT  

# Test Plan, Test Design Specifications and Test Cases  
### Version 1  

**Course:** CENG 408 - Innovative System Design and Development II  
**Project:** BelsisMIS-Intelligent-Customer-Support-Assistant (BICSA)  

**Prepared by:**  
- Ali Emrecan Selvili 202111031  
- Ahmet Selçuk Özdil 202011040  
- Ege Beçin 202011067  
- Yusuf Tuna Üner 202011077  
- Mehmet Efe Kaya 202111024  

**Advisor:** Prof. Dr. Hayri SEVER  

---

# Table of Contents
1. [Introduction](#1-introduction)  
2. [Features to be Tested](#2-features-to-be-tested)  
3. [Features Not to Be Tested](#3-features-not-to-be-tested)  
4. [Item Pass/Fail Criteria](#4-item-passfail-criteria)  
5. [References](#5-references)  
6. [Test Design Specifications](#6-test-design-specifications)  
7. [Detailed Test Cases](#7-detailed-test-cases)  

---

# 1. Introduction

## 1.1 Version Control  
| Version No | Description of Changes         | Date            |
|------------|-------------------------------|-----------------|
| 1.0        | Initial version of the test plan | March 24, 2025  |

## 1.2 Overview  
This document outlines the testing strategy for the AI-powered chatbot developed using the OpenAI Assistant model. The chatbot responds to user prompts by referencing a set of HTML-based end-user documents, which serve as its primary knowledge base.

## 1.3 Scope  
This test plan applies to all chatbot components interacting with the knowledge base, including:  
- Prompt understanding  
- Knowledge base document parsing  
- Response generation  
- Context retention within a session  
- Response traceability to HTML content  

## 1.4 Terminology  
| Acronym | Definition                          |
|---------|-------------------------------------|
| KB      | Knowledge Base                      |
| HTML    | HyperText Markup Language           |
| TC      | Test Case                           |
| AI      | Artificial Intelligence             |
| NL      | Natural Language                    |

---

# 2. Features to be Tested

## 2.1 Prompt Understanding (PU)  
The chatbot should be able to parse and understand the intent of user input using natural language processing (NLP) techniques.

## 2.2 Knowledge Retrieval (KR)  
The chatbot should extract relevant information from the uploaded HTML documents (knowledge base) based on the user's query.

## 2.3 Response Generation (RG)  
The chatbot should provide human-like, coherent, and accurate responses grounded in the knowledge base content.

## 2.4 Source Reference Inclusion (SR)  
The chatbot should reference specific sections of the knowledge base (e.g., using anchor tags or headings) to justify its response.

## 2.5 Session Context Management (SCM)  
The chatbot should maintain context within a session and provide follow-up answers based on previous interactions.

---

# 3. Features Not to Be Tested

- External API integrations (not part of current implementation)  
- User login mechanisms (not part of current implementation)  
- Multilingual support (limited to Turkish for this phase)  

---

# 4. Item Pass/Fail Criteria

A test passes if the chatbot provides an accurate, relevant, and traceable response based on the knowledge base content.

A test fails if:  
- The chatbot gives irrelevant or hallucinated content  
- No citation/reference to HTML document is included  
- The prompt is misunderstood  

## 4.1 Exit Criteria

- 100% of the test cases executed  
- At least 95% test case pass rate  
- All high and medium priority test cases must pass  

---

# 5. References

[1] Ali Emrecan Selvili, Ahmet Selçuk Özdil, Ege Beçin, Yusuf Tuna Üner, Mehmet Efe Kaya, Software Requirements Specification (SRS) for Level-0 Support Chatbot for BelsisMIS, Çankaya University, March 2025.

---

# 6. Test Design Specifications

## 6.1 Prompt Understanding (PU)

### 6.1.1 Subfeatures to be tested
- PU.INT – Intent Detection  
- PU.ENT – Entity Recognition  

### 6.1.2 Test Cases
| TC ID     | Requirements          | Priority | Scenario Description                                    |
|----------|-----------------------|----------|---------------------------------------------------------|
| PU.INT.01 | 3.1.4.1 – Inquiry     | H        | User asks a direct question based on a KB heading       |
| PU.INT.02 | 3.1.4.1 – Inquiry     | H        | User asks an abstract/vague question                    |
| PU.ENT.01 | 3.1.4.3 – AI Response | M        | User includes multiple entities, chatbot resolves both  |

## 6.2 Knowledge Retrieval (KR)

### 6.2.1 Subfeatures to be tested
- KR.HDR – Heading-Based Retrieval  
- KR.SEQ – Sequential Scanning Retrieval  

### 6.2.2 Test Cases
| TC ID     | Requirements          | Priority | Scenario Description                                    |
|----------|-----------------------|----------|---------------------------------------------------------|
| KR.HDR.01 | 3.1.4.5 – Guidance    | H        | Ask a question that maps to an HTML heading             |
| KR.SEQ.01 | 3.1.4.5 – Guidance    | M        | Ask a question requiring scanning paragraph content     |

_(devamı aşağıda...)_
