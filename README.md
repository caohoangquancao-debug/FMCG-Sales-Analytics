# FMCG Sales Analytics | Excel & Power BI

Dự án cá nhân phân tích hiệu quả bán hàng ngành hàng tiêu dùng nhanh (FMCG), sử dụng dữ liệu bán chocolate để thực hành quy trình làm sạch, tổng hợp báo cáo định kỳ và trực quan hóa chỉ số kinh doanh.

## 1. Mục tiêu

- Theo dõi doanh thu và số thùng hàng xuất theo ngày, tuần và tháng.
- Đánh giá tăng trưởng doanh thu so với kỳ trước (WoW, MoM).
- Xác định nhân viên và sản phẩm đóng góp doanh thu cao.
- Hỗ trợ theo dõi hiệu quả bán hàng theo quốc gia và thời gian.

## 2. Dữ liệu và công cụ

- Nguồn: [Chocolate Sales.csv – GitHub, Kaggle-Practice-Data-Set](https://github.com/kaledz/Kaggle-Practice-Data-Set/blob/main/Chocolate%20Sales.csv).
- Phạm vi: 03/01/2022–31/08/2022; 1.094 bản ghi, 6 quốc gia, 25 nhân viên, 22 sản phẩm.
- Công cụ: Microsoft Excel, Power Query, PivotTable, Conditional Formatting, Power BI, DAX.
- Đây là dữ liệu thực hành công khai trên kho nguồn nêu trên, không phải dữ liệu nội bộ của Orion. Ký hiệu $ được giữ theo dữ liệu nguồn; chưa xác minh loại tiền tệ cụ thể.

## 3. Quy trình thực hiện

```mermaid
flowchart LR
    A[Raw CSV] --> B[Power Query Cleaning]
    B --> C[Clean Sales Table]
    C --> D[Excel Pivot Reports]
    C --> E[Power BI DAX Measures]
    E --> F[Interactive Dashboard]
    D --> G[Business Insights]
    F --> G
```

**Tiền xử lý:** chuẩn hóa tên cột, kiểu dữ liệu ngày và số; Trim/Clean các trường văn bản; tạo Month (ngày đầu tháng) và Week_Start (thứ Hai đầu tuần). Kiểm tra lại bảng Clean_Sales: không có ô trống, không có dòng trùng hoàn toàn, doanh thu và số thùng đều dương.

**Báo cáo Excel:**

| Sheet | Nội dung |
|---|---|
| Clean_Sales | Dữ liệu đã chuẩn hóa |
| Daily_Report | Doanh thu, số thùng theo ngày |
| Weekly_Report | Doanh thu, số thùng và WoW Growth |
| Monthly_Report | Doanh thu, số thùng và MoM Growth |
| Salesperson_Report | Xếp hạng doanh thu và tỷ trọng theo nhân viên |
| Product_Report | Xếp hạng doanh thu và tỷ trọng theo sản phẩm |

## 4. Dashboard Power BI

![FMCG Sales Performance Dashboard](images/Sales_Performance.png)

Dashboard gồm 5 KPI, xu hướng doanh thu theo tháng, hai biểu đồ xếp hạng theo doanh thu và bộ lọc Country/Month. Ảnh tĩnh chỉ hiển thị các thanh vừa khung; cuộn trong Power BI để xem các mục còn lại.

| KPI | Kết quả toàn kỳ | Định nghĩa |
|---|---:|---|
| Total Revenue | $6,183,625 | Tổng Revenue |
| Total Boxes | 177,007 | Tổng Boxes_Shipped |
| Revenue per Box | $34.93 | Tổng doanh thu / tổng số thùng |
| Total Salespersons | 25 | Số nhân viên phân biệt |
| Total Products | 22 | Số sản phẩm phân biệt |

MoM/WoW = (doanh thu kỳ hiện tại / doanh thu kỳ trước − 1) × 100%. Tỷ trọng = doanh thu nhóm / tổng doanh thu trong phạm vi lọc × 100%. Kỳ đầu tiên không có kỳ so sánh. Tuần cuối chỉ có dữ liệu đến 31/08; cần thận trọng khi so sánh tuần chưa đủ ngày hoặc khi bộ lọc loại bỏ kỳ liền trước.

## 5. Business Insights

- **Xu hướng doanh thu:** Tháng 1 cao nhất ($896,105), tháng 4 thấp nhất ($674,051). Sau khi tăng 14,91% MoM trong tháng 6, doanh thu giảm 7,13% và 7,50% trong hai tháng tiếp theo. Nên phân rã biến động theo sản phẩm, quốc gia và số thùng.
- **Nhân viên:** Ches Bonnell dẫn đầu với $320,901 (5,19%); ba nhân viên dẫn đầu đóng góp 15,42%. Nên đối chiếu thêm địa bàn, chỉ tiêu và điều kiện bán hàng trước khi đánh giá hiệu suất cá nhân.
- **Sản phẩm:** Smooth Sliky Salty đứng đầu với $349,692 (5,66%); ba sản phẩm dẫn đầu chiếm 16,50%. Nên theo dõi tồn kho và mức độ sẵn có của nhóm này, kết hợp lợi nhuận nếu có dữ liệu.

Xem chi tiết: [FMCG Business Insights Report (PDF)](report/FMCG_Business_Insights.pdf).

## 6. Cấu trúc project đề xuất

```text
FMCG-Sales-Analytics/
├── README.md
├── excel/
│   └── FMCG_Sales_Analysis.xlsx
├── powerbi/
│   └── FMCG_Sales_Dashboard.pbix
├── images/
│   └── Sales_Performance.png
└── report/
    ├── FMCG_Sales_Dashboard.pdf
    └── FMCG_Business_Insights.pdf
```

## 7. Cách sử dụng

1. Mở workbook Excel để xem dữ liệu sạch và các báo cáo PivotTable.
2. Nếu cần làm mới Power Query, tải CSV ở nguồn trên và cập nhật đường dẫn nguồn trong Excel.
3. Mở file PBIX bằng Power BI Desktop; cập nhật đường dẫn đến workbook nếu Power BI không tìm thấy nguồn. Kiểm tra bộ lọc Country và Month.
4. Đọc PDF để xem nhanh dashboard và các đề xuất nghiệp vụ.

## 8. Giới hạn

Dữ liệu chỉ bao gồm 8 tháng, chưa đủ để kết luận tính mùa vụ theo năm. Không có giá vốn, mục tiêu bán hàng, mã đơn hàng, tồn kho hoặc thông tin phân bổ địa bàn; do đó không suy ra lợi nhuận, tỷ lệ hoàn thành chỉ tiêu hay năng suất nhân viên. Các đề xuất là hướng kiểm tra tiếp theo, không phải kết luận nhân quả.

**Tác giả:** Cao Hoàng Quân — Dự án cá nhân phục vụ portfolio Data Analytics.
