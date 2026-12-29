# Hướng dẫn sử dụng web ai.culur.net

[ai.culur.net](https://ai.culur.net) là web app điều khiển máy đang chạy daemon `ai`. Bạn dùng nó để xem code, chạy terminal, chat với code agent và quản lý Git từ máy khác hoặc điện thoại.

> [!WARNING]
> Một trình duyệt đã ghép có thể chạy lệnh trên máy bạn. Chỉ ghép thiết bị của mình. Xem [Security](../README.md#-security).

Về ảnh trong tài liệu:

- Dữ liệu trong ảnh là dữ liệu mẫu.
- Ảnh desktop có kích thước 1440×900, ảnh mobile 390×844.
- Thanh địa chỉ thiết bị trong ảnh ghi port `17711` (bản phát triển). Bản cài mặc định dùng port `17700`.

## Mục lục

1. [Kết nối lần đầu](#1-kết-nối-lần-đầu)
2. [Bố cục màn hình](#2-bố-cục-màn-hình)
3. [Trang thiết bị](#3-trang-thiết-bị)
4. [Explorer](#4-explorer)
5. [Git](#5-git)
6. [Agents: chat với code agent](#6-agents-chat-với-code-agent)
7. [Terminal](#7-terminal)
8. [Tasks](#8-tasks)
9. [Checks](#9-checks)
10. [Orch](#10-orch)
11. [Pipelines](#11-pipelines)
12. [Preview](#12-preview)
13. [Xử lý sự cố](#13-xử-lý-sự-cố)

## 1. Kết nối lần đầu

Cài daemon `ai` trước theo [README](../README.md#-install), rồi chạy lệnh `ai` trên máy đó.

1. Mở web từ menu tray của `ai`, hoặc vào <https://ai.culur.net>.
2. Nhập `Backend Host` và `Port`. `Device slug` là tên bạn đặt cho kết nối này.
3. Bấm `Test Connection` và đọc ba dòng trạng thái.
4. Tạo mã mời trên máy chạy daemon.
5. Dán mã hoặc link vào ô `Invite code or link`, hoặc quét QR, rồi bấm `Connect`.

Lệnh tạo mã mời (PowerShell hoặc bash, thư mục bất kỳ):

```bash
ai invite
```

Link mời dùng được một lần và hết hạn sau 1 giờ. Thêm `--role operator` hoặc `--role viewer` để cấp vai trò khác `owner`.

| Dòng trạng thái | Khi báo lỗi thì làm gì                                             |
| :-------------- | :----------------------------------------------------------------- |
| `Server`        | Kiểm tra daemon đang chạy (`ai status`), host, port và firewall    |
| `HTTPS`         | Tải `ROOT CA` và cài vào thiết bị; nút `GUIDE` có hướng dẫn        |
| `Auth`          | Trình duyệt chưa ghép: nhập mã mời, hoặc bấm `Use passkey` nếu có  |

![Màn hình kết nối](images/desktop-connect.png)

Trên mobile, các ô nhập giống desktop:

![Màn hình kết nối trên mobile](images/mobile-connect.png)

## 2. Bố cục màn hình

| Vùng                   | Nội dung                                                                        |
| :--------------------- | :------------------------------------------------------------------------------ |
| Góc trên trái          | Tên thiết bị: mở trang thiết bị, chuyển giữa các máy đã lưu                     |
| Thanh trên cùng        | Tab workspace (thư mục dự án) và VM                                             |
| Góc trên phải          | Command palette, trạng thái kết nối, Git accounts                               |
| Thanh tab của workspace | `Explorer`, `Git`, `Orch`, `Agents`, `Terminal`, `Tasks`, `Checks`, `Pipelines`, `Preview` |
| Ba nút bên trái tab    | Ẩn/hiện panel danh sách, tạo mới (`+`), toàn màn hình                           |

Trên mobile, tab thu gọn thành icon và các workspace không đủ chỗ gộp vào nút `+N`.

### Command palette và phím tắt

Nhấn `Ctrl+K` hoặc `Ctrl+Shift+K` để tìm và chạy lệnh của màn hình đang mở.

| Phím                        | Việc                        |
| :-------------------------- | :-------------------------- |
| `Shift+/`                   | Xem danh sách phím tắt      |
| `Ctrl+B`                    | Ẩn/hiện panel danh sách     |
| `Ctrl+Alt+F`                | Toàn màn hình               |
| `Ctrl+Alt+N`                | Tạo agent mới               |
| `Ctrl+Alt+T`                | Tạo terminal mới            |
| `Ctrl+Alt+PgDn` / `PgUp`    | Tab sau / tab trước         |
| `Ctrl+Alt+Shift+PgDn` / `PgUp` | Workspace sau / trước    |

![Command palette](images/desktop-command-palette.png)

### Tạo session mới

Bấm `+` rồi chọn loại session:

- `New Terminal`: `CMD`, `PowerShell`, `Git Bash` (trên Windows).
- `VM terminal`, `VM terminal (sudo)`: terminal trên máy SSH đã khai báo.
- `Claude Code CLI`, `Antigravity CLI`, `Codex CLI`: agent chạy trong terminal.
- `Claude Chat`, `Antigravity Chat`: agent hiển thị dạng chat.
- `Claude Desktop`: session của app Claude Desktop.

![Menu tạo session mới](images/desktop-new-menu.png)

## 3. Trang thiết bị

Bấm tên thiết bị ở góc trên trái. Trang này có 7 tab.

### Info

Xem server, chứng chỉ, hệ điều hành, phần cứng, các công cụ đã cài và biểu đồ CPU, memory, network trực tiếp.

![Tab Info](images/desktop-device-info.png)

### Access

Chọn cách thiết bị khác truy cập daemon.

| Cách                    | Đặc điểm                                                                                      |
| :---------------------- | :-------------------------------------------------------------------------------------------- |
| `Tailscale certificate` | Dùng tên Tailscale với chứng chỉ Let's Encrypt, không cần cài Root CA                          |
| `Cloudflare Tunnel`     | URL public trên domain của bạn. Cloudflare đọc được nội dung; upload trên 100 MB không chạy    |
| `IP + Root CA`          | Luôn bật. Dùng IP LAN hoặc Tailscale; mỗi thiết bị phải cài Root CA của daemon                 |

Mỗi địa chỉ có nút copy, hiện QR và tạo link. `Rotate Root CA` tạo Root CA mới.

![Tab Access](images/desktop-device-access.png)

### Clients

Quản lý trình duyệt đã ghép.

- Đổi tên, đổi vai trò hoặc xoá thiết bị. Thiết bị bị xoá mất quyền ngay.
- `Pair new device`: tạo link mời cho thiết bị mới.
- `Add passkey`: trình duyệt giữ passkey này ghép được mà không cần mã mời.

![Tab Clients](images/desktop-device-clients.png)

### Workspaces

1. Chọn thư mục ở ô `Open a folder on this device`.
2. Sửa slug nếu muốn. Slug xuất hiện trong URL.
3. Bấm `Open Folder`.

Nút bút chì đổi tên. Nút thùng rác gỡ đăng ký; thư mục và session vẫn còn.

![Tab Workspaces](images/desktop-device-workspaces.png)

![Tab Workspaces trên mobile](images/mobile-device.png)

### VMs

`Add VM` khai báo máy SSH. Mỗi thẻ VM có nút mở terminal, mở file và menu `…`. `Enable sync` đồng bộ alias vào `~/.ssh/config`.

![Tab VMs](images/desktop-device-vms.png)

### MCP

Cho code agent trên chính máy đó dùng terminal và task của workspace qua MCP server `culur-ai`. Chọn agent (`Claude Code`, `Codex`, `Antigravity`, `rulesync`), rồi copy lệnh được sinh sẵn.

MCP chỉ nghe trên `localhost`. Giữ token MCP bí mật như mật khẩu.

![Tab MCP](images/desktop-device-mcp.png)

### Settings

| Nhóm        | Thiết lập                                                                           |
| :---------- | :---------------------------------------------------------------------------------- |
| `Providers` | API key cho Gemini (speech-to-text), LiteLLM (sửa transcript), VieNeu (đọc văn bản) |
| `Voice`     | Model, ngôn ngữ, từ vựng riêng, sửa transcript bằng LLM                             |
| `App`       | Đồng bộ bản nháp prompt, thông báo trình duyệt, cỡ nút                              |

> [!CAUTION]
> Với Gemini key của project miễn phí, Google có thể dùng audio và text để cải thiện sản phẩm. Đừng đọc mật khẩu hay tên khách hàng.

![Tab Settings](images/desktop-device-settings.png)

## 4. Explorer

Explorer để đọc code và tài liệu, không để sửa code.

- Cây file bên trái; chấm màu đánh dấu thư mục có thay đổi.
- File Markdown có hai chế độ `RAW TEXT` và `PREVIEW`, kể cả sơ đồ Mermaid.
- `Summarize and read` tóm tắt rồi đọc to nội dung.

![Explorer đang xem README](images/desktop-explorer.png)

![Explorer trên mobile](images/mobile-explorer.png)

## 5. Git

### Lịch sử và branch

- Panel trái: branch local, remote, tag, worktree, stash.
- Graph: lịch sử commit và các nhánh merge.
- Thanh trên: `Fetch`, `Pull`, `Push`, `Stash`, undo/redo, tìm kiếm.
- Click phải (mobile: nhấn giữ) vào nhãn branch hoặc commit để mở menu thao tác.

![Git graph](images/desktop-git.png)

![Git graph trên mobile](images/mobile-git.png)

### Stage và commit

1. Bấm dòng `Uncommitted changes` trên graph.
2. Bấm `+` để stage cả file. Hoặc mở diff và tick từng dòng.
3. Chuyển `Inline` / `Split` để đổi kiểu xem diff.
4. Nhập `Summary`, `Description` nếu cần, rồi bấm `Commit`.

Tick `Amend last commit` để sửa commit cuối.

![Diff và panel commit](images/desktop-git-changes.png)

## 6. Agents: chat với code agent

Tab `Agents` liệt kê session theo từng agent: Antigravity, Claude, Codex, Claude Desktop.

- Góc trên phải khung chat: chọn model và cài đặt của session.
- Nút `×` của session mở menu `Sleep` (tạm ngủ) hoặc `Close` (đóng, phải xác nhận).
- Di chuột vào prompt cũ (mobile: hiện sẵn) để rewind hoặc sửa prompt.

| Phím trong ô prompt | Việc                 |
| :------------------ | :------------------- |
| `Ctrl+Enter`        | Gửi                  |
| `Alt+Q`             | Đính kèm ảnh         |
| `Alt+S`             | Nhập bằng giọng nói  |
| `Alt+Enter`         | Chỉnh lại bản nháp   |

Nhập giọng nói cần khai báo provider ở [Settings](#settings).

![Chat với Claude](images/desktop-chat.png)

![Chat trên mobile](images/mobile-chat.png)

## 7. Terminal

Terminal chạy trên máy host. Đóng trình duyệt không làm mất session.

| Nút             | Việc                                           |
| :-------------- | :--------------------------------------------- |
| `Input filters` | Lọc phím gửi vào session                       |
| `1x`            | Đổi tốc độ cuộn                                |
| `Fit Window`    | Chỉnh kích thước terminal theo màn hình        |
| `Change size`   | Đặt kích thước thủ công                        |
| `Refresh`       | Vẽ lại màn hình                                |

Bàn phím ảo ở dưới có `ESC`, `TAB`, `CTRL`, `ALT`, `SHFT` và phím mũi tên. Trên mobile, bấm `Fit Window` trước khi gõ.

Đóng session bằng nút `×`, rồi bấm xác nhận lần nữa.

![Terminal](images/desktop-terminal.png)

![Terminal trên mobile](images/mobile-terminal.png)

## 8. Tasks

Task là lệnh đã lưu của workspace. Người dùng và agent dùng chung.

1. Bấm `+` trên panel `Tasks`.
2. Nhập `Command`.
3. Chọn `Kind`: `Service` (chạy liên tục, như dev server) hoặc `Once` (chạy xong thoát).
4. Chọn `Role` (`Dev`, `Deploy`, `Release`, `None`) và shell.
5. Mở `Advanced` nếu cần đặt tên, thư mục, biến môi trường, ready pattern hoặc ghi chú.

Chạy, dừng, chạy lại bằng nút cạnh tên task. Bấm tên task để xem log. Shell `CMD` không báo được exit code; dùng `PowerShell`, `bash` hoặc `zsh` khi cần.

![Tasks và log dev server](images/desktop-tasks.png)

![Danh sách task trên mobile](images/mobile-tasks.png)

## 9. Checks

Checks là các bước format, lint, typecheck, test của repo.

- `Uncommitted`: chạy trên file chưa commit.
- `All`: chạy trên cả workspace.
- `+` hoặc bút chì ở mục `Steps`: thêm hoặc sửa bước. Trong lệnh, `{files}` được thay bằng danh sách file.
- Chưa có bước nào: dùng `Survey` để đề xuất bước từ config của repo.
- `Runs`: chọn lần chạy để xem `Full log`.

![Checks sau khi chạy test](images/desktop-checks.png)

## 10. Orch

Orch chia việc lớn thành task và giao cho các worker agent.

1. Chọn model cho coordinator (agent điều phối) và cho worker.
2. Nhập yêu cầu đầu tiên (không bắt buộc).
3. Bấm `Open coordinator session`.
4. Chọn coordinator hoặc task ở panel trái để xem session.

Ảnh dưới là workspace chưa có queue (hàng đợi task).

![Orch khi chưa có queue](images/desktop-orch.png)

## 11. Pipelines

Tab này hiện CI pipeline khi remote `origin` của repo nằm trên GitHub hoặc Azure DevOps. Chọn `Branch` để xem branch hiện tại, `All` để xem tất cả.

Ảnh dưới là repo chưa có remote.

![Pipelines khi repo chưa có remote](images/desktop-pipelines.png)

## 12. Preview

Xem và điều khiển app đang chạy trên máy host.

| Mục             | Nội dung                                             |
| :-------------- | :--------------------------------------------------- |
| `Edge · 9222`   | Tab của Edge đang bật remote debugging ở port `9222` |
| `Edge Bookmark` | URL lưu sẵn                                          |
| `Android`       | Emulator và điện thoại; `Pair` để ghép máy thật      |

Chọn một mục trong danh sách để xem.

![Preview](images/desktop-preview.png)

## 13. Xử lý sự cố

| Triệu chứng                     | Cách xử lý                                                                         |
| :------------------------------ | :--------------------------------------------------------------------------------- |
| Web không tới được daemon       | Trên máy host, chạy `ai status`; kiểm tra port và firewall                         |
| Trình duyệt báo lỗi chứng chỉ   | Cài Root CA từ trang kết nối, hoặc dùng Tailscale certificate                      |
| Bị đòi mã mời lại               | Chạy `ai invite` và ghép lại                                                       |
| Cần xoá thiết bị khi không mở được web | Chạy `ai clients list`, rồi `ai clients remove <key-id>`                        |
| Cần xem log của daemon          | Chạy `ai logs --follow`                                                            |
