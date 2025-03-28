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

</body></html><!--EndFragment-->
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