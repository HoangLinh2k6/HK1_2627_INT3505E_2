# Phân tích API công khai: GitHub REST API

## 1. Giới thiệu và phạm vi

GitHub REST API là API công khai cho phép ứng dụng quản lý các tài nguyên GitHub như repository, issue, pull request, commit và người dùng qua HTTP. Báo cáo này tập trung vào thiết kế tài nguyên, HTTP methods, truy vấn danh sách, biểu diễn phản hồi và cách tích hợp theo sự kiện; ví dụ chủ yếu lấy từ Issues và Pull Requests API.

## 2. Các API design patterns được sử dụng

### 2.1. Resource-oriented API và URI phân cấp

Tài nguyên được định danh bằng đường dẫn có cấu trúc, ví dụ:

- `GET /repos/{owner}/{repo}/issues` — liệt kê issue trong repository.
- `GET /repos/{owner}/{repo}/issues/{issue_number}` — lấy một issue.
- `GET /repos/{owner}/{repo}/pulls/{pull_number}` — lấy một pull request.

Đường dẫn thể hiện mối quan hệ giữa repository và tài nguyên con. Response cũng có các URL liên quan như `comments_url`, `commits_url`, `statuses_url` và `issue_url`, giúp client tiếp tục truy cập các tài nguyên liên quan.

**Lợi ích:** cấu trúc dễ hiểu, nhất quán và có thể mở rộng theo từng loại tài nguyên.  
**Đánh đổi:** client cần biết cấu trúc tài nguyên và có thể phải gọi nhiều endpoint để thu thập dữ liệu liên quan.

### 2.2. Chuẩn hóa HTTP methods và ý nghĩa thao tác

API sử dụng HTTP methods theo mục đích thông thường:

- `GET` để đọc danh sách hoặc tài nguyên.
- `POST` để tạo issue, ví dụ `POST /repos/{owner}/{repo}/issues`.
- `PATCH` để cập nhật một phần thuộc tính của issue, ví dụ `PATCH /repos/{owner}/{repo}/issues/{issue_number}`.
- `PUT` cho các thao tác thay thế hoặc cập nhật trạng thái của một tập hợp con tài nguyên, tùy endpoint.
- `DELETE` để xóa hoặc gỡ một tài nguyên/liên kết.

Việc dựa vào method giúp client hiểu loại thao tác và tận dụng được quy ước HTTP. Client vẫn cần xem tài liệu của từng endpoint để biết chính xác payload, quyền truy cập và mã phản hồi.

### 2.3. Filtering, sorting và phân trang

Các endpoint danh sách hỗ trợ query parameters để giới hạn kết quả. Chẳng hạn, `GET /repos/{owner}/{repo}/pulls` có thể lọc theo `state`, `head`, `base`, đồng thời hỗ trợ `sort`, `direction`, `per_page` và `page`. Endpoint issues cũng hỗ trợ các bộ lọc như `state`, `labels`, `sort`, `direction` và `since`.

Kết quả lớn được chia trang. GitHub trả các URL trang tiếp theo/trước trong HTTP `Link` header, với quan hệ như `rel="next"` hoặc `rel="prev"`. Client nên theo các URL này thay vì tự dựng query phân trang; `per_page` có thể điều chỉnh số phần tử mỗi trang (tối đa thường là 100 ở các endpoint được tài liệu hóa).

**Lợi ích:** giảm kích thước phản hồi, giảm tải và cho phép client chỉ lấy dữ liệu cần thiết theo từng bước.  
**Đánh đổi:** client phải lặp qua các trang để lấy toàn bộ tập dữ liệu; dữ liệu có thể thay đổi trong lúc phân trang.

### 2.4. Conditional requests và caching

Nhiều endpoint trả `ETag` hoặc `Last-Modified`. Client có thể gửi lại `If-None-Match` hoặc `If-Modified-Since`; nếu dữ liệu chưa đổi, server trả `304 Not Modified` thay vì gửi lại representation đầy đủ. Theo hướng dẫn GitHub, conditional request được xác thực và trả `304` không tính vào primary rate limit.

**Lợi ích:** giảm băng thông và hạn chế request tiêu tốn quota khi kiểm tra thay đổi.  
**Đánh đổi:** client phải lưu validator và xử lý cả phản hồi `304` lẫn phản hồi có dữ liệu.

### 2.5. Event-driven integration bằng Webhooks

GitHub khuyến nghị dùng webhook để nhận thông báo khi có sự kiện thay vì polling API liên tục. Ví dụ, ứng dụng có thể đăng ký sự kiện issue hoặc pull request và phản ứng khi có cập nhật.

**Lợi ích:** dữ liệu được đẩy khi có sự kiện, giảm polling và sử dụng quota hiệu quả hơn.  
**Đánh đổi:** ứng dụng phải cung cấp endpoint nhận webhook, xác minh và xử lý an toàn các delivery; nên thiết kế xử lý lặp lại có tính idempotent để tránh thực hiện trùng tác vụ.

### 2.6. Retry, backoff và tôn trọng rate limit

API cung cấp thông tin rate limit qua response headers. GitHub khuyến nghị client dừng hoặc trì hoãn request khi bị giới hạn: ưu tiên `Retry-After`, nếu `X-RateLimit-Remaining` bằng 0 thì đợi đến thời điểm `X-RateLimit-Reset`; với secondary rate limit, áp dụng thời gian chờ tăng dần (exponential backoff) và giới hạn số lần thử.

Đây là pattern quan trọng cho độ tin cậy của client, dù không phải một endpoint nghiệp vụ riêng. Gửi request song song quá mức hoặc retry liên tục có thể làm tình hình xấu hơn và khiến tích hợp bị hạn chế.

## 3. Anti-pattern quan sát được

### Một endpoint danh sách trả về hai loại tài nguyên

GitHub ghi rõ rằng các endpoint Issues có thể trả về cả issue lẫn pull request, vì trong mô hình của GitHub, pull request cũng là một loại issue. Ví dụ, `GET /repos/{owner}/{repo}/issues` có thể chứa đối tượng pull request; client phải kiểm tra trường `pull_request` để nhận diện.

Điều này có thể xem là **anti-pattern về tính rõ ràng của hợp đồng API**: tên endpoint gợi ý danh sách chỉ gồm issues, nhưng response có thể trộn hai loại tài nguyên. Client đơn giản có nguy cơ phân loại nhầm, cần thêm điều kiện xử lý và phải hiểu sự khác biệt giữa issue number/id và pull request id.

**Tác động và cách giảm thiểu:** kiểm tra trường `pull_request` thay vì suy luận chỉ từ URL hoặc tên endpoint; nếu cần danh sách pull request thuần túy, dùng `GET /repos/{owner}/{repo}/pulls`. Đây là anti-pattern tương đối, không phải lỗi hoàn toàn: cách mô hình hóa chung giúp tái sử dụng các thao tác issue như labels, assignees và milestones cho pull request.

## 4. Đánh giá tổng thể

GitHub REST API kết hợp tốt các pattern REST phổ biến: tài nguyên có URI phân cấp, HTTP methods theo ngữ nghĩa, query/filter, phân trang qua `Link` header, conditional requests và webhook. Các pattern này cân bằng khả năng mở rộng, hiệu năng và tính tương thích cho nhiều loại client.

Điểm cần lưu ý là client không nên đoán cấu trúc URL, tự tạo URL phân trang hoặc retry không giới hạn. Ngoài ra, một số endpoint có mô hình tài nguyên dùng chung, như Issues API bao gồm pull request, khiến hợp đồng kém trực quan hơn và đòi hỏi client xử lý discriminator rõ ràng.

## 5. Tài liệu tham khảo

1. GitHub Docs — [REST API endpoints for issues](https://docs.github.com/en/rest/issues/issues)
2. GitHub Docs — [REST API endpoints for pull requests](https://docs.github.com/en/rest/pulls/pulls)
3. GitHub Docs — [Best practices for using the REST API](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)
4. GitHub Docs — [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)
5. GitHub Docs — [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
6. GitHub Docs — [Handling webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-webhook-deliveries)