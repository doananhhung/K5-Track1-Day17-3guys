# Lab ngày 17 — Problem Framing & Problem Interview (Nhóm 3guys)

> [!NOTE]
> **Trạng thái tài liệu**: Đã hoàn thành đủ **4 chặng** và **6 phần nội dung** của nhóm **3guys** (`Case 6`), bao gồm 3 bộ hồ sơ phỏng vấn đầy đủ (`notes`, `recording-link`, `transcript`), **Insight Summary** tổng hợp từ 3/3 cuộc phỏng vấn (`P01`, `P02`, `P03`), **Reflection** cá nhân của cả 3 thành viên và **AI Support Log**.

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

## 3. Conversation Guide (Bản nhóm đã dùng để phỏng vấn)

### 3.1. Big 3 — Ba điều quan trọng nhất cần học

| STT | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :---: | :--- | :--- | :--- |
| 1 | **Cách ghi nhận & theo dõi thực tế (Workaround & Ma sát)**: Sau buổi họp nhóm gần nhất, họ chốt việc và theo sát tiến độ bằng cách nào, bước nào tốn công hoặc dễ vướng nhất? | Trình tự hành vi thật từ lúc tắt họp tới sát hạn; workaround đang dùng (nhắn ghim, Docs, note riêng, nhắn hỏi từng người) và công sức bỏ ra | Chỉ mất 1–2 phút gõ vài dòng/ghim link và thấy nhẹ nhàng, không gặp vướng mắc nào ở khâu tổng hợp hay theo dõi |
| 2 | **Hậu quả thực tế & tần suất lặp (Consequence & Pattern)**: Trục trặc theo dõi sau họp đã từng gây hậu quả thật nào chưa, và có lặp lại ở nhiều buổi họp/dự án không? | Một tình huống cụ thể đã xảy ra kèm chi phí/hậu quả rõ (phải gánh việc phút chót, làm lại vì lệch ý, nộp trễ, họp lại) và mức độ lặp lại | Chưa từng gây hậu quả đáng kể (chỉ bất tiện nhỏ, sống chung được) hoặc chỉ là 1 sự cố cá biệt |
| 3 | **Câu hỏi "đáng sợ" — Đối đầu Pain A vs. Pain B**: Khi xảy ra sót/trễ việc hoặc phải đi giục từng người, gốc rễ là do ghi thiếu / bản ghim tĩnh dễ bị quên (Pain A), hay do đã ghi rất rõ nhưng thành viên vẫn trì hoãn / cả nể không chốt cứng (Pain B)? | Chi tiết sự cố thật: lúc đó danh sách việc đã ghi rõ tên + hạn chưa? Thành viên có đọc không? Vì sao việc vẫn trễ/sót? | Phần lớn sự cố xảy ra dù danh sách việc & hạn đã ghi rõ và đã ghim (nguyên nhân nằm ở ưu tiên/trì hoãn/cả nể — Pain B) → bác bỏ Pain A và đổi hướng |

### 3.2. Kịch bản phỏng vấn đã sử dụng

- **Tiêu chí tuyển người**: Chúng tôi cần nói chuyện với người đã **họp nhóm online (học hoặc làm việc) rồi sau đó phải theo dõi ai làm việc gì** trong vòng **14** ngày gần đây.
- **Recruitment check** *(chỉ để sàng lọc, không tính là evidence chính)*:
  > *"Trong 14 ngày gần đây, bạn có tham gia buổi họp nhóm online nào mà sau cuộc họp bạn phải theo dõi xem ai làm việc gì và tiến độ tới đâu không?"*
- **Lời mở đầu**:
  > *"Chào bạn, cảm ơn bạn đã dành 15 phút trò chuyện. Mình đang tìm hiểu cách mọi người phối hợp và theo dõi đầu việc sau các buổi họp nhóm thực tế — không có câu trả lời đúng hay sai, bạn cứ kể tự nhiên đúng những gì đã xảy ra là giúp ích nhất. Trước khi bắt đầu, mình xin phép ghi âm cuộc trò chuyện này chỉ để xem lại ghi chú phục vụ bài học và không chia sẻ công khai, bạn thấy ổn chứ?"*
- **Story opener**:
  > *"Kể mình nghe về lần gần nhất bạn họp nhóm online xong rồi phải theo dõi ai làm việc gì đi — hôm đó nhóm bạn họp về chuyện gì và buổi họp diễn ra như thế nào?"*

**Big 3 Questions:**

| STT | Điều cần học | Câu hỏi đã dùng |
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
- [x] Xác nhận đủ 3 interviewee đạt tiêu chí tuyển 14 ngày (`P01`, `P02`, và `P03` có lưu ý bước sàng lọc đã ghi rõ trong `2A202603385-notes.md`).
- [x] Lưu tên & mã học viên đủ 3 người ngoài nhóm (`P01`, `P02`, `P03`) để liên hệ thử prototype ngày 19.

### 3.4. Điều chỉnh đề xuất cho fieldwork tiếp theo (rút ra sau P01, P02 & P03)

1. **Siết đúng câu `Recruitment check` và ép neo bối cảnh ở `Story opener`**: Kiểm tra đủ 2 điều kiện *họp online* và *trong 14 ngày gần đây* (tránh hỏi nhầm 1 tuần / bỏ sót yếu tố online như `P03`), hỏi rõ *môn/dự án gì, cách đây mấy hôm, mấy người* và kích hoạt ngay phản xạ **Anchor** nếu user mở đầu bằng *"Thường thì..."* (khắc phục lỗi chưa neo sự kiện cụ thể ở `P01`, `P02`, `P03`).
2. **Tách câu hỏi ghép thành câu đơn & giữ im lặng 3–5 giây**: Không ghép 2 vế dài khiến user quên vế sau (`P03: 02:00`), không liệt kê sẵn kịch bản/đáp án và không chêm câu đóng *"...đúng không?"* khi user ngập ngừng (khắc phục các mốc `P01: 01:33, 02:23, 02:51` và `P02: 02:58, 03:37, 04:32`).
3. **Bổ sung 4 câu probe mũi nhọn**: Hỏi cụ thể *tên công cụ đang dùng* (bỏ sót ở cả 3 lượt), *cách chia việc & ước lượng thời gian* (`P01`), *mốc kiểm tra tiến độ giữa chừng trước deadline* (`P02`), và *độ chi tiết của mô tả đầu việc/công cụ ngay lúc giao* (`P03`).
4. **Siết chuẩn lời mở đầu & hỏi dữ kiện ở Câu 3**: Nói đủ *trò chuyện ~15 phút* và *không chia sẻ công khai*; đổi Câu 3 sang hỏi dữ kiện quá khứ (lúc đó đầu việc & hạn đã mô tả rõ ở đâu, thành viên kể lý do cụ thể gì) thay vì hỏi quan điểm.

---

## 4. Insight Summary (Chặng 4)

> [!IMPORTANT]
> **Phạm vi dữ liệu**: Tổng hợp từ **3/3 cuộc phỏng vấn** đã hoàn thành ([2A202603880-notes.md](./interview/2A202603880-notes.md), [2A202603509-notes.md](./interview/2A202603509-notes.md), [2A202603385-notes.md](./interview/2A202603385-notes.md)). Đây là kết quả khám phá ban đầu từ 3 cuộc phỏng vấn, chưa đủ để tuyên bố giả thuyết đã kiểm chứng (*not validated*).

### 4.1. Bảng gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn / hành vi đã xảy ra) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm: ủng hộ / bác bỏ / chưa rõ |
| :--- | :--- | :--- | :--- |
| **Đoàn Anh Hùng** (`2A202603880`, phỏng vấn `P01` — Nguyễn Minh Quân) | - Tự ghi thủ công danh sách việc và gắn tên thành viên vào một công cụ theo dõi tiến độ, sau đó tự hỏi lại & đốc thúc (`00:40–00:46`, `01:10–01:36`).<br>- *"Thì cái công việc phức tạp nhất là ai làm việc gì và xác định nó làm trong khoảng bao lâu là hợp lý."* (`01:22–01:31`)<br>- *"Vì ghi thủ công nên là nhiều khi bài học trên lớp nó bận quá nên là có những thành viên là không bám sát được với cái lịch đã đề ra và bị lỡ mất cái kế hoạch ban đầu, thế là nó gây ảnh hưởng đến công việc của những người tiếp theo... khi họp với mentor thì hôm đấy đã bị phê bình rất nhiều."* (`01:56–02:21`)<br>- *"Lý do đấy chủ yếu là đấy, vì không nắm bắt được và không có một cái công cụ nào đấy để nhắc... để theo dõi sát sao được cái quá trình đấy nên là thành viên đã bị lỡ mất công việc."* (`02:44–03:00`) | Nỗi đau trọng tâm của người theo dõi không nằm ở việc tốc ký/tóm tắt nội dung nói trong buổi họp, mà nằm ở **khâu chia việc + ước lượng thời gian hợp lý** và **khó theo sát tiến độ khi thành viên bận lịch học**, gây trễ dây chuyền và bị mentor phê bình. | **Chưa rõ / Ủng hộ một phần** *(làm yếu ý "tốn công viết biên bản sau họp" của Pain A; ủng hộ phần "thiếu theo dõi/nhắc" của Pain A nhưng đồng thời có tín hiệu "bận lịch học" gần Pain B; cần lưu ý có câu đóng dẫn dắt ở `01:33`, `02:23`, `02:51`)* |
| **Nguyễn Quang Hiệp** (`2A202603509`, phỏng vấn `P02` — Đào Hồng Thắng) | - *"Thường thì trước buổi họp là mình cũng có phân công các cái task cho các thành viên trong nhóm trước. Xong đó trong buổi họp thì mình sẽ dựa vào những cái mình viết trước đó thì mình sẽ phân chia các công việc cho các thành viên."* (`01:19–01:33`)<br>- *"Thường thì mình khi mà mình phân công cho các thành viên khác làm thì sau đó mình cũng sẽ không... không có một cái gì đó để theo dõi hay là check tiến độ của thành viên, mà khi mà gần đến hạn thì mình sẽ hỏi..."* (`02:01–02:15`)<br>- *"...bởi vì mình không phân chia deadline trong... trong một cái quãng thời gian... khi mà mình gần đến deadline mình hỏi các thành viên thì thường thì các thành viên sẽ làm được khá ít, bởi vì mọi người sẽ có xu hướng là gần đến deadline mới làm."* (`02:23–02:54`)<br>- *"Thường thì các thành viên cũng sẽ có những lúc mà làm lệch theo với những cái plan mà mình đưa ra... cũng sẽ có những người sẽ chưa rõ và sẽ cần phải hỏi lại."* (`03:21–03:36`) | Danh sách việc đã được chuẩn bị sẵn từ **trước** buổi họp (không phải vướng ở viết biên bản sau họp). Trục trặc phát sinh ở **khoảng trống giữa lúc giao việc và deadline cuối**: thiếu mốc kiểm tra trung gian cộng với thói quen trì hoãn sát hạn mới làm, kèm tình trạng làm lệch plan/chưa rõ yêu cầu. | **Ủng hộ mạnh nhánh cạnh tranh (Pain B) & làm yếu một phần Pain A** *(bác bỏ giả định khó ở khâu tóm tắt sau họp; ủng hộ ý thiếu cơ chế theo dõi thường xuyên nhưng nổi rõ hành vi "gần đến deadline mới làm" của Pain B; lưu ý `P02` chưa neo vào 1 buổi họp cụ thể)* |
| **Nguyễn Hoàng Anh** (`2A202603385`, phỏng vấn `P03` — Nguyễn Ngọc Quang) | - Duy trì *Daily Standup* 15 phút hàng ngày (thành viên gửi việc đã làm & cần làm, nhận xét *"cái đấy nhanh nhanh thôi"*) kết hợp 3 buổi *Meeting* vào Thứ Ba, Thứ Năm, Thứ Bảy mỗi tuần để kiểm soát tiến độ (`01:25–02:00`).<br>- *"Trong cái buổi đầu tiên đấy thì cái phân chia công việc thì rất là khó tại vì là mình chưa xác định được đúng cái mục tiêu của bài là gì. Cái Build Phase có những cái phần gì trong đấy, có những cái feature gì trong đấy thì để phân chia công việc mà chưa rõ cái định hướng như thế thì rất là khó để chia."* (`00:55–01:18`)<br>- *"À phiền phức khó khăn nhất là tất nhiên là cái kết quả, cái chất lượng của cái tiến độ đấy. Thì mình thấy là nhóm mình cũng không, cái tiến độ cũng không đạt được đúng yêu cầu của mình lắm."* (`02:10–02:25`)<br>- *"Sai sót thì mình nghĩ là mình chưa giải thích được rõ ràng cái đầu công việc cho một vài người trong các thành viên... họ không làm đúng hoặc là không làm đủ những cái phần việc mà người ta giao cho thì một phần đó cũng là do lỗi của mình, người trưởng nhóm."* (`02:35–02:48`)<br>- *"Nguyên nhân chính là cái mô tả công việc không rõ ràng. Nếu mà mô tả công việc rõ ràng hơn mà mọi người trong nhóm đều biết mình làm việc gì, phụ trách phần gì, và dùng những cái công cụ gì thì cái việc đó sẽ làm cho cái tiến độ của dự án trôi chảy hơn."* (`02:48–03:15`) | Ngay cả khi nhóm theo dõi và nhắc tiến độ rất sát (báo cáo 15 phút hàng ngày + họp 3 buổi/tuần, không thấy tốn công tổng hợp), thành viên vẫn làm sai/làm thiếu và chất lượng không đạt kỳ vọng. Gốc rễ nằm ở **khâu định nghĩa và mô tả đầu việc ngay lúc giao** chưa làm rõ mục tiêu, phạm vi phụ trách và công cụ thực hiện. | **Làm yếu Pain A & mở ra nhánh nguyên nhân mới (độ rõ đặc tả đầu việc)** *(bác bỏ ý "thiếu nhắc việc" và "tốn công tổng hợp sau họp" của Pain A vì họp/báo cáo hàng ngày vẫn làm sai; không nghiêng về trì hoãn của Pain B mà chỉ ra lỗi đặc tả đầu việc đầu vào chưa rõ; lưu ý bước sàng lọc chưa hỏi rõ yếu tố online và buổi chia việc đầu diễn ra từ 3–4 tuần trước)* |

### 4.2. Đối chiếu với giả thuyết

1. **Tình huống, hành vi hay cách xoay xở tạm nào lặp lại ở 2 người trở lên?**
   - **3/3 người (`P01`, `P02`, `P03`)** đều ở vai trò trưởng nhóm/theo dõi tiến độ và tự phân chia công việc thủ công, nhưng **không ai coi việc tóm tắt/viết biên bản sau họp là điểm nghẽn chính**.
   - **2/3 người (`P01`, `P02`)** thiếu cơ chế kiểm tra tiến độ trung gian sau khi giao việc, chỉ tự đi hỏi lại/đốc thúc khi có trục trặc hoặc gần tới hạn (`P01: 00:40–00:46`, `P02: 02:01–02:15`).
   - **2/3 người (`P01`, `P03`)** gặp khó ngay từ **khâu chia việc đầu vào** (phân bổ ai làm gì & ước lượng thời gian hợp lý ở `P01`; chia việc khi chưa rõ mục tiêu và danh sách *features* ở `P03`).
   - **2/3 người (`P02`, `P03`)** đều gặp tình trạng **thành viên làm lệch kế hoạch / chưa rõ yêu cầu đầu việc** (`P02: 03:21–03:36`, `P03: 02:35–03:15`).
2. **Giả thuyết nào (kể cả cách giải thích cạnh tranh ở Chặng 1) có bằng chứng ủng hộ? Giả thuyết nào bị bác bỏ, hoặc không ai nhắc tới?**
   - **Không ai nhắc tới / bị làm yếu**: Phần giả định của **Pain A** cho rằng *việc tự ghi chép và tóm tắt biên bản sau buổi họp tốn công, dễ bỏ sót nội dung bàn luận* — cả **3/3 người** đều không nêu đây là nỗi đau chính (`P02` soạn sẵn task từ trước cuộc họp; `P03` duy trì *Daily Standup* 15 phút mỗi ngày thấy *"nhanh nhanh thôi"*).
   - **Ủng hộ một phần nhưng có phản chứng**: Ý *thiếu cơ chế theo dõi/nhắc thường xuyên* của **Pain A** xuất hiện ở `P01` (`02:44–03:00`) và `P02` (`02:01–02:15`, `04:17–04:31`), nhưng lại gặp phản chứng rõ ở `P03` (họp *Daily Standup* 15 phút hàng ngày + 3 buổi/tuần mà tiến độ và chất lượng vẫn không đạt yêu cầu).
   - **Ủng hộ một phần ở nhánh cạnh tranh (Pain B)**: Yếu tố *xung đột lịch học và thói quen sát deadline mới làm* xuất hiện tự phát ở `P01` (*"bài học trên lớp nó bận quá"*) và `P02` (*"mọi người sẽ có xu hướng là gần đến deadline mới làm"*), nhưng không phải nguyên nhân chính ở `P03`.
3. **Có điều gì bất ngờ, nằm ngoài giả thuyết ban đầu của nhóm không?**
   - Lộ ra một **nhánh nguyên nhân gốc nằm ngoài cả Pain A và Pain B**: **độ rõ của đặc tả và phân rã đầu việc ngay từ lúc giao**. `P01` nêu khâu phức tạp nhất là *phân bổ ai làm gì và ước lượng bao lâu hợp lý* (`01:22–01:31`); `P02` ghi nhận có người *làm lệch plan / chưa rõ yêu cầu phải hỏi lại* (`03:21–03:36`); và `P03` khẳng định trực tiếp *"Nguyên nhân chính là cái mô tả công việc không rõ ràng"* (`02:48–03:15`) khiến ngay cả khi theo dõi hàng ngày kết quả vẫn chưa đạt.
4. **Điều gì vẫn chỉ là giả định, cần hỏi thêm hoặc thử ở ngày 19?**
   - Chưa biết chính xác tên công cụ cả 3 nhóm đang dùng để lưu phân công/tiến độ; chưa phỏng vấn trực tiếp **thành viên nhận việc (Actor 2)** để kiểm chứng vì sao họ làm lệch hoặc để sát hạn mới làm (quên hạn, bận lịch học hay ngại hỏi lại khi mô tả việc chưa rõ); chưa rõ mức độ chấp nhận quyền riêng tư nếu đưa công cụ ghi âm vào cuộc họp nhóm.

### 4.3. Insight Summary của nhóm

- **Insight 1**: Điểm vướng lớn nhất của người điều phối không nằm ở việc tóm tắt biên bản sau họp, mà nằm ở **khâu phân rã, ước lượng thời gian và mô tả rõ đầu việc ngay từ lúc giao** — bằng chứng: *"cái công việc phức tạp nhất là ai làm việc gì và xác định nó làm trong khoảng bao lâu là hợp lý"* (`P01`, `01:22–01:31`), *"cái phân chia công việc thì rất là khó tại vì là mình chưa xác định được đúng cái mục tiêu của bài là gì"* (`P03`, `00:55–01:18`) và *"Nguyên nhân chính là cái mô tả công việc không rõ ràng"* (`P03`, `02:48–03:15`).
- **Insight 2**: **Thiếu mốc kiểm tra trung gian trước deadline cuối** cộng hưởng với **lịch học bận và thói quen sát hạn mới làm** khiến nhóm trưởng chỉ phát hiện trễ khi đã sát giờ nộp — bằng chứng: *"mình không theo dõi mọi người thường xuyên cho nên là khi mà mình gần đến deadline mình hỏi các thành viên thì thường thì các thành viên sẽ làm được khá ít, bởi vì mọi người sẽ có xu hướng là gần đến deadline mới làm"* (`P02`, `02:23–02:54`) và *"bài học trên lớp nó bận quá nên là có những thành viên là không bám sát được với cái lịch đã đề ra"* (`P01`, `01:56–02:06`).
- **Insight 3**: **Tăng tần suất họp hoặc nhắc tiến độ không đủ giải quyết gốc rễ nếu đặc tả đầu việc đầu vào còn mơ hồ**, và hậu quả sai/trễ đều dồn áp lực trực tiếp lên người điều phối lẫn chất lượng chung — bằng chứng: `P03` duy trì *Daily Standup* 15 phút mỗi ngày cùng 3 buổi họp/tuần nhưng *"cái tiến độ cũng không đạt được đúng yêu cầu của mình lắm"* vì *"chưa giải thích được rõ ràng cái đầu công việc"* (`01:25–02:48`), còn ở `P01` và `P02` nhóm bị mentor phê bình (`P01`, `02:19–02:21`) hoặc nhóm trưởng *"phải tự làm nốt những cái phần đấy"* (`P02`, `03:50–03:54`).
- **Giả thuyết của nhóm**: **Bị làm yếu / cần điều chỉnh trọng tâm giả thuyết (chưa đủ bằng chứng để giữ nguyên Pain A ban đầu, không kết luận *validated*)** — cả 3/3 phỏng vấn đều không ủng hộ giả định *tốn công ghi biên bản sau họp*; vế *thiếu theo dõi/nhắc* chỉ xuất hiện ở 2/3 người và có phản chứng ở `P03`, trong khi dữ liệu mở ra hướng bài toán mới cần kiểm chứng tiếp ở Ngày 18–19 về **làm rõ mô tả/phân rã đầu việc ngay khi giao kết hợp mốc kiểm tra giữa kỳ**.
- **Ẩn số còn lại**: (1) Góc nhìn của **thành viên nhận việc (Actor 2)**: khi mô tả đầu việc chưa rõ hoặc trùng lịch học bận, vì sao họ ít chủ động báo sớm hay hỏi lại; (2) Công cụ/kênh thực tế các nhóm đang dùng để lưu phân công và mức độ e ngại riêng tư khi ghi âm cuộc họp; (3) Khi thử prototype Ngày 19, việc tập trung làm rõ *mô tả đầu việc + tiêu chí hoàn thành + mốc check giữa kỳ* có giúp giảm tình trạng làm lệch/trễ tốt hơn chỉ tự tóm tắt biên bản hay không.

---

## 5. Reflection (Chặng 4)

### Đoàn Anh Hùng — 2A202603880

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - *Điểm trái giả thuyết về khâu khó nhất*: Mình nhận thấy các trưởng nhóm thật sự không gặp khó khăn trong việc ghi chép các đầu việc lớn cần hoàn thành, mà gặp khó khăn khi chia nhỏ và phân chia công việc cho các thành viên.
   - *Về lý do trễ hạn*: Bài học trên lớp bận quá nên hoàn toàn có thể quên được chứ không hẳn là không có đủ thời gian để làm deadline đã giao; cần một cơ chế nhắc deadline liên tục (không chỉ một lần) và chọn thời điểm nhắc phù hợp.
   - *Về hậu quả thực tế*: Nhóm trưởng là người đứng mũi chịu sào, rất áp lực khi không hoàn thành được đúng tiến độ mà mentor hoặc sếp đã đề ra.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi giúp người dùng kể tình huống cụ thể*: *"Trong lần họp đó — hoặc một lần họp nhóm gần đây nhất có trục trặc — đã có lúc nào đầu việc bị sót, làm lệch ý hoặc sát hạn mới phát hiện ra chưa? Lúc đó chuyện gì xảy ra tiếp theo và gây ảnh hưởng gì cho bạn hoặc cả nhóm?"*
   - *Chỗ đã dẫn dắt hoặc bỏ lỡ tín hiệu*: (1) Đặt các câu hỏi đóng / xen lời dẫn dắt ở `01:33` (*"ghi thủ công đúng không?"*), `02:23` (*"không kiểm soát được cái hạn của mọi người đúng không?"*) và chêm lời ở `02:51` (*"nhắc nhở từng thành viên đúng không?"*) khi người dùng đang ngập ngừng; (2) Bỏ lỡ cơ hội đào sâu bằng *Probe bank* ở `00:48` và `01:11` (chưa hỏi rõ tên dự án, số lượng thành viên và tên công cụ theo dõi tiến độ cụ thể nhóm đang dùng); (3) Ở lời mở đầu (`00:05–00:15`) nói nhầm thành *"tầm 5 phút khảo sát"* và quên nêu rõ bản ghi không chia sẻ công khai, tổng thời lượng còn ngắn (`03:07`).
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai*: Phỏng vấn thêm **thành viên nhận việc trong nhóm (Actor 2)** thay vì chỉ hỏi trưởng nhóm.
   - *Hỏi gì*: Thay vì hỏi câu giả định (*"nếu bài trên trường bận quá..."*) hay câu hỏi đóng, sẽ neo vào quá khứ cụ thể theo *The Mom Test*: *"Lần gần nhất bạn bận bài trên trường khiến bị quên hoặc trễ deadline việc nhóm là khi nào? Trước đó bạn có nắm rõ hạn chót không, lúc ấy bạn đã xử lý như thế nào và kết quả ra sao?"* — đồng thời giữ im lặng 3–5 giây khi người dùng suy nghĩ và hỏi rõ tên công cụ nhóm đang dùng.

### Nguyễn Quang Hiệp — 2A202603509

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - *Điểm trái giả thuyết về khâu tổng hợp sau họp*: Ban đầu nhóm giả định người điều phối tốn nhiều công ghi chép và tóm tắt biên bản *sau* buổi họp (`Pain A`), nhưng thực tế `P02` thường **soạn sẵn danh sách task từ trước buổi họp** rồi đem vào họp để chia (`01:19–01:33`). Vấn đề không nằm ở việc tốc ký lại cuộc họp.
   - *Khoảng trống theo dõi giữa chừng cộng hưởng với Pain B*: `P02` chỉ chốt một mốc deadline cuối mà không chia nhỏ mốc tiến độ theo từng quãng thời gian, cũng không có cơ chế theo dõi thường xuyên (`02:01–02:15`, `02:34–02:49`). Khi sát hạn mới hỏi thì thành viên thường mới làm được khá ít vì tâm lý *"mọi người sẽ có xu hướng là gần đến deadline mới làm"* (`02:45–02:54`) — đây là bằng chứng tự phát khá rõ nghiêng về cách giải thích cạnh tranh (`Pain B`).
   - *Vấn đề làm lệch yêu cầu & gánh nặng cho trưởng nhóm*: Dù đã có plan đưa ra từ đầu, vẫn có thành viên làm lệch plan hoặc chưa rõ cần hỏi lại (`03:21–03:36`), và đến sát hạn thì nhóm trưởng thường phải tự làm nốt phần việc đó (`03:50–03:54`).
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi hiệu quả*: Hai câu hỏi mở về các bước chốt/theo dõi sau buổi họp (`01:40–01:59`) và điểm thấy mất công/vướng mắc (`02:16–02:22`) giúp `P02` tự kể rõ cách làm thực tế, việc không chia mốc tiến độ trung gian và xu hướng sát deadline mới làm (`02:01–02:54`).
   - *Chỗ đã dẫn dắt hoặc bỏ lỡ tín hiệu*:
     - **Chưa dùng phản xạ Anchor**: Ngay từ `01:19`, `P02` trả lời theo thói quen khái quát (*"Thường thì..."*, *"mọi người sẽ..."*), nhưng mình chưa chặn lại để neo vào **1 buổi họp và 1 sự cố cụ thể gần nhất** (dự án gì, khi nào, mấy người).
     - **Câu hỏi dài, đóng và gợi ý sẵn đáp án**: Ở `02:58–03:19` mình liệt kê sẵn các kịch bản (*"sót"*, *"lệch"*, *"ngày cuối deadline mới phát hiện"*); ở `03:37–03:49` mình gợi ý thẳng đáp án hậu quả (*"tự mình phải làm nốt những cái phần đấy không?"*); và ở `04:32–04:41` mình hỏi quan điểm đóng (*"ý thức... hay hoàn toàn do không nhắc?"*) thay vì hỏi dữ kiện của một lần trễ hạn cụ thể.
     - **Bỏ lỡ cơ hội probe sâu**: Khi `P02` nói *"viết trước đó"* (`01:28`) và *"có những người sẽ chưa rõ và sẽ cần phải hỏi lại"* (`03:31–03:36`), mình chưa hỏi tiếp công cụ đang dùng là gì, lưu/chia sẻ bản plan ra sao và lần gần nhất bị lệch plan diễn ra cụ thể như thế nào.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai*: Bên cạnh nhóm trưởng có lịch họp online trong 14 ngày gần đây, mình muốn phỏng vấn thêm **thành viên trực tiếp nhận việc (Actor 2)** để kiểm chứng góc nhìn ngược lại: khi đã có plan/deadline mà vẫn sát hạn mới làm hoặc làm lệch, rào cản thực sự là do quên, do chưa rõ yêu cầu hay do ưu tiên việc khác.
   - *Hỏi gì*:
     - Bắt buộc neo vào **1 buổi họp gần nhất** ngay từ đầu (dự án nào, họp hôm nào, dùng công cụ gì lưu danh sách việc) và kích hoạt **Anchor** mỗi khi user nói *"thường thì..."*.
     - Tách các câu hỏi dài thành từng câu hỏi mở ngắn, tránh gài sẵn phương án đáp án (*"...có phải tự làm nốt không?"*), kết hợp dùng *Probe bank* (*"Lúc đó chuyện gì xảy ra tiếp theo?"*, *"Lần gần nhất chuyện đó xảy ra là khi nào?"*).
     - Đào sâu hơn về cách nhóm làm rõ yêu cầu lúc giao việc và liệu việc chia mốc kiểm tra giữa chừng có từng được thử chưa, kết quả ra sao.

### Nguyễn Hoàng Anh — 2A202603385

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - *Điểm trái giả thuyết về nhắc việc và tổng hợp sau họp*: Ban đầu mình giả định vấn đề lớn nằm ở công sức tổng hợp biên bản hoặc thiếu công cụ nhắc hạn (`Pain A`), nhưng `P03` duy trì *Daily Standup* 15 phút mỗi ngày thấy *"nhanh nhanh thôi"* cộng thêm 3 buổi họp/tuần mà tiến độ và chất lượng vẫn không đạt yêu cầu — cho thấy việc tăng tần suất nhắc/theo dõi không giải quyết được vấn đề gốc.
   - *Nguyên nhân gốc rễ mới ngoài cả Pain A và Pain B*: Tình trạng thành viên làm sai hoặc làm thiếu không xuất phát từ việc quên hạn hay cố tình trì hoãn, mà nằm ở **độ rõ của mô tả công việc ngay từ lúc giao** (khi đầu dự án chưa rõ mục tiêu và danh sách *features*, thành viên không nắm chắc mình làm gì, phụ trách phần nào, dùng công cụ gì). Nếu cuộc họp đầu vào còn mơ hồ thì dù có ghi chép hay nhắc hạn tự động, kết quả thực thi vẫn bị lệch.
   - *Góc nhìn từ người điều phối*: Khi xảy ra sai sót, người trưởng nhóm chủ động nhìn nhận trách nhiệm thuộc về khâu giải thích và đặc tả đầu việc chưa rõ của chính mình thay vì chỉ quy lỗi cho thành viên.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi hiệu quả*: Câu hỏi bám theo trình tự hành động sau khi chia việc (`01:18`) đã giúp `P03` kể cụ thể nhịp vận hành *Daily Standup* 15 phút hàng ngày và lịch họp Thứ Ba – Thứ Năm – Thứ Bảy (`01:25–02:00`); câu hỏi mở cuối buổi về nguyên nhân sai sót (`02:40`) giúp user tự chỉ ra điểm nghẽn ở mô tả công việc và công cụ (`02:48–03:15`) mà không bị dẫn dắt.
   - *Chỗ lệch kịch bản / bỏ lỡ tín hiệu*: (1) Bước sàng lọc mình hỏi nhầm thành *"trong một tuần gần đây"* và bỏ sót chữ *"online"*, khiến câu chuyện chia việc bị lùi về đầu *Build Phase* (3–4 tuần trước); (2) Ở `02:00`, mình đặt câu hỏi ghép hai vế dài khiến `P03` quên vế sau và phải hỏi lại *"Cái câu sau là, em hỏi là cái gì?"*; (3) Khi `P03` xác nhận *"Em nghĩ là có rồi"* về lần gặp sai sót (`02:30`), mình bỏ lỡ cơ hội dùng *Probe bank* neo vào **1 sự cố cụ thể** (ai làm sai hạng mục nào, hậu quả sửa lại ra sao), đồng thời quên hỏi vế kiểm tra xem nhóm lưu bản phân việc trên công cụ nào.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai*: Ngoài nhóm trưởng thỏa mãn đúng tiêu chí **họp online trong 14 ngày gần đây**, mình sẽ phỏng vấn thêm **thành viên trực tiếp nhận việc (Actor 2)** để kiểm chứng chiều ngược lại: khi nhận mô tả việc chưa rõ, vì sao họ làm lệch/thiếu mà không hỏi lại ngay trong các buổi *Daily Standup* hàng ngày.
   - *Hỏi gì*: (1) Mở đầu đúng bằng *Story opener* và dùng phản xạ **Anchor** bắt buộc neo vào **1 buổi họp và 1 lần sai sót cụ thể gần nhất** thay vì để user trả lời khái quát; (2) Tách câu hỏi ghép thành từng câu đơn ngắn gọn; (3) Hỏi rõ **kênh/công cụ lưu bản phân công và mức độ chi tiết lúc giao việc** (đã ghi rõ đầu ra, công cụ và hạn chót ở đâu chưa) trước khi hỏi nguyên nhân sai sót.

---

## 6. AI Support Log

- **Thành viên sử dụng**: Đoàn Anh Hùng (`2A202603880`), Nguyễn Quang Hiệp (`2A202603509`), Nguyễn Hoàng Anh (`2A202603385`).
- **AI đã giúp gì**:
  - Thảo luận từng mục để diễn đạt lại khung Chặng 1 (`Solution → Change → Actor → Situation & Job → Pain → Evidence`) và rà soát câu hỏi dẫn dắt theo *The Mom Test* ở Chặng 2.
  - Nghe lại tệp ghi âm thật của lượt phỏng vấn `2A202603880` (`03:07`) để chuyển giọng nói thành transcript nguyên văn cả hai bên (`interview/2A202603880-transcript.md`, không tóm tắt hay sửa ý), bóc tách trích dẫn nguyên văn (*exact quotes*) kèm mốc thời gian vào *Interview Record* (`interview/2A202603880-notes.md`, tách riêng *Facts* với *Diễn giải*), chỉ ra các mốc thời gian interviewer bị dẫn dắt để tự đối chiếu và rà diễn đạt câu hỏi quá khứ theo *The Mom Test* cho ý tưởng phỏng vấn lại ở Mục 5.
  - Nghe lại tệp ghi âm thật của lượt phỏng vấn `2A202603509` (`04:58`, `Hiệp pv Thắng.m4a`) để chuyển giọng nói thành transcript nguyên văn cả hai bên (`interview/2A202603509-transcript.md`, không tóm tắt hay sửa ý), bóc tách trích dẫn nguyên văn (*exact quotes*) kèm mốc thời gian vào *Interview Record* (`interview/2A202603509-notes.md`, tách riêng *Facts* với *Diễn giải*), tạo `interview/2A202603509-recording-link.md` và chỉ ra các mốc chưa neo được sự kiện cụ thể / câu hỏi đóng để interviewer tự nghe lại rút kinh nghiệm cho Chặng 4.
  - Đối chiếu bản ghi và bản chép lời thật của lượt phỏng vấn `2A202603385` (`04:07`, `interview/2A202603385-transcript.txt`) để bóc tách trích dẫn nguyên văn (*exact quotes*) kèm mốc thời gian, rà soát hoàn thiện *Interview Record* (`interview/2A202603385-notes.md`, tách riêng *Facts* với *Diễn giải*), tạo `interview/2A202603385-recording-link.md` và chỉ ra các mốc câu hỏi ghép / chưa neo sự kiện cụ thể để rút kinh nghiệm cho Chặng 4.
  - Tái cấu trúc `README.md` theo đúng khung 6 phần bản nộp cuối, hỗ trợ tổng hợp và đối chiếu trích dẫn nguyên văn từ đủ 3 cuộc phỏng vấn (`P01`, `P02`, `P03`) vào **Mục 4 (Insight Summary)**, rà soát lỗi chính tả tên tệp/liên kết nội bộ và đẩy lên repo nhóm.
- **Điểm AI sai / hời hợt và cách nhóm đã tự sửa**:
  1. **Giả định hời hợt về cách làm hiện tại ở Mục 4 (Situation & Job)**: AI ban đầu tự suy đoán rằng người dùng chỉ nhắn thường vào nhóm chat nên tin nhắn phân việc bị trôi mất → Đoàn Anh Hùng bác bỏ vì không sát thực tế (thực tế thường **gửi tin nhắn phân việc rồi ghim**, hoặc **gửi link Google Docs phân việc rồi ghim**), yêu cầu viết lại đúng tình huống hiện tại và xây dựng lại **Pain A vs. Pain B** xoay quanh ma sát tự tổng hợp + tính thụ động của bản ghi tĩnh so với sự trì hoãn/cả nể của con người.
  2. **Khung thời gian tuyển interviewee quá hẹp**: Bản nháp đầu của AI giữ nguyên mốc 7 ngày → Tự điều chỉnh mở rộng thành **trong vòng 14 ngày gần đây** để khả thi hơn khi tuyển người đúng tiêu chí thực tế mà vẫn nhớ rõ chi tiết cuộc họp.
  3. **Đẩy quá nhanh cả chặng một lúc**: AI trả lời gộp toàn bộ Chặng 1 trong một lượt → Yêu cầu tách thảo luận và rà chốt lần lượt từng mục để kiểm soát logic.
  4. **Trộn lẫn suy diễn vào cột Facts ở bản nháp đầu `2A202603385-notes.md`**: Bản nháp đầu gộp cả nhận định suy diễn (*"tốn nhiều thời gian vì lịch họp dày đặc"*, *"áp lực tâm lý"*) vào bảng dữ kiện dù người tham gia thực tế nói buổi *Daily 15 phút* diễn ra *"nhanh nhanh thôi"* → Nguyễn Hoàng Anh đối chiếu lại với bản chép lời để loại bỏ chi tiết người dùng chưa nói và tách riêng bảng *Facts & Exact Quotes* khỏi mục *Diễn giải*.
- **Cam kết tuân thủ luật bài lab**: Không dùng AI để tạo dữ liệu phỏng vấn, bịa trích dẫn (quote), suy diễn chi tiết người dùng chưa nói, hay viết *Practice Reflection* thay cho việc tự nghe lại bản ghi.
