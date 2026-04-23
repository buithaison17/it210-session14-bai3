Phân tích bài toán (I/O):

Input:
- productId: ID sản phẩm (iPhone 15)
- quantity: số lượng khách muốn mua (thường = 1)
- userId: ID khách hàng
- requestTime: thời điểm gửi request (dùng để mô phỏng concurrency)

Output:
- Thành công:
    + Tạo Order thành công
    + Trừ stock tương ứng
    + Trả về thông báo: "Đặt hàng thành công"
- Thất bại:
    + Nếu hết hàng: "Hết hàng"
    + Nếu xảy ra tranh chấp (concurrency conflict): "Hệ thống đang bận, vui lòng thử lại sau"

Vấn đề cốt lõi:
- Nhiều thread cùng đọc stock = 1
- Cùng pass điều kiện "còn hàng"
- Cùng trừ stock → dẫn đến stock âm hoặc bán lố

Đề xuất giải pháp:

Cách 1 - Optimistic Lock (khuyến nghị):
- Thêm field `@Version` vào entity Product
- Khi update stock, Hibernate sẽ kiểm tra version
- Nếu có thread khác đã update trước → ném ra OptimisticLockException
- Ưu điểm: hiệu năng cao, phù hợp hệ thống đọc nhiều

Cách 2 - Pessimistic Lock:
- Dùng `LockModeType.PESSIMISTIC_WRITE`
- Khi 1 thread đọc product → khóa luôn dòng đó
- Thread khác phải chờ
- Ưu điểm: an toàn tuyệt đối, không bán lố
- Nhược điểm: giảm hiệu năng, dễ gây nghẽn

=> Với Flash Sale: nên ưu tiên Optimistic Lock + retry logic

Thiết kế các bước (flow xử lý):

1. Bắt đầu Transaction
2. Lấy Product theo productId
    - (Optimistic: đọc bình thường)
    - (Pessimistic: select with lock)
3. Kiểm tra stock:
    - Nếu stock < quantity → throw Exception "Hết hàng"
4. Trừ stock:
    - product.setStock(product.getStock() - quantity)
5. Tạo Order:
    - set userId, productId, quantity, status = SUCCESS
6. Lưu Product và Order
7. Commit Transaction

Xử lý lỗi:
- Nếu OptimisticLockException:
    + Rollback
    + Trả về: "Hệ thống đang bận, vui lòng thử lại sau"
- Nếu hết hàng:
    + Rollback
    + Trả về: "Hết hàng"
- Nếu lỗi khác:
    + Rollback toàn bộ

Luồng đảm bảo:
- Mỗi transaction chỉ thành công khi version hợp lệ
- Nếu có tranh chấp → fail ngay, không gây sai lệch dữ liệu
- Đảm bảo không bao giờ xảy ra over-selling