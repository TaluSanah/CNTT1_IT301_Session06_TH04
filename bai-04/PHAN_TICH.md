# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output


| Chức năng              | Dữ liệu nhập (kiểu)                               | Kết quả khi hợp lệ                                                                      | Thông báo trong các bẫy                                                                                                                                                                                   |
| ------------------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Xem lộ trình           | Không có; dùng danh sách hiện tại               | In các điểm theo thứ tự, ví dụ: 1. Kho Quận 1 -> 2. Chợ Bến Thành                | Nếu danh sách rỗng, in: Lộ trình hiện đang trống.                                                                                                                                                     |
| Chèn điểm dừng       | Vị trí nguyên từ 1 đến n + 1; tên dạng chuỗi | Chèn tên đã bỏ khoảng trắng đầu/cuối; in vị trí và số điểm đã dịch       | Vị trí sai: Vị trí phải từ 1 đến n + 1. Tên rỗng hoặc dài hơn 40 ký tự: Tên điểm dừng phải có từ 1 đến 40 ký tự. Vị trí không phải số nguyên: Vị trí phải là số nguyên. |
| Xóa điểm dừng        | Vị trí nguyên từ 1 đến n                        | Xóa điểm ở vị trí đó; in tên điểm bị xóa và số điểm đã dịch             | Vị trí sai hoặc danh sách rỗng: Vị trí phải từ 1 đến n. Vị trí không phải số nguyên: Vị trí phải là số nguyên.                                                                         |
| Đảo ngược lộ trình | Không có; dùng danh sách hiện tại               | Đảo thứ tự tại chỗ; in số lần đổi chỗ                                            | Danh sách rỗng được giữ nguyên và có 0 lần đổi chỗ.                                                                                                                                              |
| Xoay lộ trình          | Vị trí nguyên k từ 1 đến n                      | Đưa điểm thứ k lên đầu, giữ thứ tự các điểm còn lại; in số lần đổi chỗ | Vị trí sai: Vị trí phải từ 1 đến n. Vị trí không phải số nguyên: Vị trí phải là số nguyên.                                                                                                |
| Chọn chức năng        | Chuỗi người dùng nhập ở menu                    | Thực hiện chức năng 1 đến 5; lựa chọn 5 kết thúc chương trình                  | Không phải số: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Số ngoài khoảng: Lựa chọn không hợp lệ.                                                                              |
| Chọn cách sắp lại    | Số 1 để đảo ngược hoặc 2 để xoay            | Chạy thao tác tương ứng                                                                | Giá trị không phải 1 hoặc 2: Lựa chọn không hợp lệ.                                                                                                                                                 |

Trong các thông báo vị trí, n là số điểm dừng hiện có tại thời điểm thao tác. Vị trí của điểm dừng được đánh số từ 1; chỉ số dùng nội bộ trong danh sách bắt đầu từ 0.

## 2. Luồng chương trình

* Tạo lộ trình bằng bản sao của danh sách mẫu.
* Hiển thị menu chính và đọc lựa chọn.
* Nếu lựa chọn không phải số nguyên, in thông báo lỗi menu và quay lại menu chính. Nếu số nằm ngoài 1 đến 5, in thông báo lựa chọn không hợp lệ và quay lại menu.
* Với chức năng xem, in các điểm dừng theo thứ tự hiện tại.
* Với chức năng chèn, lần lượt đọc vị trí và tên; kiểm tra dữ liệu, dịch các phần tử từ cuối về vị trí cần chèn, rồi in số điểm đã dịch. Nếu dữ liệu sai, in lỗi và tiếp tục vòng lặp.
* Với chức năng xóa, đọc vị trí; kiểm tra danh sách và vị trí, dịch các phần tử phía sau sang trái, bỏ phần tử cuối, rồi in tên điểm bị xóa và số điểm đã dịch. Nếu dữ liệu sai, in lỗi và tiếp tục vòng lặp.
* Với chức năng sắp lại, hiển thị menu phụ. Lựa chọn 1 đảo toàn bộ lộ trình; lựa chọn 2 đọc k và xoay lộ trình. Lựa chọn phụ không hợp lệ được báo lỗi và quay lại menu chính.
* Với chức năng thoát, in lời chào kết thúc và dừng vòng lặp.

Các hàm nghiệp vụ chỉ thao tác trên dữ liệu và trả về số lần dịch hoặc đổi chỗ; chúng không đọc input và không in output. Việc đọc dữ liệu, bắt lỗi và hiển thị thông báo do chương trình menu thực hiện.

## 3. Số điểm phải dịch

Gọi n là số điểm trước thao tác, i là vị trí tính từ 1. Với vị trí giữa, i nằm gần giữa danh sách.


| Thao tác | Vị trí 1 |                    Giữa | Cuối | Big-O |
| --------- | ---------: | -----------------------: | ----: | ----- |
| Chèn     |          n | n - i + 1 (xấp xỉ n/2) |     0 | O(n)  |
| Xóa      |      n - 1 |     n - i (xấp xỉ n/2) |     0 | O(n)  |

Chèn cần thêm một ô cuối danh sách, sau đó dịch các điểm từ cuối về vị trí chèn. Xóa lưu điểm cần xóa, dịch các điểm phía sau lần lượt sang trái, rồi bỏ ô cuối. Thời gian trong trường hợp xấu nhất là O(n); phần tử phụ dùng thêm ngoài danh sách là O(1).

Đảo một đoạn dài m đổi chỗ floor(m/2) lần và chạy trong O(m), dùng O(1) bộ nhớ phụ. Đảo toàn bộ danh sách là O(n). Xoay thực hiện ba lần đảo đoạn, do đó chạy trong O(n) và dùng O(1) bộ nhớ phụ.

## 4. Xoay bằng ba lần đảo

Danh sách ban đầu:

Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền

Với k = 3, chia danh sách thành đoạn trước điểm thứ k và đoạn bắt đầu từ điểm thứ k:


| Bước                                  | Lộ trình sau bước                                                         |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| Đảo đoạn đầu (chỉ số 0 đến 1) | Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền |
| Đảo đoạn sau (chỉ số 2 đến 4)   | Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà |
| Đảo cả list                          | Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành |

Lần đảo thứ nhất đảo ngược đoạn đứng trước k; lần thứ hai đảo ngược đoạn từ k đến cuối. Lần cuối đảo thứ tự hai đoạn đã đảo, đưa đoạn bắt đầu từ k lên trước, đồng thời khôi phục thứ tự ban đầu bên trong từng đoạn. Vì vậy kết quả bắt đầu ở điểm thứ k và các điểm trước đó chuyển xuống cuối mà vẫn giữ thứ tự.

Với n điểm, số lần đổi chỗ là floor((k - 1)/2) + floor((n - k + 1)/2) + floor(n/2), tương ứng với ba đoạn được đảo. Thuật toán chỉ dùng một số biến chỉ số và bộ đếm nên cần O(1) bộ nhớ phụ. Cách tạo danh sách mới bằng cắt lát cần O(n) bộ nhớ phụ.
