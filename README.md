# Sovereign Procurement

**Live: https://sjgant80-hub.github.io/sovereign-procurement/**

Load each supplier's tender. Every question on provenance, deployment and evaluation comes back quoted to page and line, refused, or sent to a person.

Built by [Sovereign Foundry](https://sjgant80-hub.github.io/sovereign-foundry/) from [spec.json](spec.json). The same spec gives the same page, byte for byte.

## Use it

1. Name each supplier and load their tender and annexes.
2. Check: every question is evidenced, refused or sent to a person.
3. Read the quoted lines and sign each answer.
4. Export the evidence packs, the questions to ask and the assessment summary.

Open `index.html` from disk or serve the folder from any static host. Nothing is uploaded.

Under "Ask the files, and keep what you proved", type a question and get the line that answers it, or the nearest lines to choose from. Press Save or Keep and the lines are kept in your browser, one record for each supplier, to look up later. Each is read back from its page first.

## What the gate proved at build time

- The spec is complete: 38 of 38
- Quoted word for word: 60 of 60
- The proof battery: 1170 of 1170
- Every evidence word proven: 97 of 97
- Planted bugs in the decision code: 118 of 118
- Hostile input: 340 of 340
- Cube bytes equal their pins: 39 of 39
- The house ship gate: 11 of 11

Reworded evidence: 0 of 20 lines found. A missed line is a refusal, never a pass.

## Obligations

- **The system and its version** (P1): The supplier names the system, its intended purpose and the version offered. [AI Act, Annex IV(1)(a)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **What the model was trained on** (P2): The supplier describes the content used to train the model behind the service. [AI Act, Article 53(1)(d)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **Copyright and rights reserved** (P3): The supplier has a policy for copyright, including rights holders who opt out. [AI Act, Article 53(1)(c)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **Model documentation** (P4): The supplier provides technical documentation for the model, including how it was tested. [AI Act, Article 53(1)(a)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **AI used to write the bid** (P5): The supplier states whether AI tools helped write the tender. [PPN 017, Annex B](https://www.gov.uk/government/publications/ppn-017-improving-transparency-of-ai-use-in-procurement/ppn-017-improving-transparency-of-ai-use-in-procurement-html)
- **Your data is not training data** (P6): The buyer's information is not used to train the supplier's AI. [PPN 017, paragraph on controls](https://www.gov.uk/government/publications/ppn-017-improving-transparency-of-ai-use-in-procurement/ppn-017-improving-transparency-of-ai-use-in-procurement-html)
- **Who else processes the data** (P7): Sub-processors are listed and need the buyer's written authorisation. [UK GDPR, Article 28(2)](https://www.legislation.gov.uk/eur/2016/679/article/28)
- **Where the data lives** (D1): The supplier states the countries where data is stored, processed and managed. [NCSC cloud principle 2.1](https://www.ncsc.gov.uk/collection/cloud/the-cloud-security-principles/principle-2-asset-protection-and-resilience)
- **Transfers abroad** (D2): Any transfer of personal data outside the UK has a lawful basis the buyer can see. [UK GDPR, Article 44A(1)](https://www.legislation.gov.uk/eur/2016/679/article/44A)
- **Runs where you choose** (D3): The service can run on the buyer's own infrastructure, on-premises or offline. [AI procurement guidelines, hosting arrangements](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **How you leave** (D4): There is an exit plan: the buyer can switch provider or bring the service in house with its data. [Data Act, Article 23](https://eur-lex.europa.eu/eli/reg/2023/2854/oj)
- **Open standards, no lock-in** (D5): Open standards and formats are used so another supplier could continue the work. [AI procurement guidelines, avoiding vendor lock-in](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **Cyber Essentials** (D6): The supplier holds Cyber Essentials, or shows equivalent controls. [PPN 014, paragraph 15](https://www.gov.uk/government/publications/ppn-014-cyber-essentials-scheme/ppn-014-cyber-essentials-scheme-html)
- **Encryption** (D7): Personal data is encrypted. [UK GDPR, Article 32(1)(a)](https://www.legislation.gov.uk/eur/2016/679/article/32)
- **Only on your instructions** (D8): Personal data is processed only on the buyer's documented instructions. [UK GDPR, Article 28(3)(a)](https://www.legislation.gov.uk/eur/2016/679/article/28)
- **Delete or return at the end** (D9): At the end, personal data is deleted or returned, as the buyer chooses. [UK GDPR, Article 28(3)(g)](https://www.legislation.gov.uk/eur/2016/679/article/28)
- **You may audit** (D10): The buyer, or an auditor it appoints, may audit and inspect. [UK GDPR, Article 28(3)(h)](https://www.legislation.gov.uk/eur/2016/679/article/28)
- **Help with your impact assessment** (D11): The supplier helps with the buyer's data protection impact assessment. [UK GDPR, Article 28(3)(f)](https://www.legislation.gov.uk/eur/2016/679/article/28)
- **Accuracy, with its metrics** (E1): The supplier states how accurate the system is and the metrics used to measure it. [AI Act, Article 13(3)(b)(ii)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **Results you can score** (E2): Results are given that can be measured against the award criteria. [Procurement Act 2023, section 23(2)(b)](https://www.legislation.gov.uk/ukpga/2023/54/section/23)
- **Tested before it is accepted** (E3): The system is tested under a range of conditions against agreed acceptance criteria. [AI procurement guidelines, robust practices](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **Repeatable results** (E4): The same input gives a result that can be reproduced and checked later. [AI procurement guidelines, robust practices](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **Bias examined** (E5): Possible bias in the data and outputs has been examined and addressed. [AI Act, Article 10(2)(f)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **Explainable answers** (E6): Outputs can be explained to the people who rely on them. [AI procurement guidelines, avoiding black box algorithms](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **People stay in charge** (E7): People can oversee the system and overrule it. [AI Act, Article 14(1)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **A record of what it did** (E8): The system records events automatically so its behaviour can be traced. [AI Act, Article 12(1)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- **Tested over its life** (E9): Performance is checked throughout the contract, not only at award. [AI procurement guidelines, lifespan testing](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **Independent audit** (E10): The algorithms can be, or have been, audited by someone independent. [AI procurement guidelines, independent audits](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **Your people can run it** (E11): Knowledge transfer and training are part of the offer. [AI procurement guidelines, knowledge transfer](https://www.gov.uk/government/publications/guidelines-for-ai-procurement/guidelines-for-ai-procurement)
- **Equality impact** (E12): The supplier gives what the buyer needs to assess the effect on equality. [Equality Act 2010, section 149(1)](https://www.legislation.gov.uk/ukpga/2010/15/section/149)

## Credits

Powered by the Konomi architecture, created by Thomas Frumkin.

DSI (Distributed Synthetic Intelligence) and GEP by Gary W. Floyd, Lumiea Systems Research Division — ThunderStruck Service LLC.

MIT. Publisher: AI Native Solutions.
