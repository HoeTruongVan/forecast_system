# forecast_system
 ---  📌 Với cấu trúc này, bạn có thể push lên GitHub, dễ dàng mở rộng thêm module (ví dụ: PnL, dòng tiền, quyết định vay đầu tư).    Bạn có muốn mình bổ sung thêm **module forecast.py** để tự động tính FC1/FC2 tháng kế tiếp dựa trên GAP và seasonal index 
# Logistics Forecast System

Ứng dụng báo cáo logistics – warehouse – LD bằng Streamlit, tương tự Power BI.

## Cấu trúc
- `data/raw/revenue_template.xlsx`: dữ liệu Inbound/Outbound & Revenue
- `data/plan/forecast_plan.xlsx`: dữ liệu Forecast & Actual
- `app.py`: ứng dụng chính
- `utils/`: module xử lý dữ liệu và KPI
- `dashboards/`: module vẽ biểu đồ

## Cài đặt
```bash
git clone https://github.com/yourname/forecast_system.git
cd forecast_system
pip install -r requirements.txt
streamlit run app.py
