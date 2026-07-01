1. Phương án chọn: B
2. Phân tích lựa chọn:
- Lý do chọn phương án B:
    + Hiểu được toàn bộ ngữ cảnh hệ thống (Full Context Awareness)
      Antigravity có khả năng index toàn bộ source code của dự án.
      AI không chỉ nhìn thấy một file riêng lẻ mà còn hiểu được mối liên kết giữa Controller → Service → Repository → Security Filter.
    + Theo dõi được luồng thực thi xuyên nhiều tầng kiến trúc
      Luồng thanh toán thường không nằm trong một file duy nhất.
      AI có thể lần theo endpoint /api/v1/checkout đến các service xử lý nghiệp vụ, repository truy xuất dữ liệu và JWT Filter xác thực người dùng.
    + Giảm thiểu Context Loss
      Toàn bộ dự án đã được index nên AI có thể truy xuất các thành phần liên quan khi cần.
      Không bị giới hạn bởi lượng code được copy hoặc bôi đen thủ công.
    + Tự động tổng hợp tài liệu ở mức nghiệp vụ
      Prompt yêu cầu AI đóng vai System Analyst.

- Lý do loại trừ 2 phương án còn lại:
    + Phương án A: Chỉ hiểu từng file riêng lẻ. Phụ thuộc nhiều vào người phân tích. Dễ xảy ra context loss. Tốn thời gian
    + Phương án C: Ngữ cảnh bị giới hạn bởi lượng code copy. Không đảm bảo đủ thông tin.Giới hạn độ dài prompt