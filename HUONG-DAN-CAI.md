# Hướng dẫn cài "Bộ não thứ 2", bản dùng chung, phiên bản 2.0

Bộ này gồm một **kho mẫu** (khung làm việc trong Obsidian, chưa có dữ liệu) và **6 kỹ năng** cho Claude. Không có dữ liệu, số liệu hay văn bản của ai.

Bước 1 đến bước 4 là đủ để dùng. Các bước sau cần tới đâu làm tới đó; riêng bước 9 (rà soát mỗi quý) nên làm đều.

## Cần chuẩn bị

1. Tài khoản Claude của riêng mình, đã bật **Code execution and file creation** (Settings › Capabilities).
2. Ứng dụng Claude trên máy tính, tải tại https://claude.ai/download.
3. Obsidian, miễn phí: https://obsidian.md.

**Máy của cơ quan:** hỏi bộ phận công nghệ thông tin và xem quy chế an toàn thông tin trước khi cài.

## Bước 1. Đặt kho

1. Giải nén tệp zip. Chép thư mục `kho-mau/Second Brain` ra Desktop hoặc nơi mình muốn. **Không** để trong thư mục OneDrive, Google Drive.
2. Mở Obsidian › **Open folder as vault** › chọn thư mục `Second Brain`.
3. Settings › Core plugins: kiểm tra đã bật **Templates**, **Daily notes**, **Bases**. Không cần plugin cộng đồng.
4. Kho có hai thư mục ẩn là `.obsidian` và `.claude`. Chép cả thư mục `Second Brain` thì hai thư mục này đi theo.

## Bước 2. Điền thông tin của mình

Tìm các chỗ bôi vàng hoặc có dấu `[ ... ]`:

1. `01-ho-so/ve-toi.md`: công việc, **cách Claude gọi mình**, người ký thường dùng.
2. `06-tri-thuc/co-quan-to-chuc.md`: tên cơ quan, người ký, đầu mối. Chỗ còn trống thì Claude hỏi, không đoán.
3. Dùng bộ dựng Word: mở `03-du-an/van-ban-hanh-chinh/bo-dung/nd30.js`, tìm `coQuan` và `[Địa danh]`, thay bằng tên cơ quan, địa danh của mình.
4. Văn bản pháp luật hay dùng: tải bản chính thức, thả vào `04-cho-nap/tai-lieu-moi/` rồi nhắn Claude "nạp tài liệu".

## Bước 3. Cài kỹ năng vào tài khoản Claude

Thư mục `skills/` có 6 tệp `.zip`, mỗi tệp một kỹ năng. **Tải lên nguyên tệp zip, không cần giải nén.**

1. Mở https://claude.ai/plugins › **Add** › **Upload plugin** › chọn tệp `.zip`. Tài khoản còn giao diện cũ thì vào Customize › Skills › **+** › Create skill › Upload a skill.
2. Làm lần lượt từng tệp. Chỉ cần tải kỹ năng mình dùng.

Anthropic có thể đổi tên nút; nếu không thấy thì xem hướng dẫn chính thức: https://support.claude.com/en/articles/12512180-use-skills-in-claude

| Kỹ năng | Dùng cho |
| --- | --- |
| `van-ban-hanh-chinh-nd30` | Văn bản hành chính theo Nghị định 30/2020/NĐ-CP |
| `bao-cao-so-lieu` | Báo cáo có số liệu: đối soát, tính lại tỷ lệ, viết nhận định |
| `doc-pdf-anh` | **Mới.** Đọc PDF, bản quét, ảnh chụp văn bản; đánh dấu chỗ nghi sai |
| `van-ban-chi-bo` | Văn bản chi bộ, đảng uỷ cơ sở (không cần thì bỏ qua) |
| `truyen-thong-hinh-anh` | Bài viết, hình ảnh, slide, phim ngắn |
| `lam-sach-toi-uu-du-an` | Rà soát kho hằng quý cho gọn |

## Bước 4. Bắt đầu dùng

1. Mở ứng dụng Claude, vào thẻ Code (hoặc Cowork), chọn thư mục `Second Brain`.
2. Giao việc bằng lời thường. Thử câu này trước: "Đọc CLAUDE.md và cho tôi biết kho đang thiếu thông tin gì."
3. Tài liệu mới thả vào `04-cho-nap/tai-lieu-moi/`, nhắn "nạp tài liệu".
4. Sản phẩm nằm ở `09-san-pham/<năm>/<dự án>/`, phiếu trình ở `02-cong-viec/trinh-duyet/`. Chỉ người dùng đổi trạng thái phiếu sang `da-duyet`.
5. Muốn dùng lệnh tắt như `/nap`, `/giaoviec`: chép các tệp trong `_cai-dat/commands/` vào `.claude/commands/`.
6. Dùng Claude theo Dự án (Project): chép mẫu ở `_cai-dat/chi-dan-du-an-mau.md` vào ô Chỉ dẫn của dự án.

## Bước 5. Đọc PDF, ảnh (kỹ năng `doc-pdf-anh`)

Đưa tệp cho Claude và nói "đọc tệp này". Kỹ năng tách chữ, đánh dấu `⟦…⟧` chỗ máy đọc chưa chắc, rồi Claude xem ảnh gốc để sửa.

- Trang quét cần Claude tải bộ nhận dạng chữ trong môi trường làm việc của nó. Mạng bị chặn thì Claude đọc bằng mắt từng trang và báo lại.
- **Giới hạn đã đo:** thử trên 20 trang quét, máy đánh dấu 350 chỗ nghi; không có con số nào sai mà không bị đánh dấu, nhưng có chỗ **bỏ sót** số hiệu, ngày ký, và chừng 15 từ sai dấu lọt qua. Vì vậy số hiệu, ngày, số tiền, tên người ký luôn phải so với bản gốc.
- Không đưa tài liệu mật cho AI đọc.

## Bước 6. Mở máy từ xa (tùy chọn)

Xem `mo-may-tu-xa/HUONG-DAN-MO-MAY-TU-XA.md`. Nhắn một lệnh trên điện thoại để đánh thức máy đang **ngủ**, rồi giao việc cho Claude trên máy đó. Cần mạng dây, Wake on LAN và một thiết bị luôn bật để phát lệnh. Máy đã tắt hẳn thì cách này không mở được. Tác giả mới thử đạt trên một máy; hãy thử khi còn ngồi cạnh máy.

## Bước 7. Tổng kết tuần theo lịch (tùy chọn)

Trong ứng dụng Claude: thẻ Code › Scheduled › New task, chọn chạy trên máy này, chọn thư mục `Second Brain`, lịch hằng tuần, nội dung: "Đọc _cai-dat/lich/tong-ket-tuan.md và làm theo". Lịch chỉ chạy khi ứng dụng đang mở và máy thức. Chỉ đặt trên một máy.

## Bước 8. Đồng bộ hai máy bằng Syncthing (tùy chọn)

Dành cho người dùng cả máy cơ quan và máy xách tay. Syncthing là phần mềm mã nguồn mở, chép kho thẳng giữa hai máy, không qua đám mây.

1. Cài trên **máy cơ quan** trước, ghi lại mã máy (Device ID). Chạy thêm `-XemTruoc` để xem trước những gì sẽ thay đổi.
2. Mang **máy xách tay** lên cùng mạng, chạy kịch bản với mã máy cơ quan, rồi quay lại máy cơ quan khai mã máy xách tay.
3. Hai máy báo **Up to Date** là xong.

Nếp dùng cần nhớ:

- Hai máy chỉ đồng bộ khi **cùng bật, cùng một mạng**. Ở nhà vẫn làm bình thường, lên cơ quan thì gửi cho nhau.
- Chờ **Up to Date** rồi mới tắt máy mang về. Không sửa cùng một tệp trên hai máy khi chưa đồng bộ.
- Đồng bộ **không thay sao lưu**: xóa ở máy này thì máy kia cũng xóa. Bản cũ được giữ 30 ngày trong thư mục ẩn `.stversions`.

Tác giả đang dùng cách này trên hai máy của mình. Kịch bản trong bộ cài là bản viết lại cho người khác dùng, chưa chạy thử trên máy mới, nên hãy chạy `-XemTruoc` và sao lưu kho trước. Từng lệnh cụ thể: `dong-bo-syncthing/HUONG-DAN-SYNCTHING.md`.

## Bước 9. Rà soát mỗi quý để bộ não luôn gọn (nên làm)

Dùng lâu thì kho nào cũng đầy lên: quy tắc trùng nhau, việc xong còn nằm trong sổ, văn bản hết hiệu lực. Claude phải đọc nhiều hơn nên chậm hơn, tốn hạn mức hơn và dễ sót.

1. Ngay hôm cài, nhắn Claude: "Ghi vào sổ giao việc: rà soát kho, hạn tuần đầu của quý tới. Mỗi lần làm xong thì ghi tiếp hạn cho quý sau."
2. Đến hạn, nhắn **"rà soát kho"**. Kỹ năng `lam-sach-toi-uu-du-an` kiểm 13 mục: độ dài các tệp quy tắc, sổ giao việc, tài liệu chờ nạp, đường dẫn hỏng, quy tắc trùng, thông tin cá nhân lọt vào kho, tệp xung đột, căn cứ pháp lý hết hiệu lực, bản Syncthing mới.
3. Đọc bảng đề xuất, chọn mục đồng ý. Claude **chỉ sửa khi được duyệt**, sao lưu bản cũ trước, và chuyển tệp thừa vào `_cho-xoa/` chứ không xóa.
4. Tự xem `_cho-xoa/`, chắc chắn rồi mới xóa hẳn.

## Bước 10. Dựng file Word (tùy chọn)

- **Bộ dựng Word** cần Node.js: cài từ https://nodejs.org hoặc xem `cai-phan-mem/`, rồi chạy `npm install -g docx@9 jszip`. Không cài thì Claude vẫn soạn được Word bằng công cụ riêng.

## Lưu ý an toàn

- Nội dung Claude đọc được gửi lên máy chủ của Anthropic. **Không đưa tài liệu mật vào kho.**
- AI chỉ dự thảo và kiểm tra; người có thẩm quyền quyết định và ký.
- Sao lưu kho hằng tuần ra ổ ngoài.

## Đang dùng phiên bản 1.0

Đừng chép đè. Sao lưu kho cũ, đặt kho 2.0 cạnh kho cũ rồi nhắn Claude chuyển dần tài liệu sang theo cấu trúc mới. Kỹ năng trùng tên thì xóa bản cũ trong tài khoản Claude trước khi tải bản mới.

## Tác giả, giấy phép, góp ý

"Bộ não thứ 2", ý tưởng và thiết kế: **Nguyễn Minh Tuệ**. Chia sẻ miễn phí theo CC BY 4.0 (giữ tên tác giả khi chia sẻ lại; xem `GIOI-THIEU.md`, `GIAY-PHEP.md`). Góp ý qua Zalo **0948623678**. Bộ não chỉ dùng cho việc tử tế, phục vụ con người và cộng đồng; Claude được dặn từ chối việc trái pháp luật, trái đạo đức.
