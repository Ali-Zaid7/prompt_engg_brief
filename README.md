### [ *Summary: Prompt Engineering (Pages 1-10)*](https://drive.google.com/file/u/0/d/1AbaBYbEa_EbPelsT40-vj64L-2IwUJHy/view)

## *1. What is Prompt Engineering?*
*   *A prompt* is the text input you give to a Large Language Model (LLM) to get a specific output. It can be a question, instruction, or the start of a story.
*   *Prompt engineering* is the art and science of designing high-quality prompts to guide an LLM to produce accurate and useful outputs. It's an iterative process of tinkering with words, style, structure, and context.
*   *Why it matters:* A poorly crafted prompt can lead to vague, incorrect, or irrelevant answers. Good prompt engineering is key to unlocking the model's potential.

## *2. LLM Output Configuration*
Once you choose a model (like Gemini), you need to configure how it generates responses. The main settings are:

*   *Output Length:* This sets the maximum number of tokens (pieces of words) the model can generate.
    *   *Important:* A shorter limit doesn't make the output more concise; it just cuts it off abruptly once the limit is reached. You must engineer your prompt to work within this limit.

*   *Sampling Controls:* LLMs predict a probability for the next possible token. These settings control how the model chooses from those possibilities.
    *   *Temperature:* Controls randomness.
        *   *Low temperature (e.g., 0.1):* Output is more deterministic and focused. Best for factual tasks.
        *   *High temperature (e.g., 1.0):* Output is more creative and unpredictable. Best for creative writing.
        *   *Temperature 0 (Greedy Decoding):* Always picks the single most probable next token.

    *   *Top-K:* The model only considers the top K most likely tokens for the next word. A low Top-K (e.g., 10) is more restrictive, a high Top-K (e.g., 100) allows more creativity.
    *   *Top-P (Nucleus Sampling):* The model considers all tokens whose cumulative probability exceeds P (a value from 0 to 1). A low Top-P (e.g., 0.5) is restrictive, a high Top-P (e.g., 0.95) is more permissive.

## *3. Putting It All Together*
*   These settings *(Temperature, Top-K, Top-P)* all interact with each other.
*   *Extreme settings cancel others out:*
    *   *Temperature = 0:* Makes Top-K and Top-P irrelevant, as it always picks the top token.
    *   *Top-K = 1:* Makes Temperature and Top-P irrelevant, as only one token is ever considered.
    *   *Top-P = 0:* Similar to Top-K=1, it makes the other settings irrelevant.
*   *Good Starting Points:*
    *   *Balanced:* Temperature=0.2, Top-P=0.95, Top-K=40
    *   *Creative:* Temperature=0.9, Top-P=0.99, Top-K=40
    *   *Factual (e.g., math):* Temperature=0

*   *⚠ Warning: The Repetition Loop Bug*
    *   Poor settings can cause the model to get stuck in a loop, repeating the same words or phrases endlessly.
    *   This can happen at both *low temperatures* (too deterministic, gets stuck on a path) and *high temperatures* (too random, accidentally circles back to a previous idea).

---

### [ *Summary: Prompt Engineering (Pages 11-20)*](https://drive.google.com/file/u/0/d/1AbaBYbEa_EbPelsT40-vj64L-2IwUJHy/view)

## *1. Prompting Techniques: An Overview*
This section introduces various techniques to get better results from LLMs. The core idea is that clearer prompts and techniques that mimic how LLMs were trained lead to more relevant outputs.

## *2. General Prompting / Zero-Shot*
*   This is the simplest method: you provide only a task description or instruction, *with no examples*.
*   It works well for straightforward tasks but often fails on more complex ones that require reasoning or a specific format.
*   *Example:* The document shows a zero-shot prompt asking the model to classify a movie review's sentiment. The prompt is just: "Classify this review as POSITIVE, NEUTRAL, or NEGATIVE."

## *3. One-Shot & Few-Shot Prompting*
*   When zero-shot fails, provide examples.
*   *One-Shot:* Providing a *single example* of the input and desired output. The model imitates this example.
*   *Few-Shot:* Providing *multiple examples*. This teaches the model a pattern to follow, greatly increasing the chance it will generate the output in the correct format.
*   *Key Best Practices for Examples:*
    *   *Use relevant, high-quality examples* that perfectly demonstrate the task.
    *   *Include diverse examples and edge cases* (unusual inputs) to make the model's output more robust.
*   *Example:* A few-shot prompt provides multiple examples of a pizza order translated into a specific JSON format before asking the model to do the same for a new order.

## *4. System, Contextual, and Role Prompting*
These are three powerful techniques used to guide the LLM, each with a slightly different focus:

*   *System Prompting:* Sets the *overall context and fundamental rules* for the task. It defines the "big picture" of what the model should do.
    *   *Example:* "Classify movie reviews. Only return the label in uppercase." or "Return the output in valid JSON format."
    *   It's excellent for enforcing output structure, improving safety, and reducing hallucinations.

*   *Role Prompting:* Assigns a *specific character or identity* for the model to adopt. This shapes the tone, style, and expertise of the response.
    *   *Example:* "You are an expert travel guide. Suggest 3 places to visit in Amsterdam."
    *   You can further refine the role by specifying a *style* (e.g., humorous, formal, inspirational).

*   *Contextual Prompting:* Provides *specific, immediate details* relevant to the current task. It's highly dynamic and tailored to the specific input.
    *   *Example:* "Context: You are writing for a blog about retro 80s arcade games. Suggest 3 article topics."
    *   This gives the model crucial background information to generate a more accurate and relevant response.

*Key Takeaway:* While these prompts can overlap, distinguishing them helps you design with clear intent:
*   *System:* What to do and how to return it.
*   *Role:* Who they are when they respond.
*   *Context:* What they need to know about the topic.


---

### [ *Summary: Prompt Engineering (Pages 21-30)*](https://drive.google.com/file/u/0/d/1AbaBYbEa_EbPelsT40-vj64L-2IwUJHy/view)

## *1. Role Prompting (Continued)*
*   This technique involves assigning a specific character or identity to the AI model to shape its responses.
*   *Defining a role* gives the model a blueprint for the tone, style, and focused expertise you want, significantly improving output quality and relevance.
*   *Example:* The document shows how changing the prompt from a generic request to "Act as a travel guide and provide suggestions in a humorous style" transforms the output from a standard list to a witty, engaging one.

## *2. Contextual Prompting (Continued)*
*   By providing context, you help the model quickly understand your request and generate more accurate, relevant responses.
*   *Example:* Instead of just "suggest blog articles," the prompt "Context: You are writing for a blog about retro 80's arcade video games. Suggest 3 article topics..." yields highly specific and appropriate ideas.

## *3. Step-Back Prompting*
*   This is a advanced technique where you first ask the LLM a *broad, conceptual question* related to your specific task. You then use the answer to that general question as context for your original, specific prompt.
*   *Why it works:* It forces the model to activate its underlying knowledge and reasoning processes before tackling the details, leading to more accurate and insightful responses.
*   *Example:*
    1.  *Step Back (General Question):* "Based on popular first-person shooter games, what are 5 key settings for a challenging level?"
    2.  *Answer:* The model generates a list of themes like "Abandoned Military Base" or "Cyberpunk City."
    3.  *Original Prompt (with Context):* "Context: [The generated list of themes]. Take one theme and write a storyline..."
*   The result is a much more creative and genre-appropriate storyline than asking the original question directly.

## *4. Chain of Thought (CoT)*
*   CoT prompting is a crucial technique for tasks that require reasoning. Instead of asking for a direct answer, you instruct the model to *generate intermediate reasoning steps*—to "think step by step."
*   *Why it's needed:* LLMs are poor at arithmetic and multi-step logic. A direct question like "When I was 3, my partner was 3x my age. I'm 20 now, how old is my partner?" often yields a wrong answer (e.g., 63).
*   *How it works:* Adding "Let's think step by step" to the prompt forces the model to break down the problem, resulting in the correct answer (26).
*   *Advantages:*
    *   *Highly effective* without needing model fine-tuning.
    *   Provides *interpretability*; you can see the model's "thinking" and identify where it goes wrong.
    *   Improves *robustness* across different model versions.
*   *Disadvantage:* It consumes more tokens (making it slower and more expensive) because the output includes the reasoning, not just the final answer.
*   *Variations:* It can be used in *zero-shot* ("think step by step") or *few-shot* (providing an example of a solved problem with its reasoning steps).

---

### [ *Summary: Prompt Engineering (Pages 31-40)*](https://drive.google.com/file/u/0/d/1AbaBYbEa_EbPelsT40-vj64L-2IwUJHy/view)

## *1. Self-Consistency*
*   This technique is an enhancement to Chain of Thought (CoT) designed to overcome the limitation of "greedy decoding" (always taking the most probable next token), which can sometimes lead to incorrect reasoning paths.
*   *How it works:*
    1.  *Generate Diverse Paths:* The same CoT prompt is sent to the LLM *multiple times* with a *high temperature* setting. This encourages the model to produce many different reasoning paths for the same problem.
    2.  *Extract Answers:* The final answer is extracted from each of these generated responses.
    3.  *Majority Vote:* The most frequently occurring answer among all the responses is selected as the final output.
*   *Why it works:* It acts like a committee, where the most consistent answer across different "opinions" (reasoning paths) is likely to be the correct one. It provides a pseudo-probability of an answer's correctness.
*   *Trade-off:* It is computationally *very expensive* (high cost and latency) because it requires generating multiple long responses.
*   *Example:* The document shows a prompt to classify a sarcastic security vulnerability email as "IMPORTANT" or "NOT IMPORTANT." When run multiple times, the model outputs both classifications. Self-consistency would take the most common result ("IMPORTANT") as the final answer, making the overall response more reliable.

## *2. Tree of Thoughts (ToT)*
*   This is a further generalization of CoT. Instead of following a single linear chain of reasoning (CoT) or multiple independent chains (Self-Consistency), ToT allows an LLM to *explore multiple reasoning paths simultaneously* in a tree-like structure.
*   *How it works:* The model maintains a "tree of thoughts," where each "thought" is an intermediate step. The model can branch out from any node to explore different reasoning possibilities, and even backtrack if a path seems fruitless.
*   *Use Case:* It is particularly well-suited for complex tasks that require exploration, strategic lookahead, or backtracking, such as coding or complex puzzle-solving.

## *3. ReAct (Reason & Act)*
*   ReAct is a paradigm that synergizes *Reasoning* and *Acting* to solve complex tasks that require information beyond the model's internal knowledge.
*   *How it works:* It puts the LLM into a thought-action loop:
    1.  *Reason:* The model thinks about what it needs to do next to solve the problem.
    2.  *Act:* It performs an action, such as using a tool (e.g., a Google Search API, a code interpreter, or a calculator).
    3.  *Observe:* It sees the result of that action (e.g., the search results).
    This loop repeats until the model has enough information to arrive at a final answer.
*   *Why it's powerful:* It mimics human problem-solving. We also reason and then take actions (like looking something up) to gather information.
*   *Example:* The document shows code where an LLM is asked, "How many kids do the band members of Metallica have?" The ReAct agent:
    *   *Reasons* that it needs to search for each band member.
    *   *Acts* by using a search API to find each member's number of children.
    *   *Observes* the results, adds them up, and finally outputs the correct total.

## *4. Automatic Prompt Engineering (APE)*
*   This is a meta-technique: *using an LLM to generate and optimize prompts* for a specific task, reducing the need for manual human effort.
*   *The Process:*
    1.  *Instruction Generation:* Prompt a model to generate many variations of an instruction for a task (e.g., "Generate 10 different ways a customer might order a t-shirt").
    2.  *Evaluation:* Score all generated instruction candidates using a metric (e.g., BLEU, ROUGE).
    3.  *Selection:* Select the candidate with the highest score. This becomes your final, optimized prompt.
*   This method can help discover highly effective, human-like prompts that might be non-intuitive for a human to write.

---

### [ *Summary: Prompt Engineering (Pages 41-50)*](https://drive.google.com/file/u/0/d/1AbaBYbEa_EbPelsT40-vj64L-2IwUJHy/view)

## *1. Code Prompting*
This section focuses on using LLMs like Gemini for programming-related tasks, emphasizing that they are powerful assistants but *must be supervised by a developer.*

## *2. Prompts for Writing Code*
*   LLMs can generate code snippets in any programming language, significantly speeding up development for common tasks.
*   *Example:* A prompt asks Gemini to "Write a Bash script to rename all files in a folder by prepending 'draft_' to the filename."
*   *Crucial Warning:* The generated code must always be *read, reviewed, and tested* before use. LLMs can hallucinate, repeat errors from their training data, or write insecure code.

## *3. Prompts for Explaining Code*
*   LLMs are excellent for deciphering unfamiliar or complex code, acting as an on-demand code reviewer and teacher.
*   *Example:* Provide a code snippet (like the generated Bash script) and ask the model to "Explain what this code does step by step."
*   The model will break down the code logically, explaining the purpose of each segment, variable, and function.

## *4. Prompts for Translating Code*
*   Models can help port code from one programming language to another, which is useful for modernizing scripts or moving logic between environments.
*   *Example:* The document shows the successful translation of the file-renaming script from *Bash to Python*.
*   *Important Note:* When prompting for code in tools like Vertex AI Studio, use the *'Markdown'* option to ensure the output preserves critical formatting like indentation, which is essential for languages like Python.

## *5. Prompts for Debugging and Reviewing Code*
*   This is one of the most practical uses for LLMs in development. You can provide a code snippet and an error message, and the model will act as a debugging partner.
*   *How it works:*
    1.  *Identify the Error:* The model parses the error message to find the root cause (e.g., NameError: name 'tollpperCase' is not defined).
    2.  *Provide the Fix:* It suggests the correct syntax (e.g., use prefix.upper() instead of the non-existent tollpperCase() function).
    3.  *Suggest Improvements:* Often, the model goes beyond the immediate bug and suggests best practices for making the code more robust (e.g., handling file extensions, using try-except blocks for error handling, etc.).
*   *Example:* The document shows a broken Python script. The model not only fixes the immediate bug but also suggests better ways to handle filenames and errors, providing a full improved code snippet.

## *6. Multimodal Prompting (Briefly)*
*   The document notes that while all the above uses a text-based LLM, *multimodal prompting* is a separate concept. It involves using multiple input formats (like text + image + audio) to guide a model, depending on the model's capabilities.

---

### [ *Summary: Prompt Engineering | Best Practices (Pages 51-60)*](https://drive.google.com/file/u/0/d/1AbaBYbEa_EbPelsT40-vj64L-2IwUJHy/view)

This section transitions from techniques to actionable best practices for becoming a proficient prompt engineer.

## *1. Provide Examples*
*   *The #1 best practice:* Use *few-shot prompting*. Providing examples is the most effective way to teach the model the desired output format, style, and tone.
*   It acts as a reference point, dramatically improving the accuracy and relevance of the response.

## *2. Design with Simplicity*
*   Prompts should be *concise, clear, and easy to understand*. If a prompt is confusing to you, it will likely confuse the model.
*   Avoid complex language and unnecessary information.
*   *Use strong, imperative verbs* to clearly state the action you want:
    *   Examples: Analyze, Categorize, Classify, Create, Define, Extract, Generate, Identify, Summarize, Translate, Write.

## *3. Be Specific About the Output*
*   Vague instructions lead to generic outputs. Specify the details of what you want.
*   *Do:* "Generate a 3-paragraph blog post about the top 5 video game consoles. Make it informative, engaging, and conversational."
*   *Do Not:* "Generate a blog post about video game consoles."

## *4. Use Instructions Over Constraints*
*   This is a crucial philosophical shift in prompt design:
    *   *Instructions* tell the model *what to do* (e.g., "Only discuss the console, company, and year").
    *   *Constraints* tell the model *what not to do* (e.g., "Do not list video game names").
*   *Why instructions are better:* They are clearer, reduce ambiguity, encourage creativity within boundaries, and avoid conflicts that can arise from a long list of "don'ts."
*   *Use constraints only when necessary* for safety, bias prevention, or strict formatting.

## *5. Control the Max Token Length*
*   You can control output length in two ways:
    1.  *Configuration:* Set the hard tokenLimit parameter.
    2.  *Prompting:* Explicitly request a length in the instruction itself (e.g., "Explain quantum physics in a tweet-length message.").

## *6. Use Variables in Prompts*
*   To make prompts *reusable and dynamic*, use variables for parts that change.
*   This is essential for integrating prompts into applications.
*   *Example:*
    *   *Variable:* {city} = "Amsterdam"
    *   *Prompt:* "You are a travel guide. Tell me a fact about {city}."
*   This saves time and allows for easy testing with different inputs.

## *7. Experiment with Input Formats & Styles*
*   Small changes in phrasing can yield different results. Experiment with:
    *   *Format:* Phrase your goal as a *question, a **statement, or an **instruction*.
    *   *Word Choice:* Try synonyms.
    *   *Style:* Test different tones (formal, humorous, etc.).
*   *Example:* Asking about the Sega Dreamcast as a question, a statement, or an instruction will produce different types of responses.

## *8. For Few-Shot Classification, Mix Up the Classes*
*   When providing examples for a classification task (e.g., positive/negative sentiment), *ensure the order of the labels in your examples is random*.
*   *Why:* If all your examples show "POSITIVE" first, the model may learn to bias towards that label. Mixing them up ensures the model learns the true features of each class.

## *9. Adapt to Model Updates*
*   Models are constantly updated. A prompt that works perfectly today might perform differently tomorrow.
*   *Re-test your prompts* with new model versions and adjust them to leverage new capabilities and data.

## *10. Experiment with Output Formats*
*   For non-creative tasks like data extraction, parsing, or categorization, *ask for structured output* like *JSON* or XML.
*   *Benefits of JSON output:*
    *   *Consistency:* Always the same structure.
    *   *Focus:* Forces the model to extract only the data you want.
    *   *Less Hallucination:* The structure limits off-topic rambling.
    *   *Data Types & Relationships:* JSON can represent numbers, booleans, arrays, and nested objects.
    *   *Easy Integration:* The output is machine-readable and can be directly used by applications.

---

### *Summary: Prompt Engineering | Final Best Practices & Conclusion (Pages 61-68)*

## *1. JSON Repair*
*   *Problem:* While JSON output is excellent, its structured nature makes it *verbose. If the output hits the token limit, it can be **truncated*, resulting in invalid JSON (e.g., missing a closing ] or }).
*   *Solution:* Use libraries like **json-repair** (available on PyPI) to automatically fix malformed or incomplete JSON generated by LLMs, making your application more robust.

## *2. Working with Schemas*
*   *Structured Input:* Just as JSON is great for output, providing *structured input* using a *JSON Schema* dramatically improves results.
*   *How it works:* A schema defines the expected structure, data types, and relationships of your input data. This gives the LLM a clear blueprint, helping it focus on relevant information and reduce misinterpretation.
*   *Example:* For an e-commerce product description task, instead of a free-text product name, provide a structured JSON object with defined fields like name, category, price, features[], and release_date. This ensures the model uses all available context accurately.

## *3. Experiment with Other Engineers*
*   If possible, have *multiple people* write prompts for the same task. Different perspectives and writing styles can lead to a variety of effective solutions, and you can learn from the best-performing attempts.

## *4. Chain of Thought (CoT) Best Practices*
*   *Placement is Key:* For CoT to work, the *final answer must come after the reasoning steps*. The reasoning process changes the model's state, which is necessary to predict the correct answer.
*   *Extract the Answer:* Your application must be able to parse the output and separate the lengthy reasoning from the final answer.
*   *Set Temperature to 0:* Since CoT is used for reasoning tasks where there is typically one correct answer, use deterministic settings (temperature=0) to avoid creative and potentially incorrect variations.

## *5. Document Your Prompt Attempts (CRITICAL)*
*   Prompt engineering is iterative. *Meticulous documentation* is essential for learning and reproducibility.
*   *What to track:* Use a table (like the one below) to log every attempt. Key fields include:
    *   Prompt name, goal, and version.
    *   Model name and version.
    *   *All configuration settings* (Temperature, Token Limit, Top-K, Top-P).
    *   The exact prompt text.
    *   The generated output.
    *   Result evaluation (OK/NOT OK).
    *   Feedback and learnings.
*   *Pro Tip:* Use Vertex AI Studio to save prompts and link them to your documentation. This creates a reproducible history you can revisit and re-test, especially after model updates.

| Name | Goal | Model | Temp | Token Limit | Top-K | Top-P | Prompt | Output |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| prompt_name_v1 | One-sentence goal | gemini-pro | 0.1 | 1024 | 40 | 0.8 | Full prompt text | Full output |

## *6. Summary & Techniques Review*
The whitepaper concludes by summarizing the vast array of techniques covered, which provide a toolkit for almost any task:
*   *Basic:* Zero-Shot, One-Shot, Few-Shot
*   *Framing:* System, Role, Contextual Prompting
*   *Advanced Reasoning:* Step-Back, Chain of Thought (CoT), Self-Consistency, Tree of Thoughts (ToT)
*   *Action & Automation:* ReAct, Automatic Prompt Engineering (APE)
*   *Code:* Writing, Explaining, Translating, Debugging

## *7. Key Takeaway*
Prompt engineering is an *iterative process of crafting, testing, analyzing, and refining. The most successful practitioners are those who **document their work thoroughly* and systematically apply these best practices and techniques.

---

```mermaid
flowchart TD
    A[Prompt Engineering Journey] --> B[Goal: Get a Good Response]
    B --> Foundation
    B --> Framing
    B --> Reasoning
    B --> Advanced
    subgraph Foundation[Foundation Techniques]
        direction LR
        F1[Zero-Shot<br>Just ask]
        F2[One-Shot<br>1 Example]
        F3[Few-Shot<br>Many Examples]
    end
    subgraph Framing[Framing Techniques]
        direction LR
        Fr1[System Prompt<br>The Task & Rules]
        Fr2[Role Prompt<br>Who You Are]
        Fr3[Context Prompt<br>Background Info]
    end
    subgraph Reasoning[Reasoning Techniques]
        direction LR
        R1[Chain of Thought<br>Think Step-by-Step]
        R2[Self-Consistency<br>Many Votes, 1 Answer]
        R3[Tree of Thoughts<br>Explore Many Paths]
    end
    subgraph Advanced[Advanced Techniques]
        direction LR
        A1[ReAct<br>Reason + Act<br>Use Tools]
        A2[APE<br>AI Writes Prompts]
    end
    Foundation --> C[Output]
    Framing --> C
    Reasoning --> C
    Advanced --> C
    C --> D[Best Practices]
    D --> E[Use Examples]
    D --> F[Be Specific]
    D --> G[Use JSON]
    D --> H[Document Everything!]
```
---
### The "Get Me Biryani" Story (A Pakistani Memory Trigger)

Imagine you're teaching someone how to get you Biryani. The evolution of your request mirrors prompt engineering perfectly:

1.  **Zero-Shot:** "Get Biryani." *(Simple, but might get you anything—maybe a plate of plain rice or even pulao!)*

2.  **One-Shot:** "Get Biryani. **Like that time you got me that delicious Beef Biryani from Student Biryani.**" *(Better! Now they have one specific example to follow.)*

3.  **Few-Shot:** "Get Biryani.
    *   **Example 1:** A plate of **Beef Biryani** with extra raita.
    *   **Example 2:** A half portion of **Chicken Biryani** with a boiled egg.
    *   **Example 3:** **Sindhi Biryani** with aloo and chaney." *(Now they see the* pattern *of what a proper Biryani order looks like.)*

4.  **System Prompt:** "**Your only task is to get Biryani.** Only get it from a reputable place, and make sure it's hot." *(You set the* overarching rules *and constraints.)*

5.  **Role Prompt:** "**You are a food critic for a famous magazine.** Get me Biryani and describe it." *(They now think with the* expertise *and perspective of a critic, focusing on aroma, taste, and presentation.)*

6.  **Context Prompt:** "**I have guests from abroad who have never tried Pakistani food.** Get me a Biryani that will amaze them." *(They understand the* "why" *and the specific situation, so they'll choose a classic, authentic version.)*

7.  **Chain of Thought (CoT):** "To get the perfect Biryani:
    1.  Check if there's enough money in my wallet.
    2.  Go to the best Biryani spot in town.
    3.  Order a **Family Pack of Chicken Biryani** with extra salan, raita, and kachumbar.
    4.  Ensure they include mint and lemon slices.
    5.  Bring it back quickly so it's still hot.
    Based on these steps, get me Biryani." *(You force them to* think step-by-step *to avoid mistakes.)*

8.  **ReAct (Reason + Act):** They **Reason**: "I need to get the best Biryani. I don't know which place is best today." They **Act**: They **use a tool**—they check Google Maps for reviews or **call a friend** to ask for the best recommendation. They then proceed. *(They interact with the world to gather information before acting.)*

---

### The Key Settings (The "How" of the Biryani Trip):

*   **Temperature:** How creative should they be with the order?
    *   **`Temperature = 0`:** "Get the exact same **Family Pack from Student Biryani** that we got last Eid." (Deterministic, no surprises)
    *   **`Temperature = 1`:** "Surprise me! Try a new place and get a Biryani you think I'll like." (Creative, unpredictable)

*   **Max Tokens:** How much can they describe?
    *   **`Max Tokens = 5`:** "Done." (short)
    *   **`Max Tokens = 100`:** "I got you the most amazing Biryani! The aroma of basmati rice and spices filled the car. The chicken was perfectly tender, and the potatoes were soaked in flavour..." (long, detailed)
---
### The Golden Rules (Best Practices Chit)

| Do This | Not This | Why |
| :--- | :--- | :--- |
| *"Write a 3-paragraph blog post about X."* | "Write about X." | *Specificity* gives you better, more controlled output. |
| *"List the main points."* | "Don't write a long essay." | *Instructions* (do) are clearer than *Constraints* (don't). |
| **Use {variable} names** | Rewrite the whole prompt every time. | *Variables* make prompts reusable and easy to test. |
| **Ask for JSON output** | Let it write free-form text. | *JSON* gives you structured data, less junk, no hallucinations. |
| *DOCUMENT EVERY ATTEMPT!* | Assume you'll remember what worked. | You *won't* remember. Documentation is your most important tool. |
