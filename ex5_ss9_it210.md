Kiến trúc và Logic

- Data Flow: Người dùng -> request với ?lang=xx -> LocaleChangeInterceptor đọc tham số -> CookieLocaleResolver lưu ngôn ngữ vào cookie -> Spring lấy resource bundle tương ứng -> Thymeleaf render view. Nếu lang không hợp lệ -> fallback về English (messages.properties).
- Interceptor: LocaleChangeInterceptor là công cụ Spring “đánh chặn” URL để nhận diện yêu cầu đổi ngôn ngữ.
- Resolver: chọn CookieLocaleResolver để nhớ ngôn ngữ qua nhiều lần truy cập (đáp ứng yêu cầu số 2 của Sếp).

Công cụ Spring “đánh chặn” URL

- LocaleChangeInterceptor: intercept request, đọc tham số lang.

Quyết định Resolver

- CookieLocaleResolver: vì yêu cầu số 2 của Sếp là “hôm sau vào lại vẫn nhớ ngôn ngữ đã chọn”.
- Nếu dùng SessionLocaleResolver thì khi đóng trình duyệt, session mất → hôm sau phải chọn lại.
- Do đó chọn CookieLocaleResolver.

