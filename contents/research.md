<div class="focus-tags"><span>Reliable AI-Driven Decisions</span><span>Retail Pricing &amp; Demand Learning</span><span>Reliable LLMs for Optimization</span></div>

My research is on **reliable AI-driven decision making for retail operations**: how a retailer can make pricing and assortment decisions with limited demand data, and how decision tools built with AI can be checked before they are used. I work on two lines that support each other, and test both at Wenzhou Buyi Pharmacy Chain.

- **Retail pricing and demand learning.** Most products in a large assortment have never had a price change, so their demand curves cannot be estimated. I study how a retailer should learn demand when competitors can see its online prices but not its in-store prices, how to set store-level prices from sales recorded under a uniform price, and how to reprice a large assortment without demand curves. A store-level field experiment is scheduled to begin in March 2027.
- **Reliable LLMs for optimization modeling.** Language models can now write the optimization models behind such decisions, but their errors are hard to see. I develop methods that verify these models through their behavior (ReLoop), certify them without labeled answers (AdmitOR), and test whether language models can identify which constraints a Dantzig-Wolfe reformulation should group together (JointDW).

The two lines meet in practice. At Buyi, I built an agent for long-tail assortment decisions that staff review and correct every quarter, and the verification method from ReLoop is how Thrice AI accepts the decision systems it delivers to clients.

Earlier work in deep learning and evolutionary computation is listed on [Google Scholar](https://scholar.google.com/citations?user=swfyyjkAAAAJ&hl=en).
