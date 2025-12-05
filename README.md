# MyToken (MTK) – Simple Explanation

## 1) What this contract is
This is a token (like ERC‑20) called **MyToken (MTK)**.  
It stores:
- Name
- Symbol
- Decimals
- Total supply
- Balances of users
- Allowance permissions

---

## 2) Deployment
- You deployed the contract in **Remix IDE**.
- You gave an **initial supply**.
- After deployment, the deployer (you) owns all tokens.

---

## 3) Basic Tests
You checked:
- `name()` → MyToken
- `symbol()` → MTK
- `decimals()` → 18
- `totalSupply()` → full supply

These all worked correctly.

---

## 4) Transfer Test
You used `transfer(address, amount)` and tokens moved:
- From sender → receiver
- Balance changed correctly
- Transaction succeeded ✔

---

## 5) Approve + TransferFrom Test
### Step 1: Approve
Owner approved someone to spend tokens.

### Step 2: TransferFrom
The spender transferred tokens from the owner.

This also worked.

---

## 6) Error Handling (Expected and Correct)
- ❌ **Insufficient allowance**
- ❌ **Cannot transfer to zero address**
- ❌ **Insufficient balance**

These errors show the contract is safe and working properly.

---

## 🎯 Final Result
✔ Token works  
✔ Transfers work  
✔ Approvals work  
✔ Allowances decrease  
✔ Errors handled safely  

Everything tested successfully!
