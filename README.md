# Triển khai các giải pháp phòng chống tấn công ARP Spoofing và MAC Spoofing trên hạ tầng mạng nội bộ

**Học phần:** An toàn mạng (INT1482) - Học viện Công nghệ Bưu chính Viễn thông (PTIT)  
**Lớp:** INT1482-20261-01  
**Giảng viên hướng dẫn:** TS. Nguyễn Ngọc Điệp  
**Nhóm thực hiện:** Nhóm 7

## Thành viên nhóm
| STT | Mã sinh viên | Họ và tên |
| :---: | :---: | :--- |
| 1 | B23DCAT233 | Hoàng Huy Phát (Nhóm trưởng) |
| 2 | B23DCAT033 | Nguyễn Đình Cương |
| 3 | B23DCAT078 | Vũ Đức Duy |
| 4 | B23DCAT128 | Nguyễn Đức Huy |

## Sơ đồ mạng (EVE-NG Topology)
![Sơ đồ mạng EVE-NG](images/topology.png)

## Cấu trúc thư mục
* `configs/`: Chứa file cấu hình Cisco IOS của `GW-ROUTER` và `SW-ACCESS-01`.
* `pcaps/`: Chứa file bắt gói tin Wireshark minh chứng kịch bản tấn công ARP Spoofing 2 chiều và nghe lén dữ liệu HTTP/ICMP/DNS.
* `docs/`: Báo cáo tổng kết và slide thuyết trình của nhóm.
* `images/`: Hình ảnh sơ đồ mạng và kết quả thực nghiệm.

## Video Demo
https://youtu.be/d8OGVOi9Q1k (demo tấn công)
https://youtu.be/LG4h2SAJXWo (demo phòng thủ)

## Tuyên bố đạo đức
Toàn bộ kịch bản thực nghiệm tấn công đều được thực hiện trong môi trường mạng ảo hóa EVE-NG cô lập hoàn toàn, chỉ sử dụng dải địa chỉ nội bộ và dữ liệu giả lập phục vụ mục đích học tập, nghiên cứu.
