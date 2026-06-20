# Lab Assignment Day 17: Kiểm chứng giả định (Hypothesis Testing)
**Tên dự án:** AI Lập Kế Hoạch Sự Kiện (AI Event Planner)
**Thành viên thực hiện:**
1. Trần Quang Thành - 2A202600620
2. Nhan Khánh Đình - 2A202600673 
3. 

---

## 1. Chọn 1 hypothesis (giả định) quan trọng nhất
Giả định rủi ro nhất của dự án không nằm ở việc AI có bóc tách được JSON hay không (vì công nghệ đã chứng minh là làm được), mà nằm ở hành vi của người dùng cuối.
**Hypothesis:** Nhân viên Sales sẽ thích việc nhập đoạn chat thô của khách vào hệ thống để AI tự động thiết kế combo bán chéo (Sự kiện + Nhà hàng + Vui chơi), thay vì tự nhặt từng báo giá từ các phòng ban khác nhau ghép vào Excel.

## 2. Cách team đang định làm (Kế hoạch ban đầu)
**Kế hoạch:** Xây dựng một bản MVP hoàn chỉnh (Web App bằng Streamlit, Backend bằng FastAPI kết nối Database giá của toàn bộ hệ sinh thái, Code tính năng sinh PDF). Mất khoảng 4 - 5 tuần code liên tục, sau đó đưa cho Sales dùng thử để đo lường.
**Rủi ro:** Quá đắt đỏ về mặt thời gian. Nếu sau 5 tuần code xong mà Sales bảo "Giao diện khó dùng quá, thà tôi gõ Word cho nhanh" thì toàn bộ công sức đổ sông đổ biển.

## 3. Nghĩ ra ít nhất 3 cách "Rẻ Hơn" để test cùng hypothesis đó
Mục tiêu là xác thực xem Sales có thực sự cần tính năng "Biến Text thành Báo giá bán chéo" này không, mà không cần phải code nguyên một hệ thống.

*   **Cách rẻ 1: "The Wizard of Oz" (Thuật toán chạy bằng... cơm)**
    Thay vì code Backend/Database phức tạp, tạo một form Google Forms cực kỳ đơn giản có 1 ô: "Nhập yêu cầu của khách vào đây". Nhân viên Sales nhập text. Ở đằng sau, chính bạn (hoặc thành viên trong team) sẽ đóng vai con AI. Bạn nhận text, tự copy paste vào ChatGPT (đã mớm sẵn Prompt bảng giá), lấy kết quả, xuất ra một file PDF nhanh rồi gửi lại cho Sales qua Zalo trong vòng 10 phút.
    *Chi phí:* 0 đồng, 0 dòng code.
    *Test được:* Sales có thực sự dùng cái form đó nhập liệu hay không.

*   **Cách rẻ 2: "Concierge MVP" (Chatbot Zalo/Telegram thô sơ)**
    Không cần làm giao diện Web Streamlit đẹp đẽ. Sử dụng các công cụ No-code (như Make.com hoặc Zapier) nối thẳng một con bot Telegram/Zalo với API của OpenAI. Sales chỉ cần nhắn tin vào bot: "Lên cho anh kịch bản tiệc 100 người có đi bơi". Bot trả về một đoạn text Markdown ngay trong khung chat (không có giao diện web, không xuất PDF).
    *Chi phí:* 1 ngày thiết lập công cụ No-code.
    *Test được:* Khả năng bóc tách và tư duy bán chéo của AI có đủ sức thuyết phục Sales copy đoạn text đó đi gửi khách không.

*   **Cách rẻ 3: "Fake Door / Clickable Prototype" (Bản nháp thiết kế đánh lừa)**
    Sử dụng Figma để vẽ 3 màn hình giao diện Web (giống hệt luồng bạn định làm bằng Streamlit). Các nút bấm chỉ là hình ảnh chuyển trang, không có code phía sau. Cầm laptop xuống gặp trực tiếp 3 nhân viên Sales, đưa cho họ một đoạn chat giả định của khách và bảo: "Em có phần mềm này, anh/chị thao tác thử xem lên báo giá mất bao lâu". Ngồi quan sát xem họ click chuột có bị vướng ở đâu không, họ có kêu ca gì không.
    *Chi phí:* 1 buổi ngồi vẽ Figma.
    *Test được:* Trải nghiệm UI/UX và mong muốn sử dụng thực tế của người dùng.

## 4. Prototype nhanh 3 cách đó (Hành động ngay)
*   **Prototype Cách 1:** Tạo ngay 1 link Google Form, gửi cho nhóm Sales test thử trong chiều nay.
*   **Prototype Cách 2:** Đăng ký tài khoản Make.com, tạo một kịch bản (Scenario) nối Telegram Bot $\rightarrow$ OpenAI $\rightarrow$ Telegram Bot. Chỉ mất 2 tiếng cấu hình.
*   **Prototype Cách 3:** Lấy giấy bút ra vẽ phác thảo 3 màn hình giao diện (Wireframe) hoặc dùng Figma làm mockup nhanh.

## 5. Present nhóm (Gợi ý cấu trúc trình bày)
Khi lên thuyết trình báo cáo phần này, hãy đi thẳng vào vấn đề theo cấu trúc:
*   "Giả định rủi ro nhất của bọn em là... (Hypothesis)"
*   "Ban đầu bọn em định code toàn bộ mất 5 tuần..."
*   "Nhưng để Lean (tinh gọn) hơn, bọn em đã nghĩ ra 3 cách test chỉ mất 1 ngày..."
*   "Bọn em đã prototype cách [chọn 1 cách] và nhận được phản hồi từ user là..."
