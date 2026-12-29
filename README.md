# PROTOCOL ENGINEERING GUIDE FOR SOLANA DEFI SOFTWARE. ESCROW PROGRAM.

### Problem
How can two people **swap tokens or digital assets without trusting each other**, or paying a middleman and still maintain confidence in the process?  
### Solution
We can build a DeFi system that facilitates the whole process, acting as the medium through which the operation is executed. Here, the program takes one 
asset under custody until the conditions of the swap are met from both sides, from which the operation is completed. If either sides fail to meet any of the conditions mid way, the operation is reverted, and token flow is rolled back from that point.

## Software Design & Architecture.
This is the core system design for the escrow program which aims to solve the trust issues between two people who want to swap tokens without paying a middleman. 
It is structured as an independent system with settlement rules it enforces independently, free from any influence from either sides, that is, participating parties or a third party. 
The design diagram provides a clear visual diagram of the end to end operational flow, showing how the system works and is structure to demonstrate the flow from when someone requests to swap an asset, when the program puts it under its custody, the other party pays agreed token amounts, the program checks the transaction and finally releases the assets to the new owner.

## System's engineering requirements.
- *Programming Language*: This system is built with **rust programming language**, a safe, highly performant programming language that offers low operational budget due to low memory footprint.
- *Blockchain Network*: The system is designed for **Solana blockchain**. Solana is one of the fastest blockchain networks primarily developed in rust, supporting on chain programs developed in rust, the system's language choice. The system will be an onchain program developed in rust. Solana also offers very low fees which is attractive.
- *Technologies*: The system is to be built with **pinocchio library** for solana programs, and **LiteSVM** for tests. This design is for maximum performance, and optimization for Compute Units(CUs) to lower operational budgets. Formal verification is achieved by **kani proofs**, where the system's invariants are maintained to provide a solid stater framework for the system's security.  

## The protocol's proof of concept(POC) requirements.
- The protocol shall allow a user to **create an offer**. This user is the maker of the deal.
- The protocol shall allow the maker to **specify terms of the offer** in a PDA. i.e Assets they are willing to give up and what they expect in return.
- The protocol shall **have a vault, scoped per user(the maker)**, controlled through a PDA(the offer PDA), which will be the escrow where assets are temporarily stored.
- The protocol shall allow **another user, the taker, to claim the offer** if the requirements are met.
- The protocol shall **reject a claim to an offer** if the requirements are not met.
- The protocol shall allow a maker **cancel an offer**.
- The protocol shall **close down the maker's offer** once the deal is done.

## Operational overview.
This is how two users in a low trust set up swap assets via this without involving a third party.
1. User, the maker, creates and offer, and specifies terms of the offer.
    - Onchain protocol creates a PDA that contains details about the offer and an escrow vault controlled by the program that briefly holds assets on offer.
    - The maker moves tokens or assets they are offering to the escrow vault.
2. Another user, the taker in this case, who wants the asset on offer and can has the required assets of tokens for the swap can select this offer.
    - The taker transfers the token to the maker through this on chain protocol.
    - After the token or asset transfer of the desired amount has been transferred to the maker, the protocol transfers the maker's offer in the escrow vault to the taker to complete the deal, according to the terms of the offer from the offer PDA.
3. If the maker cancels the offer, they get their tokens back. Transactions that don't meet the terms of the deal are rejected.

## Diagram for the design and architecture of the system.

![System architectural diagram](./escrow_program.png)

##### Operational paths.
1. **Make Offer:** *1 -> 2 -> 3 -> 4(end)*
2. **Cancel Offer:** *1 -> 5 -> 6 -> 7 -> 8 -> 12(end)*
3. **Take Offer:** *1 -> 5 -> 9 -> 10 -> 11 -> 12(end)*

## Recommendations and next steps.
- More on building solana programs can be found on, **Building Financial Softwares on Solana by Mike Maccana**. [Get the book Here](https://www.solanabook.org/#get-the-book).
- This can be solved differently by **Automated Market Makers(AMMs)**, offering passive liquidity provision for swaps.
- **Proprietery Automated Market Maker(PropAMM)** a breakthrough from the legacy AMMs that offers passive liquidity provision but creates room for toxic flows.
