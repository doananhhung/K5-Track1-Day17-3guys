# Lab ngày 17 — Problem Framing & Problem Interview (Nhóm 3guys)

> [!NOTE]
> **Trạng thái tài liệu**: Đã hoàn thành **Chặng 1 (Problem Hypothesis Brief)** và **Chặng 2 (Conversation Guide v1)**. Phần **Chặng 3 (Interview Records & Recordings)** và **Chặng 4 (Conversation Guide bản cuối + Practice Reflection)** sẽ được cập nhật sau khi các thành viên hoàn tất phỏng vấn thực tế.

---

## 1. Case đã chọn

- **Case**: **Case 6 — Meeting notes: Biên bản và chia việc tự động**
- **Danh sách thành viên**: Xem tại [TEAM.md](./TEAM.md)
- **Hồ sơ phỏng vấn (Chặng 3)**: Lưu trong thư mục [interview/](./interview/)

| Thành phần | Solution đã mô tả (nguyên văn đề bài) |
| :--- | :--- |
| **Trigger** | Cuộc họp kết thúc |
| **Input** | Ghi âm và bản chép lời cuộc họp |
| **AI action** | Tóm tắt, nhận ra việc và người phụ trách |
| **Output** | Biên bản và danh sách việc trong nhóm chat, kèm nhắc việc |
| **User control** | Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat |

---

## 2. Problem Hypothesis Brief (Chặng 1)

### 2.1. Solution — Gỡ solution khỏi hình thức cụ thể

- **Solution directive nguyên văn**: Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để: (1) Viết biên bản tóm tắt các ý chính và quyết định; (2) Nhận ra ai nhận việc gì, hạn khi nào; (3) Gửi biên bản và danh sách việc vào nhóm chat; (4) Nhắc từng người trước hạn. Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat.
- **Capability trung tính**: Chuyển các nội dung đã trao đổi bằng lời trong buổi họp thành bản ghi rõ ràng về quyết định, đầu việc, người phụ trách và thời hạn, đồng thời giúp các thành viên dễ đối chiếu và nhớ thực hiện đúng hạn.

### 2.2. Change — Chuỗi thay đổi kỳ vọng

- **Output (team tạo ra)**: Bản tóm tắt quyết định, danh sách đầu việc gắn người/hạn trong nhóm chat và tin nhắn nhắc trước hạn.
- **Outcome (team chỉ ảnh hưởng gián tiếp)**: Giảm tình trạng sót việc, làm lệch yêu cầu và trễ tiến độ sau các cuộc họp nhóm.
- **Chuỗi thay đổi**:
  `Solution (Output)` → **Thành viên đọc, đối chiếu và sửa/xác nhận lại đầu việc ngay sau họp** → **Cả nhóm thống nhất cùng một cam kết và chủ động làm việc khi được nhắc trước hạn (giảm tự ghi chép & nhắn giục thủ công)** → **Outcome: Giảm sót việc, lệch việc và trễ hạn sau họp nhóm**.

**Các thay đổi kỳ vọng:**

1. **Cách tiếp nhận & chốt việc sau họp**: Thay vì tự nhớ hoặc lục ghi chú rời rạc, các thành viên xem cùng một danh sách việc đã tổng hợp và sửa ngay nếu có điểm sai/chưa rõ.
2. **Hành vi theo dõi & thực thi**: Thành viên chủ động tra cứu và làm việc theo nhắc hạn thay vì đợi sát deadline mới nhớ; người theo dõi giảm công tự rà và nhắn riêng giục từng người.
3. **Trạng thái kết quả (Outcome)**: Tỷ lệ đầu việc sau họp bị bỏ sót, hiểu sai yêu cầu hoặc nộp trễ giảm xuống.

### 2.3. Actor — Các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **1. Người điều phối / theo dõi việc (Nhóm trưởng / PM)** | Chủ trì họp, chốt đầu việc, sau họp rà soát và nhắn hỏi tiến độ từng người | Tốn công tổng hợp biên bản & đi nhắc riêng từng người; chịu hậu quả trực tiếp nếu sót/trễ việc (phải gánh việc phút chót hoặc chịu trách nhiệm chung) | Có bản phân công minh bạch, giảm công ghi chép và bớt áp lực phải tự đi giục từng người |
| **2. Thành viên nhận việc** | Dự họp, nhận việc bằng miệng, làm song song nhiều môn/dự án khác | Quên chi tiết yêu cầu hoặc quên hạn chót; ngại hỏi lại nhóm vì sợ bị đánh giá thiếu tập trung | Tra nhanh phần việc & hạn của bản thân mà không phải hỏi lại hay lục tin nhắn cũ |
| **3. Người ghi biên bản (nếu phân riêng)** | Vừa nghe thảo luận vừa tốc ký nội dung và đầu việc | Quá tải nhận thức (khó vừa ghi vừa góp ý), dễ ghi thiếu quyết định hoặc nhầm người nhận | Giải phóng khỏi việc tốc ký thủ công trong buổi họp |
| **4. Thành viên vắng / vào muộn** | Không dự trọn cuộc họp, phải kéo lại tin nhắn hoặc hỏi người khác tóm tắt | Lệch thông tin về quyết định mới hoặc không biết mình bị gán việc | Nắm nhanh bối cảnh & đầu việc liên quan mà không làm phiền người khác kể lại |

- **Actor nhóm chọn để điều tra trước**: **Actor 1 — Người điều phối / người phải theo dõi ai làm việc gì sau buổi họp nhóm**.
- **Vì sao chọn nhánh này thay vì actor khác**: Khớp trực tiếp với tiêu chí đối tượng của Case 6 (*đã họp nhóm, rồi sau đó phải theo dõi ai làm việc gì*), dễ tuyển đúng người có trải nghiệm thật trong lớp, và đây là nhóm trực tiếp thực hiện hành vi theo dõi lẫn gánh hậu quả rõ nhất khi đầu việc bị sót hoặc trễ hạn.

### 2.4. Situation & Job

- **Tình huống bắt đầu**: Một cuộc họp nhóm online (học hoặc làm việc) có bàn luận và phát sinh đầu việc vừa kết thúc, kéo dài sang các ngày tiếp theo trước mốc kiểm tra / hạn nộp.
- **User muốn hoàn thành việc gì**: Chốt lại chính xác những quyết định và phân công (*ai – làm gì – hạn khi nào*), đồng thời nắm được các đầu việc có chạy đúng tiến độ và đúng yêu cầu không.
- **Hiện tại họ làm như thế nào**: Trong hoặc ngay sau cuộc họp, tự tổng hợp lại nội dung rồi **gửi tin nhắn phân việc vào nhóm chat và ghim lại**, hoặc **cập nhật file Google Docs phân việc rồi gửi link vào nhóm và ghim lại**; đến gần hạn thì mở lại tin ghim/Docs để đối chiếu và tự nhắn hỏi tiến độ từng thành viên.
- **Điểm bắt đầu gặp vướng mắc**:
  1. Phải tự bỏ công nghe, tóm tắt và gõ lại nội dung họp vào tin nhắn/Docs (dễ thiếu chi tiết đã thống nhất hoặc ngại cập nhật lại mỗi khi họp thêm buổi mới).
  2. Dù đã ghim sẵn tin nhắn/link Docs, đó vẫn là **bản ghi tĩnh** — không biết mọi người có chủ động mở lại xem không và không có cơ chế nhắc trước hạn, nên tới gần hạn người theo dõi vẫn phải tự nhớ để rà lại và nhắn giục từng người (hoặc sát hạn mới phát hiện có việc bị quên/làm lệch).

**Mô tả Situation & Job:**

> Khi một cuộc họp nhóm online có phát sinh đầu việc vừa kết thúc (và trong những ngày sau đó trước hạn nộp), **người phụ trách theo dõi việc của nhóm** đang cố **chốt rõ quyết định, phân công và nắm bắt tiến độ thực hiện của từng thành viên** bằng cách **tự tổng hợp sau họp, gửi tin nhắn phân việc (hoặc link Google Docs phân việc) vào nhóm chat rồi ghim lại, sau đó tự rà và nhắn hỏi tiến độ khi gần hạn**.

**JTBD Hypothesis:**

> Khi cuộc họp nhóm online kết thúc với nhiều ý đã bàn và đầu việc phát sinh, tôi muốn **nhanh chóng có bản chốt rõ ai làm việc gì, hạn khi nào và giữ được sự bám sát tiến độ sau đó**, để có thể **đảm bảo nhóm hoàn thành đúng yêu cầu, đúng hạn mà không phải tự tổng hợp thủ công và tự đi nhắc từng người**.

### 2.5. Pain — Hai cách giải thích cạnh tranh

- **Pain Hypothesis A (Nhánh Ma sát tổng hợp & Bản ghi tĩnh thụ động)**:
  > Khi một cuộc họp nhóm online có phát sinh đầu việc kết thúc và bước vào giai đoạn triển khai, **người phụ trách theo dõi việc của nhóm** gặp khó khăn trong việc **chốt đầy đủ phân công và đảm bảo các đầu việc chạy đúng hạn** vì **việc tự ghi chép, tóm tắt và cập nhật lại tin nhắn/Google Docs sau mỗi buổi họp tốn công và dễ sót chi tiết nhỏ, đồng thời tin ghim/Docs là bản ghi tĩnh (không chủ động nhắc trước hạn và không cho thấy trạng thái đã xem/đã làm)**, dẫn đến **người theo dõi vẫn phải tự nhớ để rà lại, nhắn hỏi từng người nhiều lần, hoặc sát deadline mới phát hiện có việc bị quên/làm lệch yêu cầu**.

- **Pain Hypothesis B — Cách giải thích cạnh tranh (Nhánh Cam kết & Trì hoãn của con người)**:
  > Khi một cuộc họp nhóm online có phát sinh đầu việc kết thúc và bước vào giai đoạn triển khai, **người phụ trách theo dõi việc của nhóm** gặp khó khăn trong việc **đảm bảo các đầu việc được hoàn thành đúng hạn** vì **dù tin nhắn/Google Docs phân việc đã được ghim rõ ràng, ngay trong buổi họp các thành viên chốt trách nhiệm mơ hồ do cả nể hoặc đặt ưu tiên thấp cho việc nhóm nên chủ động trì hoãn, ít mở xem lại tin ghim/tin nhắc**, dẫn đến **người theo dõi vẫn phải nhắn giục trực tiếp nhiều lần gây căng thẳng trong nhóm, hoặc phải gánh/làm thay phút chót để kịp hạn**.

- **Giả thuyết nhóm chọn để điều tra trước**: **Pain Hypothesis A** (đồng thời cài câu hỏi kiểm chứng trực diện với **Pain Hypothesis B** ở Chặng 2).
- **Lý do chọn**: Pain A là giả định cốt lõi mà solution directive Case 6 đang đặt cược; kiểm tra Pain A đối đầu với Pain B giúp làm rõ rào cản thật sự nằm ở khâu ghi nhận/nhắc việc hay nằm ở cam kết/trì hoãn của con người.

### 2.6. Evidence Map

| Cần kiểm tra | Evidence làm nhóm tin hơn (ủng hộ Pain A) | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| :--- | :--- | :--- |
| **Situation có thật** | Kể rõ được 1 buổi họp nhóm online trong 14 ngày gần nhất có nhiều đầu việc phát sinh, sau đó phải chốt phân công và theo dõi tiến độ | Cuộc họp chỉ điểm danh/trao đổi ngắn; việc đã chia cố định từ đầu, hoặc người đó không phải theo dõi ai làm gì |
| **Pain có ý nghĩa** | Từng thực sự tốn công soạn/cập nhật tin ghim hoặc Docs (ghi thiếu chi tiết khi họp nhanh) và bản ghim tĩnh khiến phải tự rà/nhắc lại vì có người quên hạn hoặc hiểu lệch ý | Thấy tự gõ vài dòng ghim tin/Docs rất nhẹ, không đáng ngại; hoặc vẫn sót/trễ dù tin ghim/Docs đã ghi cực kỳ rõ do thành viên chủ động trì hoãn (nghiêng về Pain B) |
| **Workaround tồn tại** | Đang phải làm nhiều bước chắp vá: vừa họp vừa tốc ký, gom lại gửi ghim tin/link Docs, tự đặt note/lịch riêng để nhớ ngày nhắn hỏi riêng từng thành viên | Không tốn công ghi chép/nhắc lại, hoặc đã dùng sẵn Trello/Jira/Notion/Zalo Task có nhắc hạn và thấy vận hành ổn |
| **Consequence tồn tại** | Có hậu quả thực tế đã xảy ra: sát hạn mới phát hiện thiếu/lệch phần việc phải làm lại hoặc gánh thay phút chót, nộp trễ/mất điểm, hoặc phải họp lại để chốt lại | Chỉ bất tiện nhỏ, chưa từng gây trễ hạn hay ảnh hưởng chất lượng công việc (có thể sống chung được) |
| **Pattern có lặp** | Tình huống tốn công tổng hợp và phải tự đi rà/nhắc sau khi đã ghim tin/Docs lặp lại qua nhiều buổi họp hoặc nhiều môn/dự án gần đây | Chỉ xảy ra 1 lần cá biệt (ví dụ buổi họp quá đông hoặc nhóm mới ghép buổi đầu chưa quen cách làm) |

### 2.7. Chốt Problem Hypothesis & Solution Parking Lot

- **Problem Hypothesis nhóm mang sang Chặng 2**:
  > Khi một cuộc họp nhóm online có phát sinh đầu việc kết thúc và bước vào giai đoạn triển khai, người phụ trách theo dõi việc của nhóm gặp khó khăn trong việc chốt đầy đủ phân công và đảm bảo các đầu việc chạy đúng hạn vì việc tự ghi chép – cập nhật tin nhắn/Google Docs sau mỗi buổi họp tốn công và dễ sót chi tiết nhỏ, đồng thời tin ghim/Docs là bản ghi tĩnh (không tự nhắc trước hạn và không thể hiện trạng thái thực hiện), dẫn đến phải tự nhớ rà lại, nhắn hỏi từng người nhiều lần, hoặc sát hạn mới phát hiện có việc bị quên/làm lệch yêu cầu.
- **Điều gì phải đúng để giả thuyết đứng vững**:
  1. Tình huống họp online có phát sinh đầu việc và cần theo dõi diễn ra thường xuyên.
  2. Công sức tự tổng hợp/cập nhật tin ghim hoặc Docs cùng tính thụ động của bản ghi tĩnh thực sự tạo ma sát lớn và kéo theo hậu quả thật.
  3. Rào cản chính nằm ở việc ghi nhận thiếu / bản ghi tĩnh không nhắc (Pain A), chứ không chủ yếu do thành viên cố tình trì hoãn dù đã nắm rõ việc (Pain B).
- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết**:
  1. User thấy tự tóm tắt vài dòng rồi ghim tin nhắn/Docs đủ nhanh, không tốn công và không có hậu quả rõ rệt.
  2. Bằng chứng cho thấy thành viên đã đọc rõ bản ghim, nhớ hạn, nhưng vẫn trì hoãn hoặc cả nể không nhận trách nhiệm → bác bỏ Pain A, chuyển hướng sang Pain B.
  3. Nhóm ngại quyền riêng tư khi ghi âm buổi họp, nên giải pháp vào cuộc họp ghi âm không khả thi dù có pain.

**Solution Parking Lot (5 hướng — gồm 2 hướng không dùng AI):**

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :---: | :--- | :--- |
| 1 | **Khung chốt 3 phút cuối buổi họp trên Google Docs/Sheet có cột Trạng thái**: chia sẻ màn hình để từng thành viên tự điền việc + hạn của mình trước khi rời cuộc gọi rồi ghim link | Không sử dụng AI |
| 2 | **Dùng tính năng Giao việc & Nhắc hẹn tích hợp sẵn trong app chat / lịch** (Zalo Giao việc, Google Calendar, Slack Reminder) thay cho tin nhắn văn bản tĩnh | Không sử dụng AI |
| 3 | **Bot AI vào cuộc họp ghi âm, tóm tắt biên bản, trích xuất đầu việc và gửi nhắc hạn vào nhóm chat** *(solution directive gốc)* | Có sử dụng AI |
| 4 | **AI trích xuất danh sách việc & lịch nhắc từ ghi chú nháp / file Google Docs sẵn có** (không cần bot tham gia ghi âm cuộc họp) | Có sử dụng AI |
| 5 | **AI cảnh báo thỏa thuận mơ hồ ngay trong buổi họp** (nhắc nhóm chốt rõ tên người và ngày cụ thể trước khi chuyển chủ đề) | Có sử dụng AI |

---

## 3. Conversation Guide

> [!IMPORTANT]
> **Phiên bản hiện tại: v1 (sau Chặng 2 — trước phỏng vấn)**. Sau khi hoàn tất Chặng 3, nhóm sẽ cập nhật mục này thành **Phiên bản cuối** và ghi rõ các điểm đã chỉnh sửa ở Chặng 4.

### 3.1. Big 3 — Ba điều quan trọng nhất cần học

| STT | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :---: | :--- | :--- | :--- |
| 1 | **Cách ghi nhận & theo dõi thực tế (Workaround & Ma sát)**: Sau buổi họp nhóm gần nhất, họ chốt việc và theo sát tiến độ bằng cách nào, bước nào tốn công hoặc dễ vướng nhất? | Trình tự hành vi thật từ lúc tắt họp tới sát hạn; workaround đang dùng (nhắn ghim, Docs, note riêng, nhắn hỏi từng người) và công sức bỏ ra | Chỉ mất 1–2 phút gõ vài dòng/ghim link và thấy nhẹ nhàng, không gặp vướng mắc nào ở khâu tổng hợp hay theo dõi |
| 2 | **Hậu quả thực tế & tần suất lặp (Consequence & Pattern)**: Trục trặc theo dõi sau họp đã từng gây hậu quả thật nào chưa, và có lặp lại ở nhiều buổi họp/dự án không? | Một tình huống cụ thể đã xảy ra kèm chi phí/hậu quả rõ (phải gánh việc phút chót, làm lại vì lệch ý, nộp trễ, họp lại) và mức độ lặp lại | Chưa từng gây hậu quả đáng kể (chỉ bất tiện nhỏ, sống chung được) hoặc chỉ là 1 sự cố cá biệt |
| 3 | **Câu hỏi "đáng sợ" — Đối đầu Pain A vs. Pain B**: Khi xảy ra sót/trễ việc hoặc phải đi giục từng người, gốc rễ là do ghi thiếu / bản ghim tĩnh dễ bị quên (Pain A), hay do đã ghi rất rõ nhưng thành viên vẫn trì hoãn / cả nể không chốt cứng (Pain B)? | Chi tiết sự cố thật: lúc đó danh sách việc đã ghi rõ tên + hạn chưa? Thành viên có đọc không? Vì sao việc vẫn trễ/sót? | Phần lớn sự cố xảy ra dù danh sách việc & hạn đã ghi rõ và đã ghim (nguyên nhân nằm ở ưu tiên/trì hoãn/cả nể — Pain B) → bác bỏ Pain A và đổi hướng |

### 3.2. Kịch bản phỏng vấn (Conversation Guide v1)

- **Tiêu chí tuyển người**: Chúng tôi cần nói chuyện với người đã **họp nhóm online (học hoặc làm việc) rồi sau đó phải theo dõi ai làm việc gì** trong vòng **14** ngày gần đây.
- **Recruitment check** *(chỉ để sàng lọc, không tính là evidence chính)*:
  > *"Trong 14 ngày gần đây, bạn có tham gia buổi họp nhóm online nào mà sau cuộc họp bạn phải theo dõi xem ai làm việc gì và tiến độ tới đâu không?"*
- **Lời mở đầu**:
  > *"Chào bạn, cảm ơn bạn đã dành 15 phút trò chuyện. Mình đang tìm hiểu cách mọi người phối hợp và theo dõi đầu việc sau các buổi họp nhóm thực tế — không có câu trả lời đúng hay sai, bạn cứ kể tự nhiên đúng những gì đã xảy ra là giúp ích nhất. Trước khi bắt đầu, mình xin phép ghi âm cuộc trò chuyện này chỉ để xem lại ghi chú phục vụ bài học và không chia sẻ công khai, bạn thấy ổn chứ?"*
- **Story opener**:
  > *"Kể mình nghe về lần gần nhất bạn họp nhóm online xong rồi phải theo dõi ai làm việc gì đi — hôm đó nhóm bạn họp về chuyện gì và buổi họp diễn ra như thế nào?"*

**Big 3 Questions:**

| STT | Điều cần học | Câu hỏi sẽ dùng |
| :---: | :--- | :--- |
| 1 | Cách ghi nhận & theo dõi thực tế (Workaround & Ma sát) | *"Từ lúc buổi họp đó vừa kết thúc cho tới những ngày sau đó, bạn đã làm cụ thể những bước gì để chốt lại ai làm việc gì và theo dõi xem mọi người làm tới đâu? Trong các bước đó, chỗ nào làm bạn thấy mất công hoặc vướng nhất?"* |
| 2 | Hậu quả thực tế & tần suất lặp (Consequence & Pattern) | *"Trong lần họp đó — hoặc một lần họp nhóm gần đây nhất có trục trặc — đã có lúc nào đầu việc bị sót, làm lệch ý hoặc sát hạn mới phát hiện ra chưa? Lúc đó chuyện gì xảy ra tiếp theo và gây ảnh hưởng gì cho bạn hoặc cả nhóm?"* |
| 3 | Câu hỏi "đáng sợ": Pain A vs. Pain B | *"Quay lại đúng lần trục trặc (hoặc lần bạn phải nhắn hỏi/nhắc lại mọi người) đó, trước đó danh sách việc, tên người phụ trách và hạn chót đã được nhóm ghi lại rõ ràng ở đâu chưa? Khi trao đổi lại với nhau thì lý do thực sự khiến việc bị chậm hoặc bị sót là gì?"* |

**Probe bank (chỉ dùng khi cần đào sâu câu chuyện):**

- *"Lúc đó chuyện gì xảy ra tiếp theo?"*
- *"Cụ thể lúc ấy bạn đã làm gì?"*
- *"Vì sao bạn chọn cách làm đó?"*
- *"Phần nào làm bạn thấy khó/mất thời gian nhất?"*
- *"Bạn đã từng thử cách nào khác chưa? Kết quả ra sao?"*
- *"Việc đó kéo theo hậu quả gì cho bạn hoặc nhóm?"*
- *"Lần gần nhất trước đó chuyện tương tự xảy ra là khi nào?"*

**Ba phản xạ khi data bắt đầu lệch:**

| User đưa ra | Phản xạ | Cách quay lại evidence |
| :--- | :--- | :--- |
| Lời khen / nhận xét xã giao | **Deflect** | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Câu chung chung hoặc lời hứa tương lai | **Anchor** | *"Lần gần nhất chuyện đó xảy ra là khi nào? Kể mình nghe đúng hôm đó nhé."* |
| Ý tưởng hoặc feature request | **Dig** | *"Điều đó giúp bạn giải quyết cụ thể bước nào? Hiện tại bạn đang xử lý ra sao?"* |

### 3.3. Tự rà soát 7 tiêu chí (Checkpoint 2)

- [x] Không có câu nào làm lộ solution directive (AI, bot, ghi âm cuộc họp, tóm tắt/nhắc việc tự động).
- [x] Không có câu nào hỏi ý kiến hoặc dự đoán tương lai.
- [x] Story opener đã neo trực tiếp vào *"lần gần nhất"*.
- [x] Ba câu hỏi chính nối trực tiếp 1–1 với Big 3.
- [x] Có câu hỏi *"đáng sợ"* (Câu 3) có thể làm giả thuyết Pain A yếu đi / chuyển sang Pain B.
- [ ] Xác nhận interviewee đạt tiêu chí tuyển 14 ngày trước khi phỏng vấn (Chặng 3).
- [ ] Phân công đủ 3 người ngoài nhóm và lưu tên + liên lạc phục vụ thử prototype ngày 19 (Chặng 3).

---

## 4. Practice Reflection (Chặng 4 — Chờ cập nhật sau phỏng vấn)

### Đoàn Anh Hùng — 2A202603880

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** *(Tự điền sau khi nghe lại bản ghi)*
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** *(Tự điền sau khi nghe lại bản ghi)*
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** *(Tự điền sau khi nhóm họp Chặng 4)*

### Nguyễn Quang Hiệp — 2A202603509

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** *(Tự điền sau khi nghe lại bản ghi)*
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** *(Tự điền sau khi nghe lại bản ghi)*
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** *(Tự điền sau khi nhóm họp Chặng 4)*

### Nguyễn Hoàng Anh — 2A202603385

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   - Câu hỏi bám theo trình tự hành động sau cuộc họp (*"Từ lúc mà buổi họp đó kết thúc cho tới những ngày tiếp theo ấy thì là những cái việc mà bạn đã làm để kiểm tra và cũng như theo dõi tiến độ của từng thành viên khi bạn chia việc xong?"*, `01:18`) đã giúp `P03` kể rõ quy trình thực tế nhóm đang duy trì trong *Build Phase*: họp *Daily Standup* 15 phút mỗi ngày (mọi người gửi việc đã làm và cần làm) kết hợp 3 buổi *Meeting* vào Thứ Ba, Thứ Năm và Thứ Bảy hàng tuần (`01:25–02:00`).
   - Tiếp đó, câu hỏi mở đào sâu nguyên nhân ở cuối buổi (*"Tập trung vào cái lần sai sót đấy thì khi mà cả nhóm trao đổi lại với nhau thì rốt cuộc mọi người nhận ra là cái nguyên nhân chính của việc sai sót đó là gì?"*, `02:40`) đã giúp `P03` tự bóc tách nguyên nhân gốc rễ từ phía trưởng nhóm: mô tả đầu việc chưa làm rõ từng người làm gì, phụ trách phần nào và dùng công cụ gì (`02:48–03:15`).

2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - **Hỏi chuẩn câu sàng lọc (Recruitment check)**: Mở đầu mình hỏi chệch thành *"trong một tuần gần đây"* thay vì **14 ngày** và bỏ sót cụm từ **"họp nhóm online"**, khiến câu chuyện chia việc bị lùi về đầu *Build Phase* (3–4 tuần trước) và chưa xác nhận rõ hình thức họp ngay trên bản ghi.
   - **Dùng Story opener và phản xạ Anchor vào đúng 1 sự kiện**: Mình bỏ qua *Story opener* mà hỏi thẳng câu khái quát (*"Thường thì bạn sẽ gặp khó khăn gì..."*); đến khi `P03` xác nhận *"Em nghĩ là có rồi"* về lần gặp sai sót (`02:30`), mình chuyển ngay sang hỏi nguyên nhân chung thay vì dùng *Probe bank* để neo vào **1 lần sai sót cụ thể** (hôm đó ai làm sai phần nào, phát hiện lúc nào và tốn bao nhiêu công sửa lại).
   - **Tránh câu hỏi ghép dài và không bỏ sót ý kiểm tra công cụ ghi nhận**: Ở Câu 1, việc gộp liền hai vế (*đã làm những bước gì* + *phần nào tốn công/khổ nhất*) khiến `P03` quên mất vế sau và phải hỏi lại *"Cái câu sau là, em hỏi là cái gì?"* (`02:00`); ở Câu 3, mình quên hỏi vế đầu (*"trước đó danh sách việc, tên người phụ trách và hạn chót đã được nhóm ghi lại rõ ràng ở đâu chưa?"*) nên bị thiếu dữ kiện nhóm lưu bản phân việc trên công cụ nào.

3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** *(Bản nháp đề xuất từ lượt phỏng vấn `P03` — sẽ chốt đồng bộ cùng cả nhóm lên Mục 3 ở Chặng 4)*
   - **Tách Câu hỏi 1 (Big 3) thành 2 nhịp hỏi ngắn và hỏi rõ công cụ/thời điểm ghi việc**: Tránh câu hỏi ghép hai vế làm người nghe quên ý như ở `02:00`, đồng thời hỏi rõ bản phân công được ghi ở đâu (ghim chat, Docs, bảng task hay giao miệng) và lập từ trước, trong hay sau buổi họp.
   - **Cài sẵn câu nhắc Anchor ngay tại Câu hỏi 2**: Bổ sung câu đào sâu bắt buộc khi user trả lời chung chung hoặc chỉ xác nhận ngắn (*"Kể giúp mình đúng 1 lần gần nhất chuyện đó xảy ra: hôm đó là đầu việc gì và nhóm đã xử lý tiếp ra sao?"*) để lấy được hậu quả/chi phí thực tế thay vì nhận định khái quát.
   - **Mở rộng Câu hỏi 3 ("Câu hỏi đáng sợ") để kiểm tra thêm độ rõ của đặc tả đầu việc**: Thực tế ở `P03`, nhóm họp và báo cáo hàng ngày nhưng vẫn làm sai/thiếu do **mô tả công việc đầu vào (làm gì, phụ trách gì, dùng công cụ gì) chưa rõ**, nên Câu 3 cần kiểm tra cả *mức độ chi tiết của mô tả đầu việc lúc giao* bên cạnh việc đối chiếu quên hạn (`Pain A`) với trì hoãn (`Pain B`).

---

## 5. AI Support Log

- **Thành viên sử dụng**: Đoàn Anh Hùng (`2A202603880`), Nguyễn Quang Hiệp (`2A202603509`), Nguyễn Hoàng Anh (`2A202603385`).
- **AI đã giúp gì**:
  - Thảo luận từng mục để diễn đạt lại khung Chặng 1 (`Solution → Change → Actor → Situation & Job → Pain → Evidence`) và rà soát câu hỏi dẫn dắt theo *The Mom Test* ở Chặng 2.
  - Nghe lại tệp ghi âm thật của lượt phỏng vấn `2A202603880` (`03:07`) để bóc tách trích dẫn nguyên văn (*exact quotes*) kèm mốc thời gian, sắp xếp vào bảng *Interview Record* (`interview/2A202603880-notes.md`, tách riêng *Facts* với *Diễn giải*) và chỉ ra các mốc thời gian interviewer bị dẫn dắt để tự nghe lại rút kinh nghiệm.
  - Nghe lại tệp ghi âm thật của lượt phỏng vấn `2A202603509` (`04:58`, `Hiệp pv Thắng.m4a`) để bóc tách trích dẫn nguyên văn (*exact quotes*) kèm mốc thời gian, hoàn thiện *Interview Record* (`interview/2A202603509-notes.md`, tách riêng *Facts* với *Diễn giải*), tạo `interview/2A202603509-recording-link.md` và chỉ ra các mốc chưa neo được sự kiện cụ thể / câu hỏi đóng để interviewer tự nghe lại rút kinh nghiệm cho Chặng 4.
  - Đối chiếu bản ghi và bản chép lời thật của lượt phỏng vấn `2A202603385` (`04:07`, `interview/2A202603385-transcipt.txt`) để bóc tách trích dẫn nguyên văn (*exact quotes*) kèm mốc thời gian, rà soát hoàn thiện *Interview Record* (`interview/2A202603385-notes.md`, tách riêng *Facts* với *Diễn giải*), tạo `interview/2A202603385-recording-link.md` và chỉ ra các mốc câu hỏi ghép / chưa neo được sự kiện cụ thể để rút kinh nghiệm cho Chặng 4.
  - Chuẩn hóa định dạng Markdown và đẩy tài liệu lên repo nhóm.
- **Điểm AI sai / hời hợt và cách nhóm đã tự sửa**:
  1. **Giả định hời hợt về cách làm hiện tại ở Mục 4 (Situation & Job)**: AI ban đầu tự suy đoán rằng người dùng chỉ nhắn thường vào nhóm chat nên tin nhắn phân việc bị trôi mất → Đoàn Anh Hùng bác bỏ vì không sát thực tế (thực tế thường **gửi tin nhắn phân việc rồi ghim**, hoặc **gửi link Google Docs phân việc rồi ghim**), yêu cầu viết lại đúng tình huống hiện tại và xây dựng lại **Pain A vs. Pain B** xoay quanh ma sát tự tổng hợp + tính thụ động của bản ghi tĩnh so với sự trì hoãn/cả nể của con người.
  2. **Khung thời gian tuyển interviewee quá hẹp**: Bản nháp đầu của AI giữ nguyên mốc 7 ngày → Tự điều chỉnh mở rộng thành **trong vòng 14 ngày gần đây** để khả thi hơn khi tuyển người đúng tiêu chí thực tế mà vẫn nhớ rõ chi tiết cuộc họp.
  3. **Đẩy quá nhanh cả chặng một lúc**: AI trả lời gộp toàn bộ Chặng 1 trong một lượt → Yêu cầu tách thảo luận và rà chốt lần lượt từng mục để kiểm soát logic.
  4. **Trộn lẫn suy diễn vào cột Facts ở bản nháp đầu `2A202603385-notes.md`**: Bản nháp đầu gộp cả nhận định suy diễn (*"tốn nhiều thời gian vì lịch họp dày đặc"*, *"áp lực tâm lý"*) vào bảng dữ kiện dù người tham gia thực tế nói buổi *Daily 15 phút* diễn ra *"nhanh nhanh thôi"* → Nguyễn Hoàng Anh đối chiếu lại với bản chép lời để loại bỏ chi tiết người dùng chưa nói và tách riêng bảng *Facts & Exact Quotes* khỏi mục *Diễn giải*.
- **Cam kết tuân thủ luật bài lab**: Không dùng AI để tạo dữ liệu phỏng vấn, bịa trích dẫn (quote), suy diễn chi tiết người dùng chưa nói, hay viết *Practice Reflection* thay cho việc tự nghe lại bản ghi.
