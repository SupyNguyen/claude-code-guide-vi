# Sổ tay Claude Code cho người mới bắt đầu

> Tài liệu này dành cho người **chưa biết gì** về dòng lệnh / lập trình. Mỗi thuật ngữ đều được giải thích từ đầu, có ví dụ thực tế.

---

## Mục lục

- [Phần 0: Hiểu các từ ngữ cơ bản trước khi đọc](#phần-0-hiểu-các-từ-ngữ-cơ-bản-trước-khi-đọc)
- [Phần 1: CLI flags — Tùy chọn khi mở Claude từ Terminal](#phần-1-cli-flags--tùy-chọn-khi-mở-claude-từ-terminal)
- [Phần 2: Slash commands — Lệnh gõ trong cửa sổ chat](#phần-2-slash-commands--lệnh-gõ-trong-cửa-sổ-chat)
- [Phần 3: Phím tắt và ký tự đặc biệt](#phần-3-phím-tắt-và-ký-tự-đặc-biệt)
- [Phần 4: Hooks và file settings.json — Tùy chỉnh nâng cao](#phần-4-hooks-và-file-settingsjson--tùy-chỉnh-nâng-cao)

---

## Phần 0: Hiểu các từ ngữ cơ bản trước khi đọc

Trước khi đi vào các lệnh, hãy nắm vài từ căn bản. Nếu bạn đã biết, bỏ qua phần này.

### Terminal là gì?
**Terminal** (còn gọi là "cửa sổ dòng lệnh") là cái cửa sổ màu đen/trắng mà bạn có thể gõ chữ vào để ra lệnh cho máy tính. Trên macOS có app tên là **Terminal** sẵn trong máy. Trên Windows thì có **PowerShell** hoặc **Windows Terminal**.

Khác với khi bạn click chuột vào icon ứng dụng, ở Terminal bạn **gõ tên lệnh** rồi nhấn Enter để máy chạy.

### Lệnh (Command) là gì?
**Lệnh** là một dòng chữ bạn gõ vào Terminal để bảo máy làm gì đó. Ví dụ:
- `ls` → liệt kê file trong thư mục hiện tại
- `cd Documents` → đi vào thư mục tên Documents
- `claude` → mở Claude Code

### Flag (cờ) là gì?
**Flag** là phần "tùy chọn" thêm vào sau lệnh, thường bắt đầu bằng `--` (hai gạch ngang) hoặc `-` (một gạch ngang). Flag dùng để bảo lệnh đó hoạt động khác với mặc định.

Ví dụ: `claude --resume` thì `--resume` là flag bảo Claude mở lại cuộc trò chuyện cũ.

### Slash command là gì?
**Slash** là dấu `/` (gạch chéo). **Slash command** là lệnh bắt đầu bằng `/` mà bạn gõ **bên trong** cửa sổ chat của Claude (sau khi đã mở Claude rồi), khác với flag (gõ ở Terminal trước khi mở Claude).

Ví dụ: trong chat Claude bạn gõ `/help` để xem hướng dẫn.

### File settings.json là gì?
Là một file lưu các cài đặt của Claude. File này nằm trong thư mục `.claude/` ở máy bạn. Bạn có thể mở bằng bất kỳ trình soạn thảo văn bản nào (TextEdit, VS Code...) và chỉnh sửa.

---

## Phần 1: CLI flags — Tùy chọn khi mở Claude từ Terminal

Đây là các flag bạn gõ **ở Terminal**, ngay sau từ `claude`, **trước khi vào chat**.

Cách sử dụng chung:
```
claude [flag] [nội dung nếu có]
```

### 1.1. Mở và tiếp tục cuộc trò chuyện

#### `claude`
Mở Claude Code mới trong thư mục hiện tại.
```bash
claude
```

#### `claude "câu hỏi của bạn"`
Mở Claude với câu hỏi sẵn.
```bash
claude "viết cho tao đoạn code python in Hello World"
```

#### `claude --continue` (viết tắt: `-c`)
Tiếp tục cuộc trò chuyện gần nhất bạn vừa thoát.
```bash
claude --continue
```
**Khi nào dùng:** Khi bạn lỡ tắt Claude và muốn quay lại đúng chỗ cũ.

#### `claude --resume`
Hiện danh sách các cuộc trò chuyện cũ để bạn chọn cái muốn mở lại.
```bash
claude --resume
```
**Khác với `--continue`:** `--continue` mở luôn cuộc gần nhất, còn `--resume` cho bạn chọn từ danh sách.

### 1.2. Chọn model (chọn "bộ não" cho Claude)

Claude có nhiều phiên bản (gọi là **model**), giống như xe có nhiều dòng. Phiên bản mạnh hơn thì thông minh hơn nhưng tốn tiền hơn.

#### `--model <tên model>`
Chỉ định dùng model nào.
```bash
claude --model opus
claude --model sonnet
claude --model haiku
```
- **opus** = mạnh nhất, đắt nhất
- **sonnet** = cân bằng
- **haiku** = nhanh, rẻ

#### `--effort <mức>`
Mức "suy nghĩ kỹ" của Claude. Suy nghĩ kỹ hơn thì câu trả lời chất lượng hơn nhưng chậm hơn.
```bash
claude --effort high
```
Các mức: `low`, `medium`, `high`, `xhigh`, `max`

### 1.3. Chạy nhanh không cần mở chat

#### `--print` (viết tắt: `-p`)
Chạy một câu hỏi rồi in kết quả ra Terminal và thoát luôn, **không mở giao diện chat**.
```bash
claude --print "1+1 bằng mấy?"
```
**Khi nào dùng:** Khi bạn chỉ cần câu trả lời nhanh, không muốn ngồi chat dài.

#### `--output-format <kiểu>`
Định dạng đầu ra. Hữu ích khi dùng `--print`.
```bash
claude --print "tên các thủ đô ASEAN" --output-format json
```
Các kiểu: `text` (mặc định, chữ thường), `json` (định dạng dữ liệu cho lập trình), `stream-json` (nhận từng phần).

### 1.4. Cho Claude truy cập thư mục

Mặc định Claude chỉ thấy file trong thư mục bạn mở nó. Muốn cho nó thấy thêm chỗ khác:

#### `--add-dir <đường dẫn>`
Cho phép Claude đọc thêm thư mục khác.
```bash
claude --add-dir ~/Documents/du-an-khac
```

### 1.5. Quản lý quyền (permissions)

Khi Claude muốn chạy lệnh hoặc sửa file, mặc định nó sẽ hỏi bạn trước. Bạn có thể đổi cách hỏi:

#### `--permission-mode <chế độ>`
```bash
claude --permission-mode plan
claude --permission-mode acceptEdits
```
Các chế độ:
- `default` — hỏi từng lần (an toàn nhất)
- `acceptEdits` — tự đồng ý mọi thao tác sửa file
- `plan` — Claude phải lên kế hoạch trước, bạn duyệt rồi mới làm
- `bypassPermissions` — bỏ qua hết, không hỏi gì (NGUY HIỂM)

#### `--dangerously-skip-permissions`
**Bỏ qua hết mọi câu hỏi xin phép.** Claude muốn làm gì cũng được, không hỏi bạn.

```bash
claude --dangerously-skip-permissions
```

⚠️ **CẢNH BÁO:** Tên flag có chữ "dangerously" (nguy hiểm) là có lý do. Ở chế độ này, nếu Claude bị nhầm hoặc bị lừa, nó có thể xóa file, gửi dữ liệu ra ngoài, chạy lệnh phá hệ thống mà không hỏi bạn câu nào.

**Chỉ dùng khi:**
- Bạn đang chạy trong môi trường cách ly (sandbox, máy ảo, container Docker)
- Bạn hiểu rõ rủi ro
- Bạn không chứa dữ liệu quan trọng trong thư mục đó

**Đừng dùng khi:** Bạn đang chạy trên máy chính, đang ở thư mục có code/file quan trọng, đang ở trên home folder.

#### `--allowed-tools "<danh sách tool>"`
Chỉ cho Claude dùng những tool bạn liệt kê.
```bash
claude --allowed-tools "Read Edit Bash(npm *)"
```
Ý nghĩa: chỉ cho phép đọc file (`Read`), sửa file (`Edit`), và chạy lệnh bắt đầu bằng `npm` (`Bash(npm *)`).

#### `--disallowed-tools "<danh sách>"`
Cấm các tool này.
```bash
claude --disallowed-tools "Bash(rm *) Bash(curl *)"
```
Ý nghĩa: cấm xóa file và cấm tải dữ liệu từ mạng.

### 1.6. Tùy chỉnh "tính cách" Claude

#### `--system-prompt "<nội dung>"`
Đặt lại hoàn toàn hướng dẫn gốc cho Claude.
```bash
claude --system-prompt "Bạn là chuyên gia Rust, luôn trả lời bằng tiếng Việt"
```

#### `--append-system-prompt "<nội dung>"`
Thêm vào hướng dẫn gốc, không thay thế.
```bash
claude --append-system-prompt "Luôn dùng dấu cách 4 ký tự thay vì tab"
```

### 1.7. File cấu hình và MCP

#### `--settings <đường dẫn file>`
Dùng file settings tùy chỉnh thay vì file mặc định.
```bash
claude --settings ~/cau-hinh-rieng.json
```

#### `--mcp-config <file>`
Nạp các "server MCP" — các tool bên ngoài cắm thêm vào Claude (ví dụ kết nối Gmail, Notion, database...).
```bash
claude --mcp-config ~/mcp-servers.json
```

### 1.8. Debug và chẩn đoán

#### `--debug` (viết tắt: `-d`)
Bật ghi log chi tiết để xem Claude đang làm gì.
```bash
claude --debug
```

#### `--verbose`
Hiện chi tiết hơn trong cửa sổ chat.

### 1.9. Các lệnh con (subcommands)

Đây là các "lệnh con" của `claude`, dùng để quản lý Claude chứ không phải để chat.

| Lệnh | Tác dụng | Ví dụ |
|------|----------|-------|
| `claude --help` | Hiện toàn bộ hướng dẫn flag | `claude --help` |
| `claude --version` | Xem phiên bản hiện tại | `claude --version` |
| `claude doctor` | Kiểm tra cài đặt có vấn đề gì không | `claude doctor` |
| `claude update` | Cập nhật Claude lên bản mới | `claude update` |
| `claude config` | Mở giao diện cài đặt | `claude config` |
| `claude mcp add <tên>` | Thêm server MCP | `claude mcp add gmail` |
| `claude mcp list` | Xem các MCP đã cài | `claude mcp list` |
| `claude mcp remove <tên>` | Xóa MCP | `claude mcp remove gmail` |
| `claude setup-token` | Tạo token đăng nhập dài hạn | `claude setup-token` |
| `claude install` | Cài đặt lại Claude Code | `claude install` |

---

## Phần 2: Slash commands — Lệnh gõ trong cửa sổ chat

**Quan trọng:** Đây là các lệnh gõ **bên trong** chat Claude (sau khi bạn đã mở Claude), bắt đầu bằng dấu `/`. Khi bạn gõ `/`, một danh sách lệnh sẽ hiện lên cho bạn chọn.

### 2.1. Quản lý phiên chat

#### `/help`
Hiện danh sách lệnh và hướng dẫn dùng.

#### `/exit` hoặc `/quit`
Thoát khỏi Claude.

#### `/clear` (hoặc `/new`, `/reset`)
Xóa hết cuộc trò chuyện hiện tại, bắt đầu lại từ đầu.
**Khi nào dùng:** Khi đã đổi sang chủ đề khác và muốn Claude quên hết để khỏi nhầm lẫn.

#### `/resume`
Mở lại cuộc trò chuyện cũ (chọn từ danh sách).

#### `/branch` (hoặc `/fork`)
Tạo một "nhánh" mới từ cuộc chat hiện tại — giống như phiên bản song song để thử cách khác.

#### `/rename <tên mới>`
Đổi tên phiên chat hiện tại để dễ tìm sau.

### 2.2. Đổi model trong lúc đang chat

#### `/model`
Đổi sang model khác giữa chừng.

#### `/effort <mức>`
Đổi mức "suy nghĩ kỹ".

### 2.3. Quản lý quyền và thư mục

#### `/permissions`
Xem và sửa danh sách những gì Claude được phép / phải hỏi / bị cấm làm.

#### `/add-dir <đường dẫn>`
Cho phép Claude đọc thêm thư mục mới ngay trong phiên hiện tại.

### 2.4. Quản lý ngữ cảnh (context)

**Context** là toàn bộ những gì Claude đang "nhớ" trong cuộc chat. Càng dài thì nó càng tốn dung lượng và có khi bị quên đầu.

#### `/compact [hướng dẫn nén]`
Nén lại cuộc trò chuyện thành bản tóm tắt ngắn để tiết kiệm dung lượng.
```
/compact giữ lại phần liên quan đến file authentication
```

#### `/context`
Xem hiện đang dùng bao nhiêu phần trăm dung lượng context.

#### `/export <tên file>`
Lưu cuộc trò chuyện ra file văn bản.
```
/export chat-ngay-hom-nay.txt
```

#### `/copy [N]`
Copy câu trả lời thứ N của Claude vào clipboard. Không có N thì copy câu cuối.

### 2.5. Xem và quay lui

#### `/diff`
Mở giao diện xem những gì Claude vừa sửa trong file.

#### `/rewind` (hoặc `/undo`, `/checkpoint`)
Quay lui lại một bước — hủy những gì Claude vừa làm.

### 2.6. Cài đặt giao diện

#### `/config` (hoặc `/settings`)
Mở bảng cài đặt.

#### `/theme`
Đổi màu giao diện (tối/sáng/màu).

#### `/keybindings`
Tùy chỉnh phím tắt.

#### `/statusline`
Cấu hình thanh trạng thái phía dưới.

### 2.7. Thông tin và chi phí

#### `/status`
Xem trạng thái hiện tại của session.

#### `/usage` (hoặc `/cost`, `/stats`)
Xem phiên này đã tốn bao nhiêu tiền và token.

#### `/doctor`
Chẩn đoán xem cài đặt có vấn đề gì không. Nhấn `f` để tự sửa.

#### `/release-notes`
Xem có gì mới trong phiên bản này.

### 2.8. Tác nhân (agents) và kỹ năng (skills)

#### `/agents`
Quản lý các "trợ lý phụ" (subagent) — những Claude con chuyên việc cụ thể.

#### `/skills`
Liệt kê các skill đang dùng được.

#### `/plan <mô tả>`
Vào chế độ "lập kế hoạch" — Claude phải vẽ ra kế hoạch trước, bạn duyệt rồi mới thực hiện.

### 2.9. Git và GitHub

#### `/review [PR]`
Review (đánh giá) một pull request.
```
/review 123
```

#### `/install-github-app`
Cài Claude làm bot tự động cho repo GitHub của bạn.

#### `/security-review`
Quét lỗ hổng bảo mật trong các thay đổi đang chờ commit.

### 2.10. Bộ nhớ (memory)

#### `/memory`
Mở file CLAUDE.md để chỉnh sửa các "ghi chú lâu dài" cho Claude.

#### `/init`
Tạo file CLAUDE.md mới cho dự án — Claude sẽ tự đọc cấu trúc dự án và viết hướng dẫn.

### 2.11. Tác vụ nền và lập lịch

#### `/tasks` (hoặc `/bashes`)
Xem danh sách tác vụ đang chạy ngầm.

#### `/schedule <mô tả>` (hoặc `/routines`)
Tạo lịch cho Claude tự chạy định kỳ.
```
/schedule mỗi sáng 9h kiểm tra mail mới
```

#### `/loop [thời gian] <prompt>`
Chạy lặp lại một prompt theo chu kỳ.
```
/loop 5m /review kiểm tra trạng thái build
```

### 2.12. Tích hợp IDE và Desktop

#### `/ide`
Quản lý kết nối với VS Code, Cursor, JetBrains...

#### `/terminal-setup`
Cấu hình phím tắt cho terminal.

#### `/desktop` (hoặc `/app`)
Chuyển phiên hiện tại sang ứng dụng Claude Code Desktop.

### 2.13. Đăng nhập và tài khoản

| Lệnh | Tác dụng |
|------|----------|
| `/login` | Đăng nhập tài khoản Anthropic |
| `/logout` | Đăng xuất |
| `/upgrade` | Mở trang nâng cấp gói |
| `/feedback` hoặc `/bug` | Gửi phản hồi/báo lỗi |
| `/privacy-settings` | Xem cài đặt riêng tư |

### 2.14. Skill nâng cao (bundled skills)

#### `/simplify`
Cho 3 agent cùng review code và sửa các vấn đề chất lượng.

#### `/batch <hướng dẫn>`
Phối hợp 5-30 agent cùng làm thay đổi quy mô lớn.

#### `/fewer-permission-prompts`
Quét xem các lệnh nào bạn hay phải bấm OK, rồi tự thêm vào danh sách cho phép.

#### `/fast [on|off]`
Bật/tắt chế độ chạy nhanh (chỉ có với Opus 4.6).

### 2.15. Plugin và Chrome

#### `/plugin`
Quản lý các plugin của Claude Code.

#### `/chrome`
Cấu hình tích hợp với trình duyệt Chrome.

---

## Phần 3: Phím tắt và ký tự đặc biệt

### 3.1. Phím tắt cơ bản

| Phím | Tác dụng |
|------|----------|
| `Ctrl+C` | Hủy thao tác đang gõ hoặc dừng Claude đang trả lời |
| `Ctrl+D` | Thoát Claude (giống `/exit`) |
| `Ctrl+L` | Vẽ lại màn hình (khi bị rối loạn) |
| `?` | Xem nhanh các phím tắt khả dụng |

### 3.2. Soạn tin nhắn nhiều dòng

Bình thường nhấn Enter là gửi tin. Để xuống dòng mà không gửi, dùng:

| Phím | Tác dụng |
|------|----------|
| `Shift+Enter` | Xuống dòng (cách phổ biến) |
| `Option+Enter` (macOS) hoặc `Alt+Enter` | Xuống dòng |
| `Ctrl+J` | Xuống dòng (hoạt động ở mọi terminal) |
| `\` rồi `Enter` | Xuống dòng (trick gõ tay) |

### 3.3. Di chuyển con trỏ trong dòng đang gõ

| Phím | Tác dụng |
|------|----------|
| `Ctrl+A` | Nhảy về đầu dòng |
| `Ctrl+E` | Nhảy về cuối dòng |
| `Alt+B` | Lùi 1 từ |
| `Alt+F` | Tiến 1 từ |
| `Ctrl+K` | Xóa từ con trỏ đến cuối dòng |
| `Ctrl+U` | Xóa từ con trỏ đến đầu dòng |
| `Ctrl+W` | Xóa 1 từ phía trước |
| `Ctrl+Y` | Dán lại đoạn vừa xóa |

### 3.4. Đổi chế độ và model giữa chừng

| Phím | Tác dụng |
|------|----------|
| `Shift+Tab` | Chuyển nhanh giữa các chế độ permission |
| `Option+P` (mac) hoặc `Alt+P` | Đổi model nhanh |
| `Option+T` hoặc `Alt+T` | Bật/tắt extended thinking (suy nghĩ sâu) |
| `Option+O` hoặc `Alt+O` | Bật/tắt fast mode |

### 3.5. Lịch sử và hiển thị

| Phím | Tác dụng |
|------|----------|
| `↑` / `↓` (mũi tên lên/xuống) | Duyệt lịch sử tin nhắn đã gõ |
| `Ctrl+R` | Tìm trong lịch sử |
| `Ctrl+O` | Mở chế độ xem toàn bộ transcript |
| `Ctrl+B` | Đẩy tác vụ chạy nền |
| `Ctrl+T` | Bật/tắt danh sách task |
| `Esc Esc` (nhấn 2 lần) | Quay lui hoặc tóm tắt |

### 3.6. Ảnh và voice

| Phím / hành động | Tác dụng |
|------------------|----------|
| `Ctrl+V` / `Cmd+V` | Dán ảnh từ clipboard vào chat |
| Kéo thả file ảnh | Đính kèm ảnh từ máy tính |
| Giữ phím `Space` | Dùng giọng nói (voice dictation) |

### 3.7. Ký tự đặc biệt đầu dòng

Đây là 4 ký tự "ma thuật" khi gõ ở **đầu** tin nhắn:

#### `/` — Slash command
Kích hoạt menu lệnh. Đã giải thích ở Phần 2.

#### `!` — Chế độ bash
Chạy thẳng lệnh shell **không qua Claude**, kết quả hiện luôn trong chat.
```
! ls -la
! git status
! npm install
```
**Khi nào dùng:** Khi bạn muốn chạy nhanh một lệnh terminal mà không cần Claude xử lý.

#### `@` — Tham chiếu file
Tự động hoàn thành đường dẫn file. Gõ `@` rồi bắt đầu gõ tên file, Claude sẽ gợi ý.
```
@src/app.js cho tao xem function login
```

#### `#` — Ghi nhớ vào memory
Lưu một ghi chú vào bộ nhớ dài hạn của Claude.

### 3.8. Phím trong transcript viewer (`Ctrl+O`)

| Phím | Tác dụng |
|------|----------|
| `Ctrl+E` | Hiện/ẩn nội dung đầy đủ |
| `[` | Ghi cuộc trò chuyện vào scrollback |
| `v` | Mở trong editor mặc định |
| `q` / `Esc` / `Ctrl+C` | Thoát transcript |

---

## Phần 4: Hooks và file settings.json — Tùy chỉnh nâng cao

### 4.1. File settings.json là gì? Nằm ở đâu?

`settings.json` là file lưu cài đặt của Claude. Có 3 vị trí, mỗi vị trí có ý nghĩa khác nhau:

| Đường dẫn | Phạm vi | Có chia sẻ với team không? |
|-----------|---------|----------------------------|
| `~/.claude/settings.json` | Áp dụng cho **mọi dự án** trên máy bạn | Không, chỉ máy bạn |
| `<thư mục dự án>/.claude/settings.json` | Chỉ cho **dự án này** | Có (commit lên git để team dùng chung) |
| `<thư mục dự án>/.claude/settings.local.json` | Chỉ cho **dự án này, máy này** | Không (tự động bị git ignore) |

**Thứ tự ưu tiên** (cái sau ghi đè cái trước):
1. Mặc định gốc của Claude
2. `~/.claude/settings.json` (user)
3. `<dự án>/.claude/settings.json` (project)
4. `<dự án>/.claude/settings.local.json` (local)
5. Flag bạn gõ ở Terminal khi mở Claude

### 4.2. Cấu trúc file settings.json

File này viết bằng định dạng **JSON** — kiểu chữ với dấu ngoặc nhọn `{}` và cặp `"key": "value"`.

Ví dụ tối giản:
```json
{
  "model": "claude-sonnet-4-6",
  "theme": "dark",
  "permissions": {
    "allow": ["Bash(npm *)", "Read"],
    "deny": ["Bash(rm -rf *)"]
  }
}
```

### 4.3. Các key (cài đặt) chính

#### Model và mức suy nghĩ
- `"model"` — Model mặc định khi mở Claude. Ví dụ: `"claude-opus-4-7"`
- `"effortLevel"` — Mức suy nghĩ mặc định. Ví dụ: `"high"`
- `"alwaysThinkingEnabled"` — Tự bật extended thinking (true/false)

#### Permissions (quyền)
- `"permissions.allow"` — Mảng các thao tác **luôn cho phép**, không hỏi
- `"permissions.ask"` — Mảng các thao tác **luôn hỏi**
- `"permissions.deny"` — Mảng các thao tác **luôn từ chối**
- `"permissions.defaultMode"` — Chế độ mặc định khi mở (`"default"`, `"acceptEdits"`, `"plan"`, `"bypassPermissions"`)
- `"permissions.additionalDirectories"` — Mảng thư mục thêm Claude được đọc

Cú pháp luật permission:
```
Bash(npm *)        → khớp lệnh bash bắt đầu bằng "npm"
Edit(src/*.ts)     → khớp việc sửa file .ts trong src
Read               → khớp mọi thao tác đọc
Bash|Edit|Read     → khớp bất cứ tool nào trong danh sách
```

#### Sandbox (cát chống tràn)
- `"sandbox.enabled"` — Bật chế độ sandbox cho bash (true/false)
- `"sandbox.filesystem.allowWrite"` — Mảng đường dẫn được phép ghi
- `"sandbox.filesystem.denyRead"` — Mảng đường dẫn cấm đọc
- `"sandbox.network.allowedDomains"` — Mảng tên miền được phép truy cập

#### Giao diện
- `"theme"` — `"dark"`, `"light"`, hoặc `"auto"`
- `"editorMode"` — `"vim"` hoặc `"normal"`
- `"tui"` — `"fullscreen"` hoặc `"default"`
- `"viewMode"` — `"verbose"` (chi tiết) hoặc `"focus"` (tập trung)
- `"statusLine"` — Lệnh shell sinh ra thanh trạng thái

#### Môi trường và auth
- `"env"` — Object chứa các biến môi trường, ví dụ: `{"FOO": "bar"}`
- `"apiKeyHelper"` — Đường dẫn tới script sinh API key tạm
- `"forceLoginMethod"` — Bắt buộc dùng phương thức đăng nhập cụ thể

#### Plugin và tích hợp
- `"enabledPlugins"` — Object bật/tắt từng plugin
- `"extraKnownMarketplaces"` — Mảng marketplace plugin thêm

#### Khác
- `"autoMemoryEnabled"` — Bật auto memory (true/false)
- `"cleanupPeriodDays"` — Số ngày giữ lịch sử session trước khi dọn
- `"includeCoAuthoredBy"` — Có thêm dòng "Co-Authored-By: Claude" vào commit không
- `"hooks"` — Cấu hình hooks (giải thích bên dưới)
- `"disableAllHooks"` — Tắt toàn bộ hooks (true/false)

### 4.4. Hooks là gì?

**Hook** (móc câu) là các đoạn lệnh mà Claude **tự động chạy** khi có sự kiện nào đó xảy ra. Ví dụ: mỗi khi Claude vừa sửa file `.ts`, tự động chạy `prettier` để format lại.

Hook khác với memory/preference ở chỗ: hook là **lệnh thật do hệ thống chạy**, không phải Claude tự nhớ rồi tự làm. Vì vậy hook luôn chạy đúng giờ, không quên.

### 4.5. Các sự kiện hook (hook events)

| Tên sự kiện | Khi nào kích hoạt |
|-------------|-------------------|
| `SessionStart` | Khi mở phiên Claude mới hoặc resume |
| `SessionEnd` | Khi đóng phiên |
| `UserPromptSubmit` | Khi bạn gửi 1 tin nhắn |
| `PreToolUse` | **Trước khi** Claude gọi 1 tool (có thể chặn lại) |
| `PostToolUse` | **Sau khi** tool chạy xong thành công |
| `PostToolUseFailure` | Sau khi tool chạy thất bại |
| `PermissionRequest` | Khi hộp thoại xin quyền hiện ra |
| `PermissionDenied` | Khi 1 tool bị từ chối ở chế độ auto |
| `Stop` | Khi Claude trả lời xong |
| `Notification` | Khi Claude muốn báo bạn |
| `SubagentStart` | Khi 1 subagent được sinh ra |
| `SubagentStop` | Khi subagent kết thúc |
| `ConfigChange` | Khi file cấu hình bị thay đổi |
| `CwdChanged` | Khi thư mục làm việc đổi |
| `FileChanged` | Khi 1 file bị đổi trên đĩa |
| `PreCompact` | Trước khi nén context |
| `PostCompact` | Sau khi nén xong |

### 4.6. Cấu trúc 1 hook

Ví dụ: Mỗi lần Claude sửa file `.ts`, tự chạy `prettier` để format.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "if": "Edit(*.ts)",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

Giải thích từng phần:
- `"PostToolUse"` — sự kiện kích hoạt (sau khi Claude xong 1 tool)
- `"matcher"` — chỉ chạy khi tool tên là `Edit` hoặc `Write`
- `"if"` — chỉ chạy khi đó là Edit file `.ts`
- `"type": "command"` — loại hook là chạy lệnh shell
- `"command"` — lệnh thực tế cần chạy

### 4.7. Các loại hook

| Loại | Tác dụng |
|------|----------|
| `"type": "command"` | Chạy lệnh shell |
| `"type": "http"` | Gửi POST request đến URL |
| `"type": "prompt"` | Hỏi LLM 1 câu (single-turn) |
| `"type": "agent"` | Chạy 1 agent nhiều lượt với tool |
| `"type": "mcp_tool"` | Gọi tool của 1 MCP server |

### 4.8. Mã thoát (exit code) của hook

Khi hook là `"command"`, exit code (mã thoát) quyết định kết quả:
- `0` → cho phép tiếp tục (mặc định)
- `2` → **chặn** thao tác, viết lý do ra `stderr`
- Khác → lỗi, nhưng vẫn cho tiếp tục

### 4.9. Ví dụ thực tế các hook hữu ích

**1. Tự format code Python sau khi sửa:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "if": "Edit(*.py)",
        "hooks": [{ "type": "command", "command": "black ." }]
      }
    ]
  }
}
```

**2. Cấm Claude xóa file `.env`:**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "if": "Bash(*rm*.env*)",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Cấm xóa file .env!' >&2; exit 2"
          }
        ]
      }
    ]
  }
}
```

**3. Phát âm thanh khi Claude trả lời xong:**
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [{ "type": "command", "command": "afplay /System/Library/Sounds/Glass.aiff" }]
      }
    ]
  }
}
```

---

## Phụ lục: Cheatsheet nhanh

### 5 lệnh terminal thường dùng nhất
```bash
claude                         # Mở chat mới
claude --continue              # Tiếp cuộc cũ gần nhất
claude --resume                # Chọn cuộc cũ từ danh sách
claude --print "câu hỏi"       # Hỏi nhanh không mở chat
claude doctor                  # Kiểm tra sức khỏe cài đặt
```

### 5 slash command thường dùng nhất
```
/help              # Xem hướng dẫn
/clear             # Xóa chat, làm lại từ đầu
/model             # Đổi model
/compact           # Nén bớt cho gọn context
/usage             # Xem hết bao nhiêu tiền
```

### 5 phím tắt nên thuộc
```
Ctrl+C             # Hủy / dừng
Shift+Tab          # Đổi chế độ permission
Shift+Enter        # Xuống dòng (không gửi)
Esc Esc            # Quay lui
!                  # (đầu dòng) chạy thẳng lệnh shell
```

---

## Tham khảo

- Trang chính thức: <https://docs.claude.com/en/docs/claude-code/>
- Báo lỗi / góp ý: <https://github.com/anthropics/claude-code/issues>

---

> Tài liệu được biên soạn cho người Việt mới làm quen với Claude Code.  
> Cập nhật lần cuối: tháng 5, 2026.
