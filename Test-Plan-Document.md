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
