# 🟧 **SatoshiVault Protocol**

### *Unlock Bitcoin’s Dormant Value with Trustless Collateralized Lending on Stacks*

---

## 🧭 **Overview**

**SatoshiVault** is a decentralized lending protocol built on the **Stacks** blockchain, designed to unlock the liquidity of Bitcoin without requiring holders to sell their BTC.
By using **BTC as collateral**, users can **borrow stablecoins** or other supported assets while **maintaining ownership and exposure** to Bitcoin’s potential upside.

The protocol ensures system solvency through **overcollateralization**, **price oracles**, and **automated liquidation mechanisms**, offering a transparent and trust-minimized borrowing experience.

---

## ⚙️ **System Overview**

| Component                          | Description                                                                             |
| ---------------------------------- | --------------------------------------------------------------------------------------- |
| **Users (Borrowers)**              | Deposit BTC as collateral and borrow stablecoins without losing BTC ownership.          |
| **Protocol Core (Smart Contract)** | Manages loan creation, repayment, liquidation, and system parameters.                   |
| **Price Oracle**                   | Provides real-time BTC price feeds to ensure accurate collateral valuations.            |
| **Administrator / Owner**          | Manages protocol-level parameters such as collateral ratios and liquidation thresholds. |
| **Stacks Blockchain**              | Provides secure smart contract execution and state persistence for the protocol.        |

---

## 🧩 **Contract Architecture**

### **1. Core Modules**

The SatoshiVault smart contract is composed of several functional layers:

| Module                       | Description                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Constants & Error Codes**  | Defines protocol constants and standardized error responses.                                             |
| **Data Storage**             | Maintains all stateful data: loans, collateral prices, platform stats, etc.                              |
| **Private Helpers**          | Performs internal logic such as collateral ratio checks, interest computation, and liquidation triggers. |
| **Read-Only Views**          | Provides transparent access to platform metrics and user loan information.                               |
| **Administrative Functions** | Allows authorized updates to protocol parameters and oracle feeds.                                       |
| **Core Operations**          | Implements main functionalities: deposit, loan request, repayment, and liquidation.                      |

---

## 🏗️ **Data Model**

### **Platform State Variables**

| Variable                   | Type   | Description                                     |
| -------------------------- | ------ | ----------------------------------------------- |
| `platform-initialized`     | `bool` | Indicates if the protocol is initialized.       |
| `minimum-collateral-ratio` | `uint` | Defines required collateral ratio (e.g., 150%). |
| `liquidation-threshold`    | `uint` | Ratio below which positions are liquidated.     |
| `platform-fee-rate`        | `uint` | Defines system fee rate (future expansion).     |
| `total-btc-locked`         | `uint` | Aggregate BTC locked across all loans.          |
| `total-loans-issued`       | `uint` | Incremental counter for loan IDs.               |

---

### **Loan Structure**

| Field                | Type        | Description                                             |
| -------------------- | ----------- | ------------------------------------------------------- |
| `borrower`           | `principal` | Loan owner address.                                     |
| `collateral-amount`  | `uint`      | BTC deposited as collateral.                            |
| `loan-amount`        | `uint`      | Stablecoin borrowed.                                    |
| `interest-rate`      | `uint`      | Applied loan interest rate.                             |
| `start-height`       | `uint`      | Block height when loan was created.                     |
| `last-interest-calc` | `uint`      | Last block height for interest update.                  |
| `status`             | `string`    | Current loan status (`active`, `repaid`, `liquidated`). |

---

### **Price Oracle**

| Field   | Type             | Description                             |
| ------- | ---------------- | --------------------------------------- |
| `asset` | `string-ascii 3` | Asset symbol (e.g., "BTC").             |
| `price` | `uint`           | Price in micro-units, managed by admin. |

---

## 🔄 **Core Workflow**

### **1. Platform Initialization**

* The contract owner calls `initialize-platform`.
* Sets key parameters and flags the system as active.

### **2. Deposit Collateral**

* A user deposits BTC (via a wrapped BTC mechanism on Stacks).
* `deposit-collateral(amount)` updates `total-btc-locked`.

### **3. Request a Loan**

* The borrower calls `request-loan(collateral, loan-amount)`.
* System validates collateral ratio via oracle feed.
* Creates a new loan entry with status `"active"` and assigns a unique ID.

### **4. Loan Repayment**

* Borrower repays full owed amount (`loan + interest`).
* Contract updates status to `"repaid"` and unlocks collateral.

### **5. Liquidation**

* Automatically or manually triggered if collateral ratio falls below the liquidation threshold.
* Collateral is seized, and the loan is marked `"liquidated"`.

---

## 🔐 **Administrative Controls**

| Function                                      | Description                                        |
| --------------------------------------------- | -------------------------------------------------- |
| `initialize-platform`                         | Activates protocol for the first time.             |
| `update-collateral-ratio(new-ratio)`          | Adjusts global minimum collateral ratio.           |
| `update-liquidation-threshold(new-threshold)` | Defines new liquidation boundary.                  |
| `update-price-feed(asset, new-price)`         | Updates oracle price feed. Only callable by admin. |

---

## 🧮 **Key Formulas**

### **Collateral Ratio**

[
Collateral\ Ratio = \frac{Collateral\ Value}{Loan\ Amount} \times 100
]

### **Interest Accrual**

[
Interest = \frac{Principal \times Rate \times Blocks}{100 \times 144}
]
*(Assuming 144 blocks/day on Stacks)*

---

## 📊 **Example Flow**

| Step | User Action                                 | Protocol Response                                                          |
| ---- | ------------------------------------------- | -------------------------------------------------------------------------- |
| 1    | Alice calls `deposit-collateral(1_000_000)` | BTC added to total locked collateral.                                      |
| 2    | Alice requests a loan of `5_000_000` sats   | Contract checks BTC/USD price and MCR.                                     |
| 3    | Loan approved, status set to `"active"`     | Loan entry created in registry.                                            |
| 4    | Alice repays `5_250_000` (loan + interest)  | Loan marked `"repaid"`, BTC unlocked.                                      |
| 5    | If BTC price drops drastically              | `check-liquidation` triggers and liquidates undercollateralized positions. |

---

## 🧠 **Design Considerations**

* **Trust-Minimized:** No custodial intermediary; BTC remains user-owned until liquidation.
* **Oracle-Driven Security:** Relies on verified BTC price feeds for accurate valuation.
* **Extensible Framework:** Supports additional collateral assets or stablecoin integrations.
* **Transparent Accounting:** All state data and balances accessible via read-only functions.

---

## 📘 **Read-Only Views**

| Function                    | Description                                 |
| --------------------------- | ------------------------------------------- |
| `get-loan-details(loan-id)` | Returns full loan struct.                   |
| `get-user-loans(user)`      | Lists all active loans for a given address. |
| `get-platform-stats()`      | Returns key protocol metrics.               |
| `get-valid-assets()`        | Lists all supported assets.                 |

---

## 🧩 **Future Enhancements**

* Multi-asset collateral support (STX, sBTC, wrapped assets)
* Dynamic interest rate model based on utilization
* DAO-based governance for parameter updates
* Integration with decentralized price oracles (e.g., Hiro oracles)
* Automated liquidation bots and external vault management tools

---

## 🪙 **License**

This protocol is released under the **MIT License**.
Use, modify, and distribute freely under open-source conditions.
