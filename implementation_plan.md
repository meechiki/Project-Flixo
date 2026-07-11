# Interactive C2C Escrow & AI Dispute Filtering Prototype

Create a premium, fully interactive web application prototype simulating the C2C trading platform described in the thesis chapter. It features e-KYC verification, Escrow payment (PromptPay QR), a chat system with product cart integration, Typhoon LLM-powered chatbot simulation, AI-driven dispute filtering/classification, and a comprehensive Admin Dashboard.

Since Node.js/npm is not globally available in the local path, we will build a rich, self-contained, responsive Single Page Application (SPA) using HTML5, Vanilla CSS (with modern dark-glassmorphism styling, gradients, and animations), and Vanilla JavaScript for interactive state management. This ensures it runs immediately in any browser environment.

---

## User Review Required

> [!IMPORTANT]
> The prototype will run entirely in the browser as a client-side simulation. It maintains a reactive state store (simulating a database) so that actions in the Buyer/Seller views (like paying or raising disputes) immediately update the Admin Dashboard in real-time.
>
> We will implement a multi-role view switcher allowing the user to seamlessly swap between:
> - **Buyer View** (Shop, Chat, Pay QR, e-KYC, Dispute)
> - **Seller View** (Create Chat Room, e-KYC, Send Product Offer to Chat)
> - **Admin Dashboard** (User stats, Pending e-KYC approvals, AI-assisted Dispute resolution)

---

## Proposed Changes

We will create a clean workspace in the scratch directory:
[c2c-escrow-prototype](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype)

### [Web Application Prototype]

#### [NEW] [index.html](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/index.html)
The main entry point. It contains:
- Responsive navigation to switch between Buyer, Seller, and Admin roles.
- View panels for each role.
- Popups/Modals for e-KYC (uploading ID/selfie), QR payment, and filing disputes.
- HTML structure for chat boxes, admin charts, and tables.

#### [NEW] [styles.css](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/styles.css)
The core design system with visual excellence:
- Theme: Dark glassmorphism with neon highlights (Indigo, Teal, Coral) and smooth blur backdrops (`backdrop-filter`).
- Google Font (Outfit or Inter) for premium typography.
- Micro-animations for buttons, cards, status badges, and message bubbles.
- Custom styled tables, forms, and simulated charts.

#### [NEW] [app.js](file:///C:/Users/Victus/.gemini/antigravity/scratch/c2c-escrow-prototype/app.js)
The interactive application logic:
- **State Store**: Manages users, chat rooms, messages, escrow transactions, and dispute tickets.
- **Role Router**: Toggles visibility of role panels.
- **e-KYC engine**: Simulates ID card/face matching. Automatically approves clear matches or flags edge-cases for admin manual review.
- **Escrow Controller**: Triggers PromptPay QR code, handles states (`กักเก็บ` / Hold, `ปล่อยเงิน` / Release, `ระงับ` / Suspend).
- **AI Simulator**: Simulates the Typhoon LLM. When a dispute is filed, it analyzes chat history, product category, and price, then outputs structured AI recommendations (Dispute classification: Problem type, Product type, Price tier, and priority score).
- **Chatbot Simulator**: Simulates auto-responses in chat if there's no activity.
- **Admin Dashboard Logic**: Renders dynamic charts (using SVG or clean CSS bars) and feeds real-time updates.

---

## Verification Plan

### Automated Tests
- None (static front-end web application).

### Manual Verification
- Deploy and open `index.html` in the browser.
- Perform a full end-to-end walkthrough:
  1. Login as Seller, attempt to create room -> prompted for e-KYC.
  2. Complete e-KYC (simulated selfie/ID upload) -> admin dashboard gets updated.
  3. Create room, enter chat.
  4. Seller creates a product cart item (e.g., "iPhone 15 Pro", 30,000 THB) and sends to chat.
  5. Switch to Buyer -> open chat room, see product proposal.
  6. Click "Buy" -> displays PromptPay QR code.
  7. Click "Simulate Payment" -> status changes to **กักเก็บ (Hold)**.
  8. Buyer files a dispute (requires Buyer e-KYC) -> uploads complaint "Received a broken stone instead of iPhone".
  9. Dispute enters **ระงับ (Suspend)** state.
  10. Switch to Admin Dashboard -> see new dispute, check AI classification (Type: Fraud/Damage, Product: Tech/Digital, Tier: High, Suggestion: Refund Buyer).
  11. Admin clicks "Approve Refund" -> status changes, money returned to Buyer.
