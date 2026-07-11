# Walkthrough - C2C Escrow & AI Dispute Filtering Platform

I have successfully developed a premium, fully interactive web application prototype simulating the C2C trading platform described in the thesis chapter. It features e-KYC verification, an Escrow payment system (PromptPay QR), a chat system with product cart integration, an AI-powered chatbot, Typhoon LLM dispute classification, and an Admin Dashboard.

Since Node.js/npm is not globally configured in the system path, this application is written as a self-contained Single Page Application (SPA) using HTML5, Vanilla CSS, and JavaScript. This makes it instantly runnable in any browser without needing to run terminal commands or install node modules.

---

## Workspace Structure
The application has been created in your scratch directory:
[c2c-escrow-prototype](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype)

* **Main Interface:** [index.html](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/index.html)
* **Glassmorphic Design:** [styles.css](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/styles.css)
* **Interactive Simulator Engine:** [app.js](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/app.js)

---

## How to Run & Test (Walkthrough)

To test the prototype, open the file [index.html](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/index.html) in any modern web browser (Chrome, Edge, Safari, Firefox). You will see a top navigation bar enabling you to switch roles.

Follow this step-by-step scenario to experience the complete flow:

### 1. Send Product Offer (Seller View)
1. Switch to the **ผู้ขาย (Seller)** tab at the top.
2. Under "เครื่องมือผู้ขาย" (Seller Tools) in the left panel, notice the system is locked because you must verify your identity first (e-KYC).
3. Click **ยืนยันตัวตน e-KYC** (e-KYC Verification).
4. In the pop-up modal, click **เลือกรูปภาพจำลอง** (Choose mock image) for both the ID card and Selfie, then click **ส่งตรวจและยืนยันตัวตน** (Submit for verification).
5. The simulated AI checks the similarity of the faces (takes 1.5 seconds) and approves your account, unlocking the seller tools.
6. Select the active buyer chat room "คุณสมศักดิ์ รักดี".
7. In the right panel, fill out the proposal details (e.g., "ไอดีเกม ROV Rank Conqueror", 3,500 THB) and click **ส่งใบเสนอเสนอขายไปยังแชท** (Send proposal to chat).

### 2. Scan and Pay (Buyer View)
1. Switch to the **ผู้ซื้อ (Buyer)** tab.
2. Click on the active chat room with "คุณมานี มีขาย".
3. In the chat timeline, you will see a highlighted **ตะกร้าเสนอขายสินค้า** (Shopping Cart Proposal card) sent by the seller.
4. Click **แสกน PromptPay ชำระเงิน** (Scan PromptPay QR).
5. A dynamic PromptPay QR modal will slide open. Click **จำลองลูกค้าแสกนชำระสำเร็จ (API Success Hook)** to simulate a bank payment success notification.
6. The modal closes, and the chat updates with a system alert stating the transfer was verified. The Escrow status in the right panel changes to **กักเก็บในระบบ (Hold)**.

### 3. File a Dispute (AI Typhoon Simulation)
1. To simulate a scam or defective delivery, try clicking **เปิดข้อพิพาท/แจ้งคนโกง** (Open dispute) in the right panel.
2. The platform will alert you that Buyers must complete e-KYC before raising disputes.
3. Click **ยืนยันตัวตนทันที** under the e-KYC box in the right panel, upload mock images, and submit.
4. Once verified, click **เปิดข้อพิพาท/แจ้งคนโกง** again.
5. In the dispute modal, select the issue (e.g., "ไม่ส่งสินค้า/โดนโกง"), write a complaint (e.g., *"ผู้ขายบล็อคแชทหนีไปแล้วครับ ไม่ตอบเลย"*), select mock evidence, and click **ยืนยันการเปิดข้อพิพาท**.
6. The transaction state updates to **ระงับชั่วคราว (Suspended)**, locking the funds in the escrow vault.

### 4. Admin Investigator & Verdict (Admin View)
1. Switch to the **ผู้ดูแลระบบ (Admin)** tab.
2. Observe the real-time updated metrics cards showing active users, locked funds, and the pending dispute count.
3. In the "รายการตั๋วข้อพิพาท" table, click **วิเคราะห์ AI** on the active dispute ticket.
4. The **Typhoon AI Dispute Investigator** panel on the right will dynamically process the dispute:
   - **AI Classification:** Categorizes the issue across 3 dimensions (Problem: *Scam / Non-delivery*, Goods Type: *Digital Goods*, Value Tier: *Medium*).
   - **Chat Analysis:** Scans historical messages for scam markers.
   - **AI Recommendation:** Auto-generates a summary and recommends a verdict (*Refund Buyer* or *Release to Seller*) with a confidence score (94%).
5. As an administrator, click **ตัดสินคืนเงินผู้ซื้อ** (Decide Refund Buyer) or **ตัดสินปล่อยเงินให้ผู้ขาย** to execute the final payout. The escrow status will update to release or refund the locked money.
