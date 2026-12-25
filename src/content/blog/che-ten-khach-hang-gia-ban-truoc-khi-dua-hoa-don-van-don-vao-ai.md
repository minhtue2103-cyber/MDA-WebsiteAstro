---
title: Cách che tên khách hàng và giá bán trước khi đưa chứng từ vào AI
description: Hướng dẫn 4 bước che tên khách hàng, giá bán FOB/CIF và số tài khoản
  trước khi đưa hóa đơn, vận đơn vào AI để bảo mật bí mật làm ăn cho doanh nghiệp
  XNK.
publishDate: '2026-12-25'
category: Ứng Dụng AI Trong XNK
headlinePhoto: /media/mda-05-che-ten-khach-hang-gia-ban-ai-headline-logo.webp
headlinePhotoAlt: Nhân viên XNK che tên khách hàng và giá bán trên hóa đơn, vận đơn
  trước khi đưa vào AI kiểm tra
headlinePhotoCaption: Chuyên mục Ứng Dụng AI Trong XNK — MDA Agro-Export Hub
author: Ms Jen Phạm (Nhung Phạm)
readingTime: 6 phút đọc
tags:
- ung-dung-ai-xnk
- bao-mat-du-lieu
- chung-tu-xnk
- an-toan-ai
faqSchema:
- question: Tại sao không nên tải nguyên bản hóa đơn và vận đơn lên các công cụ AI
    không kiểm soát?
  answer: Theo báo cáo Cyberhaven, khoảng 11% dữ liệu nhân viên dán vào các công cụ
    AI không kiểm soát là thông tin bảo mật. Hóa đơn và vận đơn gốc chứa tên khách
    hàng, đơn giá FOB/CIF và số tài khoản ngân hàng, nếu rò rỉ sẽ ảnh hưởng trực tiếp
    đến bí mật kinh doanh và có nguy cơ vi phạm Nghị định 13/2023/NĐ-CP về bảo vệ
    dữ liệu cá nhân.
- question: Cần che những thông tin nào trên chứng từ XNK trước khi nhờ AI đối soát?
  answer: Cần che tên người mua/người bán, thông tin liên hệ cá nhân, đơn giá FOB/CIF,
    tổng giá trị hợp đồng và số tài khoản ngân hàng bằng các mã ký hiệu thống nhất
    (như [BUYER_1], [SELLER_A]). Các thông tin kỹ thuật phục vụ soát lỗi như mô tả
    hàng hóa, số kiện, trọng lượng và mốc ngày giao hàng có thể giữ lại.
- question: Chỉ vẽ hình chữ nhật đen đè lên chữ trên file PDF có an toàn khi đưa vào
    AI không?
  answer: Không. Nếu chỉ phủ hình chữ nhật màu đen đè lên bề mặt file PDF, dữ liệu
    văn bản phía dưới vẫn còn nguyên và có thể bị đọc ra. Nên tạo bản sao riêng rồi
    xóa/thay thế hẳn văn bản gốc hoặc dùng chức năng che vĩnh viễn trước khi tải lên.
- question: Cơ chế Zero Data Retention giúp doanh nghiệp XNK an tâm hơn thế nào khi
    dùng AI?
  answer: Zero Data Retention là cam kết của nhà cung cấp dịch vụ gói doanh nghiệp
    rằng dữ liệu gửi lên sẽ không bị lưu trữ sau khi xử lý xong và không được dùng
    để huấn luyện lại mô hình. Khi kết hợp với bước che thông tin nhạy cảm ngay tại
    máy nội bộ, rủi ro rò rỉ bí mật làm ăn giảm xuống mức rất thấp.
sources:
- title: Dùng AI đúng cách trong XNK để tăng hiệu quả và giảm rủi ro bịa số | MDA
    Hub
  url: https://mekongdeltaagri.com/blog/dung-ai-dung-cach-trong-xnk-tang-hieu-qua-giam-hallucination
- title: Khác biệt giữa học XNK truyền thống và thực chiến AI cho nghề nghiệp
  url: https://mekongdeltaagri.com/blog/hoc-xnk-truyen-thong-khac-gi-khoa-thuc-chien-ung-dung-ai
- title: 'Nghị định 13/2023/NĐ-CP: Việc cần làm để bảo vệ dữ liệu cá nhân'
  url: https://www.vnetwork.vn/news/nghi-dinh-13-2023-nd-cp
- title: 'Understanding AI Trust Layers: Core Principles and Implementation | Adlib
    News'
  url: https://www.adlibsoftware.com/news/ai-trust-layer
- title: 'Data masking explained: techniques, use cases, and limits'
  url: https://netwrix.com/en/resources/blog/data-masking
- title: 'Data Redaction Guide: Protect Sensitive Information | AI-Redact | AI-Redact'
  url: https://ai-redact.com/blog/data-redaction-guide
- title: Selling @ FOB in Triangle Trade--Document Obsuscation & INCO term selection
  url: https://www.reddit.com/r/logistics/comments/1ltri5r/selling_fob_in_triangle_tradedocument_obsuscation/
- title: Bill of Lading information
  url: https://www.reddit.com/r/supplychain/comments/z8c2fa/bill_of_lading_information/
---

> **Bạn có biết**
> 
> Hướng dẫn 4 bước che tên khách hàng, giá bán FOB/CIF và số tài khoản trước khi đưa hóa đơn, vận đơn vào AI để bảo mật bí mật làm ăn cho doanh nghiệp XNK.
> 
> - Theo báo cáo Cyberhaven, khoảng 11% dữ liệu nhân viên dán vào các công cụ AI không kiểm soát là thông tin bảo mật. Khi đưa nguyên bản hóa đơn, vận đơn hay thư tín dụng lên mạng, doanh nghiệp dễ làm lộ giá bán FOB/CIF, danh tính khách hàng và vi phạm Nghị định 13/2023/NĐ-CP.
> - Trước khi đưa hóa đơn, Packing List hay vận đơn vào AI, nhân viên cần phân tách đúng nhóm thông tin bắt buộc phải che (tên công ty, người liên hệ, đơn giá FOB/CIF, số tài khoản, số hợp đồng) và nhóm dữ liệu kỹ thuật được phép giữ lại để đối chiếu lỗi.
> - Quy trình che thông tin nhạy cảm gồm 4 bước thực hiện nhanh trên máy tính nội bộ: tạo bản sao riêng để làm việc, thay tên đối tác và số tài khoản bằng mã ký hiệu, chỉ nhờ AI đối soát phần mô tả và mốc ngày tháng, rồi tự lắp lại thông tin thật sau khi kiểm xong.
> - Khi doanh nghiệp dùng AI thường xuyên cho bộ chứng từ L/C hoặc hóa đơn, nên ưu tiên các gói doanh nghiệp có cam kết Zero Data Retention (không lưu trữ và không dùng dữ liệu để huấn luyện mô hình) kết hợp che thông tin ngay tại máy nội bộ và lưu nhật ký kiểm duyệt.

## Hiểu rõ cái giá của việc kéo thả nguyên bản hóa đơn và vận đơn lên mạng

Sáng thứ Hai bận rộn, bạn nhân viên chứng từ cần soát nhanh lỗi chính tả giữa hóa đơn thương mại và vận đơn. Sẵn tab chat AI mở trên máy, bạn kéo thả thẳng file PDF gốc lên hỏi cho kịp giờ cắt máng. Thao tác chỉ mất ba giây, nhưng hậu quả thương mại lại có thể kéo dài cả năm.

Báo cáo của Cyberhaven ghi nhận khoảng **11% dữ liệu** nhân sự dán vào các công cụ AI không kiểm soát thực chất là thông tin bảo mật của công ty. Với doanh nghiệp xuất nhập khẩu, một tờ hóa đơn hay vận đơn gốc chứa trọn bí mật làm ăn nhạy cảm nhất: tên người mua lâu năm, địa chỉ nhà máy, đơn giá FOB hoặc CIF, tổng giá trị hợp đồng và số tài khoản ngân hàng.

Không chỉ là nỗi lo mất khách hay lộ biên lợi nhuận, việc gửi dữ liệu định danh cá nhân (như tên, email, số điện thoại người đại diện) ra bên ngoài khi chưa có biện pháp bảo vệ còn tiềm ẩn rủi ro vi phạm **Nghị định 13/2023/NĐ-CP** về bảo vệ dữ liệu cá nhân. Ngay cả những công ty đã ban hành quy chế nội bộ, khảo sát cũng cho thấy 84% tổ chức vẫn để lọt ngoại lệ nếu không hướng dẫn nhân viên cách làm cụ thể dễ nhớ.

## Phân biệt ngay thông tin bắt buộc che và thông tin giữ lại để máy rà lỗi

Nhiều anh chị nghe nói đến bảo mật dữ liệu thì nghĩ phải thuê kỹ sư viết phần mềm phức tạp mới làm được. Thực ra, ở góc độ người làm nghiệp vụ không chuyên công nghệ, bước quan trọng nhất lại là **biết rõ cái gì cần che và cái gì giữ lại** trước khi nhấn nút tải file.

Hãy dùng bảng phân loại đơn giản này ngay trên bàn làm việc của phòng chứng từ:

| Thông tin trên hóa đơn, vận đơn | Cần che trước khi đưa vào AI? | Cách thay thế gọn gàng |
|:--- |:--- |:--- |
| Tên người bán, người mua, bên nhận thông báo | Bắt buộc che | Đổi thành `[SELLER_A]`, `[BUYER_1]`, `[NOTIFY_1]` |
| Tên, số điện thoại, email người liên hệ | Bắt buộc che | Xóa hoặc đổi thành `[CONTACT_INFO]` |
| Đơn giá FOB/CIF, tổng tiền thanh toán | Bắt buộc che nếu chỉ soát lỗi câu chữ | Đổi thành `[UNIT_PRICE]` hoặc nhân cùng một hệ số giả định |
| Số tài khoản ngân hàng, số SWIFT riêng | Bắt buộc che | Đổi thành `[BANK_ACCOUNT]` |
| Mô tả hàng hóa, số kiện, trọng lượng, ngày tàu | Giữ nguyên để AI đối chiếu chéo | Không cần sửa |

Nếu muốn hiểu thêm vì sao việc phân tách dữ liệu đầu vào lại quyết định độ an toàn khi chọn công cụ, anh chị có thể xem bài [so sánh giải pháp AI rà soát bộ chứng từ XNK](/blog/so-sanh-giai-phap-ai-ra-soat-bo-chung-tu-xnk). Chỉ cần che đúng bốn dòng đầu tiên, gần như toàn bộ bí mật thương mại cốt lõi của lô hàng đã nằm an toàn trong máy tính công ty mình.

## Làm đúng bốn bước che thông tin trong hai phút trước khi nhờ AI kiểm tra

Thay vì cấm tuyệt đối nhân viên dùng AI (cấm kiểu gì mọi người cũng lén dùng trên điện thoại cá nhân cho kịp tiến độ), cách quản lý hiệu quả hơn là đưa cho cả phòng một quy trình che thông tin nhạy cảm thật gọn chỉ mất khoảng hai phút trước khi hỏi máy:

1. **Tạo một bản sao riêng trên máy tính nội bộ:** Tuyệt đối không sửa trực tiếp lên file gốc đã ký đóng dấu. Đặt thêm chữ `_CLEAN` vào tên file bản sao để dễ phân biệt.
2. **Thay thế thông tin định danh bằng mã ký hiệu thống nhất:** Dùng tính năng Tìm và Thay thế (Ctrl + H) trong Word hoặc Excel, hay công cụ tô che vĩnh viễn trên PDF (chứ không chỉ vẽ hình chữ nhật màu đen đè lên chữ vì người khác vẫn bôi đen chép chữ phía dưới được). Nhớ giữ nguyên mã ký hiệu giữa các file để AI vẫn biết `[BUYER_1]` trên hóa đơn khớp với `[BUYER_1]` trên vận đơn.
3. **Nạp bản đã che vào AI kèm câu hỏi rõ ràng:** Nhờ AI rà chéo mô tả hàng hóa, số kiện, trọng lượng, ngày giao hàng muộn nhất và các điều kiện bổ sung trên L/C. Anh chị có thể kết hợp với bài [rà soát tám trường SWIFT MT700](/blog/rui-ro-nho-thu-da-urc-522-swift-mt700-va-upas-lc-4-ben) để đặt câu hỏi sát thực tế hơn.
4. **Kiểm tra lại trên bản gốc trước khi gửi ngân hàng hoặc hãng tàu:** Khi AI liệt kê xong các điểm nghi vấn, nhân viên tự mở lại bản gốc trên máy mình để sửa lỗi và chốt quyết định cuối cùng.

Chỉ cần rèn thành thói quen hai phút này cho mỗi bộ hồ sơ, nhân viên vẫn tiết kiệm được rất nhiều thời gian soát lỗi mà sếp không còn nơm nớp lo mất danh sách khách hàng.

## Chuyển sang cơ chế không lưu dữ liệu khi cả phòng dùng AI mỗi ngày

Khi số lượng lô hàng tăng lên và phòng chứng từ cần dùng AI mỗi ngày, việc ngồi che tay từng tờ hóa đơn sẽ dễ gây mệt mỏi và bỏ sót lúc cao điểm. Lúc đó, chủ doanh nghiệp nên cân nhắc hai lớp bảo vệ bài bản hơn mà vẫn rất dễ hiểu:

- **Chọn dịch vụ có cam kết không lưu dữ liệu (Zero Data Retention):** Khác với tài khoản miễn phí thường dùng dữ liệu người dùng để cải tiến hệ thống, các gói doanh nghiệp hoặc cổng kết nối trả phí có cam kết Zero Data Retention bảo đảm nội dung gửi lên sẽ không bị lưu giữ lại sau khi xử lý xong và không bao giờ dùng để huấn luyện lại mô hình.
- **Đặt bước che thông tin tự động ngay tại máy nội bộ:** Trước khi dữ liệu rời khỏi máy tính công ty, một công cụ nhỏ đặt tại nội bộ tự động thay tên khách hàng, số tài khoản và đơn giá bằng mã ký hiệu; khi kết quả kiểm tra trả về mới tự ghép lại tên thật cho nhân viên đọc. Cách làm này giữ đúng ranh giới an toàn và giúp tuân thủ tốt hơn Nghị định 13/2023/NĐ-CP.

Hãy nhớ: công cụ tốt đến đâu cũng không thay thế được ý thức bảo mật của người cầm bộ chứng từ. Che đúng thông tin trước khi hỏi máy là cách đơn giản, rẻ tiền và thực tế nhất để doanh nghiệp XNK tận dụng được tốc độ của AI mà vẫn giữ chặt bí mật làm ăn của mình.

---

Liên hệ MDA Agro-Export Hub để được hướng dẫn chuẩn hóa quy trình che thông tin nhạy cảm khi dùng AI và đào tạo thực chiến an toàn dữ liệu cho phòng chứng từ XNK.
