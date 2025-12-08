# HIP-0: Hetu Governance Improvement Proposal Process

## Title  
HIP-0: Hetu Governance Improvement Proposal Process Specification

## Authors  
Hetu Core Team

## Status  
Final

## Created  
2025-12-08

## Scope  
Hetu Mainnet / Testnet / Subnet System / Cross-chain Bridge / EVM Module / Economic System

---

## I. Purpose  

The Hetu Improvement Proposal (HIP) standardizes changes to the Hetu blockchain, including:  

- Protocol upgrades  
- Parameter adjustments  
- Economic model amendments  
- Cross-chain mechanism updates  
- Subnet system modifications  
- Introduction of privacy-preserving, TEE, or ZK modules  

Any change that affects **consensus rules, on-chain behavior, token economics, or cross-chain asset security** MUST go through the HIP process.

---

## II. Proposal Types  

1. **Text Proposal**  
   - Community announcements  
   - Roadmap publications  
   - Policy statements  
   - Intent declarations  
   *Non-executable; records governance consensus only.*

2. **Parameter Change Proposal**  
   - Staking parameters  
   - Inflation parameters  
   - Fee models  
   - Subnet-incentive parameters  
   *Executed automatically on-chain upon passage.*

3. **Software Upgrade Proposal**  
   - Consensus upgrades  
   - New modules  
   - VM upgrades  
   - Bridge-protocol upgrades  
   *Triggers an automatic version switch at a specified block height.*

4. **Community-Pool Spend Proposal**  
   - Developer grants  
   - Validator incentives  
   - Ecosystem funding  

5. **Subnet Governance Proposal**  
   - Subnet registration rules  
   - Subnet-incentive allocation  
   - Alpha-token mechanism changes  

---

## III. Lifecycle  

```text
Draft  
 → Community Discussion  
 → On-chain Submission  
 → Voting Period  
 → Passed → Active  
 → Execution → Final
```