# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?
- Gỡ ZM003 nhưng chưa giảm size, sau đó add_first() lại tăng thêm 1 nên số bài thành 5
- Thiếu playlist.size -= 1

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm
- tail vẫn trỏ tới node ZM004 vừa bị gỡ
- cần thêm playlist.tail = prev ngay sau khi gỡ node cuối

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?
Vòng while chỉ kiểm tra prev.next nên bỏ qua head, ZM004 đã ở đầu nhưng chương trình vẫn thêm một node ZM004 mới

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?
Không tìm thấy ZM999 nhưng chương trình vẫn chạy add_first(code) và trả về True, cần trả về False khi duyệt hết danh sách mà không thấy bài

## 5. Vì sao ZM005 không xuất hiện?
Vì tail chưa được cập nhật sau khi gỡ ZM004 nên add_last() nối ZM005 vào sai vị trí

## 6. Vì sao danh sách rỗng báo AttributeError?
Vì danh sách rỗng làm prev = None, khi gọi prev.next thì bị lỗi vì None không có thuộc tính next

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng |Không làm gì |False |
| Bài đã ở đầu |Giữ nguyên |True |
| Bài ở giữa |Gỡ rồi chuyển lên đầu |True |
| Bài ở cuối |Gỡ, cập nhật tail rồi chuyển lên đầu |True |
| Không có bài |Giữ nguyên |False |


## 8. Big-O thời gian của play_now và lý do
- Big-O: O(n)
- vì phải duyệt danh sách để tìm bài, chuyển node lên đầu chỉ sửa con trỏ nên mất O(1)