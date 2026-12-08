# Ex.No.4 - EXP 4: Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, Active Prompting

## DATE: 27/11/2026

## REGISTER NUMBER: 212223045003

## Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics):
* Zero-shot Prompting
* Few-shot Prompting
* Chain of Thought
* Persona Pattern
* Reverse Prompting
* Graph Prompting
* Active Prompting

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.
---

## Procedure:

### 1. Define the Scenario and Use Case:
* **Scenario:** An online retail store wants to improve customer experience, reduce cart abandonment, and automate customer support using Generative AI. The system will assist shoppers in finding products, resolving order queries, and handling returns efficiently.
* **Target Audience:** Online shoppers, e-commerce store managers, and customer support teams.
* **Main Objectives:**
  * Increase conversion rates by providing personalized product recommendations.
  * Reduce customer support response time by 50%.
  * Automate order tracking, refund eligibility checks, and FAQ handling.
  * Minimize cart abandonment through proactive assistance.

---

### 2. Prompt Generation for Different Prompt Patterns:

#### A. Zero-shot Prompting
* **Prompt:**
  > "Suggest 3 budget-friendly wireless earbuds under ₹3,000 for daily gym workouts and list one key feature for each."
* **Sample Output (AI Tool 1 - ChatGPT / AI Tool 2 - Gemini):**
  1. **boAt Airdopes 141:** IPX4 sweat resistance with 42-hour playback.
  2. **Realme Buds T300:** 30dB Active Noise Cancellation and snug ear-tip fit.
  3. **OnePlus Nord Buds 2r:** Dual mics for clear calls and IP55 water/sweat resistance.

#### B. Few-shot Prompting
* **Prompt:**
  > "Classify the e-commerce customer review sentiment and tag the issue category based on the examples below:
  > 
  > Review: 'The dress fits perfectly and arrived a day early!'
  > Sentiment: Positive | Category: Delivery & Sizing
  > 
  > Review: 'The zipper broke on the first day of use.'
  > Sentiment: Negative | Category: Product Quality
  > 
  > Review: 'The shoes are comfortable, though the box was slightly damaged.'
  > Sentiment: Neutral | Category: Packaging"
* **Sample Output:**
  > Sentiment: Neutral | Category: Packaging

#### C. Chain of Thought (CoT) Prompting
* **Prompt:**
  > "A customer bought a jacket for ₹4,000 using a 20% discount coupon. Later, they returned it, and the store deducts a ₹150 return shipping fee on discounted items. Calculate the exact refund amount step by step."
* **Sample Output:**
  > * **Step 1:** Original price of the jacket = ₹4,000.
  > * **Step 2:** Calculate 20% discount = 20% of ₹4,000 = ₹800.
  > * **Step 3:** Amount paid by customer = ₹4,000 - ₹800 = ₹3,200.
  > * **Step 4:** Deduct return shipping fee = ₹3,200 - ₹150 = ₹3,050.
  > * **Final Refund Amount:** ₹3,050.

#### D. Persona Pattern
* **Prompt:**
  > "Act as a senior E-Commerce Conversion Rate Optimization (CRO) specialist. A fashion website has a 72% cart abandonment rate on mobile devices. Give 3 actionable fixes to reduce this drop-off."
* **Sample Output:**
  > 1. **Enable Guest Checkout:** Remove mandatory account creation before payment.
  > 2. **Add One-Tap UPI/Wallet Payments:** Minimize typing card details on small screens.
  > 3. **Show Total Cost Upfront:** Display shipping fees and taxes on the product page to avoid checkout surprises.

#### E. Reverse Prompting
* **Prompt:**
  > "I want to generate high-converting product descriptions for eco-friendly skincare products on my e-commerce store. Ask me 5 essential questions first so you can write the best possible description."
* **Sample Output:**
  > 1. Who is your target demographic (age group, skin type)?
  > 2. What are the top 3 hero ingredients in the product?
  > 3. What specific skin problem does this product solve?
  > 4. What brand tone do you prefer (clinical, luxurious, playful, or minimalist)?
  > 5. Are there any certifications (vegan, cruelty-free, dermatologist-tested) to highlight?

#### F. Graph Prompting
* **Prompt:**
  > "Represent the relationships between the following e-commerce entities as a structured knowledge graph (Node -> Relationship -> Node) to build a recommendation engine:
  > Entities: Customer (Riya), Product (Running Shoes), Category (Footwear), Brand (Nike), Accessory (Ankle Socks), Review (5-Star)."
* **Sample Output:**
  > * `(Customer: Riya)` --[PURCHASED]--> `(Product: Running Shoes)`
  > * `(Product: Running Shoes)` --[BELONGS_TO]--> `(Category: Footwear)`
  > * `(Product: Running Shoes)` --[MANUFACTURED_BY]--> `(Brand: Nike)`
  > * `(Product: Running Shoes)` --[FREQUENTLY_BOUGHT_WITH]--> `(Accessory: Ankle Socks)`
  > * `(Customer: Riya)` --[WROTE]--> `(Review: 5-Star)` --[FOR]--> `(Product: Running Shoes)`

#### G. Active Prompting
* **Prompt:**
  > "Here are 3 ambiguous customer support queries from an e-commerce store:
  > 1. 'It doesn't work.'
  > 2. 'Where is my stuff?'
  > 3. 'I want my money back.'
  > Identify which query has the highest uncertainty for an automated bot, explain why, and provide the ideal clarifying response."
* **Sample Output:**
  > * **Highest Uncertainty Query:** "It doesn't work."
  > * **Reason:** Lacks product context, order ID, and whether the issue is a defect, setup error, or website bug.
  > * **Clarifying Response:** "I'd be happy to help resolve this. Could you please share your Order ID and let me know which item is having the issue?"

---

## Conclusion:
In this experiment, seven distinct prompt engineering patterns—Zero-shot, Few-shot, Chain of Thought, Persona, Reverse, Graph, and Active Prompting—were successfully designed and applied to an E-Commerce Customer Support and Product Recommendation System. Through this implementation, it was observed that structured techniques such as Few-shot and Chain of Thought significantly improve response accuracy, logical step-by-step reasoning, and output formatting compared to basic Zero-shot prompts. Furthermore, advanced patterns like Persona, Reverse, Graph, and Active Prompting effectively handle specialized e-commerce requirements, including conversion optimization, interactive requirement gathering, product relationship mapping, and resolving ambiguous customer queries. Overall, the experiment demonstrates that choosing the appropriate prompt pattern directly enhances the reliability and usefulness of Generative AI in automated e-commerce workflows.

## Result:
The various types of prompts for the E-Commerce use case were designed and compared across different AI tools successfully.
