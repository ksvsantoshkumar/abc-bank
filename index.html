(() => {
  "use strict";

  const STORE_KEY = "abcBankStudentDemo_v1";
  const $ = (selector, root = document) => root.querySelector(selector);
  const content = $("#content");
  const modalRoot = $("#modalRoot");
  const toastBox = $("#toast");
  let toastTimer;
  let page = "dashboard";
  let searchText = "";
  let selectedAccountId = null;

  const now = Date.now();
  const hoursAgo = (hours) => new Date(now - hours * 3600000).toISOString();
  const demoData = () => ({
    nextAcc: 1004,
    activeId: 1001,
    accounts: [
      { accNo: 1001, name: "Asha Sharma", father: "Ravi Sharma", age: 28, gender: "Female", phone: "9000001001", email: "asha@example.test", address: "12 Demo Street", city: "Hyderabad", pinCode: "500001", aadhaar: "111122223333", pin: "1234", balance: 62500, createdAt: hoursAgo(120) },
      { accNo: 1002, name: "Rohan Kumar", father: "Mohan Kumar", age: 32, gender: "Male", phone: "9000001002", email: "rohan@example.test", address: "8 Sample Road", city: "Vijayawada", pinCode: "520001", aadhaar: "222233334444", pin: "2345", balance: 42800, createdAt: hoursAgo(92) },
      { accNo: 1003, name: "Meera Das", father: "Arun Das", age: 21, gender: "Female", phone: "9000001003", email: "meera@example.test", address: "5 Learning Lane", city: "Guntur", pinCode: "522001", aadhaar: "333344445555", pin: "3456", balance: 12350, createdAt: hoursAgo(55) }
    ],
    transactions: [
      { id: 1, accountId: 1001, kind: "deposit", amount: 5000, other: null, at: hoursAgo(2), description: "Deposited Rs. 5,000.00" },
      { id: 2, accountId: 1001, kind: "transferOut", amount: 1200, other: 1002, at: hoursAgo(7), description: "Transferred Rs. 1,200.00 to 1002" },
      { id: 3, accountId: 1002, kind: "transferIn", amount: 1200, other: 1001, at: hoursAgo(7), description: "Received Rs. 1,200.00 from 1001" },
      { id: 4, accountId: 1001, kind: "withdraw", amount: 800, other: null, at: hoursAgo(27), description: "Withdrawn Rs. 800.00" },
      { id: 5, accountId: 1002, kind: "deposit", amount: 2500, other: null, at: hoursAgo(34), description: "Deposited Rs. 2,500.00" },
      { id: 6, accountId: 1003, kind: "withdraw", amount: 650, other: null, at: hoursAgo(49), description: "Withdrawn Rs. 650.00" },
      { id: 7, accountId: 1003, kind: "deposit", amount: 3000, other: null, at: hoursAgo(70), description: "Deposited Rs. 3,000.00" }
    ]
  });

  function loadData() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORE_KEY));
      if (saved && Array.isArray(saved.accounts) && Array.isArray(saved.transactions)) return saved;
    } catch (_) { /* Start with sample data if browser storage is unavailable or invalid. */ }
    return demoData();
  }

  let data = loadData();
  if (!data.accounts.length) data = demoData();

  function saveData() {
    try { localStorage.setItem(STORE_KEY, JSON.stringify(data)); }
    catch (_) { showToast("Browser storage is unavailable; changes may not be saved.", true); }
  }

  function escapeHtml(value) {
    return String(value ?? "").replace(/[&<>"']/g, (char) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" })[char]);
  }

  function money(value) {
    return new Intl.NumberFormat("en-IN", { style: "currency", currency: "INR", maximumFractionDigits: 2 }).format(Number(value) || 0);
  }

  function initials(name) {
    return String(name || "?").trim().split(/\s+/).slice(0, 2).map((part) => part[0] || "").join("").toUpperCase();
  }

  function stamp(value, includeTime = true) {
    const date = new Date(value);
    if (Number.isNaN(date.getTime())) return "—";
    return date.toLocaleString("en-IN", includeTime ? { day: "2-digit", month: "short", hour: "2-digit", minute: "2-digit" } : { day: "2-digit", month: "short", year: "numeric" });
  }

  function activeAccount() {
    return data.accounts.find((account) => account.accNo === Number(data.activeId)) || null;
  }

  function accountById(id) {
    return data.accounts.find((account) => account.accNo === Number(id));
  }

  function orderedTransactions(list = data.transactions) {
    return [...list].sort((a, b) => new Date(b.at) - new Date(a.at));
  }

  function initialsCell(name) {
    return `<span class="person-avatar">${escapeHtml(initials(name))}</span>`;
  }

  function transactionName(kind) {
    return ({ deposit: "Deposit", withdraw: "Withdrawal", transferOut: "Transfer sent", transferIn: "Transfer received", created: "Account opened" })[kind] || "Transaction";
  }

  function transactionTone(kind) {
    if (kind === "deposit" || kind === "transferIn" || kind === "created") return "amount-positive";
    return "amount-negative";
  }

  function transactionSign(kind) {
    return (kind === "deposit" || kind === "transferIn" || kind === "created") ? "+" : "−";
  }

  function transactionIcon(kind) {
    if (kind === "deposit" || kind === "transferIn" || kind === "created") return ["in", "↓"];
    if (kind === "withdraw") return ["out", "↑"];
    return ["transfer", "↗"];
  }

  function transactionRows(list, includeCustomer = false) {
    if (!list.length) return `<tr><td colspan="${includeCustomer ? 6 : 5}"><div class="empty-state">No transactions yet. Use a demo banking action to get started.</div></td></tr>`;
    return list.map((tx) => {
      const account = accountById(tx.accountId);
      const [tone, icon] = transactionIcon(tx.kind);
      const customer = includeCustomer ? `<td><div class="person-cell">${initialsCell(account?.name || "Account") }<span><b>${escapeHtml(account?.name || "Account")}</b><small>Account ${escapeHtml(tx.accountId)}</small></span></div></td>` : "";
      return `<tr>${customer}<td><div class="person-cell"><span class="tx-icon ${tone}">${icon}</span><span><b>${escapeHtml(transactionName(tx.kind))}</b><small>${escapeHtml(tx.description || "")}</small></span></div></td><td>${stamp(tx.at)}</td><td>${includeCustomer ? `Account ${escapeHtml(tx.other || tx.accountId)}` : (tx.other ? `Account ${escapeHtml(tx.other)}` : "—")}</td><td class="${transactionTone(tx.kind)}">${transactionSign(tx.kind)}${money(tx.amount)}</td><td><span class="status">Completed</span></td></tr>`;
    }).join("");
  }

  function updateHeader() {
    const account = activeAccount();
    $("#topName").textContent = account ? account.name : "Guest demo";
    $("#topAccount").textContent = account ? `Account ${account.accNo}` : "Sign in to demo";
    $("#avatar").textContent = account ? initials(account.name) : "?";
    $("#crumb").textContent = ({ dashboard: "Dashboard", accounts: "Accounts", transactions: "Transactions", open: "Open account" })[page] || "Dashboard";
    document.querySelectorAll(".nav-link").forEach((link) => link.classList.toggle("active", link.dataset.page === page));
  }

  function pageHeading(title, subtitle, action = "") {
    return `<div class="page-heading"><div><div class="eyebrow">ABC BANK · DEMO WORKSPACE</div><h1>${title}</h1><p>${subtitle}</p></div>${action ? `<div class="heading-actions">${action}</div>` : ""}</div>`;
  }

  function dashboard() {
    const account = activeAccount();
    if (!account) return `<div class="empty-welcome"><div class="big-icon">◉</div><h2>Welcome to ABC Bank demo</h2><p>Sign in with one of the sample accounts to explore balances and transactions.</p><button class="button button-primary" data-action="login">Sign in to demo</button></div>`;
    const totalBalance = data.accounts.reduce((sum, item) => sum + Number(item.balance || 0), 0);
    const today = new Date().toDateString();
    const todayTx = data.transactions.filter((tx) => new Date(tx.at).toDateString() === today);
    const deposits = todayTx.filter((tx) => tx.kind === "deposit").reduce((sum, tx) => sum + tx.amount, 0);
    const withdrawals = todayTx.filter((tx) => tx.kind === "withdraw" || tx.kind === "transferOut").reduce((sum, tx) => sum + tx.amount, 0);
    const recent = orderedTransactions(data.transactions).slice(0, 5);
    const txCount = data.transactions.length;
    return `${pageHeading("Good day, " + escapeHtml(account.name.split(" ")[0]) + " 👋", "Here is a quick view of your demo banking activity.", `<button class="button button-light" data-page="accounts">▤ View accounts</button><button class="button button-primary" data-action="transaction" data-kind="deposit">＋ Make a deposit</button>`)}
      <section class="hero"><div class="hero-copy"><div class="eyebrow">YOUR ABC BANK DEMO ACCOUNT</div><h1>Welcome to your dashboard</h1><p>Manage demo funds and review your recent account activity.</p></div><div class="hero-actions"><button class="button button-light" data-action="transaction" data-kind="transfer">↗ Transfer funds</button><button class="button button-light" data-page="transactions">▤ View statement</button></div></section>
      <section class="stat-grid" aria-label="Bank summary">
        <article class="stat-card"><div><div class="stat-label">Total demo funds</div><div class="stat-value">${money(totalBalance)}</div><div class="stat-note">Across all sample accounts</div></div><span class="stat-icon">₹</span></article>
        <article class="stat-card"><div><div class="stat-label">Customer accounts</div><div class="stat-value">${data.accounts.length}</div><div class="stat-note"><em>Available</em> in this browser demo</div></div><span class="stat-icon blue">▤</span></article>
        <article class="stat-card"><div><div class="stat-label">Transactions today</div><div class="stat-value">${todayTx.length}</div><div class="stat-note">Deposit ${money(deposits)} · Out ${money(withdrawals)}</div></div><span class="stat-icon gold">↔</span></article>
      </section>
      <section class="dashboard-grid"><article class="panel"><div class="panel-head"><div><h2>Account overview</h2><p>Your signed-in sample account</p></div><button class="text-link" data-action="account-details" data-id="${account.accNo}">Account details ↗</button></div>
        <div class="account-highlight"><div class="account-name"><span class="account-logo">A</span><span><b>${escapeHtml(account.name)}</b><small>Account ${account.accNo} · Customer</small></span></div><div class="balance-side"><div class="balance-label">Available balance</div><div class="balance-num">${money(account.balance)}</div><div class="balance-label">Demo balance</div></div></div>
        <div class="quick-actions"><button class="quick-action" data-action="transaction" data-kind="deposit"><span>↓</span><b>Deposit</b><small>Add demo funds</small></button><button class="quick-action" data-action="transaction" data-kind="withdraw"><span>↑</span><b>Withdraw</b><small>Withdraw demo funds</small></button><button class="quick-action" data-action="transaction" data-kind="transfer"><span>↗</span><b>Transfer</b><small>Send to an account</small></button></div>
      </article><article class="panel"><div class="panel-head"><div><h2>Account balances</h2><p>Sample customer accounts</p></div><span class="type-pill">${data.accounts.length} accounts</span></div><div class="mini-bars">${data.accounts.slice(0, 4).map((item, index) => { const max = Math.max(...data.accounts.map((row) => Number(row.balance) || 0), 1); const width = Math.max(6, Math.round((Number(item.balance) || 0) / max * 100)); return `<div class="bar-line"><span>${escapeHtml(item.name.split(" ")[0])}</span><div class="bar-track"><div class="bar-fill ${index % 2 ? "current" : ""}" style="width:${width}%"></div></div><span class="bar-amount">${money(item.balance)}</span></div>`; }).join("")}</div><div class="callout">This demo keeps account information in your browser. Use fictional details only.</div></article></section>
      <section class="panel"><div class="panel-head"><div><h2>Recent transactions</h2><p>Latest activity across the sample bank · ${txCount} records</p></div><button class="text-link" data-page="transactions">See all transactions →</button></div><div class="table-wrap"><table class="data-table"><thead><tr><th>Activity</th><th>Date</th><th>Reference</th><th>Amount</th><th>Status</th></tr></thead><tbody>${transactionRows(recent)}</tbody></table></div></section>`;
  }

  function accountsPage() {
    const query = searchText.trim().toLowerCase();
    const list = data.accounts.filter((account) => [account.name, String(account.accNo), account.phone, account.email].some((value) => String(value || "").toLowerCase().includes(query)));
    const selected = data.accounts.find((account) => account.accNo === Number(selectedAccountId));
    const rows = list.map((account) => `<tr><td><div class="person-cell">${initialsCell(account.name)}<span><b>${escapeHtml(account.name)}</b><small>${escapeHtml(account.email || "No email")}</small></span></div></td><td><b>${account.accNo}</b></td><td>••••••${escapeHtml(String(account.phone || "").slice(-4))}</td><td>${money(account.balance)}</td><td><span class="status">Active</span></td><td><button class="icon-button" title="View account details" aria-label="View ${escapeHtml(account.name)} details" data-action="account-details" data-id="${account.accNo}">↗</button></td></tr>`).join("");
    let detailMarkup = "";
    if (selected) {
      const safeAadhaar = selected.aadhaar ? `XXXX-XXXX-${String(selected.aadhaar).slice(-4)}` : "Not provided";
      const history = orderedTransactions(data.transactions.filter((tx) => tx.accountId === selected.accNo)).slice(0, 5);
      detailMarkup = `<article class="panel" style="margin-top:16px"><div class="panel-head"><div><h2>Customer account details</h2><p>${escapeHtml(selected.name)} · Account ${selected.accNo}</p></div><button class="icon-button" data-action="close-details" aria-label="Close details">×</button></div><div class="account-details"><div class="detail-box"><span>Customer name</span><b>${escapeHtml(selected.name)}</b></div><div class="detail-box"><span>Father's name</span><b>${escapeHtml(selected.father || "—")}</b></div><div class="detail-box"><span>Age and gender</span><b>${escapeHtml(selected.age || "—")} · ${escapeHtml(selected.gender || "—")}</b></div><div class="detail-box"><span>Mobile</span><b>••••••${escapeHtml(String(selected.phone || "").slice(-4))}</b></div><div class="detail-box"><span>Email</span><b>${escapeHtml(selected.email || "—")}</b></div><div class="detail-box"><span>Address</span><b>${escapeHtml([selected.address, selected.city, selected.pinCode].filter(Boolean).join(", ") || "—")}</b></div><div class="detail-box"><span>Demo ID value</span><b>${safeAadhaar}</b></div><div class="detail-box"><span>Account number</span><b>${selected.accNo}</b></div><div class="detail-box"><span>Available balance</span><b>${money(selected.balance)}</b></div></div><h3 class="detail-subhead">Recent mini statement</h3><div class="table-wrap"><table class="data-table"><thead><tr><th>Activity</th><th>Date</th><th>Amount</th></tr></thead><tbody>${history.length ? history.map((tx) => `<tr><td>${escapeHtml(tx.description)}</td><td>${stamp(tx.at)}</td><td class="${transactionTone(tx.kind)}">${transactionSign(tx.kind)}${money(tx.amount)}</td></tr>`).join("") : `<tr><td colspan="3">No transactions yet.</td></tr>`}</tbody></table></div></article>`;
    }
    return `${pageHeading("Accounts", "Search sample customers and view their account details.", `<button class="button button-primary" data-page="open">＋ Open account</button>`)}<article class="panel table-panel"><div class="toolbar"><div class="panel-head" style="margin:0"><div><h2>Customer accounts</h2><p>${list.length} of ${data.accounts.length} accounts</p></div></div><label class="searchbox"><span>⌕</span><input id="accountSearch" type="search" placeholder="Search name, account or email" value="${escapeHtml(searchText)}" autocomplete="off"></label></div><div class="table-wrap"><table class="data-table"><thead><tr><th>Customer</th><th>Account number</th><th>Mobile</th><th>Balance</th><th>Status</th><th>Details</th></tr></thead><tbody>${rows || `<tr><td colspan="6"><div class="empty-state">No matching accounts found.</div></td></tr>`}</tbody></table></div></article>${detailMarkup}`;
  }

  function transactionsPage() {
    const list = orderedTransactions(data.transactions);
    const deposits = list.filter((tx) => tx.kind === "deposit" || tx.kind === "transferIn").length;
    const out = list.filter((tx) => tx.kind === "withdraw" || tx.kind === "transferOut").length;
    return `${pageHeading("Transactions", "Review the recent activity recorded in your demo banking system.", `<button class="button button-primary" data-action="transaction" data-kind="deposit">＋ New transaction</button>`)}<section class="stat-grid"><article class="stat-card"><div><div class="stat-label">All records</div><div class="stat-value">${list.length}</div><div class="stat-note">Stored in this browser demo</div></div><span class="stat-icon blue">▤</span></article><article class="stat-card"><div><div class="stat-label">Money in</div><div class="stat-value">${deposits}</div><div class="stat-note">Deposits and incoming transfers</div></div><span class="stat-icon">↓</span></article><article class="stat-card"><div><div class="stat-label">Money out</div><div class="stat-value">${out}</div><div class="stat-note">Withdrawals and outgoing transfers</div></div><span class="stat-icon gold">↑</span></article></section><article class="panel table-panel"><div class="account-list-head"><div><h2>Mini statement</h2><p class="form-subtitle" style="margin:5px 0 0">Most recent transactions appear first.</p></div><span class="type-pill">Last ${Math.min(list.length, 100)} records</span></div><div class="table-wrap"><table class="data-table"><thead><tr><th>Customer</th><th>Activity</th><th>Date</th><th>Reference</th><th>Amount</th><th>Status</th></tr></thead><tbody>${transactionRows(list.slice(0, 100), true)}</tbody></table></div></article><div class="callout">Each account keeps up to 10 recent entries in its mini statement, matching the C program's history limit.</div>`;
  }

  function openAccountPage() {
    return `${pageHeading("Open a demo account", "Enter fictional customer details to create a sample ABC Bank account.")}
      <div class="form-layout"><article class="panel form-panel"><h2>Customer registration</h2><p class="form-subtitle">Fields follow the account information used in your C program.</p><form id="accountForm"><div class="form-grid">
        <div class="field"><label for="fullName">Full name *</label><input id="fullName" name="name" maxlength="59" required placeholder="Enter customer name"></div>
        <div class="field"><label for="fatherName">Father's name</label><input id="fatherName" name="father" maxlength="59" placeholder="Enter father's name"></div>
        <div class="field"><label for="age">Age *</label><input id="age" name="age" type="number" min="18" max="120" required placeholder="18 or above"></div>
        <div class="field"><label for="gender">Gender</label><select id="gender" name="gender"><option value="">Choose an option</option><option>Female</option><option>Male</option><option>Non-binary</option><option>Prefer not to say</option></select></div>
        <div class="field"><label for="phone">10-digit mobile number *</label><input id="phone" name="phone" inputmode="numeric" pattern="[0-9]{10}" maxlength="10" required placeholder="10 digits"></div>
        <div class="field"><label for="email">Email address</label><input id="email" name="email" type="email" maxlength="69" placeholder="name@example.test"></div>
        <div class="field full"><label for="address">Full address</label><textarea id="address" name="address" maxlength="99" placeholder="Street and house details"></textarea></div>
        <div class="field"><label for="city">City</label><input id="city" name="city" maxlength="39" placeholder="City"></div>
        <div class="field"><label for="pinCode">6-digit PIN code *</label><input id="pinCode" name="pinCode" inputmode="numeric" pattern="[0-9]{6}" maxlength="6" required placeholder="6 digits"></div>
        <div class="field"><label for="aadhaar">Fictional 12-digit demo value *</label><input id="aadhaar" name="aadhaar" inputmode="numeric" pattern="[0-9]{12}" maxlength="12" required placeholder="Made-up 12-digit value"><span class="field-help">Enter sample digits only. Do not use a real identity number.</span></div>
        <div class="field"><label for="pin">Create 4-digit bank PIN *</label><input id="pin" name="pin" type="password" inputmode="numeric" pattern="[0-9]{4}" maxlength="4" required placeholder="4 digits"><span class="field-help">For this browser demo only. Never use your real banking PIN.</span></div>
        <div class="field"><label for="initialDeposit">Initial deposit (₹) *</label><input id="initialDeposit" name="balance" type="number" min="0" step="0.01" required value="0"></div>
      </div><div class="form-actions"><button class="button button-light" type="reset">Clear form</button><button class="button button-primary" type="submit">Create demo account →</button></div></form></article>
      <aside class="info-panel"><h3>About this demo</h3><p>This screen mirrors the registration fields in your C backend. It creates a sample account in this browser so you can demonstrate account creation without a server connection.</p><div class="info-list"><div class="info-row"><span>✓</span><span>Age must be 18 or above.</span></div><div class="info-row"><span>✓</span><span>Mobile, PIN code and demo ID values are checked for digit counts.</span></div><div class="info-row"><span>✓</span><span>New account numbers are generated from 1001 onward.</span></div><div class="info-row"><span>✓</span><span>Account data stays in this browser's local storage.</span></div></div><div class="callout">Use only fictional details. This is a student project and is not connected to a real bank.</div></aside></div>`;
  }

  function render() {
    updateHeader();
    content.innerHTML = ({ dashboard, accounts: accountsPage, transactions: transactionsPage, open: openAccountPage })[page]?.() || dashboard();
  }

  function showToast(message, isError = false) {
    toastBox.textContent = message;
    toastBox.classList.toggle("error", isError);
    toastBox.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => toastBox.classList.remove("show"), 2800);
  }

  function modal(title, subtitle, body, widthClass = "") {
    modalRoot.innerHTML = `<div class="modal-backdrop" data-action="backdrop"><section class="modal ${widthClass}" role="dialog" aria-modal="true" aria-label="${escapeHtml(title)}"><header class="modal-head"><div><h2>${escapeHtml(title)}</h2><p>${escapeHtml(subtitle)}</p></div><button class="close-modal" data-action="close-modal" aria-label="Close">×</button></header><div class="modal-body">${body}</div></section></div>`;
    const focusable = $(".modal input", modalRoot);
    if (focusable) focusable.focus();
  }

  function closeModal() { modalRoot.innerHTML = ""; }

  function loginModal() {
    modal("Sign in to ABC Bank demo", "Choose one of the sample customers or use the account you created.", `<form id="loginForm"><div class="field"><label for="loginAccount">Account number</label><input id="loginAccount" name="accNo" type="number" required placeholder="For example, 1001"></div><div class="field" style="margin-top:13px"><label for="loginPin">4-digit demo PIN</label><input id="loginPin" name="pin" type="password" inputmode="numeric" maxlength="4" required placeholder="Enter demo PIN"></div><div class="callout">Sample: account 1001 with PIN 1234. Other sample PINs: account 1002 uses 2345; account 1003 uses 3456.</div><div class="modal-actions"><button type="button" class="button button-light" data-action="close-modal">Cancel</button><button class="button button-primary" type="submit">Sign in</button></div></form>`);
  }

  function transactionModal(kind) {
    const account = activeAccount();
    if (!account) { loginModal(); showToast("Sign in to a sample account first.", true); return; }
    const kindNames = { deposit: "Deposit demo funds", withdraw: "Withdraw demo funds", transfer: "Transfer between accounts" };
    const isTransfer = kind === "transfer";
    const isDeposit = kind === "deposit";
    const options = data.accounts.filter((item) => item.accNo !== account.accNo).map((item) => `<option value="${item.accNo}">${escapeHtml(item.name)} · ${item.accNo}</option>`).join("");
    const transferField = isTransfer ? `<div class="field" style="margin-top:13px"><label for="receiver">Receiver account</label><select id="receiver" name="receiver" required><option value="">Choose a demo account</option>${options}</select></div>` : "";
    const actionWord = isDeposit ? "Add" : isTransfer ? "Send" : "Withdraw";
    modal(kindNames[kind] || "Banking transaction", `Account ${account.accNo} · ${account.name} · Balance ${money(account.balance)}`, `<form id="transactionForm" data-kind="${kind}"><div class="field"><label for="amount">Amount (₹)</label><input id="amount" name="amount" type="number" min="0.01" step="0.01" required placeholder="Enter amount"></div>${transferField}<div class="callout">This action changes sample balances saved in this browser only.</div><div class="modal-actions"><button type="button" class="button button-light" data-action="close-modal">Cancel</button><button class="button button-primary" type="submit">${actionWord} funds</button></div></form>`);
  }

  function accountDetailsModal(id) {
    const account = accountById(id);
    if (!account) return;
    const recent = orderedTransactions(data.transactions.filter((tx) => tx.accountId === account.accNo)).slice(0, 4);
    modal("Account details", `Customer account ${account.accNo}`, `<div class="account-details"><div class="detail-box"><span>Customer</span><b>${escapeHtml(account.name)}</b></div><div class="detail-box"><span>Father's name</span><b>${escapeHtml(account.father || "—")}</b></div><div class="detail-box"><span>Age / gender</span><b>${escapeHtml(account.age || "—")} / ${escapeHtml(account.gender || "—")}</b></div><div class="detail-box"><span>Mobile</span><b>••••••${escapeHtml(String(account.phone || "").slice(-4))}</b></div><div class="detail-box"><span>Email</span><b>${escapeHtml(account.email || "—")}</b></div><div class="detail-box"><span>City</span><b>${escapeHtml(account.city || "—")}</b></div><div class="detail-box"><span>PIN code</span><b>${escapeHtml(account.pinCode || "—")}</b></div><div class="detail-box"><span>Demo ID value</span><b>${account.aadhaar ? `XXXX-XXXX-${escapeHtml(String(account.aadhaar).slice(-4))}` : "—"}</b></div><div class="detail-box"><span>Balance</span><b>${money(account.balance)}</b></div></div><h3 class="detail-subhead">Mini statement</h3><div class="table-wrap"><table class="data-table"><thead><tr><th>Activity</th><th>Date</th><th>Amount</th></tr></thead><tbody>${recent.length ? recent.map((tx) => `<tr><td>${escapeHtml(tx.description)}</td><td>${stamp(tx.at)}</td><td class="${transactionTone(tx.kind)}">${transactionSign(tx.kind)}${money(tx.amount)}</td></tr>`).join("") : `<tr><td colspan="3">No transactions yet.</td></tr>`}</tbody></table></div><div class="modal-actions"><button class="button button-light" data-action="close-modal">Close</button><button class="button button-primary" data-action="switch-account" data-id="${account.accNo}">Use this account</button></div>`);
  }

  function addTransaction(accountId, kind, amount, other = null, description = "") {
    const tx = { id: Date.now() + Math.floor(Math.random() * 10000), accountId: Number(accountId), kind, amount: Number(amount), other: other === null ? null : Number(other), at: new Date().toISOString(), description };
    data.transactions.push(tx);
    return tx;
  }

  function switchPage(nextPage) {
    if (!["dashboard", "accounts", "transactions", "open"].includes(nextPage)) return;
    page = nextPage;
    searchText = "";
    selectedAccountId = null;
    $("#sidebar").classList.remove("open");
    render();
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  document.addEventListener("click", (event) => {
    const target = event.target.closest("[data-page], [data-action], #loginButton, #resetDemo, #menuToggle");
    if (!target) return;
    if (target.matches("#menuToggle")) { $("#sidebar").classList.toggle("open"); return; }
    if (target.matches("#loginButton") || target.dataset.action === "login") { loginModal(); return; }
    if (target.matches("#resetDemo")) {
      if (window.confirm("Reset the sample accounts and transactions for this browser demo?")) {
        data = demoData(); saveData(); page = "dashboard"; searchText = ""; selectedAccountId = null; closeModal(); render(); showToast("Demo data reset to the original sample accounts.");
      }
      return;
    }
    if (target.dataset.page) { switchPage(target.dataset.page); return; }
    const action = target.dataset.action;
    if (action === "transaction") { transactionModal(target.dataset.kind || "deposit"); return; }
    if (action === "close-modal" || (action === "backdrop" && event.target === target)) { closeModal(); return; }
    if (action === "account-details") { accountDetailsModal(target.dataset.id); return; }
    if (action === "switch-account") { data.activeId = Number(target.dataset.id); saveData(); closeModal(); render(); showToast(`Now viewing account ${data.activeId}.`); return; }
    if (action === "close-details") { selectedAccountId = null; render(); return; }
  });

  document.addEventListener("input", (event) => {
    if (event.target.id === "accountSearch") {
      const start = event.target.selectionStart;
      searchText = event.target.value;
      render();
      const input = $("#accountSearch");
      input.focus();
      input.setSelectionRange(start, start);
    }
  });

  document.addEventListener("submit", (event) => {
    const form = event.target;
    if (form.id === "accountForm") {
      event.preventDefault();
      const fields = new FormData(form);
      const age = Number(fields.get("age"));
      const phone = String(fields.get("phone") || "");
      const pinCode = String(fields.get("pinCode") || "");
      const aadhaar = String(fields.get("aadhaar") || "");
      const pin = String(fields.get("pin") || "");
      const balance = Number(fields.get("balance"));
      if (age < 18 || age > 120) { showToast("Age must be from 18 to 120.", true); return; }
      if (!/^\d{10}$/.test(phone) || !/^\d{6}$/.test(pinCode) || !/^\d{12}$/.test(aadhaar) || !/^\d{4}$/.test(pin)) { showToast("Check the mobile, PIN code, demo ID and 4-digit PIN fields.", true); return; }
      if (!Number.isFinite(balance) || balance < 0) { showToast("Enter a valid initial deposit.", true); return; }
      if (data.accounts.length >= 100) { showToast("The demo account limit of 100 has been reached.", true); return; }
      const account = { accNo: Number(data.nextAcc) || 1001, name: String(fields.get("name")).trim(), father: String(fields.get("father") || "").trim(), age, gender: String(fields.get("gender") || ""), phone, email: String(fields.get("email") || "").trim(), address: String(fields.get("address") || "").trim(), city: String(fields.get("city") || "").trim(), pinCode, aadhaar, pin, balance, createdAt: new Date().toISOString() };
      if (!account.name) { showToast("Enter the customer's full name.", true); return; }
      data.nextAcc = account.accNo + 1;
      data.accounts.push(account);
      addTransaction(account.accNo, "created", balance, null, "Account successfully created");
      data.activeId = account.accNo;
      saveData();
      page = "dashboard";
      render();
      showToast(`Account ${account.accNo} created. Your demo account is ready.`);
      return;
    }
    if (form.id === "loginForm") {
      event.preventDefault();
      const fields = new FormData(form);
      const account = accountById(fields.get("accNo"));
      if (!account || account.pin !== String(fields.get("pin"))) { showToast("Account number or demo PIN is incorrect.", true); return; }
      data.activeId = account.accNo;
      saveData(); closeModal(); render(); showToast(`Welcome, ${account.name}.`);
      return;
    }
    if (form.id === "transactionForm") {
      event.preventDefault();
      const kind = form.dataset.kind;
      const fields = new FormData(form);
      const account = activeAccount();
      const amount = Number(fields.get("amount"));
      if (!account) { showToast("Sign in to a sample account first.", true); return; }
      if (!Number.isFinite(amount) || amount <= 0) { showToast("Enter an amount greater than zero.", true); return; }
      if (kind === "deposit") {
        account.balance = Number(account.balance) + amount;
        addTransaction(account.accNo, "deposit", amount, null, `Deposited ${money(amount)}`);
      } else if (kind === "withdraw") {
        if (amount > Number(account.balance)) { showToast("Insufficient demo balance for this withdrawal.", true); return; }
        account.balance = Number(account.balance) - amount;
        addTransaction(account.accNo, "withdraw", amount, null, `Withdrawn ${money(amount)}`);
      } else if (kind === "transfer") {
        const receiverId = Number(fields.get("receiver"));
        const receiver = accountById(receiverId);
        if (!receiver || receiver.accNo === account.accNo) { showToast("Choose a different sample receiver account.", true); return; }
        if (amount > Number(account.balance)) { showToast("Insufficient demo balance for this transfer.", true); return; }
        account.balance = Number(account.balance) - amount;
        receiver.balance = Number(receiver.balance) + amount;
        addTransaction(account.accNo, "transferOut", amount, receiver.accNo, `Transferred ${money(amount)} to ${receiver.accNo}`);
        addTransaction(receiver.accNo, "transferIn", amount, account.accNo, `Received ${money(amount)} from ${account.accNo}`);
      }
      saveData(); closeModal(); render(); showToast("Demo transaction completed and added to the mini statement.");
    }
  });

  document.addEventListener("keydown", (event) => {
    if (event.key === "Escape" && modalRoot.innerHTML) closeModal();
  });

  window.addEventListener("storage", (event) => {
    if (event.key === STORE_KEY) { data = loadData(); render(); }
  });

  render();
})();
