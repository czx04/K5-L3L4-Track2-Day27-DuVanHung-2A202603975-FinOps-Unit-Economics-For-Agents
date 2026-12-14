# Bài làm Ngày 27 · FinOps

**Họ tên** Dư Văn Hùng

**Mã sinh viên** 2A202603975

## Bài 1 · Unit economics

1. Mỗi lần gọi Haiku tốn 0,0005 USD, bằng 1/20 chi phí gọi Sonnet (0,0100 USD). Khi tính trên mỗi ticket agent xử lý thành công, cấu hình Haiku tốn 0,6486 USD, gấp 3,93 lần cấu hình Sonnet (0,1652 USD). Haiku phải chuyển 30 ticket cho người xử lý, tốn 45 USD, tương đương 99,1% tổng chi phí của cấu hình này.
2. Gọi `x` là chi phí chuyển một ticket cho người xử lý. Ngoài khoản này, 100 ticket của A tốn 3,20 USD và 100 ticket của B tốn 0,40 USD. Giải phương trình `(3,20 + 8x) / 92 = (0,40 + 30x) / 70` cho `x` xấp xỉ 0,08509 USD. Khi đó, hai cấu hình cùng tốn khoảng 0,04218 USD cho mỗi ticket agent xử lý thành công.
3. Chi phí trên mỗi request hoặc token phản ánh giá sử dụng model. Một cấu hình có thể cải thiện chỉ số đó dù phải gọi lại nhiều lần, dùng thêm công cụ hoặc chuyển thêm ticket cho người xử lý. Chi phí trên mỗi ticket thành công tính cả chi phí của những ticket agent xử lý không thành công.

## Bài 2 · Visibility & attribution

1. Trong mẫu log production, `acme` đứng đầu trong các tenant đã xác định, với 0,1320 USD, chiếm 40,8% tổng chi phí. Nhóm `(untagged)` theo tenant còn 0,0270 USD (8,3%). Nếu toàn bộ phần này thuộc về `lawfirm`, chi phí của tenant đó sẽ lên 0,1430 USD và vượt `acme`. Phần thiếu tenant và tỷ lệ 5,8% chi phí thiếu tag bắt buộc là hai phép đo khác nhau.
2. Gateway tự gắn `user_id` từ danh tính đã xác thực, kể cả tài khoản dịch vụ, lấy `feature` từ metadata của route và lấy `model` từ quyết định định tuyến cuối cùng. Chỉ kiểm tra ba trường sau khi đã điền từ những nguồn đó. Request hợp lệ vẫn đi qua nếu gateway tự xác định được đầy đủ tag.
3. Bắt đầu bằng showback để các tenant đối soát chi phí và xác minh khoản chưa gán được tenant trước khi tính phí nội bộ. Rủi ro là các nhóm có thể chậm sửa lỗi gắn tag vì khoản chi hiển thị chưa ảnh hưởng trực tiếp đến ngân sách của họ.

## Bài 3 · Routing & cascade theo Pareto

1. Khi đặt chi phí chuyển cho người xử lý là 0 USD, ngưỡng 0,6 đạt tỷ lệ xử lý thành công 90,5% và chuyển 17,4% ticket lên Sonnet. Chi phí khoảng 0,00199 USD/ticket thành công, thấp hơn 75,64% so với 0,00819 USD nếu gọi thẳng Sonnet.
2. Khi mỗi ticket cần người xử lý tốn 1,50 USD, ngưỡng tối ưu trong các cấu hình cascade đã thử tăng lên 1,0. Lúc này toàn bộ ticket được chuyển lên Sonnet, đạt tỷ lệ xử lý thành công 98,3%. Khoản tiết kiệm từ việc giảm số ticket phải chuyển cho người xử lý lớn hơn chi phí gọi thêm Sonnet so với các ngưỡng thấp hơn. Nếu được chọn cả baseline, gọi thẳng Sonnet rẻ hơn, khoảng 0,03413 USD/ticket thành công so với 0,03454 USD của cascade.
3. Trong lần quét với chi phí chuyển cho người xử lý bằng 0 USD, ngưỡng 1,0 là điểm duy nhất đắt hơn gọi thẳng Sonnet. Cả hai có cùng tỷ lệ xử lý thành công, nhưng cascade trả tiền gọi Haiku trước khi gọi Sonnet cho mọi ticket, nên chi phí tăng từ khoảng 0,00819 lên 0,00860 USD/ticket thành công.
4. Trước khi áp dụng ngưỡng vào production, cần chạy lại trên tập ticket thực tế chưa dùng để chọn ngưỡng. Nên kiểm tra tỷ lệ xử lý đúng và độ tin cậy của điểm confidence theo nhóm ticket, đo p95 latency và TTFT, rồi tính lại chi phí theo tỷ lệ và giá chuyển ticket cho người xử lý thực tế.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hòa vốn là 20,83% cho TTL 5 phút và 51,28% cho TTL 1 giờ. TTL dài hơn đáng dùng khi lượt đọc tăng đủ để bù tiền ghi cache. Chẳng hạn, nếu TTL 5 phút có hit rate 80%, TTL 1 giờ cần vượt khoảng 87,69% để có chi phí thấp hơn trong mô hình của bài.
2. Khi order ID đứng đầu, mỗi mã đơn mới làm đổi khóa của cả prefix. Request bị cache miss và phải ghi prefix với giá cao hơn giá input thường. Trong mẫu 10 request, cách đặt phần ổn định lên đầu cho 9 hit, còn cách đặt order ID lên đầu chỉ cho 2 hit, đều từ mã đơn lặp lại.
3. Với hit rate 80% và TTL 5 phút, 500 output token tốn 0,005 USD, chiếm 49,8% chi phí 0,01004 USD/request. Có thể thử rút gọn câu trả lời hoặc giới hạn output theo từng tác vụ, rồi kiểm tra lại tỷ lệ xử lý thành công.
4. Bài thử với llama.cpp chưa chạy. Các số trên đến từ mô phỏng prefix, chưa có phép đo TTFT.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0,85, có 8 cache hit và 7 hit trả sai, tức false-hit rate 87,5%. Chẳng hạn, hệ thống có thể trả trạng thái hoàn tiền của một đơn khác, khiến khách hàng hiểu sai hoặc thấy thông tin của người khác.
2. Tăng ngưỡng lên 0,95 cho 0 hit trên cả 16 cặp. False-hit rate được ghi là 0% vì không có hit nào, đồng thời mọi cơ hội tái sử dụng đáp án cũng mất đi. Ở ngưỡng 0,85, thêm entity guard giữ được 1 hit đúng và loại hết 7 hit sai trong tập thử.
3. Entity guard của bài chỉ so tập từ có chữ số. Nó có thể bỏ sót phủ định, thay đổi ngày viết bằng chữ hoặc việc đổi vai trò của hai mã đơn trong cùng một câu.
4. Embedding tốt hơn có thể tăng điểm cho các câu diễn đạt lại, nhưng mức rủi ro còn phụ thuộc vào điểm của các cặp near-miss. Cần đo riêng số hit đúng và false-hit rate trên hai nhóm ở cùng ngưỡng. Bài làm dùng character trigram offline và chưa đo với embedding Gemini.

## Bài 6 · Log sampling

1. Giữ lại 8.538 trên 50.000 log, giảm 5,86 lần và giữ đủ 98 log ERROR. Riêng 567 trace thuộc diện giữ toàn bộ đã chiếm 5.670 log, tức 11,34% ban đầu. Sau khi cộng phần INFO và DEBUG lấy mẫu, mức giảm nằm dưới 10 lần. Với 1 triệu log/ngày và 4 KB/log, chi phí ước tính giảm từ 2,10 xuống 0,36 USD/ngày.
2. Dùng chung `bucket(trace_id)` giúp các log cùng cấp trong một trace được giữ hoặc bỏ nhất quán. Ngưỡng DEBUG thấp hơn ngưỡng INFO nên trace bình thường được chọn giữ DEBUG cũng giữ INFO, giúp đọc lại ngữ cảnh khi debug.
3. Head sampling quyết định lúc request mới bắt đầu. Nó có thể bỏ trace trước khi tổng thời gian vượt 10 giây, chi phí tích lũy vượt 1 USD hoặc lỗi xuất hiện ở bước cuối. Tail sampling dùng các thông tin đó khi trace đã hoàn tất.
4. Có thể tăng tỷ lệ giữ DEBUG tạm thời cho một workflow cụ thể, đặt hạn mức log bổ sung theo giờ và tự trả tỷ lệ về mức cũ sau đợt debug. Cách này cho thêm trace bình thường để tìm pattern mà vẫn giới hạn chi phí.

## Bài 7 · Cut-validation gate

1. Haiku 5.5 chạy một mình rẻ nhất, 0,00049 USD/ticket thành công, giảm khoảng 94% so với baseline. Eval score 81,8% thấp hơn mức tối thiểu 90%, đồng thời giảm 10,2 điểm phần trăm so với baseline, vượt mức cho phép là 2 điểm phần trăm. Cascade ngưỡng 0,6 là ứng viên duy nhất qua gate với eval 90,5%, p95 latency 3.900 ms, p95 TTFT 700 ms và chi phí giảm khoảng 76%. Gate này dùng baseline JSON với eval 92,0%, còn script bài 3 đo baseline 98,3% trên tập ticket giả lập.
2. Thử giữ một replica đã nạp model vào ban đêm và cho các replica bổ sung co về 0 khi rảnh. Request đầu tiên có thể vào replica đang chạy để tránh cold start. Cần đo lại chi phí và thử tải ban đêm để xác nhận p95 TTFT dưới hoặc bằng 800 ms và p95 latency dưới hoặc bằng 4.000 ms. Ở lượt chạy hiện tại, hai chỉ số lần lượt là 8.900 ms và 9.400 ms.
3. Gate kiểm tra mức tiết kiệm thực tế trên mỗi ticket thành công. Cấu hình đặt order ID lên đầu đạt yêu cầu về eval và độ trễ nhưng tăng chi phí khoảng 11%, nên bị loại với mã `no_savings`.
4. Đặt gate trong CI khi có thay đổi cấu hình router hoặc cache, và chạy lại trên số liệu canary trước khi mở rộng triển khai. Nếu cần ngoại lệ, người phụ trách dịch vụ và người chịu trách nhiệm SLO nên cùng phê duyệt, ghi rõ lý do, thời hạn áp dụng và điều kiện rollback.
