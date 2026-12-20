## Số tệp Font trong thẻ Network.

| Trang | Số tệp | Tên các tệp |
|---|---|---|
| `index.html` | 5 | `wlpwgwvFAVdoq2_v-6QU82RHaA.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTEKTt8mdow.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTEKTt8mdozBg.woff2`, `wlpwgwvFAVdoq2_v9KQU82RHaBBX.woff2`, `wlpwgwvFAVdoq2_v9aQU82RHaBBX.woff2`, |
| `dat-lich.html` | 6 | `wlpwgwvFAVdoq2_v-6QU82RHaA.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTEKTt8mdow.woff2` , `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTEKTt8mdozBg.woff2`, `wlpwgwvFAVdoq2_v9KQU82RHaBBX.woff2`, `wlpwgwvFAVdoq2_v9aQU82RHaBBX.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTEKTt8mdozBg.woff2` |

## Rendered Fonts.

| Phần tử | Rendered Fonts |
|---|---|
| `h1` (index.html) | Literata |
| `h1` (dat-lich.html) | Literata |
| Liên kết "Đặt lịch đo" | Lexend |
| Ô "Kiểu áo" (`th`) | Lexend |
| Nhãn "Họ tên" | Lexend |
| Ô nhập "Họ tên" | Arial |

**Ô nhập "Họ tên" nhập khác nhãn vì:** `input` không kế thừa `font-family` từ `body`. Stylesheet mặc định của trình duyệt gán cho ô nhập phông riêng của hệ thống, nên nó không dùng Lexend như nhãn, vốn kế thừa từ `body`.

Số tệp không bằng số độ đậm vì Google chia mỗi phông thành nhiều tệp theo bảng chữ (vietnamese, latin-ext, latin) và trình duyệt chỉ tải bảng chữ mà trang dùng. `dat-lich.html` nhiều hơn `index.html` 1 tệp Literata vì tiêu đề của trang này cần thêm một bảng chữ.
