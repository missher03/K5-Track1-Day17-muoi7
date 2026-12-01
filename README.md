# K5-Track1-Day17-muoi7 — Lab ngày 17: Problem Framing & Problem Interview

> Danh sách thành viên nhóm xem tại [TEAM.md](./TEAM.md).

---

## 1. Case đã chọn

**Case 6 — Meeting notes: Biên bản và chia việc tự động**

* **Solution directive nguyên văn:**
  > Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để: 1. Viết biên bản tóm tắt các ý chính và quyết định. 2. Nhận ra ai nhận việc gì, hạn khi nào. 3. Gửi biên bản và danh sách việc vào nhóm chat. 4. Nhắc từng người trước hạn. *(Thành viên sửa biên bản và danh sách việc ngay trong nhóm chat).*

---

## 2. Problem Hypothesis Brief (Kết quả Chặng 1)

### 2.1. Solution → Capability trung tính
* **Capability trung tính:** Giúp mỗi thành viên sau cuộc họp có thể nhanh chóng nắm rõ chính xác phần việc mình phụ trách, bối cảnh/quyết định liên quan và thời hạn hoàn thành (đồng bộ với cách hiểu của cả nhóm), đồng thời duy trì khả năng nhớ và theo dõi đúng hạn mà không phải phụ thuộc hoàn toàn vào trí nhớ cá nhân.

### 2.2. Change — Chuỗi thay đổi được kỳ vọng
`Solution (AI ghi chép, tóm tắt, liệt kê việc theo từng người vào nhóm chat & nhắc trước hạn)` → `Output (Thành viên nhận việc thấy rõ phần việc, bối cảnh quyết định và hạn của mình trong nhóm chat + nhận nhắc trước hạn)` → `Thay đổi hành vi (Thành viên rà soát và sửa ngay nếu hiểu sai sau họp; khi bắt tay vào làm thì tra lại thay vì đoán hoặc hỏi lại; chủ động hoàn thành/báo tiến độ khi được nhắc trước hạn)` → `Outcome (Giảm tình trạng quên việc, làm lệch yêu cầu phải sửa lại và trễ hạn cá nhân)`.

1. **Biết khác đi:** Ngay sau họp và vài ngày sau khi bắt tay vào làm, thành viên nhận việc biết chính xác mình phải làm gì, dựa trên quyết định nào và hạn chót khi nào, đồng bộ với cả nhóm.
2. **Làm khác đi:** Thay vì vừa họp vừa ghi chú vội hoặc cố nhớ bằng đầu rồi sát hạn mới sực nhớ/hỏi lại đồng đội, thành viên kiểm tra danh sách việc được chốt, chỉnh sửa nếu lệch và chủ động xử lý trước hạn.
3. **Outcome kỳ vọng:** Giảm số đầu việc bị bỏ sót, giảm thời gian làm lại (rework) do hiểu sai yêu cầu sau họp, và giảm áp lực chạy gấp vào sát deadline.

### 2.3. Actor — Nhóm người liên quan & lựa chọn điều tra

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **Thành viên nhận việc (Action Owner)** | Tham gia họp, đóng góp ý kiến, tiếp nhận đầu việc rồi quay lại xử lý công việc chuyên môn hàng ngày. | Khó vừa tập trung thảo luận vừa ghi đủ chi tiết; vài ngày sau quay lại làm thì quên bối cảnh/yêu cầu/deadline; làm sai phải sửa lại hoặc ngại đi hỏi lại Lead/đồng đội. | Yên tâm tập trung thảo luận trong họp, có nguồn tra cứu chính xác khi làm việc, tránh quên việc và tránh hiểu lầm trách nhiệm. |
| **Người chủ trì họp / Team Lead / PM** | Điều phối thảo luận, chốt hướng đi, phân bổ việc và theo dõi tiến độ giữa các buổi họp. | Phải mất công tổng hợp biên bản và đi nhắn tin nhắc từng người; chịu trách nhiệm khi dự án trễ. | Giảm công sức nhắc việc thủ công và nắm rõ tiến độ của nhóm. |
| **Người ghi biên bản (Note-taker)** | Vừa nghe họp vừa ghi chép ý chính, sau họp dọn lại biên bản gửi nhóm. | Mất tập trung vào thảo luận, tốn thời gian biên tập sau họp, áp lực sợ ghi thiếu ý. | Giảm tải gánh nặng ghi chép thủ công. |
| **Người vắng mặt / Stakeholder** | Không dự họp nhưng cần biết kết quả ảnh hưởng đến công việc của mình. | Mù thông tin, phải hỏi lại hoặc xem lại bản ghi âm dài. | Nắm nhanh các quyết định và phân công liên quan. |

* **Actor nhóm chọn điều tra trước:** **Thành viên nhận việc (Action Owner)**.
* **Lý do chọn:** Đây là nhóm trực tiếp phải thay đổi hành vi (đọc biên bản, sửa danh sách việc, phản hồi lời nhắc và thực thi đúng đầu việc) để outcome xảy ra. Nếu chính thành viên nhận việc không thấy việc nhớ/hiểu đầu việc sau họp là pain đủ lớn hoặc bỏ qua thông báo nhắc, solution sẽ thất bại.

### 2.4. Situation & Job
* **Mô tả Situation & Job:** Khi một cuộc họp online nhiều thảo luận kết thúc và quay lại guồng công việc hàng ngày, **thành viên nhận việc** đang cố **ghi nhớ, hiểu đúng yêu cầu và hoàn thành đầy đủ các đầu việc được giao đúng hạn** bằng cách **tự ghi chú nhanh rời rạc trong lúc họp, tự nhớ bằng đầu hoặc nhắn tin hỏi lại đồng đội/Lead khi cần**.
* **JTBD Hypothesis:** Khi vừa kết thúc một buổi họp online nhiều thảo luận và phải quay lại xử lý nhiều công việc song song, tôi muốn dễ dàng tra cứu lại chính xác những đầu việc mình nhận, bối cảnh đã thống nhất và hạn chót mà không phải vừa họp vừa ghi chép vội vã, để có thể hoàn thành công việc đúng yêu cầu, đúng hạn và không phải ngại ngùng đi hỏi lại hay làm lại từ đầu.

### 2.5. Pain — Hai cách giải thích cạnh tranh
* **Pain Hypothesis A (Được chọn để điều tra trước — *Memory & Context Loss*):**
  > Khi kết thúc buổi họp online nhiều thảo luận và quay lại làm việc, **thành viên nhận việc** gặp khó khăn trong việc triển khai đúng và đủ đầu việc được giao **vì trong lúc họp họ phải tập trung nghe và phát biểu nên không ghi chép kịp chi tiết, bối cảnh quyết định và thời hạn (hoặc ghi chú cá nhân rời rạc dễ trôi)**, dẫn đến **quên việc, làm lệch yêu cầu phải sửa lại, hoặc tốn thời gian/ngại đi hỏi lại đồng đội và Lead**.

* **Pain Hypothesis B (Cách giải thích cạnh tranh — *Workload & Ambiguous Delegation*):**
  > Khi kết thúc buổi họp online, **thành viên nhận việc** gặp khó khăn trong việc hoàn thành đầu việc đúng hạn **vì họ bị quá tải bởi nhiều việc song song ưu tiên cao hơn, hoặc bản thân cuộc họp không hề chốt rõ ràng ai làm gì và hạn khi nào ngay từ lúc thảo luận (chứ không phải do họ quên hay thiếu biên bản)**, dẫn đến **trễ hạn hoặc đẩy việc sang phút chót dù họ vẫn nhớ rõ mình có việc đó**.

### 2.6. Evidence Map

| Cần kiểm tra | Evidence làm nhóm tin hơn (Ủng hộ A) | Evidence làm nhóm nghi ngờ hoặc bác bỏ (Chuyển sang B hoặc dừng) |
| :--- | :--- | :--- |
| **Situation có thật** | Kể được 1–2 buổi họp online trong 1–2 tuần gần đây mà họ trực tiếp nhận nhiều đầu việc và tự quản lý sau họp. | Chủ yếu nhận task tạo sẵn trên Jira/Trello/Asana, hoặc buổi họp hiếm khi giao việc mới bằng lời nói. |
| **Pain có ý nghĩa** | Kể khoảnh khắc bắt tay vào làm mới thấy ghi chú thiếu ý, không nhớ phương án đã chốt, hoặc sát buổi họp sau mới giật mình nhớ ra việc bị quên. | Nhớ rõ việc, chỉ cần ghi vài từ khóa là đủ và không thấy ghi chú khi họp gây bất tiện đáng kể. |
| **Workaround tồn tại** | Tự chụp màn hình slide, nghe lại record đoạn giao việc, tạo checklist/nhắc lịch thủ công, hoặc thường xuyên nhắn riêng hỏi đồng đội *"hôm qua chốt làm thế nào?"*. | Không ghi chú, không cài nhắc việc, không xem lại gì mà công việc vẫn đúng ý và đúng hạn. |
| **Consequence tồn tại** | Phải làm lại vì hiểu lệch yêu cầu, bị nhắc tên/mất uy tín vì quên việc, thức khuya chạy gấp do sát hạn mới nhớ, làm chậm người kế tiếp. | Lỡ quên chi tiết chỉ cần nhắn hỏi 1 câu mất 30 giây là xong, không ảnh hưởng tiến độ hay chất lượng. |
| **Pattern có lặp** | Tình trạng quên chi tiết, hỏi lại hoặc sát hạn mới nhớ lặp lại hàng tuần hoặc ở các buổi họp đông người. | Chỉ xảy ra 1 lần cá biệt; hoặc việc bị trễ lặp lại **ngay cả khi đã có ghi chú/biên bản rõ ràng** do quá tải *(nghiêng về B)*. |

### 2.7. Chốt Problem Hypothesis & Solution Parking Lot
* **Problem Hypothesis:** Khi kết thúc các buổi họp online có nhiều thảo luận và quay lại guồng công việc hàng ngày, **thành viên nhận việc** gặp khó khăn trong việc triển khai đúng và đủ các đầu việc được giao **vì không thể vừa tập trung thảo luận vừa ghi chép đầy đủ chi tiết, bối cảnh quyết định và thời hạn**, dẫn đến **quên việc, hiểu lệch yêu cầu phải làm lại, trễ hạn hoặc mất thời gian đi hỏi lại đồng đội/Lead**.
* **Điều gì phải đúng để giả thuyết đứng vững:** (1) Thường xuyên nhận đầu việc qua trao đổi miệng trong họp online; (2) Nguyên nhân chính gây sót/lệch/trễ là do mất ngữ cảnh, thiếu ghi chép rõ hoặc quên hạn; (3) Có hậu quả thực tế và đã tự tạo workaround.
* **Điều gì khiến nhóm sửa hoặc bác bỏ giả thuyết:** (1) Vẫn trễ hạn dù đã có ghi chú/biên bản đầy đủ vì quá tải công việc *(→ chuyển sang B)*; (2) Cuộc họp vốn không chốt rõ ai làm gì/hạn khi nào ngay từ đầu; (3) Quá tải thông báo trong nhóm chat và pain thực tế quá nhỏ.

**Solution Parking Lot:**

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :--- | :--- | :--- |
| 1 | Quy ước **5 phút cuối họp (Read-back)**: mỗi thành viên nhận việc tự nói lại trong 30 giây *"Tôi sẽ làm X trước ngày Y"* và gõ 1 dòng vào nhóm chat trước khi rời phòng. | Không sử dụng AI |
| 2 | Bảng **Action Log dùng chung** chia sẻ màn hình ngay trong lúc họp để người nhận việc tự điền 1 dòng (Việc – Bối cảnh ngắn – Hạn) và cả nhóm xác nhận tại chỗ. | Không sử dụng AI |
| 3 | Nút đánh dấu mốc thời gian (*Bookmark*) trong phòng họp online để thành viên bấm lưu lại đúng đoạn ghi âm 30 giây nhắc đến việc của mình. | Không sử dụng AI |
| 4 | AI trích xuất **thẻ việc cá nhân (Personal Action Card)** gửi riêng cho từng thành viên sau họp kèm 2–3 câu trích dẫn ngữ cảnh và nút xác nhận/sửa. | Có sử dụng AI |
| 5 | AI ghi âm, chép lời, tóm tắt biên bản, trích xuất danh sách việc vào nhóm chat, cho sửa trực tiếp và tự động nhắc từng người trước hạn *(hướng gốc Case 6)*. | Có sử dụng AI |

---

## 3. Conversation Guide phiên bản cuối (Đã cập nhật sau phỏng vấn)

> Bản v2 dưới đây đã sửa sau 3 buổi phỏng vấn thực hành. Những chỗ thay đổi được đánh dấu **[v2]** và giải thích ở mục 3.3.

### 3.1. Tiêu chí tuyển & Mở đầu
* **Tiêu chí tuyển người:** Chúng tôi cần nói chuyện với người đã **tham gia ít nhất 2 cuộc họp nhóm online với vai trò thành viên (không phải người chủ trì/nhóm trưởng) và trực tiếp nhận đầu việc về làm tiếp** trong vòng **14 ngày** gần đây.
* **Recruitment check [v2]:** *"Trong 2 tuần vừa rồi, bạn có họp nhóm online buổi nào mà bạn trực tiếp nhận ít nhất 1–2 đầu việc về làm không? Ở buổi đó bạn là người chia việc hay người nhận việc?"* → Nếu là người chia việc thì không phải actor của nhóm, cần đổi người.
* **Xin phép ghi âm:** *"Trước khi bắt đầu, mình xin phép ghi âm lại buổi trò chuyện này để xem lại và bóc ghi chép phục vụ bài học hôm nay, không chia sẻ công khai. Bạn có đồng ý không?"*
* **Lời mở đầu:** *"Cảm ơn bạn đã dành 15 phút. Bọn mình đang tìm hiểu cách mọi người xử lý và theo dõi các đầu việc nhận được từ các buổi họp online hàng ngày. Không có câu trả lời đúng hay sai, bạn cứ kể lại đúng những trải nghiệm gần đây của bạn nhé."*

### 3.2. Story Opener & Big 3 Questions
* **Story opener:** *"Kể mình nghe về **lần gần nhất** bạn tham gia một buổi họp nhóm online có nhiều thảo luận và bạn trực tiếp nhận đầu việc về làm?"*

| # | Điều cần học (Big 3) | Câu hỏi chính (v2) |
| :--- | :--- | :--- |
| **1** | **Hành vi & Workaround thực tế** của thành viên nhận việc từ lúc họp đến lúc làm | *"Từ lúc được giao việc trong buổi họp đó cho đến khi bạn thực sự ngồi xuống bắt tay vào làm, bạn đã làm thế nào để nhớ và nắm rõ yêu cầu cũng như hạn chót của việc đó?"*<br>**[v2] Probe bắt buộc:** *"Lúc bắt tay vào làm, bạn có biết rõ kết quả cần trông như thế nào và phần nào là của bạn, phần nào của người khác không?"* |
| **2** | **Hậu quả thực tế & Tần suất** khi quên/thiếu thông tin sau họp | *"Trong khoảng 1 tháng gần đây, kể mình nghe một lần cụ thể mà sau buổi họp bạn bị quên chi tiết, làm lệch ý hoặc sát hạn mới nhớ tới một đầu việc — lúc đó chuyện gì đã xảy ra và nó ảnh hưởng thế nào đến bạn/nhóm?"*<br>**[v2] Probe bắt buộc:** *"Lần gần nhất trước đó là khi nào?"* · *"Việc của bạn chậm thì ai phải chờ?"* |
| **3** | *(Câu hỏi "đáng sợ")* **Phân tách nguyên nhân A (quên/thiếu ngữ cảnh) vs. B (quá tải/họp không chốt rõ/hiểu sai yêu cầu)** | **[v2]** *"Sau buổi họp đó, phần tóm tắt hoặc phân công việc nằm ở đâu? Lần gần nhất bạn mở lại nó là khi nào, và lúc đó bạn tìm gì trong đó?"*<br>→ Nếu có tóm tắt mà vẫn chậm/sai: *"Lúc đó cái gì khiến việc bị chậm — không nhớ, không hiểu yêu cầu, hay đang vướng việc khác?"* |

* **Probe bank:** *"Lúc đó chuyện gì xảy ra tiếp theo?"* · *"Bạn đã làm gì để xử lý?"* · *"Vì sao bạn chọn cách đó?"* · *"Đoạn nào khiến bạn mất công hoặc khó chịu nhất?"* · *"Bạn đã thử cách nào khác chưa?"* · *"Việc đó kéo theo hậu quả gì?"* · *"Lần gần nhất trước đó là khi nào?"* · **[v2]** *"Bạn bắt đầu làm cách đó từ khi nào? Mỗi lần mất bao lâu? Bây giờ còn làm không?"* · **[v2]** khi user trả lời một từ (vd *"Nhớ nhầm."*): *"Bạn nhớ nhầm thành cái gì? Bạn nhận ra mình nhầm lúc nào?"*

* **[v2] Câu cấm dùng** (đã xảy ra trong buổi thực hành): ~~"Nếu có một ứng dụng ghi chú đầy đủ cuộc họp thì có giải quyết được vấn đề của bạn không?"~~ · ~~"Nếu nhóm mình có sản phẩm cho bạn thử thì bạn có tin hướng giải quyết này không?"~~ · ~~"Nếu được cải thiện thì bạn muốn thay đổi gì?"~~

### 3.3. Nhật ký chỉnh sửa Conversation Guide (v1 → v2)

| # | Chỗ sửa | Lý do (bằng chứng từ buổi phỏng vấn) |
| :--- | :--- | :--- |
| 1 | **Tiêu chí tuyển + Recruitment check:** thêm điều kiện "vai trò thành viên, không phải nhóm trưởng" và hỏi thẳng "bạn là người chia việc hay nhận việc?" | Buổi của **Thắng**: người tham gia kể toàn bộ từ góc nhìn **nhóm trưởng** (tự ghi chép, nhắc việc, review cuối), nên dữ liệu không đúng actor. Câu check v1 chỉ hỏi "có nhận việc không" nên không lọc được. |
| 2 | **Thêm danh sách "Câu cấm dùng"** | Buổi của **Tuấn**: hai câu giả định về "ứng dụng ghi chú" làm lộ solution. Người tham gia trả lời *"ý tưởng cũng hay nhưng mà mình sẽ trải nghiệm"*, loại câu trả lời không phải là bằng chứng. Buổi của Thắng có câu *"nếu được cải thiện thì bạn muốn thay đổi gì?"* nên chỉ thu về ý kiến. |
| 3 | **Viết lại Q3:** từ câu giả định "những lần đã ghi chú/có tóm tắt rõ" sang hỏi **tóm tắt nằm ở đâu và lần gần nhất mở lại là khi nào** | Buổi của **Quốc**: nhóm *"tóm tắt đi tóm tắt lại mấy lần"* mà người tham gia vẫn nhớ nhầm. Buổi của **Tuấn**: người tham gia mở Sheet phân công mỗi ngày. Vậy thông tin thường đã có sẵn; điều cần học là **người nhận việc có mở lại không và lúc nào**. Q3 v1 cũng khiến người tham gia chỉ lặp lại câu chuyện cũ. |
| 4 | **Probe Q1:** hỏi người tham gia có biết rõ "kết quả cần như thế nào" và "phần nào của mình" không | Thắng nghe được vấn đề là **hiểu sai yêu cầu, các phần không ăn khớp** (*"ý thức… không phải là vấn đề"*). Quốc nghe được chuyện **làm lẫn việc của người khác**. Cả hai cho thấy cần tách "quên việc" khỏi "không rõ phạm vi/yêu cầu". |
| 5 | **Probe bắt buộc ở Q2:** "Lần gần nhất trước đó là khi nào?" và "ai phải chờ?" | Cả 3 buổi đều **không đo được tần suất** (Tuấn chỉ nghe được *"ít xảy ra"*). Hậu quả "đồng đội bị chặn" ở buổi Quốc là tín hiệu rất mạnh nhưng chỉ xuất hiện tình cờ. |
| 6 | **Probe cho workaround và câu trả lời một từ** | Buổi Quốc: workaround mới (*ghi note vào Zalo → My Documents*) và câu trả lời *"Nhớ nhầm."* đều không được đào tiếp, nên không biết workaround tốn bao nhiêu công và có duy trì được không. |

### 3.4. Tín hiệu ban đầu với Problem Hypothesis *(3 buổi thực hành, chưa phải kết luận)*
* **Ủng hộ một phần A:** cả 2 người đúng actor (buổi Tuấn, buổi Quốc) đều **không ghi chép trong họp**, dựa vào trí nhớ, Sheet hoặc hỏi lại nhóm trưởng. Có hậu quả thật: bị trừ 2 điểm tiến độ, mất thêm 2 ngày, đồng đội bị chặn.
* **Thách thức A:** barrier không phải là "không kịp ghi" mà là **"không có thói quen ghi"**. Tóm tắt **đã tồn tại** nhưng vẫn nhớ nhầm, nên giả định "chỉ cần gửi biên bản vào nhóm chat" là yếu.
* **Tín hiệu cho B:** góc nhìn nhóm trưởng (buổi Thắng) cho thấy vấn đề là **hiểu sai yêu cầu và thiếu gắn kết giữa các phần**, không phải quên việc.
* **Hướng điều chỉnh cho fieldwork thật:** thu hẹp A thành *"thành viên nhận việc nhầm phạm vi việc của mình so với người khác, dù thông tin đã có ở đâu đó"*, và kiểm tra song song nhánh "hiểu sai yêu cầu".

---

## 4. Practice Reflection

### Nguyễn Văn Quốc — 2A202603864
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   > Câu Q2: *"Trong khoảng 1 tháng gần đây, kể mình nghe một lần cụ thể sau họp bạn quên chi tiết, làm lệch ý đã chốt, hoặc sát hạn mới nhớ ra việc?"*. Người tham gia kể được trọn một sự cố: nhớ nhầm nên làm trùng việc với bạn khác, quên hỏi lại, đến buổi họp thì thiếu phần việc, bị mentor cho 2 điểm tiến độ, mất thêm 2 ngày, và một đồng đội bị chặn. Story opener neo vào "Chủ nhật tuần trước" cũng giúp có bối cảnh rõ (Gate 3, nhóm 4 người, hạn 3 ngày).
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   > (1) Khi user trả lời một từ *"Nhớ nhầm."*, mình chuyển câu luôn thay vì hỏi *"nhầm thành cái gì, phát hiện lúc nào?"*. (2) Không đào workaround mới (ghi note vào Zalo, gửi My Documents): bắt đầu từ khi nào, có duy trì không. (3) Không hỏi *"lần gần nhất trước đó"* nên không biết tần suất. (4) Bỏ lỡ tín hiệu *"làm lẫn cả việc của người khác"* và *"tóm tắt đi tóm tắt lại mấy lần"*: đáng lẽ phải hỏi tóm tắt nằm ở đâu, bạn có mở lại không. (5) Recruitment check mới xác nhận 1 buổi họp, chưa đủ 2 buổi.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   > Viết lại Q3 thành câu hỏi "tóm tắt nằm ở đâu, lần gần nhất bạn mở lại là khi nào" (thay đổi #3), vì buổi của mình cho thấy tóm tắt đã có mà vẫn nhớ nhầm. Thêm probe bắt buộc "lần gần nhất trước đó / ai phải chờ" (#5) và probe cho câu trả lời một từ (#6), từ chính những chỗ mình bỏ lỡ.

### Đào Hồng Thắng — 2A202604076
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   > Câu hỏi về khó khăn khi làm việc theo cách đó (*"…trong quá trình làm việc thì mình có gặp khó khăn gì không?"*). Người tham gia kể ra vấn đề lớn nhất: thành viên **hiểu sai yêu cầu**, làm phần không liên quan, các phần không gắn kết, và nhóm trưởng phải **tự sửa lại rồi nộp lại**. Câu hỏi về theo dõi tiến độ cũng cho ra workaround thật: nhắn tin nhắc, *"hỏi bằng mồm"*, giục mọi người tới cuối ngày trước hạn.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   > (1) Không lọc vai trò ngay từ đầu, nên người tham gia kể từ góc nhìn **nhóm trưởng** thay vì thành viên nhận việc. (2) Câu chuyện chung chung (*"hồi còn làm…"*), mình chưa neo vào **một buổi họp cụ thể, ngày nào**. (3) Hỏi câu tương lai *"nếu được cải thiện thì bạn muốn thay đổi cái gì?"* nên nhận về ý kiến, không phải hành vi. (4) Một số câu hỏi dài, lặp ý, có lúc tóm tắt hộ user (*"tức là nguyên nhân của mình sẽ là tin tưởng mọi người…"*). (5) Chưa hỏi chi phí cụ thể của việc tự sửa lại (mất bao lâu, bao nhiêu lần).
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   > Sửa tiêu chí tuyển và recruitment check để hỏi rõ "người chia việc hay nhận việc" (thay đổi #1), vì buổi của mình bị lệch actor. Thêm probe phân biệt "quên việc" với "không rõ yêu cầu/phạm vi" (#4), vì người tham gia nói *"ý thức… không phải là vấn đề"*, vấn đề là hiểu sai yêu cầu.

### Nguyễn Văn Tuấn — 2A202604121
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   > Câu hỏi khi được giao việc thì *"bắt tay làm luôn, ghi ra ứng dụng khác hay chỉ nhớ?"*. Người tham gia kể hành vi thật: chỉ nhớ, quên thì hỏi lại nhóm trưởng, và **mở Sheet phân công mỗi ngày** để theo dõi tiến độ. Câu hỏi về hậu quả cho ra sự cố nhóm bị chậm tiến độ ở buổi họp mentor.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   > (1) **Làm lộ solution và hỏi ý kiến về tương lai**: *"nếu có một ứng dụng ghi chú đầy đủ… có chắc giải quyết được không?"* và *"nhóm mình có sản phẩm cho bạn thử thì bạn có tin tưởng…?"*, nên chỉ nhận được *"ý tưởng cũng hay nhưng mình sẽ trải nghiệm"*. (2) Câu hỏi gộp nhiều lựa chọn, gợi ý sẵn câu trả lời. (3) Khi nghe *"ít xảy ra"* và *"miss một việc nhỏ ảnh hưởng việc to hơn"*, mình chưa hỏi "lần gần nhất là khi nào, việc nhỏ đó là gì". (4) Sự cố chậm tiến độ trộn nhiều nguyên nhân (sai hướng triển khai, chưa kịp deadline), mình chưa tách ra được.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   > Thêm danh sách "Câu cấm dùng" (thay đổi #2) từ chính hai câu mình đã hỏi. Đóng góp vào việc viết lại Q3 (#3), vì người tham gia mở Sheet mỗi ngày, tức là thông tin phân công đã có; cần hỏi họ dùng nó lúc nào chứ không hỏi có cần biên bản không.

---

## 5. AI Support Log

* **Ai đã dùng AI:** Nguyễn Văn Quốc (2A202603864) dùng trợ lý AI cho Chặng 1 và soạn câu hỏi phỏng vấn  và voice to script. Thắng và Tuấn dùng công cụ chuyển giọng nói thành chữ (sherpa-onnx, Gemini NotebookLM) để bóc transcript từ bản ghi.
* **AI đã giúp gì:**
  * Hỗ trợ tách Solution Directive của Case 6 thành Capability trung tính, chuỗi Change, bảng Actor, Situation & Job, hai giả thuyết cạnh tranh (A vs. B) và Evidence Map ở Chặng 1.
  * Hỗ trợ xây dựng cấu trúc Conversation Guide
* **Điểm AI đề xuất chưa sát / hời hợt và nhóm đã tự sửa thế nào:**
  * Ban đầu AI gợi ý chọn Actor chính là **Team Lead / PM (Người chủ trì họp)**, tuy nhiên nhóm đánh giá **Thành viên nhận việc (Action Owner)** mới là người trực tiếp phải thay đổi hành vi (đọc biên bản, sửa việc, làm theo lời nhắc) nên nhóm đã chủ động chuyển Actor chính và yêu cầu viết lại toàn bộ giả thuyết, Evidence Map và Conversation Guide theo góc nhìn Thành viên nhận việc.
  * **AI hời hợt ở barrier của Hypothesis A:** AI viết barrier là *"không thể vừa tập trung thảo luận vừa ghi chép"*. Phỏng vấn thực tế cho thấy người tham gia *"không phải không kịp mà là không có thói quen ghi lại"*, và tóm tắt đã có sẵn mà vẫn nhớ nhầm. Nhóm ghi nhận điểm này ở mục 3.4 và thu hẹp hướng giả thuyết cho fieldwork thật.
  * **Guide v1 do AI soạn có Q3 dạng giả định** ("ở những lần đã ghi chú rõ…"), nên người tham gia chỉ lặp lại câu chuyện cũ. Nhóm viết lại thành câu hỏi về hành vi cụ thể (tóm tắt nằm ở đâu, lần gần nhất mở lại).
  * **Transcript tự động có nhiều từ nghe sai** (vd "ví hub", "ship", "Tune"). Nhóm giữ nguyên, đánh dấu `(?)`, và chỉ trích dẫn những câu đã nghe lại để đối chiếu.
  * **AI hỗ trợ soạn Interview Record và bản nháp Practice Reflection** từ transcript. Mỗi thành viên tự đọc lại và chỉnh phần reflection của mình theo trải nghiệm thật.
