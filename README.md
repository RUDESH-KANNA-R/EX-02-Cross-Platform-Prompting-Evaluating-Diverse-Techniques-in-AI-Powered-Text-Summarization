[# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm
1. Basic Prompt
Summarize the following 500-word article on "The Basics of Blockchain Technology"

OUTPUT:
A blockchain is a distributed digital ledger that stores records across many networked computers, making past entries resistant to unauthorized modification. Blocks group transaction details together and connect chronologically through cryptographic hashes referencing the prior block. Instead of depending on a centralized intermediary, nodes validate new entries using consensus protocols such as Proof of Work or Proof of Stake. Beyond digital currencies like Bitcoin, organizations apply blockchain to supply chain traceability, healthcare data management, and smart contracts.


2. Role Prompt
Act as a Computer Science university professor who specializes in simplifying emerging technologies for undergraduate students. Summarize the following 500-word article on "The Basics of Blockchain Technology"

OUTPUT:
Imagine a digital logbook duplicated across thousands of computers around the globe rather than locked inside one company's vault. Each new batch of transactions is packed into a "block," time-stamped, and chained to the prior block with a cryptographic code—like a tamper-evident seal. Because many machines keep matching copies and must agree before appending new data, nobody can quietly rewrite history behind closed doors. First introduced to power digital money like Bitcoin without banks, this shared ledger model is now applied to tracking shipments, safeguarding health records, and executing automatic agreements called smart contracts.


3. Context Prompt
Act as a Computer Science university professor who specializes in simplifying emerging technologies. You are creating study notes for an educational platform used by first- and second-year undergraduate students who have no prior background in cryptography or distributed systems. Summarize the following 500-word article on "The Basics of Blockchain Technology" so they can quickly grasp why it matters and how it works

OUTPUT:
If you have never studied distributed systems or cryptography, start by picturing a shared record book kept in sync across many computers instead of sitting on one central server. Transactions are collected into blocks and tied in order using cryptographic hashes—special codes that change immediately if someone alters the underlying information. Computers in the network follow a shared agreement method called consensus to check and approve new blocks before locking them in. That combination of shared copies and verification rules makes blockchain valuable beyond cryptocurrency, supporting supply chain tracking, health data security, and self-running smart contracts.


4. Constraint Prompt
Act as a Computer Science university professor who specializes in simplifying emerging technologies. You are creating study notes for an educational platform used by first- and second-year undergraduate students with no prior background in cryptography or distributed systems. Summarize the following 500-word article on "The Basics of Blockchain Technology" under these rules: Keep the total summary between 120 and 150 words. Rely strictly on facts stated in the article without adding external concepts.Replace technical jargon with plain language, or define any essential term in parentheses.

OUTPUT:
A blockchain is a shared digital record book stored across a network of computers instead of managed by one central authority. Groups of transactions are placed into blocks and linked in order using a hash (a unique digital code calculated from a block's contents). Changing earlier information alters the hash and breaks the link, making tampering obvious across the network. Participating computers verify new blocks together through consensus (a shared rule for agreeing on valid updates). Alongside powering cryptocurrencies, blockchain supports tracking items in supply chains, protecting records, and running automated agreements without a middleman.


5. Output Format Prompt
Act as a Computer Science university professor who specializes in simplifying emerging technologies. You are creating study notes for an educational platform used by first- and second-year undergraduate students with no prior background in cryptography or distributed systems. Summarize the following 500-word article on "The Basics of Blockchain Technology" under these rules: Keep the total summary between 120 and 150 words. Rely strictly on facts stated in the article without adding external concepts. Replace technical jargon with plain language, or define any essential term in parentheses. Avoid introductory filler like "Here is a summary." Format the response using this exact structure: Core Idea: One-sentence takeaway (max 25 words). Key Mechanisms: 3 bullet points explaining how the technology works. Real-World Significance: 1 short sentence on why it is useful. Key Terms: 2–3 essential terms from the text with one-line definitions.

OUTPUT:
Core Idea: Blockchain is a shared, tamper-evident digital ledger maintained across a computer network without a central authority.

* Key Mechanisms:
* Transactions are grouped into blocks and connected in sequence using cryptographic hashes (unique digital codes).
* Multiple computers in the network store identical ledger copies, reducing single-point control.
* Network participants verify new blocks together using consensus rules before adding them permanently.


* Real-World Significance: Beyond cryptocurrencies, it supports supply chain tracking, record protection, and automated smart contracts without intermediaries.
* Key Terms:
* Hash: A unique digital code that links blocks in order and flags unauthorized changes.
* Consensus: The shared rule network computers use to agree on valid new blocks.
* Smart Contract: A digital agreement that executes automatically when its conditions are met.

## Result
All five structured prompting strategies were applied and assessed across multiple generative AI systems for summarizing the 500-word article on Blockchain technology, producing the following comparative performance results:

| Prompt Type | Accuracy | Coherence | Simplicity | Speed | User Experience |
| --- | --- | --- | --- | --- | --- |
| **1. Basic** | High | Medium | Medium | Very Fast | Moderate |
| **2. Role** | High | High | High | Fast | Good |
| **3. Context** | High | Very High | Very High | Fast | Good |
| **4. Constraint** | Very High | High | Very High | Medium | Very Good |
| **5. Output Format** | Very High | Very High | Very High | Medium | Excellent |

Accordingly, the evaluation was completed with consistent findings, confirming that iteratively combining persona, audience context, strict boundaries, and a defined layout generates the clearest, most reliable, and easiest-to-study summary for undergraduate students while maintaining practical response speed.


](https://github.com/RUDESH-KANNA-R/PROMPT-ENGINEERING.git)
