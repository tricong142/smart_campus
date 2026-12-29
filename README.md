# Smart Campus

**Đồ án Nhóm 2 · Lớp 68CS3 · Khoa Công nghệ thông tin · Trường Đại học Xây dựng Hà Nội**

Smart Campus dùng chung hồ sơ sinh viên cho ba hoạt động trong trường gồm mua hàng tại căn tin, gửi xe và điểm danh. Một lần quét thẻ có thể xác nhận danh tính, nhưng mỗi dịch vụ có điều kiện hoàn tất riêng. Căn tin cần ghi thu và xuất kho, bãi xe cần xác nhận xe đã qua cổng, còn lớp học cần ghi nhận đúng sinh viên trong đúng phiên.

[Chạy trên Windows](#chạy-trên-windows) · [Demo 8 phút](#demo-8-phút) · [Kiến trúc](#kiến-trúc) · [Thẻ MIFARE](#thẻ-mifare) · [Kiểm thử](#kiểm-thử) · [Đối chiếu báo cáo](#đối-chiếu-báo-cáo)

> **Phạm vi thử nghiệm.** Có thể chạy kịch bản phần mềm mà không cần đầu đọc. Nạp điểm dùng `MOCK`, cổng xe dùng `SIMULATOR`, khuôn mặt và OCR trong kịch bản dùng `DEMO`. Ví, tồn kho, lượt xe và bản ghi điểm danh được lưu trên PostgreSQL. Hệ thống dành cho môi trường phát triển và kiểm thử.

## Chạy trên Windows

Cần Git, PowerShell, **Node.js 24.x** kèm npm, **PostgreSQL 17** và **Flutter từ 3.38.0** với Dart `>=3.11.0 <4.0.0`. Kiểm tra phiên bản theo [backend/package.json](backend/package.json) và [flutter/app/pubspec.yaml](flutter/app/pubspec.yaml). Các lệnh dưới đây dùng Flutter trong `PATH` và PostgreSQL ở vị trí cài đặt mặc định.

```powershell
git clone https://github.com/tricong142/smart_campus.git
Set-Location smart_campus

New-Item -ItemType Directory -Force -Path .work | Out-Null
Push-Location backend
npm ci
Pop-Location

Push-Location flutter/app
flutter pub get
flutter build web --release --no-web-resources-cdn
Pop-Location

.\tools\start-campus.ps1
```

Nếu đã clone, bắt đầu từ bước tạo `.work` tại thư mục gốc repo. [Script khởi động](tools/start-campus.ps1) tạo cụm PostgreSQL cục bộ ở cổng `54332`, chạy migration, tạo dữ liệu mẫu và phục vụ bản Web đã build tại **[localhost:8081](http://localhost:8081)**. Có thể truyền `-PgBin` và `-Node` nếu cài công cụ ở vị trí khác.

Mở cửa sổ PowerShell thứ hai để kiểm tra API.

```powershell
Invoke-RestMethod http://localhost:8081/healthz
Invoke-RestMethod http://localhost:8081/readyz
```

- `/healthz` cho biết tiến trình API đang chạy. `/readyz` kiểm tra khả năng phục vụ với cơ sở dữ liệu. Nếu API phản hồi nhưng giao diện chưa xuất hiện, kiểm tra `flutter/app/build/web/index.html` rồi khởi động lại backend.
- Mở `.work/campus-access.txt` trên máy để lấy mật khẩu và PIN thử nghiệm. Các tài khoản gồm `student`, `student2`, `canteen`, `parking`, `lecturer` và `admin` với đuôi `@campus.test`. Dùng các cửa sổ trình duyệt có phiên đăng nhập riêng khi đổi vai trò.
- Dừng bằng `Ctrl+C` trong cửa sổ chạy script. Dữ liệu được giữ lại giữa các lần chạy. Không đưa `.work`, tệp môi trường, PIN, token thiết bị hoặc ảnh khuôn mặt vào Git.

<details>
<summary>Chạy bằng Docker Compose thay cho cụm PostgreSQL cục bộ</summary>

Cần Docker đang chạy và bản Flutter Web đã build. Từ thư mục gốc repo, tạo cấu hình một lần rồi khởi động các dịch vụ.

```powershell
node tools/init-compose.mjs
docker compose --env-file deploy/.env -f deploy/compose.yaml config --quiet
docker compose --env-file deploy/.env -f deploy/compose.yaml up --build -d
docker compose --env-file deploy/.env -f deploy/compose.yaml ps
```

Nếu đã có `deploy/.env`, bỏ qua bước khởi tạo. Truy cập [localhost:8080](http://localhost:8080) và sử dụng `.work/compose-access.txt`. Compose có cơ sở dữ liệu và tài khoản riêng. Dịch vụ AI thuộc profile `future-camera`.

Dừng dịch vụ và giữ lại volume dữ liệu bằng lệnh sau.

```powershell
docker compose --env-file deploy/.env -f deploy/compose.yaml down
```

Xem [cấu hình Compose](deploy/compose.yaml) và [hướng dẫn triển khai, sao lưu](docs/SETUP_SMART_CAMPUS.md).

</details>

## Demo 8 phút

Kịch bản theo mục 5.7 của báo cáo. Chọn sinh viên `DEMO001` có ví ban đầu bằng 0, sản phẩm `DEMO-01` còn 30 chiếc, lịch học hợp lệ và xe chưa có lượt gửi đang mở. Nếu đã chạy thử trước đó, ghi lại số dư và tồn kho đầu kỳ để so sánh mức thay đổi.

| Phút | Vai trò và thao tác | Kết quả cần quan sát |
| --- | --- | --- |
| 0–1 | Quản trị viên kiểm tra dữ liệu mẫu và thiết bị mô phỏng. | Có lớp tại `DEMO-A101` và đủ tài khoản cho các vai trò. |
| 1–2 | Sinh viên nạp 100.000 điểm theo tỷ lệ mẫu 1:1. Gửi lại cùng nội dung và cùng `Idempotency-Key` qua API. | Chỉ một lệnh nạp được ghi nhận. Ví có 100.000 điểm. |
| 2–4 | Thu ngân tạo đơn một bánh mì `DEMO-01`. Dùng `demo-pos`, mô phỏng nhận diện thành công và chọn luồng duyệt PIN qua API. | Đơn chuyển sang `COMPLETED`. Tồn kho còn 29, ví còn 85.000 điểm. |
| 4–6 | Nhân viên bãi xe ghi nhận biển `59-A1 123.45`. Ở cả chiều vào và ra, đợi `OPENED` rồi gửi `PASSAGE`. | Phí một lượt là 3.000 điểm. Chỉ hoàn tất thu phí khi xác nhận xe qua cổng ra. |
| 6–7 | Giảng viên mở phiên đúng phòng, mô phỏng hai lần điểm danh cho `DEMO001` rồi đóng phiên. | `DEMO001` có một bản ghi. `DEMO002` được ghi vắng nếu có trong danh sách và chưa điểm danh. |
| 7–8 | Sinh viên kiểm tra ví. Đối chiếu mã đơn, lượt xe và phiên học. | Ví đã ghi sổ **82.000 điểm**, không còn khoản giữ. |

**Vì sao phải xem cả khoản giữ?** Trước khi xe qua cổng ra, ví có 85.000 điểm đã ghi sổ, 3.000 đang giữ và 82.000 khả dụng. Sau khi thu, số đã ghi sổ giảm còn 82.000 và khoản giữ về 0. Số khả dụng giống nhau ở cả hai thời điểm.

Các tuyến nghiệp vụ dùng tiền tố `/api/v1`. Xem [khai báo API](backend/src/app.ts) và [ví dụ gửi yêu cầu](tools/smoke-compose.mjs). Khi thử lại cùng thao tác, giữ nguyên khóa và nội dung. Với thao tác mới, dùng khóa mới và `expectedVersion` hiện tại nếu tuyến yêu cầu.

## Kiến trúc

```mermaid
flowchart LR
    UI["Flutter Web / Android"] <-->|HTTP và Socket.IO| API["Node.js / Express"]
    ESP["ESP32 và đầu đọc RFID"] <-->|MQTT| Broker["MQTT broker"]
    Broker <--> Bridge["Cầu MQTT"]
    Bridge -->|HTTP| API
    API <--> DB[("PostgreSQL")]
    API <--> Face["Dịch vụ khuôn mặt Python"]
    DB --> Worker["Worker xử lý sự kiện"]
    Worker -->|Socket.IO| UI
    classDef mono fill:#fff,stroke:#111,color:#111
    class UI,API,ESP,Broker,Bridge,DB,Face,Worker mono
    linkStyle default stroke:#222
```

Sơ đồ thể hiện các thành phần logic. [backend/server.ts](backend/server.ts) khởi động API, worker và cầu MQTT trong cùng tiến trình. Cầu chỉ hoạt động khi có cấu hình MQTT. Nhánh đối sánh ảnh thật cần môi trường Python và mô hình tương ứng.

| Phân hệ | Mã nguồn | Quy tắc cần kiểm tra |
| --- | --- | --- |
| Giao diện và phân quyền | [Flutter](flutter/app/lib/main.dart) · [Xác thực](backend/src/auth.ts) | Kiểm tra vai trò trên máy chủ và phạm vi dữ liệu của người dùng. |
| Định danh | [Thiết bị](backend/src/devices.ts) · [Cầu MQTT](backend/src/mqtt-bridge.ts) | Sự kiện phải khớp thiết bị, ngữ cảnh và challenge. Xác nhận danh tính chưa làm thay đổi số dư. |
| Ví và căn tin | [Ví](backend/src/wallet.ts) · [Căn tin](backend/src/canteen.ts) | Phân biệt giữ điểm, thu và hoàn. Đối chiếu giao dịch ví với đơn hàng và tồn kho. |
| Bãi xe | [Xử lý lượt xe](backend/src/parking.ts) | Phân biệt lệnh mở cổng và sự kiện xe qua. Nếu mất phản hồi, cần xác minh trước khi tất toán. |
| Điểm danh | [Xử lý phiên học](backend/src/attendance.ts) | Chốt danh sách khi mở phiên, tránh ghi trùng và bổ sung người vắng khi đóng phiên. |
| Nhận diện khuôn mặt | [Điều phối](backend/src/face-service.ts) · [Đối sánh](ai-service/face_engine.py) · [Chất lượng ảnh](ai-service/face_quality.py) | YuNet phát hiện khuôn mặt, SFace trích xuất đặc trưng. Kết quả mô phỏng chưa đo độ chính xác thực tế. |

### Cơ sở dữ liệu và mẫu thiết kế

- **PostgreSQL** dùng schema `campus`. [Migration 002](database/migrations/002-campus.sql) định nghĩa bảng, ràng buộc và hàm `post_wallet`. [Migration 003](database/migrations/003-operational-indexes.sql) bổ sung chỉ mục. Tổng biến động của các dòng sổ thuộc cùng một giao dịch phải bằng 0.
- **Strategy** được thể hiện qua các hợp đồng của [bộ cung cấp mô phỏng](backend/src/providers.ts). Một số nơi vẫn khởi tạo lớp cụ thể trực tiếp.
- **Adapter** chuyển bản tin MQTT thành yêu cầu API và chuyển yêu cầu nhận diện từ Node.js sang Python.
- **Transactional Outbox** lưu sự kiện cùng giao dịch nghiệp vụ. [Worker](backend/src/worker.ts) xử lý sau khi ghi dữ liệu. Bên nhận cần tính đến khả năng sự kiện được phát lại.

## Thẻ MIFARE

Luồng thử nghiệm MIFARE Classic 1K lưu điểm trực tiếp trên thẻ. Lệnh `PAY` ở đây không ghi nợ ví PostgreSQL. Màn hình điều khiển vẫn cần backend, MQTT và ESP32.

| Lệnh | Tuyến sau `/api/v1` | Mục đích |
| --- | --- | --- |
| `WRITE` | `POST /offline-card/write` | Ghi hồ sơ, số điểm và thiết lập quyền truy cập vùng nhớ. |
| `READ` | `POST /offline-card/read` | Đọc lại hồ sơ và số dư trên thẻ. |
| `PAY` | `POST /offline-card/pay` | Trừ điểm trên thẻ rồi đọc lại để kiểm tra. |
| `RESET` | `POST /offline-card/reset` | Đặt lại dữ liệu và cấu hình vùng nhớ của **thẻ thử dành riêng**. |
| Trạng thái | `GET /offline-card/status` | Xem lệnh chờ, kết quả gần nhất và lịch sử tạm thời. |

Firmware tạo Key A và Key B theo UID bằng SHA-256 và bí mật cấu hình, sau đó thiết lập Access Bits cho hai sector chứa dữ liệu. Xem [firmware ESP32](firmware/MqttCampusRFID/MqttCampusRFID.ino), [cấu hình mẫu](firmware/MqttCampusRFID/mqtt_secrets.example.h) và [màn hình Flutter](flutter/app/lib/features/offline_card_demo.dart).

Phản hồi `armed` cho biết lệnh đã được chuyển cho cầu MQTT. Nếu mất phản hồi sau `PAY`, đọc lại số dư trước khi gửi lại. Sau `RESET`, kiểm tra dữ liệu trên thẻ và ánh xạ UID ở máy chủ. Cờ `locked` riêng lẻ chưa đủ để kết luận cả hai sector đã được đặt lại.

## Kiểm thử

Chạy từ thư mục gốc sau khi cài phụ thuộc. Script backend tạo cụm PostgreSQL thử riêng tại `127.0.0.1:54331`, kiểm tra TypeScript rồi chạy [campus.test.ts](backend/test/campus.test.ts). Bộ thử có thể đặt lại dữ liệu thử nghiệm.

```powershell
.\tools\test-campus.ps1

Push-Location flutter/app
flutter analyze
flutter test
Pop-Location
```

Nếu đang chạy Compose với dữ liệu dùng riêng cho demo, có thể chạy thêm `node tools/smoke-compose.mjs`. Script tạo giao dịch thật trong cơ sở dữ liệu thử. Khi chạy luồng tạo mới, script nạp **50.000** điểm trên số dư hiện có, sau đó chi 18.000 điểm. Mức tăng dự kiến là **32.000 điểm**. Đây là kịch bản khác với ví khởi đầu bằng 0 trong bảng demo.

### Kết quả và giới hạn tại phiên bản báo cáo

Báo cáo đối chiếu [commit ea0485d](https://github.com/tricong142/smart_campus/tree/ea0485d9cf947aa67db53f944771587c5bc4206d). Nhóm ghi nhận **36 phép kiểm tra** gồm 11 phép thử SQL, 11 phép thử hàm Node.js, 9 phép thử Python và 5 phép thử xử lý lệnh thẻ với các thành phần mô phỏng. Số này bao gồm các ca tái hiện lỗi. **24 kịch bản TC01–TC24** là danh sách nghiệm thu riêng.

| Phát hiện | Bằng chứng và phạm vi |
| --- | --- |
| Nguồn điểm danh `REAL` | Ca D1 tái hiện lỗi `23514` do ràng buộc trong migration 002 chỉ nhận `DEMO` và `MANUAL`. Kịch bản demo dùng `DEMO`. |
| Phản hồi `RESET` đến trễ | Ca R5 tái hiện việc kết quả cũ xóa lệnh chờ mới ở mức hàm backend. Cần đối chiếu `txId` khi kết thúc lệnh. |
| Hạn chờ không đồng nhất | API đặt 45 giây, firmware đặt 90 giây kể từ lúc nhận lệnh. Cần kiểm thử trên thiết bị trước khi sử dụng thực tế. |
| Xác nhận đặt lại thẻ | Nhánh `RESET` chưa kiểm tra hết giá trị trả về của thao tác ghi xóa và khôi phục cấu hình. Cần kiểm tra lại thẻ trước khi cấp lại. |

Các script kiểm tra độc lập và log tương ứng nằm trong gói `Kiem_chung_Smart_Campus.zip` đi kèm báo cáo. [Thư mục evidence](docs/evidence/) lưu kết quả theo từng lần chạy của dự án. Không cộng các log lịch sử vào số phép kiểm tra của báo cáo.

## Đối chiếu báo cáo

| Phần báo cáo | Tài liệu và mã nguồn liên quan |
| --- | --- |
| Chương 1–2 · Phạm vi, yêu cầu, ca sử dụng | [Yêu cầu](docs/requirements.md) · [Luồng nghiệp vụ](docs/business-flows.md) |
| Chương 3 · Kiến trúc, UML, thiết kế dữ liệu | [Kiến trúc](docs/architecture.md) · [Cơ sở dữ liệu](docs/database-design.md) · [Migration](database/migrations/) |
| Chương 4 · Hiện thực | [Backend](backend/src/) · [Flutter](flutter/app/lib/features/) · [AI](ai-service/) · [ESP32](firmware/MqttCampusRFID/) |
| Chương 5 · Triển khai, demo và kiểm thử | [Hướng dẫn chạy](docs/SETUP_SMART_CAMPUS.md) · [Compose](deploy/compose.yaml) · [Kiểm thử tích hợp](backend/test/campus.test.ts) |
| Chương 6 · Quy trình phát triển có AI hỗ trợ | [Kế hoạch triển khai](docs/implementation-plan.md) · [Kết quả và phạm vi kiểm chứng](docs/implementation-status.md) |
| Phụ lục A–D | Truy vết yêu cầu và ca thử, sơ đồ giao dịch, đối soát ví, đặt lại thẻ MIFARE. |

Khi dùng AI để hỗ trợ sửa một nghiệp vụ, hãy xác định điều kiện cần giữ, đối chiếu cả tuyến API lẫn ràng buộc dữ liệu, tạo ca thử tái hiện và ca đối chứng, sau đó xem lại thay đổi và lưu kết quả. Ví dụ, với lỗi D1, cần kiểm tra đồng thời `checkinReal` và miền giá trị của `attendance_records.source` để tránh làm mất thông tin nguồn điểm danh.

### Tài liệu lịch sử

[Nguyên mẫu tuần 1](NGHIEM_THU_TUAN_1.md) dùng [prototype-server.ts](backend/prototype-server.ts), schema `public` và API `/v1`. Bản Smart Campus trong báo cáo dùng [server.ts](backend/server.ts), schema `campus` và API `/api/v1`. Xem thêm [quyết định kế thừa TapCard](docs/KE_THUA_TAPCARD.md) và [ghi nhận thành phần bên thứ ba](THIRD_PARTY_NOTICES.md).
