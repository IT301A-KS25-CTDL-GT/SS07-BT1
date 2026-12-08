Phân tích lỗi: danh sách phát Zing MP3
1. Danh sách sau từng lệnh add_last (mã hiện tại)
Sau lệnh	Các node từ head	tail đang trỏ tới
add_last("ZM001")	ZM001 -> None (head = ZM001), size = 1	ZM001
add_last("ZM002")	ZM001 -> ZM002 -> None (head = ZM001), size = 2	ZM001 (sai, lẽ ra là ZM002)
add_last("ZM003")	ZM001 -> ZM003 -> None (head = ZM001), size = 3	ZM001 (sai, lẽ ra là ZM003)

Sơ đồ sau lệnh thứ hai (tail vẫn đứng yên ở node đầu):

head, tail
   |
ZM001 -> ZM002 -> None

Sau lệnh thứ hai, tail đang trỏ tới node ZM001, không phải ZM002.

2. Vì sao ZM002 biến mất?

Ở lệnh add_last("ZM003"), code chạy self.tail.next = node. Vì tail vẫn là ZM001 nên ZM001.next bị ghi đè từ ZM002 thành ZM003. Sau đó không còn node nào trỏ tới ZM002 (head chỉ đi qua ZM001 -> ZM003). Khi duyệt từ head, ZM002 không bao giờ được tới nữa, và Python sẽ thu hồi nó vì không còn tham chiếu nào.

3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Thêm self.tail = node ở nhánh else (danh sách đã có bài), ngay sau self.tail.next = node:

python
else:
    self.tail.next = node   # nối node mới sau node cuối cũ
    self.tail = node        # dời tail sang node mới

Thứ tự quan trọng: phải nối trước (self.tail.next = node), rồi mới dời tail. Nếu dời trước thì self.tail.next = node sẽ làm node mới tự trỏ vào chính nó.

4. head và tail của morning sau add_first("ZM010")

Với mã hiện tại: head = ZM010, nhưng tail = None (add_first không đụng tới tail), size = 0. Danh sách có một node mà tail lại báo là rỗng, trạng thái này không nhất quán.

5. Vì sao self.tail.next = node báo AttributeError?

Sau add_first("ZM010"), head khác None nên add_last("ZM011") đi vào nhánh else. Ở đó code gọi self.tail.next, mà self.tail đang là None. None không có thuộc tính next, nên Python báo AttributeError: 'NoneType' object has no attribute 'next'. Gốc lỗi nằm ở add_first, không phải ở add_last.

6. add_first cần làm thêm gì khi danh sách đang rỗng?

Khi danh sách rỗng (self.tail is None), node mới vừa là node đầu vừa là node cuối, nên phải gán self.tail = node:

python
if self.tail is None:
    self.tail = node

Khi danh sách đã có bài thì không đổi tail, vì node mới chèn ở đầu, node cuối vẫn là node cũ.

7. Vì sao số bài là 3? Phương thức nào quên tăng size?

Người nghe thêm 4 bài (3 bằng add_last, 1 bằng add_first). add_last tăng size đúng 3 lần, còn add_first quên self.size += 1, nên size dừng ở 3. Sửa bằng cách thêm self.size += 1 vào add_first.

8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Còn, cả hai đều O(1):

add_first: tạo 1 node, gán head, có thể gán tail, tăng size. Chỉ vài phép gán, không có vòng lặp.
add_last: nhờ có con trỏ tail nên đi thẳng tới node cuối, không phải duyệt từ head. Chỉ gồm tạo node, nối tail.next, dời tail, tăng size.

Số bước không phụ thuộc số bài trong danh sách, dù có vài bài hay vài nghìn bài. (Nếu không có tail, add_last phải duyệt từ head nên sẽ là O(n).)