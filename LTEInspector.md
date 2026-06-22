# [LTEInspector: A Systematic Approach for Adversarial Testing of LTE Protocol Implementations](https://www.ndss-symposium.org/wp-content/uploads/2018/02/ndss2018_02A-3_Hussain_paper.pdf)

**Citation:**

Hussain, S. R., Mehnaz, S., Bertino, E., & Chowdhury, O. (2018). *LTEInspector: A Systematic Approach for Adversarial Testing of LTE Protocol Implementations*. Proceedings of the Network and Distributed System Security Symposium (NDSS 2018). https://doi.org/10.14722/ndss.2018.23161

---

In this research paper, the authors used formal methods to:

1. Evaluate the ability of their framework to rediscover previously known LTE vulnerabilities (9 attacks).
2. Discover new vulnerabilities in LTE (10 attacks).

First, they modeled the LTE **attach**, **paging**, and **detach** procedures as **Finite State Machines (FSMs)** based on the 3GPP specifications.

Next, they used **NuSMV** to identify protocol execution traces that violate security properties. Once such a trace (logical flow) was discovered, **ProVerif** was invoked lazily to determine whether the attack remained feasible when LTE's cryptographic mechanisms, authentication procedures, and key-exchange protocols were taken into account.

If the attack trace was still feasible under the cryptographic model, it was classified as a vulnerability.

Using this methodology, the framework successfully rediscovered **9 previously known LTE attacks** and identified **10 new attacks**.

Finally, the authors experimentally validated **8 of the 10 newly discovered attacks** on a real LTE testbed, demonstrating that they were practical and exploitable in LTE networks.
