# ⚡ LNbits Integration Models for Shops with Opago Gen1

Lightning payments in shops, bars, and restaurants can be organized in different ways depending on whether you want **one shared wallet** or **separate wallets per shop**.  
LNbits acts as the “control panel” for payments, while the actual funds are always held in a funding backend such as **Blink** or **Alby Hub**.  
The **Opago Gen1 POS terminal** can connect directly to LNbits, making Lightning payments simple and practical at the counter.

---

## 🔑 Solution 1: LNbits with Blink as Funding Source

**Concept**  
LNbits is connected directly to a single Blink wallet. All sub‑accounts (wallets) created inside LNbits are backed by the same Blink account.

**Lightning addresses**  
- LNbits generates a **unique Lightning address (LNURL)** for each sub‑account.  
- These addresses are **independent of Blink’s phone‑number‑bound address**.  
- From the customer’s perspective, each shop or device has its own Lightning address.  
- However, all payments ultimately settle into the same Blink wallet.

**How it works**  
- LNbits provides multiple sub‑accounts, each with its own Lightning address, API key, and invoice generation.  
- Payments received on any sub‑account are technically processed by Blink.  
- LNbits keeps track of balances per sub‑account, but the sats themselves are stored in the same Blink wallet.  
- The Opago Gen1 terminal can be configured to point to one of these LNbits sub‑accounts, so customers pay via LNbits but funds end up in Blink.

**Use case**  
- ✅ Perfect for **one shop with multiple cashiers or POS devices**.  
- Each cashier or device can have its own LNbits wallet, but all funds end up in the same Blink account.  
- Simple to set up, minimal overhead, custodial backend.

**Limitations**  
- ❌ Not suitable if you want **separate Blink wallets per shop**.  
- All sub‑accounts share the same funding source.

---

## 🌐 Solution 2: LNbits with Alby Hub (or another Lightning Node) as Funding Source

**Concept**  
LNbits is connected to a self‑hosted Lightning node (e.g. Alby Hub). LNbits then manages multiple sub‑accounts, and extensions like *Scrub* or *Split Payments* can forward incoming payments to different external wallets.

**Lightning addresses**  
- LNbits generates a **unique Lightning address for each sub‑account**, just like in Solution 1.  
- These addresses are also independent of Blink’s phone‑number‑bound address.  
- The difference is in the **funding flow**: payments can be routed to different Blink wallets, not just one.

**How it works**  
- LNbits runs on top of your Lightning node.  
- Each sub‑account can be configured with rules for forwarding payments.  
- Using *Scrub* or *Split Payments*, LNbits can automatically send incoming sats to different Blink wallets (e.g. Shop A → Blink A, Shop B → Blink B).  
- LNbits remains the central interface, while Alby Hub supplies liquidity.  
- The Opago Gen1 terminal connects to LNbits, and LNbits ensures that each shop’s payments are routed to its own Blink wallet.

**Use case**  
- ✅ Ideal for **multiple shops or merchants**, each requiring their own Blink wallet.  
- LNbits provides a unified interface, while Alby Hub supplies liquidity.  
- Shops receive their payments directly in their own custodial Blink wallets, even though LNbits is the shared frontend.  
- Crucially, the Lightning address used by the shop is **independent of Blink’s phone‑number‑bound address**, and the funds are also separated per shop.

**Advantages**  
- 🏪 Multi‑shop capable.  
- 🔒 Greater autonomy: you control the Lightning node.  
- 🔀 Flexible routing of payments.  
- 📧 Shop Lightning addresses are not tied to phone numbers.

**Considerations**  
- Requires hosting LNbits publicly (with a domain and HTTPS).  
- Slightly more technical setup compared to Blink‑only integration.

---

## 🏙️ Real‑World Scenario: Shops in Paramaribo Using Opago Gen1

Imagine two businesses in Paramaribo:  
- **🍹 Bar A**, a lively spot with multiple bartenders.  
- **🍽️ Restaurant B**, a family‑run place that wants its own independent accounting.

Both want to accept Lightning payments at the counter using the **Opago Gen1 POS terminal**.

### Scenario 1: LNbits + Blink (Single Wallet)
- Bar A sets up several LNbits sub‑accounts, one for each bartender.  
- Each sub‑account has its own Lightning address, so customers see unique addresses when paying.  
- The Opago Gen1 terminal is configured to one of these LNbits accounts.  
- **Result:** All payments, regardless of bartender or device, flow into the same Blink wallet.  
- **Benefit:** Simple setup, easy to manage, perfect for one shop with multiple cashiers.  
- **Limitation:** Restaurant B cannot have its own Blink wallet through this setup; all funds are pooled.

### Scenario 2: LNbits + Alby Hub (Multi‑Wallet Forwarding)
- LNbits creates sub‑accounts for Bar A and Restaurant B.  
- Each sub‑account has its own Lightning address, independent of Blink’s phone‑number system.  
- Using *Scrub* or *Split Payments*, LNbits forwards Bar A’s payments to Blink Wallet A and Restaurant B’s payments to Blink Wallet B.  
- Each Opago Gen1 terminal is configured to the respective LNbits sub‑account.  
- **Result:** Customers pay to LNbits addresses, but funds are routed to the correct Blink wallet for each shop.  
- **Benefit:** Shops remain financially independent, while LNbits provides a unified interface.  
- **Limitation:** Requires hosting LNbits publicly with a domain and HTTPS, plus node management.

---

## 📌 Takeaway

- **LNbits + Blink:**  
  - Each sub‑account gets its own Lightning address, independent of Blink’s phone number.  
  - All funds still settle into one Blink wallet.  
  - Best for one shop with multiple cashiers or POS devices.  

- **LNbits + Alby Hub:**  
  - Each sub‑account gets its own Lightning address, also independent of Blink’s phone number.  
  - Payments can be forwarded to different Blink wallets, so shops remain financially independent.  
  - Best for multiple shops, each requiring its own Blink wallet.  
  - Opago Gen1 connects to LNbits, and LNbits handles distribution.  
