<img src="./v2qfbblw.png"
style="width:1.5625in;height:1.5625in" />

> **ÇANKAYA** **UNIVERSITY** **FACULTY** **OF** **ENGINEERING**
>
> **COMPUTER** **ENGINEERING** **DEPARTMENT**
>
> **Test** **Plan,** **Test** **Design** **Specifications** **and**
> **Test** **Cases** **Version** **1**
>
> **CENG** **408**
>
> Innovative System Design and Development II

**BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

> **Ali** **Emrecan** **Selvili** **202111031** **Ahmet** **Selçuk**
> **Özdil** **202011040** **Ege** **Beçin** **202011067**
>
> **Yusuf** **Tuna** **Üner** **202011077** **Mehmet** **Efe** **Kaya**
> **202111024**
>
> Advisor: **Prof.** **Dr.** **Hayri** **SEVER**
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA** Table of
> Contents

**İçindekiler** **Tablosu**

**1.**
**INTRODUCTION........................................................................................................................................................1**
*1.1* *Version*
*Control......................................................................................................................................................1*
*1.2* *Overview*
*...............................................................................................................................................................1*
*1.3*
*Scope.....................................................................................................................................................................1*
*1.4*
*Terminology...........................................................................................................................................................1*

**2.** **FEATURES** **TO** **BE**
**TESTED....................................................................................................................................2**
*2.1* *Prompt* *Understanding* *(PU)*
*...................................................................................................................................2*
*2.2* *Knowledge* *Retrieval*
*(KR).......................................................................................................................................2*
*2.3* *Response* *Generation*
*(RG)......................................................................................................................................2*
*2.4* *Source* *Reference* *Inclusion*
*(SR)..............................................................................................................................2*
*2.5* *Session* *Context* *Management*
*(SCM)......................................................................................................................2*

**3.** **FEATURES** **NOT** **TO** **BE**
**TESTED...........................................................................................................................2**

**4.** **ITEM** **PASS/FAIL**
**CRITERIA.....................................................................................................................................2**
*4.1* *Exit*
*Criteria............................................................................................................................................................3*

**5.**
**REFERENCES...........................................................................................................................................................3**

**6.** **TEST** **DESIGN**
**SPECIFICATIONS...........................................................................................................................4**

> *6.1* *Prompt* *Understanding* *(PU)*
> *...................................................................................................................................4*
> 6.1.1 Subfeatures to be
> tested.......................................................................................................................................4
> 6.1.2 Test
> Cases.............................................................................................................................................................4
>
> *6.2* *Knowledge* *Retrieval*
> *(KR).......................................................................................................................................4*
> 6.2.1 Subfeatures to be
> tested.......................................................................................................................................4
> 6.2.2 Test
> Cases.............................................................................................................................................................5
>
> *6.3* *Response* *Generation*
> *(RG)......................................................................................................................................5*
> 6.3.1 Subfeatures to be
> tested.......................................................................................................................................5
> 6.3.2 Test
> Cases.............................................................................................................................................................5
>
> *6.4* *Source* *Reference* *Inclusion*
> *(SR)..............................................................................................................................6*
> 6.4.1 Subfeatures to be
> tested.......................................................................................................................................6
> 6.4.2 Test
> Cases.............................................................................................................................................................6
>
> *6.5* *Session* *Context* *Management*
> *(SCM)......................................................................................................................6*
> 6.5.1 Subfeatures to be
> tested.......................................................................................................................................6
> 6.5.2 Test
> Cases.............................................................................................................................................................6

**7.** **Detailed** **Test**
**Cases.......................................................................................................................................................7**
*7.1* *PU.INT.01* *—* *Understand* *Direct* *Prompt* *with* *Clear*
*Intent.......................................................................................7*
*7.1* *PU.INT.02* *—* *Handle* *Vague* *or* *Abstract*
*Prompt....................................................................................................7*
*7.2* *PU.ENT.01* *—* *Entity* *Recognition* *with* *Multiple*
*Concepts*
*........................................................................................8*
*7.3* *KR.HDR.01* *—* *Match* *Prompt* *to* *HTML* *Heading*
*......................................................................................................8*
*7.4* *KR.SEQ.01* *—* *Sequential* *Scanning* *Retrieval*
*...........................................................................................................9*
*7.5* *RG.COH.01* *—* *Generate* *Coherent*
*Response...........................................................................................................9*

> i
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

*7.6* *RG.COMP.01* *—* *Multi-Part* *Answer*
*Completion...................................................................................................10*

*7.7* *SR.INL.01* *—* *Inline* *Reference* *in*
*Response.............................................................................................................10*
*7.7* *SR.INL.02* *—* *Inline* *Reference* *for* *Multiple* *Sections*
*...............................................................................................11*
*7.8* *SCM.FUP.01* *—* *Handle* *Follow-Up*
*Prompt............................................................................................................12*
*7.9* *SCM.MUL.01* *—* *Multi-Turn* *Conversation* *with*
*Context.........................................................................................13*

> ii
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**1.** **INTRODUCTION**

> **1.1** **Version** **Control**

||
||
||
||

> **1.2** **Overview**

This document outlines the testing strategy for the AI-powered chatbot
developed using the OpenAI Assistant model. The chatbot is designed to
respond to user prompts by referencing a set of HTML-based end-user
documents, which serve as its primary knowledge base. The test plan aims
to ensure that the chatbot accurately retrieves and presents information
from this knowledge base in a coherent and contextually appropriate
manner.

> **1.3** **Scope**

This test plan applies to all components of the chatbot that interact
with the knowledge base \[1\], including:

> • Prompt understanding
>
> • Knowledge base document parsing • Response generation
>
> • Context retention within a session
>
> • Response traceability to HTML content

It includes both manual and automated test cases, test design
specifications, and validation strategies to ensure the chatbot performs
correctly under various scenarios.

> **1.4** **Terminology**

||
||
||
||
||
||
||
||

> 1

**BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA** **2.**
**FEATURES** **TO** **BE** **TESTED**

> **2.1** **Prompt** **Understanding** **(PU)**

The chatbot should be able to parse and understand the intent of user
input using natural language processing (NLP) techniques.

> **2.2** **Knowledge** **Retrieval** **(KR)**

The chatbot should extract relevant information from the uploaded HTML
documents (knowledge base) based on the user's query.

> **2.3** **Response** **Generation** **(RG)**

The chatbot should provide human-like, coherent, and accurate responses
grounded in the knowledge base content.

> **2.4** **Source** **Reference** **Inclusion** **(SR)**

The chatbot should reference specific sections of the knowledge base
(e.g., using anchor tags or headings) to justify its response.

> **2.5** **Session** **Context** **Management** **(SCM)**

The chatbot should maintain context within a session and provide
follow-up answers based on previous interactions.

**3.** **FEATURES** **NOT** **TO** **BE** **TESTED**

• External API integrations (not part of current implementation)

• User Login (not part of current implementation)

• Multilingual support (limited to Turkish for this phase)

**4.** **ITEM** **PASS/FAIL** **CRITERIA**

A test passes if the chatbot provides an accurate, relevant, and
traceable response based on the knowledge base content.

A test fails if:

> • The chatbot gives irrelevant or hallucinated content
>
> • No citation/reference to HTML document is included • The prompt is
> misunderstood
>
> 2
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA** **4.1**
> **Exit** **Criteria**
>
> •     100% of the test cases executed •     At least 95% test case
> pass rate
>
> • All high and medium priority test cases must pass

**5.** **REFERENCES**

\[1\] Ali Emrecan Selvili, Ahmet Selçuk Özdil, Ege Beçin, Yusuf Tuna
Üner, Mehmet Efe Kaya, *Software* *Requirements* *Specification* *(SRS)*
*for* *Level-0* *Support* *Chatbot* *for* *BelsisMIS*, Çankaya
University, March 2025.

> 3
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**6.** **TEST** **DESIGN** **SPECIFICATIONS**

> **6.1** **Prompt** **Understanding** **(PU)**

**6.1.1** **Subfeatures** **to** **be** **tested**

> • **PU.INT** – Intent Detection: The chatbot correctly identifies the
> user’s goal or information need.
>
> • **PU.ENT** – Entity Recognition: The chatbot detects and isolates
> important entities within the input prompt.

**6.1.2** **Test** **Cases**

Here list all the related test cases for this feature:

||
||
||
||
||
||

> **6.2** **Knowledge** **Retrieval** **(KR)**

**6.2.1** **Subfeatures** **to** **be** **tested**

**KR.HDR** – Heading-Based Retrieval: Retrieve based on HTML headings

**KR.SEQ** – Sequential Scanning: Scan full document for matching
content beyond headers.

> 4
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**6.2.2** **Test** **Cases**

Here list all the related test cases for this feature:

||
||
||
||
||

> **6.3** **Response** **Generation** **(RG)**

**6.3.1** **Subfeatures** **to** **be** **tested**

> • **RG.COH** – Coherent Response: Response must be grammatically
> correct and readable. • **RG.COMP** – Complete Answer: Covers all
> parts of a multi-part question.

**6.3.2** **Test** **Cases**

Here list all the related test cases for this feature:

||
||
||
||
||

> 5
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**
>
> **6.4** **Source** **Reference** **Inclusion** **(SR)**

**6.4.1** **Subfeatures** **to** **be** **tested**

> • **SR.INL** – Inline References: Include direct reference (e.g., “As
> described under section 4.1”).

**6.4.2** **Test** **Cases**

Here list all the related test cases for this feature:

||
||
||
||
||

> **6.5** **Session** **Context** **Management** **(SCM)**

**6.5.1** **Subfeatures** **to** **be** **tested**

> • **SCM.FUP** – Follow-Up Prompt Resolution: Chatbot retains context
> of previous message. • **SCM.MUL** – Multi-turn Sessions: Handles 3+
> interactions with consistent context.

**6.5.2** **Test** **Cases**

Here list all the related test cases for this feature:

||
||
||
||

> 6
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.** **Detailed** **Test** **Cases**

> **7.1** **PU.INT.01** **—** **Understand** **Direct** **Prompt**
> **with** **Clear** **Intent**

||
||
||
||
||
||
||
||
||
||
||
||
||

> **7.1** **PU.INT.02** **—** **Handle** **Vague** **or** **Abstract**
> **Prompt**

||
||
||
||
||
||
||
||
||
||
||
||
||

> 7
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.2** **PU.ENT.01** **—** **Entity** **Recognition** **with**
**Multiple** **Concepts**

||
||
||
||
||
||
||
||
||
||
||
||
||

**7.3** **KR.HDR.01** **—** **Match** **Prompt** **to** **HTML**
**Heading**

||
||
||
||
||
||
||
||
||
||
||
||
||

> 8
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.4** **KR.SEQ.01** **—** **Sequential** **Scanning** **Retrieval**

||
||
||
||
||
||
||
||
||
||
||
||
||

**7.5** **RG.COH.01** **—** **Generate** **Coherent** **Response**

||
||
||
||
||
||
||
||
||
||
||
||
||

> 9
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.6** **RG.COMP.01** **—** **Multi-Part** **Answer** **Completion**

||
||
||
||
||
||
||
||
||
||
||
||
||

**7.7** **SR.INL.01** **—** **Inline** **Reference** **in** **Response**

||
||
||
||
||
||
||
||
||
||
||
||
||

> 10
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.7** **SR.INL.02** **—** **Inline** **Reference** **for**
**Multiple** **Sections**

||
||
||
||
||
||
||
||
||
||
||
||
||

> 11
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.8** **SCM.FUP.01** **—** **Handle** **Follow-Up** **Prompt**

||
||
||
||
||
||
||
||
||
||
||
||
||
||

> 12
>
> **BelsisMIS-Intelligent-Customer-Support-Assistant-BICSA**

**7.9** **SCM.MUL.01** **—** **Multi-Turn** **Conversation** **with**
**Context**

||
||
||
||
||
||
||
||
||
||
||
||
||
||
||
||

> 13
