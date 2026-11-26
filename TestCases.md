# 📄 Manual Test Cases – Parabank Banking Website

## 🌐 Environment
- Website: https://parabank.parasoft.com/parabank/index.htm  
- Browser: Chrome v124  
- OS: Windows 10  
- Tester: Vikanshu 
- Test Date: 24-06-2025

---

| TC ID | Title | Test Steps | Test Data | Expected Result | Actual Result | Status | Severity |
|-------|-------|------------|-----------|------------------|----------------|--------|----------|
| TC001 | Account Registration | 1. Open site  <br> 2. Click Register <br> 3. Fill form <br> 4. Click Submit | Username: sagar01 <br> Pass: Test@123 | Account should be created and user should be logged in | Account created successfully, user logged in | ✅ Pass | None |
| TC002 | Fund Transfer | 1. Login <br> 2. Go to Transfer Funds <br> 3. Enter amount <br> 4. Submit | From Acc: 12345 <br> To Acc: 67890 <br> Amount: 100 | "Transfer Complete!" message appears | Transfer Complete! | ✅ Pass | None |
| TC003 | Fund Not Deducted | 1. Transfer money <br> 2. Check Account Balance | Amount: 500 | Balance should decrease by 500 | Balance did not change | ❌ Fail | 🔴 Critical |
| TC004 | Profile Update | 1. Login <br> 2. Go to Update Contact Info <br> 3. Change phone & address <br> 4. Save | Phone: 1234567890 | Confirmation message shown | Update confirmed | ✅ Pass | None |
| TC005 | Broken Link (Solutions) | 1. Login <br> 2. Click “Solutions” from nav menu | N/A | New page should open | Page does not open | ❌ Fail | Low |
| TC006 | Invalid Login Reset | 1. Click "Forgot Login Info" <br> 2. Enter wrong info <br> 3. Submit | Name: Wrong User <br> SSN: 0000 | Error message shown | Error shown correctly | ✅ Pass | None |

---

## Legend:
- ✅ Pass – Test passed successfully
- ❌ Fail – Test failed or bug found
- 🔴 Critical – Blocks major functionality
