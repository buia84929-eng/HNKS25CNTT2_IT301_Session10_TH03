Phân tích và thiết kế: mẫu in Sapo

1. Input / Output
- Chức năng : Xem các mẫu in
Dữ liệu nhập (kiểu) : Lựa chọn 1
Kết quả in ra khi hợp lệ : Danh sách mẫu in hiện có
Thông báo trong các bẫy : Không có

- Chức năng: Thêm mẫu in
Dữ liệu nhập (kiểu): Mẫu in (str)
Kết quả in ra khi hợp lệ: Đã thêm mẫu 4
Thông báo trong các bẫy: Lỗi sai ngoặc, thiếu nháy kép hoặc mẫu không đủ 1–200 ký tự

- Chức năng: Kiểm tra một mẫu
Dữ liệu nhập (kiểu): Cách kiểm tra và mẫu in (str)
Kết quả in ra khi hợp lệ: Hợp lệ
Thông báo trong các bẫy:
   ([)]: Không khớp tại vị trí 3
   "{" "}": Hợp lệ
   Nháy kép chưa đóng: Báo vị trí dấu nháy
   a)(: Không có dấu mở tại vị trí 2
   {[(: Dấu ( tại vị trí 3 chưa đóng
   Mẫu trống hoặc quá dài: Báo lỗi độ dài
   Menu phụ sai: Lựa chọn không hợp lệ

- Chức năng: Thoát
Dữ liệu nhập (kiểu): Lựa chọn 4
Kết quả in ra khi hợp lệ: Đã lưu các mẫu in. Tạm biệt!
Thông báo trong các bẫy: Menu chính sai thì yêu cầu nhập lại từ 1 đến 4

2. Luồng chương trình
- Khởi tạo danh sách mẫu in
- Hiển thị menu và nhập lựa chọn
- Thực hiện chức năng tương ứng
- Khi kiểm tra, duyệt từng ký tự từ trái sang phải
- Gặp ngoặc mở thì push, gặp ngoặc đóng thì kiểm tra peek và pop nếu khớp
- Bỏ qua ngoặc trong nháy kép
- Trả về lỗi đầu tiên nếu có
- Lặp lại menu cho đến khi chọn thoát

3. Chạy tay check_template
- Mẫu : Giảm (10%]
Ký tự (vị trí) : ( (6), ] (10)
Ngăn xếp (đáy -> đỉnh) : Rỗng -> [(6)] -> [(6)]
Kết luận : Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6

- Mẫu: ([)]
Ký tự (vị trí): ( (1), [ (2), ) (3)
Ngăn xếp (đáy -> đỉnh): Rỗng -> [(1)] -> [(1), [2] -> Không đổi
Kết luận: Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2

4. Big-O, bộ nhớ
- Chỉ đếm số ngoặc không đủ vì không kiểm tra được thứ tự và loại ngoặc
- Big-O thời gian: O(n), vì duyệt mẫu một lần
- Big-O bộ nhớ: O(n), do lưu các ngoặc mở
- Bộ nhớ lớn nhất khi mẫu chứa toàn ngoặc mở ngoài nháy kép
- Các thao tác push, pop, peek, size: O(1)