<div class="focus-tags"><span>Artificial Intelligence</span><span>Operations Research</span><span>Retail Decision Making</span></div>

My research combines **AI and operations research for retail decision making**. I study how a retailer should set prices, choose its assortment, and manage inventory when data are limited, and how large language models can write optimization models that are reliable enough to use. Both lines are developed with, and tested at, Wenzhou Buyi Pharmacy Chain.

- **Retail operations: pricing, assortment, and inventory.** Most products in a large assortment have never had a price change, so their demand curves cannot be estimated. I study how a retailer should learn demand when competitors can see its online prices but not its in-store prices, how to set store-level prices from sales recorded under a uniform price, and how to reprice a large assortment without demand curves. I also study which products a chain should keep or delist in a long-tail assortment, and how inventory policies can be executed with cost guarantees. A store-level repricing field experiment is scheduled to begin in March 2027.
- **Large language models for optimization.** Language models can now write the optimization models behind such decisions, but their errors are hard to see. I develop methods that verify these models through their behavior (ReLoop), certify them without labeled answers (AdmitOR), and test whether language models can identify which constraints a Dantzig-Wolfe reformulation should group together (JointDW).

The two lines meet in practice. At Buyi, I built an agent for long-tail assortment decisions that staff review and correct every quarter, and the verification method from ReLoop is how Thrice AI accepts the decision systems it delivers to clients.

Earlier work in deep learning and evolutionary computation is listed on [Google Scholar](https://scholar.google.com/citations?user=swfyyjkAAAAJ&hl=en).
