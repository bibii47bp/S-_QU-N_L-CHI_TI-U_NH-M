# So_quan_ly_chi_tieu
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Group Expense & Debt Splitter (DSA + Greedy)</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #18202c;
      --muted: #5c687a;
      --primary: #0f52ba;
      --primary-hover: #0b3f91;
      --border: #dfe5ee;
      --ok-bg: #e7f6ec;
      --ok-text: #136f38;
      --warn-bg: #fff3e0;
      --warn-text: #9a4d00;
      --err-bg: #fdecea;
      --err-text: #a61b1b;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); line-height: 1.5; }
    header {
      background: var(--card); border-bottom: 1px solid var(--border);
      padding: 12px 20px; display: flex; flex-wrap: wrap; gap: 12px;
      align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 20;
    }
    .brand { font-weight: 700; font-size: 17px; color: var(--primary); }
    .container { max-width: 1180px; margin: 20px auto; padding: 0 16px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 10px;
      padding: 16px; margin-bottom: 16px; box-shadow: 0 1px 3px rgba(0,0,0,0.03);
    }
    h1, h2, h3 { margin: 0 0 10px; }
    h2 { font-size: 18px; }
    h3 { font-size: 15px; }
    .grid { display: grid; gap: 12px; }
    .grid-2 { grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); }
    .grid-3 { grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
    label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 4px; color: var(--muted); }
    input, select, textarea {
      width: 100%; padding: 8px 10px; border: 1px solid var(--border); border-radius: 7px;
      font-size: 14px; background: #fff; color: var(--text);
    }
    button {
      padding: 8px 13px; border: 1px solid transparent; border-radius: 7px;
      font-size: 13px; font-weight: 600; cursor: pointer; background: var(--primary); color: #fff;
    }
    button:hover { background: var(--primary-hover); }
    button.secondary { background: #eef2f7; color: var(--text); border-color: var(--border); }
    button.secondary:hover { background: #e2e8f0; }
    button.danger { background: #c62828; color: #fff; }
    button.success { background: #1e7e34; color: #fff; }
    button:disabled { opacity: 0.45; cursor: not-allowed; }
    .row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    .badge {
      display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 12px; font-weight: 600;
    }
    .badge-ok { background: var(--ok-bg); color: var(--ok-text); }
    .badge-warn { background: var(--warn-bg); color: var(--warn-text); }
    .badge-err { background: var(--err-bg); color: var(--err-text); }
    table { width: 100%; border-collapse: collapse; margin-top: 8px; font-size: 13.5px; }
    th, td { border-bottom: 1px solid var(--border); padding: 8px; text-align: left; vertical-align: top; }
    th { background: #f8fafc; font-weight: 700; }
    .pos { color: var(--ok-text); font-weight: 700; }
    .neg { color: var(--err-text); font-weight: 700; }
    .zero { color: var(--muted); font-weight: 600; }
    .tabs { display: flex; flex-wrap: wrap; gap: 6px; border-bottom: 1px solid var(--border); padding-bottom: 10px; margin-bottom: 14px; }
    .tabs button.active { background: var(--primary); color: #fff; }
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(15,23,42,0.45);
      display: none; align-items: center; justify-content: center; padding: 16px; z-index: 50;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: #fff; border-radius: 10px; max-width: 640px; width: 100%;
      max-height: 88vh; overflow-y: auto; padding: 18px; border: 1px solid var(--border);
    }
    .toast {
      position: fixed; right: 16px; bottom: 16px; background: #18202c; color: #fff;
      padding: 10px 14px; border-radius: 8px; font-size: 13.5px; z-index: 60; display: none;
    }
    .toast.show { display: block; }
    .proof-img { max-width: 240px; max-height: 180px; border-radius: 6px; border: 1px solid var(--border); display: block; margin-top: 6px; }
    .member-check { display: flex; align-items: center; gap: 6px; padding: 6px 8px; border: 1px solid var(--border); border-radius: 6px; }
    .member-check input[type="checkbox"] { width: auto; }
  </style>
</head>
<body>
  <header>
    <div class="brand">Group Expense Splitter • Greedy + Heap + Undo/Redo</div>
    <div class="row" id="headerUserArea"></div>
  </header>

  <div class="container">
    <!-- MÀN HÌNH ĐĂNG NHẬP / ĐĂNG KÝ NHANH -->
    <section id="authView" class="card">
      <h2>Đăng nhập hoặc Tạo tài khoản thử nghiệm (Mock)</h2>
      <p class="badge badge-warn">Lưu ý: Chỉ dùng dữ liệu giả lập khi test/demo, không dùng STK/PIN/SĐT thật.</p>
      <div class="row" style="margin: 12px 0;">
        <button id="btnShowLogin" class="secondary" onclick="setAuthTab('login')">Đăng nhập</button>
        <button id="btnShowRegister" onclick="setAuthTab('register')">Đăng ký nhanh</button>
        <span style="font-size:13px; color:var(--muted);">Chuyển nhanh tài khoản mẫu:</span>
        <button class="secondary" onclick="quickLogin('U01')">An (U01)</button>
        <button class="secondary" onclick="quickLogin('U02')">Bình (U02)</button>
        <button class="secondary" onclick="quickLogin('U03')">Chi (U03)</button>
        <button class="secondary" onclick="quickLogin('U04')">Dũng (U04)</button>
      </div>

      <div id="loginBox" class="grid grid-3" style="display:none;">
        <div>
          <label>Chọn tài khoản hoặc nhập Email/SĐT</label>
          <input id="loginContact" placeholder="VD: an.demo@example.com hoặc 0900000001" />
        </div>
        <div>
          <label>Mã PIN 4 số</label>
          <input id="loginPin" type="password" maxlength="4" placeholder="1234" />
        </div>
        <div style="display:flex; align-items:flex-end;">
          <button onclick="handleLogin()" style="width:100%;">Đăng nhập</button>
        </div>
      </div>

      <div id="registerBox" class="grid grid-3">
        <div>
          <label>Tên hiển thị *</label>
          <input id="regName" placeholder="VD: Võ Minh Khang" />
        </div>
        <div>
          <label>Mã PIN 4 số *</label>
          <input id="regPin" type="password" maxlength="4" placeholder="1234" />
        </div>
        <div>
          <label>Email hoặc SĐT *</label>
          <input id="regContact" placeholder="VD: khang.demo@example.com" />
        </div>
        <div>
          <label>Ngân hàng nhận tiền (tùy chọn)</label>
          <input id="regBank" placeholder="VD: DemoBank" />
        </div>
        <div>
          <label>Số tài khoản (STK - tùy chọn)</label>
          <input id="regAccount" placeholder="VD: 9999888877" />
        </div>
        <div style="display:flex; align-items:flex-end;">
          <button onclick="handleRegister()" style="width:100%;">Tạo tài khoản & Vào hệ thống</button>
        </div>
      </div>
    </section>

    <!-- MÀN HÌNH CHÍNH SAU KHI ĐĂNG NHẬP -->
    <main id="appView" style="display:none;">
      <!-- Dashboard cá nhân -->
      <div class="card">
        <div class="row" style="justify-content:space-between;">
          <div>
            <h2 id="welcomeTitle">Xin chào</h2>
            <div id="personalSummary" class="row" style="margin-top:6px;"></div>
          </div>
          <div class="row">
            <button class="secondary" onclick="openNotificationsModal()">Thông báo nhắc nợ (<span id="unreadNotiCount">0</span>)</button>
            <button class="secondary" onclick="openProfileModal()">Hồ sơ & STK</button>
            <button class="danger" onclick="resetDemoData()">Reset dữ liệu mẫu</button>
          </div>
        </div>
      </div>

      <!-- Tạo nhóm & Tham gia nhóm bằng mã mời -->
      <div class="grid grid-2">
        <div class="card">
          <h3>Tạo nhóm mới (Tối đa 100 thành viên)</h3>
          <div class="row">
            <input id="newGroupName" placeholder="VD: Du lịch Đà Lạt hoặc Tiền nhà KTX" style="flex:1; min-width:200px;" />
            <button onclick="handleCreateGroup()">Tạo nhóm</button>
          </div>
        </div>

        <div class="card">
          <h3>Tham gia nhóm bằng mã mời</h3>
          <p style="font-size:13px; color:var(--muted); margin:0 0 8px;">Nhập mã 6 ký tự từ Admin nhóm. Yêu cầu vào hàng đợi chờ duyệt.</p>
          <div class="row">
            <input id="joinInviteCode" maxlength="6" placeholder="VD: 8VQ86H" style="max-width:160px; text-transform:uppercase;" />
            <button onclick="handleRequestJoinGroup()">Gửi yêu cầu tham gia</button>
          </div>
        </div>
      </div>

      <!-- Danh sách nhóm -->
      <div class="card">
        <h3>Danh sách nhóm của bạn (Bấm "Mở chi tiết" để xem giao diện nhóm)</h3>
        <div id="groupsList"></div>
      </div>

      <!-- Giao diện Chi tiết Nhóm -->
      <section id="groupDetailSection" class="card" style="display:none;">
        <div class="row" style="justify-content:space-between; margin-bottom:10px;">
          <div>
            <h2 id="detailGroupTitle">Chi tiết nhóm</h2>
            <div id="detailGroupMeta" class="row" style="margin-top:4px;"></div>
          </div>
          <button class="secondary" onclick="closeGroupDetail()">Đóng chi tiết nhóm</button>
        </div>

        <div class="tabs">
          <button id="tab-expenses" class="active" onclick="switchGroupTab('expenses')">1. Khoản chi & Lọc</button>
          <button id="tab-settlement" class="secondary" onclick="switchGroupTab('settlement')">2. Số dư & Cân đối Greedy</button>
          <button id="tab-repayments" class="secondary" onclick="switchGroupTab('repayments')">3. Hoàn trả & Minh chứng</button>
          <button id="tab-members" class="secondary" onclick="switchGroupTab('members')">4. Thành viên & Mã duyệt</button>
          <button id="tab-history" class="secondary" onclick="switchGroupTab('history')">5. Undo / Redo & Lịch sử</button>
        </div>

        <!-- TAB 1: KHOẢN CHI & LỌC -->
        <div id="panel-expenses">
          <h3>Thêm khoản chi mới</h3>
          <div class="grid grid-3">
            <div>
              <label>Tên / Nội dung khoản chi *</label>
              <input id="expDesc" placeholder="VD: Tiền ăn tối, Khách sạn..." />
            </div>
            <div>
              <label>Số tiền (VNĐ, > 0) *</label>
              <input id="expAmount" type="number" min="1" step="1" placeholder="VD: 600000" />
            </div>
            <div>
              <label>Ngày phát sinh *</label>
              <input id="expDate" type="date" />
            </div>
            <div>
              <label>Người thanh toán *</label>
              <select id="expPayer"></select>
            </div>
            <div>
              <label>Hình thức chia tiền *</label>
              <select id="expSplitMethod" onchange="renderSplitInputs()">
                <option value="equal">Chia đều</option>
                <option value="percentage">Chia theo phần trăm (tổng = 100%)</option>
                <option value="weight">Chia theo trọng số (> 0)</option>
              </select>
            </div>
            <div>
              <label>Ghi chú</label>
              <input id="expNote" placeholder="Tùy chọn" />
            </div>
          </div>

          <div style="margin-top:12px;">
            <label>Thành viên tham gia & cấu hình chia *</label>
            <div class="row" style="margin-bottom:8px;">
              <button type="button" class="secondary" onclick="toggleAllParticipants(true)">Chọn tất cả</button>
              <button type="button" class="secondary" onclick="toggleAllParticipants(false)">Bỏ chọn tất cả</button>
            </div>
            <div id="expParticipantsBox" class="grid grid-3"></div>
          </div>

          <div class="row" style="margin-top:12px;">
            <button onclick="handleAddExpense()">Lưu khoản chi</button>
          </div>

          <hr style="border:none; border-top:1px solid var(--border); margin:18px 0;" />

          <h3>Tra cứu mã khoản chi & Lọc khoảng tiền (Binary Search)</h3>
          <div class="grid grid-3">
            <div>
              <label>Tìm chính xác theo Mã khoản chi</label>
              <div class="row">
                <input id="searchExpId" placeholder="VD: E-1001" style="flex:1;" />
                <button class="secondary" onclick="handleSearchById()">Tìm</button>
              </div>
            </div>
            <div>
              <label>Khoảng tiền từ (VNĐ)</label>
              <input id="filterMin" type="number" min="0" placeholder="VD: 100000" />
            </div>
            <div>
              <label>Đến (VNĐ)</label>
              <div class="row">
                <input id="filterMax" type="number" min="0" placeholder="VD: 1000000" style="flex:1;" />
                <button class="secondary" onclick="handleFilterByRange()">Lọc</button>
                <button class="secondary" onclick="clearExpenseFilter()">Bỏ lọc</button>
              </div>
            </div>
          </div>
          <div id="suggestedRanges" class="row" style="margin-top:8px;"></div>

          <div id="expensesTableWrap" style="margin-top:10px;"></div>
        </div>

        <!-- TAB 2: SỐ DƯ & CÂN ĐỐI GREEDY -->
        <div id="panel-settlement" style="display:none;">
          <h3>Bảng công nợ từng thành viên (B_current = Paid - Share + RepSent - RepRecv)</h3>
          <p style="font-size:13px; color:var(--muted); margin:0 0 8px;">
            Tổng số dư toàn nhóm: <strong id="sumBalanceCheck">0đ</strong>
          </p>
          <div id="balancesTableWrap"></div>

          <h3 style="margin-top:18px;">Gợi ý chuyển khoản tối ưu (Thuật toán Greedy + Max/Min Heap)</h3>
          <div id="greedySettlementsWrap"></div>
        </div>

        <!-- TAB 3: HOÀN TRẢ & MINH CHỨNG -->
        <div id="panel-repayments" style="display:none;">
          <h3>Ghi nhận hoàn trả kèm minh chứng (Xác nhận 2 bước)</h3>
          <p style="font-size:13px; color:var(--muted); margin:0 0 10px;">
            Khi gửi khoản hoàn trả kèm ảnh minh chứng, trạng thái là <strong>Chờ xác nhận</strong>; chỉ khi người nhận bấm <strong>Xác nhận đã nhận tiền</strong> thì mới trừ vào số dư công nợ.
          </p>
          <div class="grid grid-3">
            <div>
              <label>Người chuyển tiền</label>
              <select id="repFrom"></select>
            </div>
            <div>
              <label>Người nhận tiền</label>
              <select id="repTo"></select>
            </div>
            <div>
              <label>Số tiền hoàn trả (VNĐ)</label>
              <input id="repAmount" type="number" min="1" step="1" placeholder="VD: 150000" />
            </div>
            <div>
              <label>Ảnh biên lai / minh chứng chuyển khoản</label>
              <input id="repProofFile" type="file" accept="image/*" />
            </div>
            <div>
              <label>Ghi chú / Mã tham chiếu</label>
              <input id="repNote" placeholder="VD: CK VietQR đợt 1" />
            </div>
            <div style="display:flex; align-items:flex-end;">
              <button onclick="handleCreateRepayment()" style="width:100%;">Gửi khoản hoàn trả</button>
            </div>
          </div>

          <h3 style="margin-top:18px;">Danh sách khoản hoàn trả trong nhóm</h3>
          <div id="repaymentsTableWrap"></div>
        </div>

        <!-- TAB 4: THÀNH VIÊN & MÃ DUYỆT -->
        <div id="panel-members" style="display:none;">
          <div class="grid grid-2">
            <div>
              <h3>Mã mời vào nhóm (Dành cho Admin)</h3>
              <div class="row">
                <button id="btnGenInvite" onclick="handleGenerateInviteCode()">Tạo mã mời 6 ký tự</button>
                <span id="currentInviteDisplay" class="badge badge-ok">Chưa tạo mã</span>
              </div>
            </div>
            <div>
              <h3>Thêm thành viên trực tiếp (Tối đa 100 người)</h3>
              <div class="row">
                <select id="directAddUserSelect" style="flex:1;"></select>
                <button onclick="handleDirectAddMember()">Thêm vào nhóm</button>
              </div>
            </div>
          </div>

          <h3 style="margin-top:16px;">Hàng đợi chờ duyệt vào nhóm (FIFO Queue)</h3>
          <div id="pendingQueueWrap"></div>

          <h3 style="margin-top:16px;">Danh sách thành viên hiện tại</h3>
          <div id="membersTableWrap"></div>
        </div>

        <!-- TAB 5: UNDO / REDO & LỊCH SỬ -->
        <div id="panel-history" style="display:none;">
          <div class="row" style="margin-bottom:10px;">
            <button id="btnUndo" onclick="handleUndo()">Undo (Hoàn tác)</button>
            <button id="btnRedo" class="secondary" onclick="handleRedo()">Redo (Làm lại)</button>
          </div>
          <h3>Nhật ký thao tác (ActionHistory)</h3>
          <div id="historyTableWrap"></div>
        </div>
      </section>
    </main>
  </div>

  <!-- MODAL CHI TIẾT KHOẢN CHI / THÔNG BÁO / HỒ SƠ -->
  <div id="modalBackdrop" class="modal-backdrop" onclick="if(event.target===this)closeModal()">
    <div class="modal" id="modalContent"></div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    const STORAGE_KEY = "group_expense_splitter_v1";
    const MAX_MEMBERS_PER_GROUP = 100;

    function nowISO() {
      const d = new Date();
      const pad = (n) => String(n).padStart(2, "0");
      return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
    }

    function todayDate() {
      return new Date().toISOString().slice(0, 10);
    }

    function formatVND(num) {
      const n = Math.round(Number(num) || 0);
      return n.toLocaleString("vi-VN") + "đ";
    }

    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => el.classList.remove("show"), 3200);
    }

    // --- MAX-HEAP & MIN-HEAP (PHỤC VỤ THUẬT TOÁN GREEDY CÂN ĐỐI CÔNG NỢ) ---
    class BinaryHeap {
      constructor(comparator) {
        this.data = [];
        this.cmp = comparator; // trả về < 0 nếu a có độ ưu tiên cao hơn b
      }
      size() { return this.data.length; }
      push(item) {
        this.data.push(item);
        this._siftUp(this.data.length - 1);
      }
      pop() {
        if (this.data.length === 0) return null;
        const top = this.data[0];
        const last = this.data.pop();
        if (this.data.length > 0) {
          this.data[0] = last;
          this._siftDown(0);
        }
        return top;
      }
      _siftUp(idx) {
        while (idx > 0) {
          const parent = Math.floor((idx - 1) / 2);
          if (this.cmp(this.data[idx], this.data[parent]) < 0) {
            [this.data[idx], this.data[parent]] = [this.data[parent], this.data[idx]];
            idx = parent;
          } else break;
        }
      }
      _siftDown(idx) {
        const n = this.data.length;
        while (true) {
          let best = idx;
          const left = 2 * idx + 1;
          const right = 2 * idx + 2;
          if (left < n && this.cmp(this.data[left], this.data[best]) < 0) best = left;
          if (right < n && this.cmp(this.data[right], this.data[best]) < 0) best = right;
          if (best !== idx) {
            [this.data[idx], this.data[best]] = [this.data[best], this.data[idx]];
            idx = best;
          } else break;
        }
      }
    }

    function createInitialState() {
      const now = nowISO();
      const g1 = "GRP-01";
      return {
        currentUserId: null,
        users: {
          "U01": { user_id: "U01", name: "An", pin: "1234", contact: "an.demo@example.com", bank: "DemoBank", account: "99990001" },
          "U02": { user_id: "U02", name: "Bình", pin: "1234", contact: "binh.demo@example.com", bank: "DemoBank", account: "99990002" },
          "U03": { user_id: "U03", name: "Chi", pin: "1234", contact: "chi.demo@example.com", bank: "DemoBank", account: "99990003" },
          "U04": { user_id: "U04", name: "Dũng", pin: "1234", contact: "dung.demo@example.com", bank: "DemoBank", account: "99990004" }
        },
        // Hash Table ánh xạ mã mời (chuẩn hóa chữ hoa) -> group_id
        inviteCodes: {
          "DEMO01": g1
        },
        groups: {
          [g1]: {
            group_id: g1,
            group_name: "Chuyến đi Vũng Tàu (Mẫu)",
            admin_id: "U01",
            created_at: now,
            // Hash Table member_id -> member object
            members: {
              "U01": { member_id: "U01", name: "An", joined_at: now, is_active: true },
              "U02": { member_id: "U02", name: "Bình", joined_at: now, is_active: true },
              "U03": { member_id: "U03", name: "Chi", joined_at: now, is_active: true },
              "U04": { member_id: "U04", name: "Dũng", joined_at: now, is_active: true }
            },
            // FIFO Queue lưu yêu cầu tham gia chờ Admin duyệt
            pendingQueue: [],
            // Mảng động lưu các khoản chi theo thứ tự thời gian
            expenses: [
              {
                expense_id: "EXP-1001",
                description: "Đặt phòng khách sạn",
                amount: 1200000,
                payer_id: "U01",
                created_by: "U01",
                expense_date: todayDate(),
                created_at: now,
                updated_at: now,
                split_method: "equal",
                note: "Chia đều 4 người",
                allocations: [
                  { member_id: "U01", share_amount: 300000 },
                  { member_id: "U02", share_amount: 300000 },
                  { member_id: "U03", share_amount: 300000 },
                  { member_id: "U04", share_amount: 300000 }
                ]
              }
            ],
            repayments: [],
            history: [
              {
                history_id: "HIS-1",
                action_type: "ADD_EXPENSE",
                entity_id: "EXP-1001",
                created_at: now,
                summary: "An tạo khoản chi 'Đặt phòng khách sạn' (1.200.000đ)"
              }
            ],
            undoStack: [],
            redoStack: []
          }
        },
        notifications: []
      };
    }

    let state = loadState();
    let activeGroupId = null;
    let activeGroupTab = "expenses";
    let filteredExpenseIds = null; // null = hiển thị tất cả

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) {
          const init = createInitialState();
          saveState(init);
          return init;
        }
        return JSON.parse(raw);
      } catch (e) {
        return createInitialState();
      }
    }

    function saveState(nextState = state) {
      state = nextState;
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function resetDemoData() {
      activeGroupId = null;
      filteredExpenseIds = null;
      saveState(createInitialState());
      renderAll();
      showToast("Đã khôi phục dữ liệu mẫu ban đầu.");
    }

    // --- ĐĂNG NHẬP & HỒ SƠ ---
    function setAuthTab(tab) {
      document.getElementById("loginBox").style.display = tab === "login" ? "grid" : "none";
      document.getElementById("registerBox").style.display = tab === "register" ? "grid" : "none";
      document.getElementById("btnShowLogin").className = tab === "login" ? "" : "secondary";
      document.getElementById("btnShowRegister").className = tab === "register" ? "" : "secondary";
    }

    function quickLogin(userId) {
      if (!state.users[userId]) return;
      state.currentUserId = userId;
      saveState();
      renderAll();
      showToast(`Đã đăng nhập tài khoản ${state.users[userId].name}.`);
    }

    function handleLogin() {
      const contact = document.getElementById("loginContact").value.trim().toLowerCase();
      const pin = document.getElementById("loginPin").value.trim();
      const found = Object.values(state.users).find(
        (u) => (u.contact.toLowerCase() === contact || u.user_id.toLowerCase() === contact) && u.pin === pin
      );
      if (!found) {
        alert("Không tìm thấy tài khoản hoặc mã PIN không đúng (mã PIN mặc định của tài khoản mẫu là 1234).");
        return;
      }
      state.currentUserId = found.user_id;
      saveState();
      renderAll();
      showToast(`Chào mừng ${found.name} quay lại!`);
    }

    function handleRegister() {
      const name = document.getElementById("regName").value.trim();
      const pin = document.getElementById("regPin").value.trim();
      const contact = document.getElementById("regContact").value.trim();
      const bank = document.getElementById("regBank").value.trim();
      const account = document.getElementById("regAccount").value.trim();

      if (!name || !/^\d{4}$/.test(pin) || !contact) {
        alert("Vui lòng nhập đầy đủ Tên hiển thị, Mã PIN gồm đúng 4 chữ số và Email/SĐT.");
        return;
      }
      const id = "U" + String(Object.keys(state.users).length + 1).padStart(2, "0") + "_" + Math.floor(10 + Math.random() * 89);
      state.users[id] = { user_id: id, name, pin, contact, bank, account };
      state.currentUserId = id;
      saveState();
      renderAll();
      showToast(`Tạo tài khoản thành công cho ${name}.`);
    }

    function logout() {
      state.currentUserId = null;
      activeGroupId = null;
      saveState();
      renderAll();
    }

    function openProfileModal() {
      const u = state.users[state.currentUserId];
      if (!u) return;
      openModal(`
        <h3>Hồ sơ cá nhân & Thông tin nhận hoàn trả</h3>
        <div class="grid grid-2">
          <div><label>Tên hiển thị</label><input id="profName" value="${escapeHtml(u.name)}" /></div>
          <div><label>Email / SĐT</label><input id="profContact" value="${escapeHtml(u.contact)}" /></div>
          <div><label>Ngân hàng</label><input id="profBank" value="${escapeHtml(u.bank || "")}" /></div>
          <div><label>Số tài khoản (STK)</label><input id="profAccount" value="${escapeHtml(u.account || "")}" /></div>
        </div>
        <div class="row" style="margin-top:12px;">
          <button onclick="saveProfile()">Lưu thay đổi</button>
          <button class="secondary" onclick="closeModal()">Đóng</button>
        </div>
      `);
    }

    function saveProfile() {
      const u = state.users[state.currentUserId];
      if (!u) return;
      const name = document.getElementById("profName").value.trim();
      if (!name) return alert("Tên hiển thị không được để trống.");
      u.name = name;
      u.contact = document.getElementById("profContact").value.trim();
      u.bank = document.getElementById("profBank").value.trim();
      u.account = document.getElementById("profAccount").value.trim();
      // Đồng bộ tên trong các nhóm
      Object.values(state.groups).forEach((g) => {
        if (g.members[u.user_id]) g.members[u.user_id].name = u.name;
      });
      saveState();
      closeModal();
      renderAll();
      showToast("Đã cập nhật hồ sơ cá nhân.");
    }

    // --- TÍNH CÔNG NỢ & THUẬT TOÁN GREEDY + HEAP ---
    function computeGroupBalances(group) {
      const balMap = {};
      Object.keys(group.members).forEach((mid) => {
        balMap[mid] = {
          member_id: mid,
          name: group.members[mid].name,
          paid: 0,
          share: 0,
          repSent: 0,
          repRecv: 0,
          balance: 0
        };
      });

      for (const exp of group.expenses) {
        if (!balMap[exp.payer_id]) {
          balMap[exp.payer_id] = { member_id: exp.payer_id, name: group.members[exp.payer_id]?.name || exp.payer_id, paid: 0, share: 0, repSent: 0, repRecv: 0, balance: 0 };
        }
        balMap[exp.payer_id].paid += exp.amount;
        for (const alloc of exp.allocations) {
          if (!balMap[alloc.member_id]) {
            balMap[alloc.member_id] = { member_id: alloc.member_id, name: group.members[alloc.member_id]?.name || alloc.member_id, paid: 0, share: 0, repSent: 0, repRecv: 0, balance: 0 };
          }
          balMap[alloc.member_id].share += alloc.share_amount;
        }
      }

      // Chỉ các khoản hoàn trả đã CONFIRMED mới trừ vào số dư công nợ
      for (const rep of group.repayments) {
        if (rep.status !== "CONFIRMED") continue;
        if (balMap[rep.from_member_id]) balMap[rep.from_member_id].repSent += rep.amount;
        if (balMap[rep.to_member_id]) balMap[rep.to_member_id].repRecv += rep.amount;
      }

      Object.values(balMap).forEach((row) => {
        row.balance = row.paid - row.share + row.repSent - row.repRecv;
      });

      return balMap;
    }

    function simplifyDebtsGreedy(group) {
      const balMap = computeGroupBalances(group);
      // Max-Heap cho chủ nợ (balance > 0 lớn nhất lên trước)
      const creditors = new BinaryHeap((a, b) => b.amount - a.amount);
      // Max-Heap cho con nợ theo giá trị tuyệt đối nợ (|balance| lớn nhất lên trước)
      const debtors = new BinaryHeap((a, b) => b.amount - a.amount);

      Object.values(balMap).forEach((row) => {
        if (row.balance > 0) creditors.push({ member_id: row.member_id, name: row.name, amount: row.balance });
        else if (row.balance < 0) debtors.push({ member_id: row.member_id, name: row.name, amount: Math.abs(row.balance) });
      });

      const transfers = [];
      while (creditors.size() > 0 && debtors.size() > 0) {
        const cred = creditors.pop();
        const debt = debtors.pop();
        const pay = Math.min(cred.amount, debt.amount);
        transfers.push({
          from_id: debt.member_id,
          from_name: debt.name,
          to_id: cred.member_id,
          to_name: cred.name,
          amount: pay
        });
        if (cred.amount - pay > 0) creditors.push({ ...cred, amount: cred.amount - pay });
        if (debt.amount - pay > 0) debtors.push({ ...debt, amount: debt.amount - pay });
      }
      return transfers;
    }

    function getGroupDebtStatus(group) {
      const balMap = computeGroupBalances(group);
      const hasDebt = Object.values(balMap).some((r) => r.balance !== 0);
      return hasDebt ? "CÓ NỢ" : "KHÔNG NỢ";
    }

    // --- NHÓM & MÃ MỜI DUYỆT THÀNH VIÊN ---
    function handleCreateGroup() {
      const name = document.getElementById("newGroupName").value.trim();
      if (!name) return alert("Vui lòng nhập tên nhóm.");
      const u = state.users[state.currentUserId];
      const gid = "GRP-" + Math.floor(1000 + Math.random() * 9000);
      const now = nowISO();
      state.groups[gid] = {
        group_id: gid,
        group_name: name,
        admin_id: u.user_id,
        created_at: now,
        members: {
          [u.user_id]: { member_id: u.user_id, name: u.name, joined_at: now, is_active: true }
        },
        pendingQueue: [],
        expenses: [],
        repayments: [],
        history: [{ history_id: "HIS-" + Date.now(), created_at: now, summary: `${u.name} tạo nhóm '${name}'` }],
        undoStack: [],
        redoStack: []
      };
      document.getElementById("newGroupName").value = "";
      activeGroupId = gid;
      saveState();
      renderAll();
      showToast(`Đã tạo nhóm "${name}".`);
    }

    function handleRequestJoinGroup() {
      const code = document.getElementById("joinInviteCode").value.trim().toUpperCase();
      if (!code) return alert("Vui lòng nhập mã mời 6 ký tự.");
      const gid = state.inviteCodes[code];
      if (!gid || !state.groups[gid]) {
        alert(`Không tìm thấy nhóm nào với mã mời "${code}".`);
        return;
      }
      const group = state.groups[gid];
      const uid = state.currentUserId;
      if (group.members[uid]) {
        alert("Bạn đã là thành viên của nhóm này rồi.");
        return;
      }
      if (Object.keys(group.members).length >= MAX_MEMBERS_PER_GROUP) {
        alert(`Nhóm đã đạt giới hạn tối đa ${MAX_MEMBERS_PER_GROUP} thành viên.`);
        return;
      }
      if (group.pendingQueue.some((req) => req.user_id === uid)) {
        alert("Bạn đã gửi yêu cầu tham gia nhóm này và đang chờ Admin duyệt.");
        return;
      }
      group.pendingQueue.push({
        user_id: uid,
        name: state.users[uid].name,
        requested_at: nowISO()
      });
      document.getElementById("joinInviteCode").value = "";
      saveState();
      renderAll();
      showToast(`Đã gửi yêu cầu vào nhóm "${group.group_name}". Chờ Admin duyệt.`);
    }

    function handleGenerateInviteCode() {
      const g = state.groups[activeGroupId];
      if (!g) return;
      if (g.admin_id !== state.currentUserId) {
        return alert("Chỉ Admin nhóm mới có quyền tạo mã mời.");
      }
      const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
      let code = "";
      for (let i = 0; i < 6; i++) code += chars[Math.floor(Math.random() * chars.length)];
      state.inviteCodes[code] = g.group_id;
      saveState();
      renderGroupDetail();
      showToast(`Đã tạo mã mời: ${code}`);
    }

    function handleApproveRequest(userId, approved) {
      const g = state.groups[activeGroupId];
      if (!g || g.admin_id !== state.currentUserId) return;
      const idx = g.pendingQueue.findIndex((r) => r.user_id === userId);
      if (idx === -1) return;
      const [req] = g.pendingQueue.splice(idx, 1);

      if (approved) {
        if (Object.keys(g.members).length >= MAX_MEMBERS_PER_GROUP) {
          alert(`Không thể duyệt: nhóm đã đủ ${MAX_MEMBERS_PER_GROUP} thành viên.`);
          g.pendingQueue.unshift(req);
          return;
        }
        // Thành viên mới có số dư mặc định 0đ, không tính hồi tố các khoản chi cũ
        g.members[req.user_id] = {
          member_id: req.user_id,
          name: req.name,
          joined_at: nowISO(),
          is_active: true
        };
        g.history.unshift({
          history_id: "HIS-" + Date.now(),
          created_at: nowISO(),
          summary: `Admin duyệt ${req.name} vào nhóm (số dư khởi tạo 0đ)`
        });
        showToast(`Đã duyệt ${req.name} vào nhóm.`);
      } else {
        showToast(`Đã từ chối yêu cầu của ${req.name}.`);
      }
      saveState();
      renderAll();
    }

    function handleDirectAddMember() {
      const g = state.groups[activeGroupId];
      if (!g) return;
      if (Object.keys(g.members).length >= MAX_MEMBERS_PER_GROUP) {
        return alert(`Nhóm đã đạt giới hạn tối đa ${MAX_MEMBERS_PER_GROUP} thành viên.`);
      }
      const uid = document.getElementById("directAddUserSelect").value;
      if (!uid || !state.users[uid]) return;
      if (g.members[uid]) return alert("Thành viên này đã có trong nhóm.");
      g.members[uid] = {
        member_id: uid,
        name: state.users[uid].name,
        joined_at: nowISO(),
        is_active: true
      };
      g.history.unshift({
        history_id: "HIS-" + Date.now(),
        created_at: nowISO(),
        summary: `Thêm thành viên ${state.users[uid].name} vào nhóm`
      });
      saveState();
      renderAll();
      showToast(`Đã thêm ${state.users[uid].name} vào nhóm.`);
    }

    function handleRemoveMember(memberId) {
      const g = state.groups[activeGroupId];
      if (!g) return;
      if (memberId === g.admin_id) return alert("Không thể xóa Admin của nhóm.");
      const balMap = computeGroupBalances(g);
      const bal = balMap[memberId]?.balance || 0;
      if (bal !== 0) {
        return alert(`Chặn xóa: ${g.members[memberId].name} đang có số dư ${formatVND(bal)} (khác 0đ). Hãy cân đối công nợ trước.`);
      }
      const removedName = g.members[memberId].name;
      delete g.members[memberId];
      g.history.unshift({
        history_id: "HIS-" + Date.now(),
        created_at: nowISO(),
        summary: `Xóa thành viên ${removedName} khỏi nhóm (số dư 0đ)`
      });
      saveState();
      renderAll();
      showToast(`Đã xóa ${removedName} khỏi nhóm.`);
    }

    // --- KHOẢN CHI, PHÂN BỔ & LỌC BINARY SEARCH ---
    function renderSplitInputs() {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const method = document.getElementById("expSplitMethod").value;
      const box = document.getElementById("expParticipantsBox");
      const memberList = Object.values(g.members);
      box.innerHTML = memberList.map((m) => {
        let extraInput = "";
        if (method === "percentage") {
          extraInput = `<input type="number" step="0.1" min="0" max="100" data-pct="${m.member_id}" placeholder="% (VD: 50)" style="width:95px;" />`;
        } else if (method === "weight") {
          extraInput = `<input type="number" step="0.1" min="0.1" data-wt="${m.member_id}" placeholder="Trọng số" style="width:95px;" />`;
        }
        return `
          <div class="member-check">
            <input type="checkbox" class="part-chk" value="${m.member_id}" checked />
            <span style="flex:1;">${escapeHtml(m.name)}</span>
            ${extraInput}
          </div>
        `;
      }).join("");
    }

    function toggleAllParticipants(checked) {
      document.querySelectorAll(".part-chk").forEach((chk) => { chk.checked = checked; });
    }

    function calculateAllocations(amount, participants, method) {
      const k = participants.length;
      if (method === "equal") {
        const base = Math.floor(amount / k);
        const rem = amount - base * k;
        return participants.map((uid, idx) => ({
          member_id: uid,
          share_amount: base + (idx < rem ? 1 : 0)
        }));
      }
      if (method === "percentage") {
        const pcts = participants.map((uid) => {
          const inp = document.querySelector(`input[data-pct="${uid}"]`);
          return Number(inp ? inp.value : 0);
        });
        if (pcts.some((p) => isNaN(p) || p < 0)) {
          throw new Error("Tỷ lệ phần trăm phải là số không âm.");
        }
        const sumPct = pcts.reduce((a, b) => a + b, 0);
        if (Math.abs(sumPct - 100) > 0.01) {
          throw new Error(`Tổng tỷ lệ phần trăm hiện tại là ${sumPct}%, phải bằng đúng 100%.`);
        }
        const items = participants.map((uid, idx) => {
          const exact = amount * (pcts[idx] / 100);
          const fl = Math.floor(exact);
          return { uid, pct: pcts[idx], fl, frac: exact - fl };
        });
        let rem = amount - items.reduce((s, it) => s + it.fl, 0);
        const order = items.map((_, i) => i).sort((a, b) => items[b].frac - items[a].frac);
        const extraSet = new Set(order.slice(0, rem));
        return items.map((it, i) => ({
          member_id: it.uid,
          share_amount: it.fl + (extraSet.has(i) ? 1 : 0),
          percentage: it.pct
        }));
      }
      if (method === "weight") {
        const wts = participants.map((uid) => {
          const inp = document.querySelector(`input[data-wt="${uid}"]`);
          return Number(inp ? inp.value : 0);
        });
        if (wts.some((w) => isNaN(w) || w <= 0)) {
          throw new Error("Trọng số của mỗi thành viên tham gia phải lớn hơn 0.");
        }
        const sumW = wts.reduce((a, b) => a + b, 0);
        const items = participants.map((uid, idx) => {
          const exact = amount * (wts[idx] / sumW);
          const fl = Math.floor(exact);
          return { uid, wt: wts[idx], fl, frac: exact - fl };
        });
        let rem = amount - items.reduce((s, it) => s + it.fl, 0);
        const order = items.map((_, i) => i).sort((a, b) => items[b].frac - items[a].frac);
        const extraSet = new Set(order.slice(0, rem));
        return items.map((it, i) => ({
          member_id: it.uid,
          share_amount: it.fl + (extraSet.has(i) ? 1 : 0),
          weight: it.wt
        }));
      }
      throw new Error("Hình thức chia tiền không hợp lệ.");
    }

    function handleAddExpense() {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const desc = document.getElementById("expDesc").value.trim();
      const amount = Number(document.getElementById("expAmount").value);
      const payerId = document.getElementById("expPayer").value;
      const expDate = document.getElementById("expDate").value || todayDate();
      const method = document.getElementById("expSplitMethod").value;
      const note = document.getElementById("expNote").value.trim();
      const participants = Array.from(document.querySelectorAll(".part-chk:checked")).map((c) => c.value);

      if (!desc) return alert("Vui lòng nhập tên khoản chi.");
      if (!Number.isInteger(amount) || amount <= 0) return alert("Số tiền phải là số nguyên dương (> 0).");
      if (!payerId) return alert("Vui lòng chọn người thanh toán.");
      if (participants.length === 0) return alert("Vui lòng chọn ít nhất 1 thành viên tham gia.");

      try {
        const allocations = calculateAllocations(amount, participants, method);
        const now = nowISO();
        const exp = {
          expense_id: "EXP-" + Math.floor(1000 + Math.random() * 9000),
          description: desc,
          amount,
          payer_id: payerId,
          created_by: state.currentUserId,
          expense_date: expDate,
          created_at: now,
          updated_at: now,
          split_method: method,
          note,
          allocations
        };
        g.expenses.push(exp);
        g.undoStack.push({ type: "ADD_EXPENSE", expense: exp });
        g.redoStack = [];
        g.history.unshift({
          history_id: "HIS-" + Date.now(),
          created_at: now,
          summary: `${state.users[state.currentUserId].name} thêm '${desc}' (${formatVND(amount)})`
        });
        filteredExpenseIds = null;
        document.getElementById("expDesc").value = "";
        document.getElementById("expAmount").value = "";
        document.getElementById("expNote").value = "";
        saveState();
        renderAll();
        showToast("Đã thêm khoản chi và cập nhật công nợ.");
      } catch (err) {
        alert(err.message);
      }
    }

    function handleDeleteExpense(expenseId) {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const idx = g.expenses.findIndex((e) => e.expense_id === expenseId);
      if (idx === -1) return;
      const [removed] = g.expenses.splice(idx, 1);
      const now = nowISO();
      g.undoStack.push({ type: "DELETE_EXPENSE", expense: removed, index: idx });
      g.redoStack = [];
      g.history.unshift({
        history_id: "HIS-" + Date.now(),
        created_at: now,
        summary: `Xóa khoản chi '${removed.description}' (${formatVND(removed.amount)})`
      });
      filteredExpenseIds = null;
      saveState();
      renderAll();
      showToast("Đã xóa khoản chi (có thể bấm Undo để khôi phục).");
    }

    // Undo / Redo dùng 2 Stack
    function handleUndo() {
      const g = state.groups[activeGroupId];
      if (!g || g.undoStack.length === 0) return alert("Không có thao tác nào để Undo.");
      const action = g.undoStack.pop();
      const now = nowISO();
      if (action.type === "ADD_EXPENSE") {
        g.expenses = g.expenses.filter((e) => e.expense_id !== action.expense.expense_id);
        g.redoStack.push(action);
        g.history.unshift({ history_id: "HIS-" + Date.now(), created_at: now, summary: `Undo thêm '${action.expense.description}'` });
      } else if (action.type === "DELETE_EXPENSE") {
        g.expenses.splice(Math.min(action.index, g.expenses.length), 0, action.expense);
        g.redoStack.push(action);
        g.history.unshift({ history_id: "HIS-" + Date.now(), created_at: now, summary: `Undo xóa '${action.expense.description}'` });
      }
      filteredExpenseIds = null;
      saveState();
      renderAll();
      showToast("Đã hoàn tác (Undo).");
    }

    function handleRedo() {
      const g = state.groups[activeGroupId];
      if (!g || g.redoStack.length === 0) return alert("Không có thao tác nào để Redo.");
      const action = g.redoStack.pop();
      const now = nowISO();
      if (action.type === "ADD_EXPENSE") {
        g.expenses.push(action.expense);
        g.undoStack.push(action);
        g.history.unshift({ history_id: "HIS-" + Date.now(), created_at: now, summary: `Redo thêm '${action.expense.description}'` });
      } else if (action.type === "DELETE_EXPENSE") {
        g.expenses = g.expenses.filter((e) => e.expense_id !== action.expense.expense_id);
        g.undoStack.push(action);
        g.history.unshift({ history_id: "HIS-" + Date.now(), created_at: now, summary: `Redo xóa '${action.expense.description}'` });
      }
      filteredExpenseIds = null;
      saveState();
      renderAll();
      showToast("Đã làm lại (Redo).");
    }

    function handleSearchById() {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const code = document.getElementById("searchExpId").value.trim().toUpperCase();
      if (!code) {
        filteredExpenseIds = null;
        renderExpensesTab();
        return;
      }
      // Hash Map tra cứu nhanh theo mã khoản chi
      const expMap = new Map(g.expenses.map((e) => [e.expense_id.toUpperCase(), e]));
      const found = expMap.get(code);
      if (!found) {
        alert(`Không tìm thấy khoản chi có mã "${code}".`);
        return;
      }
      filteredExpenseIds = new Set([found.expense_id]);
      renderExpensesTab();
      openExpenseDetailModal(found.expense_id);
    }

    function lowerBound(arr, target) {
      let lo = 0, hi = arr.length;
      while (lo < hi) {
        const mid = Math.floor((lo + hi) / 2);
        if (arr[mid].amount < target) lo = mid + 1;
        else hi = mid;
      }
      return lo;
    }

    function upperBound(arr, target) {
      let lo = 0, hi = arr.length;
      while (lo < hi) {
        const mid = Math.floor((lo + hi) / 2);
        if (arr[mid].amount <= target) lo = mid + 1;
        else hi = mid;
      }
      return lo;
    }

    function handleFilterByRange(presetMin = null, presetMax = null) {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const minVal = presetMin !== null ? presetMin : Number(document.getElementById("filterMin").value || 0);
      const maxVal = presetMax !== null ? presetMax : Number(document.getElementById("filterMax").value || Number.MAX_SAFE_INTEGER);
      if (minVal > maxVal) return alert("Khoảng tiền tối thiểu không được lớn hơn tối đa.");

      const sorted = [...g.expenses].sort((a, b) => a.amount - b.amount);
      const l = lowerBound(sorted, minVal);
      const r = upperBound(sorted, maxVal);
      const matched = sorted.slice(l, r);
      filteredExpenseIds = new Set(matched.map((x) => x.expense_id));
      renderExpensesTab();
      showToast(`Tìm thấy ${matched.length} khoản chi trong khoảng ${formatVND(minVal)} - ${formatVND(maxVal)}.`);
    }

    function clearExpenseFilter() {
      filteredExpenseIds = null;
      document.getElementById("searchExpId").value = "";
      document.getElementById("filterMin").value = "";
      document.getElementById("filterMax").value = "";
      renderExpensesTab();
    }

    function openExpenseDetailModal(expenseId) {
      const g = state.groups[activeGroupId];
      const exp = g?.expenses.find((e) => e.expense_id === expenseId);
      if (!exp) return;
      const rows = exp.allocations.map((a) => `
        <tr>
          <td>${escapeHtml(g.members[a.member_id]?.name || a.member_id)}</td>
          <td>${formatVND(a.share_amount)}</td>
          <td>${a.percentage != null ? a.percentage + "%" : a.weight != null ? "Trọng số " + a.weight : "Chia đều"}</td>
        </tr>
      `).join("");

      openModal(`
        <h3>Chi tiết khoản chi: ${escapeHtml(exp.description)} (${escapeHtml(exp.expense_id)})</h3>
        <p><strong>Tổng tiền:</strong> ${formatVND(exp.amount)} | <strong>Người trả:</strong> ${escapeHtml(g.members[exp.payer_id]?.name || exp.payer_id)}</p>
        <p><strong>Ngày phát sinh:</strong> ${escapeHtml(exp.expense_date)} | <strong>Giờ hệ thống ghi nhận:</strong> ${escapeHtml(exp.created_at)}</p>
        <p><strong>Ghi chú:</strong> ${escapeHtml(exp.note || "Không có")}</p>
        <h4>Bảng phân bổ chi phí (Allocation)</h4>
        <table>
          <thead><tr><th>Thành viên</th><th>Số tiền chịu</th><th>Chi tiết chia</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
        <div class="row" style="margin-top:12px;">
          <button class="secondary" onclick="closeModal()">Đóng</button>
        </div>
      `);
    }

    // --- NHẮC TRẢ NỢ & MINH CHỨNG XÁC NHẬN 2 BƯỚC ---
    function handleRemindDebt(toUserId, fromUserId, amount) {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const receiver = state.users[toUserId];
      const sender = state.users[fromUserId];
      const bankInfo = receiver && (receiver.bank || receiver.account)
        ? `STK nhận: ${receiver.bank || ""} - ${receiver.account || ""}`
        : "Chưa cập nhật STK";
      state.notifications.unshift({
        noti_id: "NOTI-" + Date.now() + "-" + Math.floor(Math.random() * 100),
        to_user_id: fromUserId,
        from_user_id: toUserId,
        group_id: g.group_id,
        group_name: g.group_name,
        amount,
        bank_info: bankInfo,
        created_at: nowISO(),
        is_read: false,
        message: `${receiver?.name || "Thành viên"} nhắc bạn hoàn trả ${formatVND(amount)} trong nhóm "${g.group_name}" (${bankInfo}).`
      });
      saveState();
      renderHeaderAndDashboard();
      showToast(`Đã gửi nhắc trả nợ ${formatVND(amount)} tới ${sender?.name || fromUserId}.`);
    }

    function readFileAsBase64(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result);
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function handleCreateRepayment() {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const fromId = document.getElementById("repFrom").value;
      const toId = document.getElementById("repTo").value;
      const amount = Number(document.getElementById("repAmount").value);
      const note = document.getElementById("repNote").value.trim();
      const fileInput = document.getElementById("repProofFile");

      if (!fromId || !toId || fromId === toId) return alert("Người chuyển và người nhận phải khác nhau.");
      if (!Number.isInteger(amount) || amount <= 0) return alert("Số tiền hoàn trả phải lớn hơn 0.");

      let proofBase64 = "";
      if (fileInput.files && fileInput.files[0]) {
        proofBase64 = await readFileAsBase64(fileInput.files[0]);
      }

      const now = nowISO();
      g.repayments.unshift({
        repayment_id: "REP-" + Math.floor(1000 + Math.random() * 9000),
        from_member_id: fromId,
        to_member_id: toId,
        amount,
        note,
        proof_image: proofBase64,
        created_at: now,
        status: "PENDING" // PENDING -> CONFIRMED hoặc REJECTED
      });
      g.history.unshift({
        history_id: "HIS-" + Date.now(),
        created_at: now,
        summary: `${g.members[fromId]?.name} gửi minh chứng hoàn trả ${formatVND(amount)} cho ${g.members[toId]?.name} (Chờ xác nhận)`
      });
      document.getElementById("repAmount").value = "";
      document.getElementById("repNote").value = "";
      fileInput.value = "";
      saveState();
      renderAll();
      showToast("Đã gửi hoàn trả ở trạng thái Chờ xác nhận.");
    }

    function handleConfirmRepayment(repaymentId, accept) {
      const g = state.groups[activeGroupId];
      if (!g) return;
      const rep = g.repayments.find((r) => r.repayment_id === repaymentId);
      if (!rep) return;
      if (rep.to_member_id !== state.currentUserId && g.admin_id !== state.currentUserId) {
        return alert("Chỉ người nhận tiền (hoặc Admin nhóm) mới có thể xác nhận minh chứng này.");
      }
      rep.status = accept ? "CONFIRMED" : "REJECTED";
      rep.confirmed_at = nowISO();
      g.history.unshift({
        history_id: "HIS-" + Date.now(),
        created_at: nowISO(),
        summary: `${accept ? "Xác nhận" : "Từ chối"} hoàn trả ${formatVND(rep.amount)} từ ${g.members[rep.from_member_id]?.name}`
      });
      saveState();
      renderAll();
      showToast(accept ? "Đã xác nhận hoàn trả và cập nhật số dư." : "Đã từ chối khoản hoàn trả.");
    }

    function openNotificationsModal() {
      const uid = state.currentUserId;
      const myNotis = state.notifications.filter((n) => n.to_user_id === uid);
      state.notifications.forEach((n) => { if (n.to_user_id === uid) n.is_read = true; });
      saveState();
      renderHeaderAndDashboard();

      const html = myNotis.length === 0
        ? "<p>Bạn chưa có thông báo nhắc nợ nào.</p>"
        : myNotis.map((n) => `
            <div style="padding:10px; border:1px solid var(--border); border-radius:8px; margin-bottom:8px;">
              <div><strong>${escapeHtml(n.message)}</strong></div>
              <div style="font-size:12px; color:var(--muted); margin-top:4px;">Thời gian: ${escapeHtml(n.created_at)}</div>
            </div>
          `).join("");

      openModal(`
        <h3>Thông báo nhắc trả nợ của bạn</h3>
        ${html}
        <div class="row" style="margin-top:12px;"><button class="secondary" onclick="closeModal()">Đóng</button></div>
      `);
    }

    function openModal(innerHtml) {
      document.getElementById("modalContent").innerHTML = innerHtml;
      document.getElementById("modalBackdrop").classList.add("open");
    }

    function closeModal() {
      document.getElementById("modalBackdrop").classList.remove("open");
    }

    function escapeHtml(str) {
      return String(str || "").replace(/[&<>"']/g, (m) => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[m]));
    }

    // --- RENDER GIAO DIỆN ---
    function renderAll() {
      const isLoggedIn = Boolean(state.currentUserId && state.users[state.currentUserId]);
      document.getElementById("authView").style.display = isLoggedIn ? "none" : "block";
      document.getElementById("appView").style.display = isLoggedIn ? "block" : "none";
      renderHeaderAndDashboard();
      if (!isLoggedIn) return;
      renderGroupsList();
      renderGroupDetail();
    }

    function renderHeaderAndDashboard() {
      const u = state.users[state.currentUserId];
      const headerArea = document.getElementById("headerUserArea");
      if (!u) {
        headerArea.innerHTML = `<span class="badge badge-warn">Chưa đăng nhập</span>`;
        return;
      }
      headerArea.innerHTML = `
        <span>Tài khoản: <strong>${escapeHtml(u.name)}</strong> (${escapeHtml(u.user_id)})</span>
        <button class="secondary" onclick="logout()">Đăng xuất</button>
      `;

      document.getElementById("welcomeTitle").textContent = `Xin chào, ${u.name}`;
      let totalNetForUser = 0;
      let myGroupCount = 0;
      Object.values(state.groups).forEach((g) => {
        if (g.members[u.user_id]) {
          myGroupCount++;
          const bal = computeGroupBalances(g)[u.user_id]?.balance || 0;
          totalNetForUser += bal;
        }
      });
      const unread = state.notifications.filter((n) => n.to_user_id === u.user_id && !n.is_read).length;
      document.getElementById("unreadNotiCount").textContent = String(unread);

      const netCls = totalNetForUser > 0 ? "pos" : totalNetForUser < 0 ? "neg" : "zero";
      const netLabel = totalNetForUser > 0
        ? `Tổng được nhận trên các nhóm: +${formatVND(totalNetForUser)}`
        : totalNetForUser < 0
          ? `Tổng đang nợ trên các nhóm: ${formatVND(totalNetForUser)}`
          : `Tổng công nợ trên các nhóm: 0đ (Cân bằng)`;

      document.getElementById("personalSummary").innerHTML = `
        <span class="badge badge-ok">Số nhóm tham gia: ${myGroupCount}</span>
        <span class="${netCls}">${netLabel}</span>
        <span style="font-size:13px; color:var(--muted);">STK nhận tiền: ${escapeHtml(u.bank || "Chưa có")} - ${escapeHtml(u.account || "Chưa có")}</span>
      `;
    }

    function renderGroupsList() {
      const uid = state.currentUserId;
      const myGroups = Object.values(state.groups).filter((g) => Boolean(g.members[uid]));
      const wrap = document.getElementById("groupsList");
      if (myGroups.length === 0) {
        wrap.innerHTML = `<p style="color:var(--muted);">Bạn chưa thuộc nhóm nào. Hãy tạo nhóm mới hoặc nhập mã mời để xin vào nhóm.</p>`;
        return;
      }
      const rows = myGroups.map((g) => {
        const status = getGroupDebtStatus(g);
        const badgeCls = status === "KHÔNG NỢ" ? "badge-ok" : "badge-err";
        const myBal = computeGroupBalances(g)[uid]?.balance || 0;
        const balCls = myBal > 0 ? "pos" : myBal < 0 ? "neg" : "zero";
        return `
          <tr>
            <td><strong>${escapeHtml(g.group_name)}</strong><br><small style="color:var(--muted);">${escapeHtml(g.group_id)}</small></td>
            <td><span class="badge ${badgeCls}">${status}</span></td>
            <td>${Object.keys(g.members).length} / ${MAX_MEMBERS_PER_GROUP}</td>
            <td class="${balCls}">${myBal > 0 ? "+" + formatVND(myBal) : formatVND(myBal)}</td>
            <td><button onclick="openGroupDetail('${g.group_id}')">Mở chi tiết</button></td>
          </tr>
        `;
      }).join("");

      wrap.innerHTML = `
        <table>
          <thead><tr><th>Tên nhóm</th><th>Trạng thái nợ</th><th>Thành viên</th><th>Số dư của bạn</th><th>Thao tác</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
      `;
    }

    function openGroupDetail(gid) {
      activeGroupId = gid;
      filteredExpenseIds = null;
      document.getElementById("expDate").value = todayDate();
      renderGroupDetail();
      document.getElementById("groupDetailSection").scrollIntoView({ behavior: "smooth" });
    }

    function closeGroupDetail() {
      activeGroupId = null;
      renderGroupDetail();
    }

    function switchGroupTab(tab) {
      activeGroupTab = tab;
      ["expenses", "settlement", "repayments", "members", "history"].forEach((t) => {
        document.getElementById(`panel-${t}`).style.display = t === tab ? "block" : "none";
        document.getElementById(`tab-${t}`).className = t === tab ? "active" : "secondary";
      });
    }

    function renderGroupDetail() {
      const sec = document.getElementById("groupDetailSection");
      const g = state.groups[activeGroupId];
      if (!g || !g.members[state.currentUserId]) {
        sec.style.display = "none";
        return;
      }
      sec.style.display = "block";
      const status = getGroupDebtStatus(g);
      const badgeCls = status === "KHÔNG NỢ" ? "badge-ok" : "badge-err";
      const codesOfGroup = Object.entries(state.inviteCodes)
        .filter(([, gid]) => gid === g.group_id)
        .map(([code]) => code);

      document.getElementById("detailGroupTitle").textContent = `${g.group_name} (${g.group_id})`;
      document.getElementById("detailGroupMeta").innerHTML = `
        <span class="badge ${badgeCls}">${status}</span>
        <span>Admin: <strong>${escapeHtml(g.members[g.admin_id]?.name || g.admin_id)}</strong></span>
        <span>Mã mời đang mở: <strong>${codesOfGroup.length ? codesOfGroup.join(", ") : "Chưa có"}</strong></span>
      `;

      // Populate selects
      const memberOpts = Object.values(g.members)
        .map((m) => `<option value="${m.member_id}">${escapeHtml(m.name)}</option>`)
        .join("");
      document.getElementById("expPayer").innerHTML = memberOpts;
      document.getElementById("repFrom").innerHTML = memberOpts;
      document.getElementById("repTo").innerHTML = memberOpts;

      const availableUsers = Object.values(state.users).filter((u) => !g.members[u.user_id]);
      document.getElementById("directAddUserSelect").innerHTML = availableUsers.length
        ? availableUsers.map((u) => `<option value="${u.user_id}">${escapeHtml(u.name)} (${u.user_id})</option>`).join("")
        : `<option value="">Tất cả tài khoản đã ở trong nhóm</option>`;

      renderSplitInputs();
      renderExpensesTab();
      renderSettlementTab();
      renderRepaymentsTab();
      renderMembersTab();
      renderHistoryTab();
      switchGroupTab(activeGroupTab);
    }

    function renderExpensesTab() {
      const g = state.groups[activeGroupId];
      const sugWrap = document.getElementById("suggestedRanges");
      if (g.expenses.length > 0) {
        const amounts = g.expenses.map((e) => e.amount);
        const minA = Math.min(...amounts);
        const maxA = Math.max(...amounts);
        if (minA === maxA) {
          sugWrap.innerHTML = `<button class="secondary" onclick="handleFilterByRange(${minA}, ${maxA})">Mức duy nhất (${formatVND(minA)})</button>`;
        } else {
          const step = Math.round((maxA - minA) / 3);
          sugWrap.innerHTML = `
            <span style="font-size:12.5px; color:var(--muted);">Gợi ý lọc nhanh:</span>
            <button class="secondary" onclick="handleFilterByRange(${minA}, ${minA + step})">Nhỏ (${formatVND(minA)} - ${formatVND(minA + step)})</button>
            <button class="secondary" onclick="handleFilterByRange(${minA + step + 1}, ${minA + 2 * step})">Trung bình</button>
            <button class="secondary" onclick="handleFilterByRange(${minA + 2 * step + 1}, ${maxA})">Lớn (đến ${formatVND(maxA)})</button>
          `;
        }
      } else {
        sugWrap.innerHTML = "";
      }

      const list = filteredExpenseIds
        ? g.expenses.filter((e) => filteredExpenseIds.has(e.expense_id))
        : g.expenses;

      if (list.length === 0) {
        document.getElementById("expensesTableWrap").innerHTML = `<p style="color:var(--muted);">Chưa có khoản chi nào phù hợp.</p>`;
        return;
      }

      const rows = list.map((exp) => {
        const payerName = g.members[exp.payer_id]?.name || exp.payer_id;
        return `
          <tr>
            <td><strong>${escapeHtml(exp.expense_id)}</strong></td>
            <td>${escapeHtml(exp.description)}<br><small style="color:var(--muted);">Ngày chi: ${escapeHtml(exp.expense_date)} | Nhập: ${escapeHtml(exp.created_at)}</small></td>
            <td><strong>${formatVND(exp.amount)}</strong></td>
            <td>${escapeHtml(payerName)}</td>
            <td class="row">
              <button class="secondary" onclick="openExpenseDetailModal('${exp.expense_id}')">Chi tiết</button>
              <button class="danger" onclick="handleDeleteExpense('${exp.expense_id}')">Xóa</button>
            </td>
          </tr>
        `;
      }).join("");

      document.getElementById("expensesTableWrap").innerHTML = `
        <table>
          <thead><tr><th>Mã</th><th>Khoản chi & Thời gian</th><th>Số tiền</th><th>Người trả</th><th>Thao tác</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
      `;
    }

    function renderSettlementTab() {
      const g = state.groups[activeGroupId];
      const balMap = computeGroupBalances(g);
      const rowsArr = Object.values(balMap);
      const sumAll = rowsArr.reduce((s, r) => s + r.balance, 0);
      const checkEl = document.getElementById("sumBalanceCheck");
      checkEl.textContent = sumAll === 0 ? "0đ (Hợp lệ - Bảo toàn tổng bằng 0)" : `${formatVND(sumAll)} (CẢNH BÁO LỆCH)`;
      checkEl.className = sumAll === 0 ? "pos" : "neg";

      const balRows = rowsArr.map((r) => {
        const cls = r.balance > 0 ? "pos" : r.balance < 0 ? "neg" : "zero";
        const statusTxt = r.balance > 0 ? "Được nhận lại" : r.balance < 0 ? "Phải trả thêm" : "Đã cân bằng";
        return `
          <tr>
            <td><strong>${escapeHtml(r.name)}</strong></td>
            <td>${formatVND(r.paid)}</td>
            <td>${formatVND(r.share)}</td>
            <td>+${formatVND(r.repSent)} / -${formatVND(r.repRecv)}</td>
            <td class="${cls}">${r.balance > 0 ? "+" + formatVND(r.balance) : formatVND(r.balance)}</td>
            <td>${statusTxt}</td>
          </tr>
        `;
      }).join("");

      document.getElementById("balancesTableWrap").innerHTML = `
        <table>
          <thead><tr><th>Thành viên</th><th>Đã trả (Pi)</th><th>Phải chịu (Ci)</th><th>Hoàn trả (Sent/Recv)</th><th>Số dư hiện tại</th><th>Trạng thái</th></tr></thead>
          <tbody>${balRows}</tbody>
        </table>
      `;

      const transfers = simplifyDebtsGreedy(g);
      if (transfers.length === 0) {
        document.getElementById("greedySettlementsWrap").innerHTML = `<p class="pos">Nhóm đã cân bằng công nợ (0 giao dịch chuyển khoản cần thực hiện).</p>`;
        return;
      }

      const tRows = transfers.map((t, idx) => `
        <tr>
          <td>${idx + 1}</td>
          <td><strong>${escapeHtml(t.from_name)}</strong></td>
          <td><strong>${escapeHtml(t.to_name)}</strong></td>
          <td class="neg">${formatVND(t.amount)}</td>
          <td><button class="secondary" onclick="handleRemindDebt('${t.to_id}', '${t.from_id}', ${t.amount})">Nhắc trả nợ</button></td>
        </tr>
      `).join("");

      document.getElementById("greedySettlementsWrap").innerHTML = `
        <table>
          <thead><tr><th>#</th><th>Người chuyển</th><th>Người nhận</th><th>Số tiền tối ưu</th><th>Hành động</th></tr></thead>
          <tbody>${tRows}</tbody>
        </table>
      `;
    }

    function renderRepaymentsTab() {
      const g = state.groups[activeGroupId];
      if (g.repayments.length === 0) {
        document.getElementById("repaymentsTableWrap").innerHTML = `<p style="color:var(--muted);">Chưa có khoản hoàn trả nào.</p>`;
        return;
      }
      const rows = g.repayments.map((r) => {
        const fromName = g.members[r.from_member_id]?.name || r.from_member_id;
        const toName = g.members[r.to_member_id]?.name || r.to_member_id;
        let badge = `<span class="badge badge-warn">Chờ xác nhận</span>`;
        if (r.status === "CONFIRMED") badge = `<span class="badge badge-ok">Đã xác nhận</span>`;
        if (r.status === "REJECTED") badge = `<span class="badge badge-err">Đã từ chối</span>`;

        const canConfirm = r.status === "PENDING" && (r.to_member_id === state.currentUserId || g.admin_id === state.currentUserId);
        const actions = canConfirm
          ? `<button class="success" onclick="handleConfirmRepayment('${r.repayment_id}', true)">Xác nhận</button> <button class="danger" onclick="handleConfirmRepayment('${r.repayment_id}', false)">Từ chối</button>`
          : "";
        const proofHtml = r.proof_image
          ? `<img src="${r.proof_image}" alt="Minh chứng chuyển khoản" class="proof-img" />`
          : `<small style="color:var(--muted);">Không đính kèm ảnh</small>`;

        return `
          <tr>
            <td><strong>${escapeHtml(r.repayment_id)}</strong><br><small style="color:var(--muted);">${escapeHtml(r.created_at)}</small></td>
            <td><strong>${escapeHtml(fromName)}</strong> → <strong>${escapeHtml(toName)}</strong><br><strong>${formatVND(r.amount)}</strong><br><small>${escapeHtml(r.note || "")}</small></td>
            <td>${proofHtml}</td>
            <td>${badge}</td>
            <td>${actions}</td>
          </tr>
        `;
      }).join("");

      document.getElementById("repaymentsTableWrap").innerHTML = `
        <table>
          <thead><tr><th>Mã & Thời gian</th><th>Giao dịch</th><th>Minh chứng</th><th>Trạng thái</th><th>Duyệt</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
      `;
    }

    function renderMembersTab() {
      const g = state.groups[activeGroupId];
      const codes = Object.entries(state.inviteCodes).filter(([, gid]) => gid === g.group_id).map(([c]) => c);
      document.getElementById("currentInviteDisplay").textContent = codes.length ? `Mã: ${codes[codes.length - 1]}` : "Chưa tạo mã";

      const qWrap = document.getElementById("pendingQueueWrap");
      if (g.pendingQueue.length === 0) {
        qWrap.innerHTML = `<p style="color:var(--muted);">Không có yêu cầu nào đang chờ duyệt.</p>`;
      } else {
        const qRows = g.pendingQueue.map((req, idx) => `
          <tr>
            <td>${idx + 1}</td>
            <td><strong>${escapeHtml(req.name)}</strong> (${escapeHtml(req.user_id)})</td>
            <td>${escapeHtml(req.requested_at)}</td>
            <td class="row">
              <button class="success" onclick="handleApproveRequest('${req.user_id}', true)">Duyệt</button>
              <button class="danger" onclick="handleApproveRequest('${req.user_id}', false)">Từ chối</button>
            </td>
          </tr>
        `).join("");
        qWrap.innerHTML = `
          <table>
            <thead><tr><th>Thứ tự</th><th>Người xin vào</th><th>Thời điểm gửi</th><th>Thao tác</th></tr></thead>
            <tbody>${qRows}</tbody>
          </table>
        `;
      }

      const balMap = computeGroupBalances(g);
      const mRows = Object.values(g.members).map((m) => {
        const bal = balMap[m.member_id]?.balance || 0;
        const isAdmin = m.member_id === g.admin_id;
        return `
          <tr>
            <td><strong>${escapeHtml(m.name)}</strong> ${isAdmin ? '<span class="badge badge-ok">Admin</span>' : ""}</td>
            <td>${escapeHtml(m.member_id)}</td>
            <td>${escapeHtml(m.joined_at)}</td>
            <td>${formatVND(bal)}</td>
            <td>
              ${isAdmin ? "-" : `<button class="danger" onclick="handleRemoveMember('${m.member_id}')">Xóa</button>`}
            </td>
          </tr>
        `;
      }).join("");

      document.getElementById("membersTableWrap").innerHTML = `
        <table>
          <thead><tr><th>Thành viên</th><th>Mã</th><th>Ngày vào nhóm</th><th>Số dư hiện tại</th><th>Xóa</th></tr></thead>
          <tbody>${mRows}</tbody>
        </table>
      `;
    }

    function renderHistoryTab() {
      const g = state.groups[activeGroupId];
      document.getElementById("btnUndo").disabled = g.undoStack.length === 0;
      document.getElementById("btnRedo").disabled = g.redoStack.length === 0;

      const rows = g.history.map((h) => `
        <tr>
          <td>${escapeHtml(h.created_at)}</td>
          <td>${escapeHtml(h.summary)}</td>
        </tr>
      `).join("");

      document.getElementById("historyTableWrap").innerHTML = `
        <table>
          <thead><tr><th>Thời gian</th><th>Nội dung thao tác</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
      `;
    }

    renderAll();
  </script>
</body>
</html>
