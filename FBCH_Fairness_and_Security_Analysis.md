# Analysis of Centralization and User Risk in Future Bitcoin Cash (FBCH)

## 1. Executive Summary

This document outlines critical systemic risks within the Future Bitcoin Cash (FBCH) project that create an unfair advantage for its creators and sophisticated actors (bots), leading to potential financial losses for common users. While the system is not an outright scam and contains no obvious backdoors for direct theft, its current architecture suffers from centralization and is vulnerable to economic exploitation.

We have identified two primary categories of issues:
1.  **Centralized Creator Control:** The project's deployer holds significant power to set key economic parameters, creating a system that can be skewed in their favor.
2.  **Systemic User Risks:** The design inherently favors high-speed bots over manual users and can lead to a slow drain of user funds through architectural flaws like UTXO dust.

This document proposes concrete architectural changes to mitigate these issues and evolve FBCH into a truly fair and decentralized financial ecosystem.

---

## 2. Identified Issues and Risks

### 2.1. Centralized Control by the Creator

The most significant vulnerability is the trust placed in the entity that deploys the contracts. This entity single-handedly controls the economic parameters of the entire system.

*   **Problem:** The deployer can set crucial parameters like the `amount` required to claim a `Coupon` or the `timelocks` for `Vaults`.
*   **Risk of Manipulation:** A malicious or self-interested creator could:
    *   Set the `amount` for coupons to be prohibitively high for regular users, reserving them for themselves or their partners.
    *   Design the `Battery` and `Gantry` lifecycle to create `Vaults` with conditions that strategically benefit them.
    *   Instantly claim all low-cost coupons, giving themselves a permanent, system-wide discount.
*   **Conclusion:** This centralization goes against the ethos of a decentralized system. It creates an unfair playing field where the system's architect has an insurmountable advantage.

### 2.2. Systemic Risks for Common Users

Beyond the centralization issue, the system's design contains mechanisms that can lead to financial loss for non-expert users.

#### a) Front-Running and Bot Advantage

*   **Problem:** The system operates on a "first-come, first-served" basis. Profitable opportunities, like claiming a valuable coupon, are awarded to the fastest participant.
*   **Risk:** Automated bots can monitor the blockchain's mempool and submit transactions faster than any human. They will systematically win every profitable race, claiming all valuable opportunities the moment they appear.
*   **Impact:** Regular users will be left with less profitable options or will lose funds on failed transaction fees while competing with bots. The system, as designed, is an extractive environment for bots, not a productive one for users.

#### b) Value Leakage via Dust UTXOs

*   **Problem:** As confirmed in the 2024 security audit, the system's complex multi-contract interactions tend to leave behind "dust" UTXOs—tiny, economically unspendable fractions of BCH.
*   **Risk:** Over time, users engaging with the system will see a portion of their capital become trapped in these dust UTXOs. The cost of the transaction fee to spend them is greater than their value, resulting in a permanent, slow loss of funds.
*   **Impact:** This represents a hidden "tax" on users, where the system's inefficiency slowly drains their capital.

---

## 3. Proposed Solutions for a Fair and Robust System

To address these fundamental issues, the project requires significant architectural changes, not just minor bug fixes.

### 3.1. Solution: Decentralize Governance to Mitigate Creator Advantage

*   **Concept:** Shift the power to set economic parameters from a single deployer to a community-driven process.
*   **Implementation:**
    1.  **Introduce a DAO and Timelock:**
        *   Create a new `governance.cash` contract to allow token holders to vote on proposals (e.g., "Set coupon `amount` to X").
        *   Create a `timelock.cash` contract. Approved proposals are sent here and can only be executed after a mandatory waiting period (e.g., 7 days). This makes all changes transparent and gives users time to react or exit the system if they disagree.
    2.  **Update Contracts to be Governed:**
        *   Modify contracts like `coupon.v2.cash` and `battery.v2.cash` to read their parameters from the `governance.cash` contract instead of receiving them at deployment.
*   **Outcome:** This eliminates the creator's centralized power and makes the system's evolution a public, democratic process.

### 3.2. Solution: Implement Anti-Bot and Front-Running Mechanisms

*   **Concept:** Neutralize the speed advantage of bots by redesigning how opportunities are processed.
*   **Implementation:**
    1.  **Batch Auctions:**
        *   Instead of instant claims, modify the `coupon.v2.cash` contract to collect all claim requests within a single block period.
        *   At the end of the block, all requests are processed as a single "batch." If there are more requests than available items, they are distributed fairly (e.g., proportionally or via a lottery) among all participants in the batch.
    2.  **Commit-Reveal Schemes:**
        *   For sensitive actions, implement a two-step process. A user first "commits" their intent by publishing a hash. In a later block, they "reveal" their action. This hides the action from bots monitoring the mempool.
*   **Outcome:** Speed is no longer the deciding factor. This creates a level playing field for both manual users and bots, rewarding participation over raw speed.

### 3.3. Solution: Add Cleanup Routines to Prevent Value Leakage

*   **Concept:** Design contracts with a full lifecycle, including an end-of-life phase for cleaning up residual value.
*   **Implementation:**
    1.  **"Sweep Dust" Function:**
        *   Add a new `sweepDust()` function to the `vault.v2.cash` contract.
        *   This function would only become callable after a long period of inactivity (e.g., 1 year past the timelock). It would allow anyone to consolidate the remaining dust UTXOs into a single, spendable output, incentivizing cleanup.
    2.  **Enforce Minimum Output Values:**
        *   In all contracts, add a `require(tx.outputs[i].value > DUST_THRESHOLD * 3)` check wherever transaction outputs are created. This prevents the formation of dust in the first place.
*   **Outcome:** The system becomes more efficient, preventing the slow loss of user funds and reducing blockchain bloat.

## 4. Conclusion

The Future Bitcoin Cash project shows technical ingenuity but currently fails to provide a fair and safe environment for common users. By implementing the solutions outlined above—decentralizing governance, neutralizing the bot advantage, and preventing value leakage—the project can transition from a high-risk platform for experts into a robust, equitable, and truly decentralized financial system.
