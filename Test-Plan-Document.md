<html><body>
<!--StartFragment--><html><head></head><body><h1>ÇANKAYA UNIVERSITY</h1>
<h2>FACULTY OF ENGINEERING</h2>
<h3>COMPUTER ENGINEERING DEPARTMENT</h3>
<h1>Test Plan, Test Design Specifications and Test Cases</h1>
<h3>Version 1</h3>
<p><strong>Course:</strong> CENG 408 - Innovative System Design and Development II<br>
<strong>Project:</strong> BelsisMIS-Intelligent-Customer-Support-Assistant (BICSA)</p>
<p><strong>Prepared by:</strong></p>
<ul>
<li>
<p>Ali Emrecan Selvili 202111031</p>
</li>
<li>
<p>Ahmet Selçuk Özdil 202011040</p>
</li>
<li>
<p>Ege Beçin 202011067</p>
</li>
<li>
<p>Yusuf Tuna Üner 202011077</p>
</li>
<li>
<p>Mehmet Efe Kaya 202111024</p>
</li>
</ul>
<p><strong>Advisor:</strong> Prof. Dr. Hayri SEVER</p>
<hr>
<h1>Table of Contents</h1>
<ol>
<li>
<p><a href="#1-introduction">Introduction</a></p>
</li>
<li>
<p><a href="#2-features-to-be-tested">Features to be Tested</a></p>
</li>
<li>
<p><a href="#3-features-not-to-be-tested">Features Not to Be Tested</a></p>
</li>
<li>
<p><a href="#4-item-passfail-criteria">Item Pass/Fail Criteria</a></p>
</li>
<li>
<p><a href="#5-references">References</a></p>
</li>
<li>
<p><a href="#6-test-design-specifications">Test Design Specifications</a></p>
</li>
<li>
<p><a href="#7-detailed-test-cases">Detailed Test Cases</a></p>
</li>
</ol>
<hr>
<h1>1. Introduction</h1>
<h2>1.1 Version Control</h2>

Version No | Description of Changes | Date
-- | -- | --
1.0 | Initial version of the test plan | March 24, 2025


<hr>
<h1>7. Detailed Test Cases</h1>
<p>(Tüm detaylı test case’leri de buraya markdown formatında bölümler halinde ekleyeceğim. Karakter limiti nedeniyle ayrı adımda devam edeceğim.)</p></body></html><!--EndFragment-->
</body>
</html># ÇANKAYA UNIVERSITY  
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
1. [[Introduction](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#1-introduction)](#1-introduction)  
2. [[Features to be Tested](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#2-features-to-be-tested)](#2-features-to-be-tested)  
3. [[Features Not to Be Tested](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#3-features-not-to-be-tested)](#3-features-not-to-be-tested)  
4. [[Item Pass/Fail Criteria](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#4-item-passfail-criteria)](#4-item-passfail-criteria)  
5. [[References](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#5-references)](#5-references)  
6. [[Test Design Specifications](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#6-test-design-specifications)](#6-test-design-specifications)  
7. [[Detailed Test Cases](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA/wiki/Test-Plan-Document/_edit#7-detailed-test-cases)](#7-detailed-test-cases)  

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
- **PU.INT** – Intent Detection: The chatbot correctly identifies the user’s goal or information need.  
- **PU.ENT** – Entity Recognition: The chatbot detects and isolates important entities within the input prompt.  

### 6.1.2 Test Cases
| TC ID       | Requirements           | Priority | Scenario Description                                               |
|-------------|------------------------|----------|--------------------------------------------------------------------|
| PU.INT.01   | 3.1.4.1 – Inquiry Resolution | H        | User asks a direct question based on a heading in the KB           |
| PU.INT.02   | 3.1.4.1 – Inquiry Resolution | H        | User asks an abstract/vague question; chatbot should infer intent  |
| PU.ENT.01   | 3.1.4.3 – AI Text Response   | M        | User includes multiple entities; chatbot should resolve them       |

## 6.2 Knowledge Retrieval (KR)

### 6.2.1 Subfeatures to be tested
- **KR.HDR** – Heading-Based Retrieval  
- **KR.SEQ** – Sequential Scanning Retrieval  

### 6.2.2 Test Cases
| TC ID       | Requirements           | Priority | Scenario Description                                               |
|-------------|------------------------|----------|--------------------------------------------------------------------|
| KR.HDR.01   | 3.1.4.5 – Step-by-Step Guidance | H        | Ask a question that maps directly to an HTML heading               |
| KR.SEQ.01   | 3.1.4.5 – Step-by-Step Guidance | M        | Ask a question requiring scanning paragraph text                   |

## 6.3 Response Generation (RG)

### 6.3.1 Subfeatures to be tested
- **RG.COH** – Coherent Response  
- **RG.COMP** – Complete Answer  

### 6.3.2 Test Cases
| TC ID       | Requirements           | Priority | Scenario Description                                               |
|-------------|------------------------|----------|--------------------------------------------------------------------|
| RG.COH.01   | 3.1.4.3 – AI Text Response | H        | Evaluate the linguistic quality of the output                      |
| RG.COMP.01  | 3.1.4.3 – AI Text Response | M        | Ask a two-part question; chatbot answers both clearly              |

## 6.4 Source Reference Inclusion (SR)

### 6.4.1 Subfeatures to be tested
- **SR.INL** – Inline References in Responses  

### 6.4.2 Test Cases
| TC ID       | Requirements           | Priority | Scenario Description                                               |
|-------------|------------------------|----------|--------------------------------------------------------------------|
| SR.INL.01   | 3.1.4.5 – Step-by-Step Guidance | H        | Include inline mention of section or heading                       |
| SR.INL.02   | 3.1.4.5 – Step-by-Step Guidance | M        | Reference multiple HTML sections in one response                   |

## 6.5 Session Context Management (SCM)

### 6.5.1 Subfeatures to be tested
- **SCM.FUP** – Follow-Up Prompt Resolution  
- **SCM.MUL** – Multi-turn Session Handling  

### 6.5.2 Test Cases
| TC ID       | Requirements           | Priority | Scenario Description                                               |
|-------------|------------------------|----------|--------------------------------------------------------------------|
| SCM.FUP.01  | 3.1.4.5 – Step-by-Step Guidance | H        | Follow-up question using pronouns or ellipsis                      |
| SCM.MUL.01  | 3.1.4.5 – Step-by-Step Guidance | M        | 3-turn conversation; ensure context is maintained                  |

---

# 7. Detailed Test Cases

(Tüm detaylı test case’leri de buraya markdown formatında bölümler halinde ekleyeceğim. Karakter limiti nedeniyle ayrı adımda devam edeceğim.)