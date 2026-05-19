<img width="210"  alt="af935956-4509-4374-8c1a-daaeca557cc9" src="https://github.com/user-attachments/assets/52066296-23a9-494c-8eb3-57f2c94d3410" />
<img width="210"  alt="859ec90d-a6f8-475c-9990-1a1236559153" src="https://github.com/user-attachments/assets/8d877a99-aada-410e-9820-d8d709729284" />
<img width="210"  alt="441f9149-f173-4ce5-94d5-3c2afd87eba5" src="https://github.com/user-attachments/assets/159e49f6-102d-4355-8780-8e58c0d74db3" />

# 💰 Expense Tracker App

Ứng dụng quản lý tài chính cá nhân (production-level) được xây dựng hoàn toàn bằng **SwiftUI**, sử dụng **SwiftData** để lưu trữ cục bộ và **Swift Charts** để trực quan hóa dữ liệu thống kê. 

Dự án này là kết quả của **LAB 14**, tập trung vào kiến trúc UI/UX hiện đại, tư duy phân tích dữ liệu (Financial UI mindset) và áp dụng các quy tắc Clean Code.

---

## ✨ Tính năng nổi bật (Features)

*   **Quản lý giao dịch (Transaction Management):** Thêm mới các khoản Thu (Income) và Chi (Expense) với giao diện trực quan.
*   **Phân loại thông minh (Category Selection):** Hỗ trợ nhiều danh mục đa dạng (Food, Transport, Shopping, Entertainment, Salary, Other) kèm hệ thống màu sắc nhận diện riêng biệt.
*   **Dashboard Hiện đại (Dark Mode):** Giao diện tổng quan hiển thị tổng số dư (Total Balance) và các giao dịch gần nhất, được tối ưu hóa hoàn toàn cho giao diện tối.
*   **Trực quan hóa dữ liệu (Data Visualization):**
    *   **Pie Chart:** Biểu đồ tròn thống kê tỷ trọng chi tiêu theo từng danh mục.
    *   **Bar Chart:** Biểu đồ cột theo dõi biến động chi tiêu qua các tháng.
*   **Lịch sử & Tìm kiếm (History & Search):** Xem danh sách toàn bộ giao dịch, tìm kiếm theo tên và lọc (filter) theo danh mục.
*   **Kiến trúc tối ưu (Performance):** Tách biệt hoàn toàn logic tính toán (aggregation) ra khỏi View thông qua ViewModel.

---

## 🛠 Công nghệ sử dụng (Technologies)

*   **Framework:** SwiftUI (iOS 17+)
*   **Database:** SwiftData
*   **Analytics:** Swift Charts
*   **Architecture:** MVVM (Model - View - ViewModel)

---

## 📂 Cấu trúc thư mục (Folder Structure)

Dự án tuân thủ nghiêm ngặt cấu trúc phân chia Component và Logic để đảm bảo tính dễ bảo trì:

```text
ExpenseTracker/
│
├── Models/                 # Định nghĩa dữ liệu
│   ├── Transaction.swift
│   ├── TransactionCategory.swift
│   └── TransactionType.swift
│
├── ViewModels/             # Xử lý logic & tính toán
│   └── ExpenseViewModel.swift
│
├── Views/                  # Các màn hình chính
│   ├── DashboardView.swift
│   ├── AddTransactionView.swift
│   ├── TransactionListView.swift
│   └── AnalyticsView.swift
│
├── Components/             # Các UI element có thể tái sử dụng
│   ├── BalanceCard.swift
│   ├── TransactionCard.swift
│   ├── ExpensePieChart.swift
│   ├── ExpenseBarChart.swift
│   └── CategoryBadge.swift
│
└── ExpenseTrackerApp.swift # Entry point & Configs
```
