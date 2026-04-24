

In-Scope: 
- Khách hàng có chịu trả tiền cho sản phẩm chị nhắc nhở những thứ trong quá khứ
- Nhắc nhở thế nào để người dùng không cảm thấy phiền khi bị spam tin nhắn từ chatbot
- Giao diện nhập liệu tối giản.
- Chatbot phản hồi về trạng thái hoặc là gợi lại một nhật ký tương tự của người dùng
- Giao diện list danh sách nhật ký viết mỗi ngày
- Giao diện lịch để đánh dấu các nhật ký mỗi ngày, lịch hẹn, nhắc nhở
Out-of-Scope: 
- Chia sẻ kỉ niệm cho người khác
- Nhắc nhở kèm theo thông điệp
- Tích hợp vào app thứ 3 (notion, obsidian, facebook)
- Đưa ra gợi ý lịch hẹn phù hợp cho người dùng chọn
- Theo dõi điện thoại người dùng để nhận tình huống
- Phân loại cảm xúc, đánh giá mức độ của người dùng ngày đó
- 
Non-Goals:
- Không sử dụng dữ liệu người dùng khi không được phép
- Không trở thành mạng xã hội
- Chatbot không đưa ra lời khuyên, tâm sự



## Cấu trúc PRD Skeleton của bạn
### Phần chung
- **Problem:** Mọi người thường lặp lại sai lầm trong quá khứ hoặc quen đi những kí ức đã từng quan trọng đối với họ.
- **Target User:** Những người có thói quen viết nhật ký. (Hơi rộng)
- **User Story:** As a một người hay quên và thường mắc lại sai lầm cũ, I want nhận cảnh báo khi chuẩn bị gặp tình huống tương tự, so that tôi có thể thay đổi hành động kịp thời và phát triển bản thân.
- **User Story:** As a một người bận rộn và bị cuốn vào công việc, I want gợi nhắc về những chi tiết sâu sắc, món quà họ thích, một lời hứa, một khoảng thời gian từng vui vẻ khi ở bên họ lúc sắp tới ngày quan trọng của họ, so that tôi có thể bày tỏ sự quan tâm một cách chân thành, tinh tế thay vì chỉ chúc mừng xã giao, sẽ cảm thấy vui vẻ hơn khi nhớ lại kỉ niệm.
- **User Story:** As a là một người dễ bị mất tập trung, dễ bị cuốn vào những thứ vui, I want được nhắc nhở lại bản thân đã từng khóc và hứa phải trở nên xuất sắc hơn, so that tôi sẽ dùng chính lời khuyên, động lực của bản thân để vượt qua khó khăn, tập trung để tốt hơn.

=> Solution chưa đủ mạnh mẽ, cách giải quyết cái problem đấy chưa đủ mạnh mẽ

### AI-Specific (Bắt buộc)
- **Model Selection:** Gemini 1.5 Flash chi phí rẻ 
- **Data Source:** Dữ liệu tự tạo từ của cá nhân và dữ liệu được cho phép xử dụng từ user
- **Fallback UX:** 
	- Kịch bản 1 (Low Confidence): Khi AI không tìm được nhắc nhở phù hợp, sẽ phản hồi kiểu không chắc chắn hoặc hỏi xem nhắc nhở này có phù hợp không
	- Có biểu tượng like, dislike để tinh chỉnh lại model


# Workshop 3: Hypothesis & PMF
- **Riskiest Assumption:** 
	- User có thực sự tin tưởng để AI đọc những bí mật thầm kín không
	- Việc nhắc lại lỗi sai có khiến họ dừng lại lỗi sai không hay bị áp lực hơn
- **Hypothesis:** Chúng tôi tin rằng nhắc nhở về hành động và sự kiện trong quá khứ sẽ giúp người dùng tránh lặp lại sai lầm trong quá khứ, và nhớ lại kí ức với người từng quan trọng với mình đạt được sự tiến bộ rõ rệt khi không lặp lại sai lầm.
- **Aha Moment:** Khi người dùng nhận được một thông báo nhắc nhở về một bài học cũ đúng lúc họ đang định làm điều tương tự, và họ phản hồi cảm ơn hoặc chia sẻ về sự kiện đó.
	- Khi người dùng viết nhật ký đều đều trên app
- **PMF Signal:** 

|**Chỉ số**|**Cách đo lường**|**Mục tiêu (Success Signal)**|
|---|---|---|
|**Sean Ellis Test**|Khảo sát: "Bạn cảm thấy thế nào nếu không thể sử dụng app này nữa?"|**> 40%** người dùng trả lời "Rất thất vọng".|
|**Retention (L8)**|Tỷ lệ người dùng quay lại viết nhật ký hoặc tương tác với nhắc nhở sau 8 tuần.|Đường cong Retention đi ngang (flatten) ở mức **20-30%**.|
|**Aha Metric**|Số lượng "Active Insights" được người dùng xác nhận là có ích mỗi tuần.|Trung bình **1.5 insights/user/tuần**.|
