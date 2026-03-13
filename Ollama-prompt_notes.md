### 1️⃣ System Prompt

Purpose



Defines global behavior of the model.



It tells the model:



• what role to assume

• how to behave

• tone/style of response

• rules it must follow



System prompts work because most modern models are instruction-tuned.



During training, they were fine-tuned on datasets that look like:



<system> You are a helpful assistant

<user> explain recursion

<assistant> ...



So the model learned that:



system message = behavioral rule



Example

{

&#x20; "model": "gemma3:270m",

&#x20; "messages": \[

&#x20;   {

&#x20;     "role": "system",

&#x20;     "content": "You are a professional Java software tester."

&#x20;   },

&#x20;   {

&#x20;     "role": "user",

&#x20;     "content": "Generate test cases for this function..."

&#x20;   }

&#x20; ]

}

What the model does



The model now behaves like a software tester, not a general assistant.

Production Example — Security Assistant



Instead of:



Explain this API vulnerability



Production prompt:



You are a senior application security engineer.



Analyze the following API code and identify:



1\. security vulnerabilities

2\. exploit scenarios

3\. recommended fixes



Return the result in structured JSON.



Code:

{API\_CODE}



Why this works better:



• sets expertise

• sets evaluation criteria

• sets response structure



When to use



Whenever you want:



✔ domain expertise

✔ strict behavior

✔ role-based responses



Example roles:



You are a security auditor

You are a Java interviewer

You are a test engineer

You are a DevOps expert





### 2️⃣ User Prompt

Purpose



The actual request sent to the model.



This is usually:



• question

• task

• instruction



Example:



Generate test cases for the following Java function.



Example request:



{

&#x20; "prompt": "Generate test cases for this function..."

}

When to use



Always.



User prompt = the task.





### 3️⃣ Assistant Prompt



This represents previous responses from the model.



Used mainly in chat conversations.



Example:



{

&#x20; "messages": \[

&#x20;   {"role":"user","content":"What is polymorphism?"},

&#x20;   {"role":"assistant","content":"Polymorphism allows objects to take multiple forms."},

&#x20;   {"role":"user","content":"Give a Java example"}

&#x20; ]

}

Why this matters



The model uses conversation history to generate the next answer.



When to use



For:



✔ chat systems

✔ conversational memory

✔ multi-turn reasoning



### 

### 4️⃣ Instruction Prompt



Instruction prompts give very clear directives.



Example:



Analyze this Java code and generate test cases.



Return output ONLY in JSON format with these keys:

\- normal\_cases

\- edge\_cases

\- boundary\_cases

\- error\_cases



This is what you used in your PromptBuilder.



Why important



LLMs perform much better with:



✔ explicit instructions

✔ constraints

✔ expected output format





### 5️⃣ Few-Shot Prompt



Few-shot prompting gives the model examples of expected behavior.

Few-shot prompting is used heavily when:



• output must follow a format

• classification tasks

• extraction tasks



Example — Bug Classification System

Prompt:



Classify the following bug report.



Example 1:

Bug: login page crashes on invalid input

Category: Input Validation



Example 2:

Bug: application slow during search

Category: Performance



Example 3:

Bug: password visible in logs

Category: Security



Now classify:



Bug: API returns 500 error when null payload sent

Category:



This dramatically improves accuracy.



Example:



Example 1:

Function:

int add(int a,int b)



Test case:

input: a=2,b=3

output: 5



Example 2:

Function:

int multiply(int a,int b)



Test case:

input: a=3,b=4

output: 12



Now generate test cases for this function:

int subtract(int a,int b)

Why it works



The model learns pattern from examples.



When to use



For:



✔ structured output

✔ classification

✔ extraction tasks





### 6️⃣ Chain-of-Thought Prompt



This forces the model to reason step-by-step.



Example:



Analyze the function step by step.



1\. Identify input parameters

2\. Identify logic branches

3\. Identify edge cases

4\. Generate test cases



Why?



LLMs reason better when asked to think step-by-step.



Example:



Think step by step before answering.

When to use



For:



✔ reasoning tasks

✔ debugging

✔ algorithm analysis





### 7️⃣ Structured Output Prompt



This forces the model to produce machine-readable output.



Example:



Return the result STRICTLY in this JSON format:



{

&#x20;"normal\_cases": \[],

&#x20;"edge\_cases": \[],

&#x20;"boundary\_cases": \[],

&#x20;"error\_cases": \[]

}



Without this, models return messy text.



Very important for backend systems.







### 8️⃣ Prompt Template



This is what you implemented with PromptBuilder.



A template inserts dynamic values.



Example template:



Analyze the following {language} function:



{code}



Generate test cases in JSON format.



Then backend fills it.



Example:



language = java

code = public int add(int a,int b){ return a+b; }



Final prompt sent to AI.







### 9️⃣ Prompt Parameters (Generation Control)



Prompts also interact with parameters.



Example:



{

&#x20;"temperature":0.2,

&#x20;"top\_p":0.9,

&#x20;"max\_tokens":200

}



Meaning:



Parameter	Purpose

temperature	creativity

top\_p	diversity

max\_tokens	output length



Lower temperature → more deterministic output.







How All These Work Together



Your current system basically does:



System Prompt → define role

User Prompt → task

Instruction Prompt → output format



Combined prompt example:



You are a senior Java software tester.



Analyze the following Java function.



Return JSON test cases with:

\- normal\_cases

\- edge\_cases

\- boundary\_cases

\- error\_cases



Function:

public int add(int a,int b){ return a+b; }





### Why Different Models Need Different Prompts



This is very real and your colleague is correct.



Different models were trained differently.



The important factors are:



Factor					Effect

instruction tuning			affects instruction following

chat training				affects system prompts

tokenization				affects formatting

dataset bias				affects reasoning style







### Why Gemma 270M Needs Simpler Prompts

Small models have:



• smaller reasoning capacity

• less instruction training

• weaker format following



So prompts must be:



• simple

• explicit

• short

Good Prompt for Gemma 270M

Generate test cases for this Java function.



Return JSON with keys:

normal\_cases

edge\_cases

error\_cases



Function:

{code}

Bad Prompt for Gemma 270M

You are a professional senior enterprise software testing architect specializing in test automation frameworks...



Small models get confused.





### Why Qwen 1.7B Works Better With Detailed Prompts



Larger models handle:



• longer instructions

• structured reasoning

• system roles



Example prompt for Qwen:



You are a senior software testing engineer.



Analyze the following Java function and generate unit test cases.



Include:

\- normal cases

\- boundary cases

\- error scenarios



Return structured JSON.



Function:

{code}





Temperature + Prompt Interaction



Prompt alone is not everything.



Parameters matter.



Example:



For deterministic outputs:



temperature = 0.2



For creativity:



temperature = 0.8



For your project:



temperature = 0.2



Better for consistent test cases.

