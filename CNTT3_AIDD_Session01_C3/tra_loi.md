# C3 - Lý do chọn từng hàng

| Hàng | Lý do chọn |
|---|---|
| A 09:00 07/12 | Hàng mẫu: hạn hôm nay (T2) và ngày mai (T4, T6) cùng xuất hiện, trong khi T5 đã xong cùng hạn hôm nay nên bắt được bản quên lọc việc đã xong và bản chỉ lấy một trong hai ngày. |
| B 06:30 07/12 | Chọn sáng sớm trước 07:00 để bản lấy ngày theo giờ UTC bị lùi sang 06/12 và trả về T1, T2 thay vì T2, T4, T6. |
| C 23:30 06/12 | Chọn buổi tối ngày 06/12 để kiểm tra cả hạn hôm nay (T1, T2) lẫn hạn ngày mai, đồng thời lộ bản quên lọc việc đã xong vì T3 và T5 đều đã xong trong hai ngày này. |
| D 09:00 10/12 | Chọn một ngày không có việc nào đến hạn để lộ bản quên chặn trên, vì bản chỉ so `due >= hôm nay` sẽ kéo cả T7 (hạn 01/01/2027) vào thay vì trả về rỗng. |
| E 09:00 31/12 | Chọn ngày cuối tháng cuối năm để bản cộng 1 vào số ngày tạo ra "32/12" và bỏ sót T7 có hạn 01/01/2027. |
