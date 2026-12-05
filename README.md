# ĐỒ ÁN MÔN HỌC INTERNET OF THINGS (0101101975 / IT4735) - NHÓM 12
## ĐỀ TÀI 04: HỆ THỐNG BÁO KHÓI CẢNH BÁO SỚM (EARLY FIRE & SMOKE DETECTION SYSTEM)

> **Trường Đại học Công Thương TP.HCM (HUIT)**  
> **Khoa Công nghệ Thông tin - Bộ môn Mạng máy tính & Truyền thông**  
> **Lớp học phần:** `14DHTH05` (Thứ 7, Tiết 7 - 9)  
> **Giảng viên hướng dẫn:** Thầy Võ Hoàng Hải  
> **Tiêu chuẩn đồ án:** Kế hoạch 10 tuần (tối thiểu 60 giờ/sinh viên, tổng $\ge 180$ giờ), đáp ứng đầy đủ Rubric 100 điểm và Checklist 10 hạng mục bàn giao.

---

## 👥 THÀNH VIÊN NHÓM 12 & PHÂN CÔNG ĐÓNG GÓP THỰC TẾ

| STT | Họ và Tên | MSSV | Vai trò thực tế | Công việc chính đã thực hiện | Tỷ lệ đóng góp |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | **Lục Xuân Thịnh** | **2001230931** | **Nhóm trưởng • Phụ trách chính Tầng 2, 3, 4 & Tích hợp** | Khởi tạo dự án và kiến trúc 4 tầng; xây dựng toàn bộ Tầng 4 (Web Dashboard, phân quyền Operator/Viewer, Bot Telegram `@BaoKhoiCanhBao_bot` chống lặp 60s, tách tệp bảo mật Token); xây dựng và hoàn thiện chính luồng Node-RED Tầng 3, cấu hình HiveMQ SSL 8883 đa máy, các script khởi chạy (`CHAY_DASHBOARD.bat`, `MO_MOHINH_WOKWI.bat`, `CHAY_GIA_LAP_ESP32.bat`); hợp nhất kiểm thử E2E, báo cáo Word, bộ slide 14 trang & thuyết trình Slide 01-07 | **~50%** *(25/33 commits)* |
| 2 | **Tăng Gia Huy** | **2001230313** | **Phụ trách chính Tầng 1 • Mạch Wokwi, ESP32 & Demo** | Thiết kế mạch Wokwi trong VS Code (`diagram.json`), lập trình và mô-đun hóa Firmware `main.cpp` (lọc trung bình trượt $N=10$, DHT22 chống lỗi `NaN`, nháy LED đỏ, nhận lệnh Downlink, căn chỉnh Serial Monitor), `GUI_LENH_BAT_QUAT.bat`, bản vẽ bố trí phòng bếp 3D, kiểm thử Tầng 1 & trực tiếp chạy Demo | **~35%** *(5/33 commits)* |
| 3 | **Châu Phát Lộc** | **2001230469** | **Hỗ trợ kiểm thử Tầng 2-3, minh chứng & Thuyết trình** | Tham gia kiểm thử thực tế luồng Tầng 2-3 (lọc dữ liệu rác, cảnh báo mất kết nối > 20s), chụp 3 ảnh minh chứng giao diện (Online, Offline, luồng Node-RED), cập nhật nhật ký CSV, hoàn thiện báo cáo nghiệm thu cá nhân Tầng 2-3 & thuyết trình Slide 08-14 | **~15%** *(3/3 commits)* |

* **Kho lưu trữ GitHub nhóm:** [https://github.com/tidocr0/IoT_HeThongBaoKhoi_Nhom12](https://github.com/tidocr0/IoT_HeThongBaoKhoi_Nhom12)
* **Video Demo chạy thực tế (3 phút 18 giây, HD 720p, công khai):** [Xem Video Demo trên Google Drive](https://drive.google.com/file/d/1lBZcJzWvf7oWbjNO-RY71LBiMNqifeGQ/view?usp=sharing)
* **Báo cáo Word chốt cuối & Slide 14 trang:** [docs/Nhom12_DeTai04.docx](docs/Nhom12_DeTai04.docx) · [docs/BaoCao_KetMon_IoT_Nhom12_14Slide.pptx](docs/BaoCao_KetMon_IoT_Nhom12_14Slide.pptx)
* **Mô phỏng Wokwi (Hỗ trợ chạy trực tiếp trong VS Code & Web):** [https://wokwi.com/projects/480660154780749825](https://wokwi.com/projects/480660154780749825)

---

## 🏛️ 1. KIẾN TRÚC 4 TẦNG IOT HAI CHIỀU (UPLINK & DOWNLINK)

![Sơ đồ Kiến trúc 4 Tầng IoT Nhóm 12](docs/SoDo_KienTruc_4Tang_Nhom12.png)

```text
[TẦNG 1: SENSING & ACTUATING]          [TẦNG 2: NETWORK]           [TẦNG 3: MIDDLEWARE]            [TẦNG 4: APPLICATION]
┌───────────────────────────┐        ┌───────────────────┐       ┌────────────────────────┐      ┌──────────────────────────┐
│ • MQ-2 (ADC1 GPIO34)      │ Uplink │ HiveMQ Cloud      │ MQTT  │ Node-RED Rule Engine   │ UI   │ • Web Dashboard (ISA-101)│
│ • DHT22 (1-Wire GPIO15)   │ ─────▶ │ MQTT Broker       │ ────▶ │ • Anti-Junk JSON Filter│ ───▶ │ • Phân quyền RBAC        │
│ • ESP32 DevKitC V4        │ ◀───── │ TLS/SSL Port 8883 │ ◀──── │ • Edge-Trigger 3 mức   │ ◀─── │ • Bảng CSV Event History │
│ • Relay Quạt (GPIO18)     │Downlink│ Auth: User/Pass   │  cmd  │ • Watchdog Timeout 20s │ Nút  │ • Telegram Bot Cảnh báo  │
│ • Còi Buzzer (GPIO19)     │        └───────────────────┘       │ • Ghi event_history.csv│ bấm  │   @BaoKhoiCanhBao_bot    │
│ • 3 LED Xanh/Vàng/Đỏ      │                                    └────────────────────────┘      └──────────────────────────┘
└───────────────────────────┘
```

* **Tầng 1 – Sensing / Physical (Tăng Gia Huy):** Vi điều khiển ESP32 DevKitC V4 thu thập nồng độ khói từ cảm biến **MQ-2 (`GPIO34`)** qua bộ lọc trung bình trượt **10 mẫu (`SMOKE_SAMPLES = 10`)**, đọc nhiệt độ và độ ẩm từ **DHT22 (`GPIO15`)** kèm cơ chế chống lỗi `NaN`. Tầng 1 trực tiếp điều khiển cơ cấu chấp hành gồm **Module Relay kích quạt hút (`GPIO18`)**, **Còi Buzzer PWM 1000Hz (`GPIO19`)** và **3 đèn LED chỉ thị (`GPIO25, 26, 27`)**.
* **Tầng 2 – Network / Connectivity (Châu Phát Lộc):** Truyền thông không dây qua Wi-Fi kết nối tới **HiveMQ Cloud MQTT Broker** qua cổng bảo mật **SSL/TLS `8883`**, xác thực bằng tài khoản `iot_t4_1315`, tự động sinh `Client ID` ngẫu nhiên tránh xung đột khi mở nhiều máy và tự động kết nối lại (`reconnect()`) mỗi 5 giây khi rớt mạng.
* **Tầng 3 – Middleware / Automation Engine (Châu Phát Lộc):** Luồng Node-RED thực thi bộ lọc gói tin rác (`typeof msg.payload.smoke_ppm !== "number"`), giải thuật **Edge-Trigger 3 ngưỡng** (chỉ phát lệnh tự động khi chuyển trạng thái để không ghi đè thao tác bật/tắt quạt thủ công của người vận hành), bộ đếm **Watchdog Timeout > 20 giây** phát hiện đứt kết nối thiết bị và lưu vết toàn bộ 7 mã sự kiện vào tệp **[logs/event_history.csv](logs/event_history.csv)**.
* **Tầng 4 – Application / Platform (Lục Xuân Thịnh):** Giao diện giám sát và điều khiển từ xa trên **Node-RED Dashboard** thiết kế theo tiêu chuẩn công nghiệp **ISA-101 High-Performance HMI** (nền sáng trung tính, đồng hồ Gauge 3 dải màu, biểu đồ đường thời gian thực, huy hiệu trạng thái Online/Offline, bảng nhật ký CSV, phân quyền **Operator / Viewer RBAC**) kết hợp cảnh báo tức thời qua **Bot Telegram `@BaoKhoiCanhBao_bot`**.

---

## 🔌 2. SƠ ĐỒ CHÂN LINH KIỆN (PINOUT), BẢNG NỐI DÂY & ĐẶC TÍNH ĐIỆN TẦNG 1

![Sơ đồ mạch Wokwi ESP32 Nhóm 12](docs/Sodo_Wokwi_3LED_Huy.png)

### 2.1. Sơ đồ chân (Pinout) và giải thích chức năng từng chân linh kiện

#### A. Cảm biến khói MQ-2 (Module 4 chân / Mô phỏng Analog ADC trên Wokwi)
```text
      ┌──────────────────────┐
      │   CẢM BIẾN KHÓI MQ-2 │
      │     (Hoặc Pot ADC)   │
      └──┬─────┬─────┬─────┬─┘
         │     │     │     │
        VCC   GND   DO    AO (SIG)
```
* **`VCC`**: Chân cấp nguồn nuôi mạch và dây đốt điện trở sưởi bên trong cảm biến. Trên mạch thực tế cấp nguồn `5V`; trên mô phỏng Wokwi chiết áp tạo áp chuẩn nối vào `3V3` của ESP32.
* **`GND`**: Chân Mass tham chiếu, **bắt buộc nối chung `GND`** với ESP32 để bộ biến đổi tương tự - số (ADC) đo đúng mức điện áp.
* **`DO` (Digital Output)**: Ngõ ra mức logic số (`0` hoặc `1`) qua IC so sánh LM393 trên module. Hệ thống không dùng chân `DO` vì cần đọc giá trị nồng độ khói liên tục từ $0 - 1000\text{ PPM}$.
* **`AO` / `SIG` (Analog Output)**: Ngõ ra điện áp tương tự tuyến tính ($0 - 3.3\text{V}$), nối trực tiếp vào chân **`GPIO34` (`ADC1_CH6`)** của ESP32 để đọc giá trị thô 12-bit ($0 - 4095$).

#### B. Cảm biến nhiệt độ và độ ẩm DHT22 (4 chân)
```text
      ┌──────────────────────┐
      │   ┌──────────────┐   │
      │   │  Lưới DHT22  │   │
      │   └──────────────┘   │
      └──┬─────┬─────┬─────┬─┘
        Chân1 Chân2 Chân3 Chân4
         VCC   SDA   NC    GND
```
* **Chân 1 (`VCC`)**: Cấp nguồn logic $3.3\text{V}$ từ chân `3V3` trên board ESP32 DevKitC V4.
* **Chân 2 (`SDA` / `DATA`)**: Chân truyền dữ liệu số hai chiều theo giao thức đơn dây (1-Wire), nối vào **`GPIO15`** của ESP32 (mạch thực tế dùng điện trở kéo lên $4.7\text{k}\Omega - 10\text{k}\Omega$ nối lên `3V3`).
* **Chân 3 (`NC` - Not Connected)**: Chân trống của nhà sản xuất, để hở không đấu nối.
* **Chân 4 (`GND`)**: Chân Mass nối chung với `GND.1` của ESP32.

#### C. Module Relay 1 kênh kích Quạt hút DC (6 chân chia 2 phía cách ly)
```text
   Phía điều khiển Logic (ESP32)          Phía tiếp điểm đóng cắt tải (Quạt hút)
         VCC ──▶ [           ] ◀── NO  (Thường mở -> Nối cực dương A của Quạt)
         GND ──▶ [  MODULE   ] ◀── COM (Chân chung -> Nối nguồn dương cấp tải 5V)
   GPIO18 IN ──▶ [   RELAY   ] ◀── NC  (Thường đóng -> Bỏ trống)
```
* **`VCC` & `GND` (Phía điều khiển)**: Cấp nguồn `5V` và `GND.2` để nuôi cuộn dây từ trường bên trong Relay.
* **`IN` (Tín hiệu kích)**: Nhận mức logic $3.3\text{V}$ từ chân **`GPIO18`** của ESP32. Khi `GPIO18 = HIGH`, transistor trên module dẫn dòng kích cuộn hút, đóng tiếp điểm từ `COM` sang `NO`.
* **`COM` (Common - Tiếp điểm chung)**: Đấu vào nguồn dương `5V` cấp cho mạch tải quạt.
* **`NO` (Normally Open - Tiếp điểm thường mở)**: Bình thường hở mạch (quạt tắt); khi có lệnh kích `GPIO18 = HIGH` thì `COM` nối thông với `NO` cấp điện cho chân Anode (`A`) của Quạt hút (`fan_sim`).
* **`NC` (Normally Closed - Tiếp điểm thường đóng)**: Để trống, không sử dụng.

#### D. Còi báo động Buzzer (2 chân) & Cụm 3 đèn LED chỉ thị (2 chân/LED)
* **Buzzer (`wokwi-buzzer`)**: Chân `1` (Cực âm `-`) nối `GND.2`; Chân `2` (Cực dương `+`) nối **`GPIO19`** nhận xung PWM tần số $1000\text{Hz}$ từ hàm `tone(BUZZER_PIN, 1000)`.
* **3 Đèn LED (`led_green`, `led_yellow`, `led_red`)**:
  * Chân **`A` (Anode - Cực dương)**: Nối lần lượt vào **`GPIO25`** (LED Xanh - `SAFE`), **`GPIO26`** (LED Vàng - `WARNING`), **`GPIO27`** (LED Đỏ - `DANGER`). Trên mạch phần cứng thật mắc nối tiếp qua điện trở hạn dòng $R = 220\,\Omega$.
  * Chân **`C` (Cathode - Cực âm)**: Nối chung về đường Mass `GND.1` của ESP32.

---

### 2.2. Sơ đồ logic ghép chân & Bảng đấu nối chi tiết (Khớp 100% `firmware_esp32/diagram.json`)

```text
                    ESP32 DevKitC V4
             ┌────────────────────────────┐
  MQ-2 (SIG) │ GPIO34 (ADC1_CH6)   GPIO18 │ ──── IN  ──▶ [Module Relay] (COM=5V, NO ──▶ Quạt Hút ──▶ GND.3)
 DHT22 (SDA) │ GPIO15 (1-Wire)     GPIO19 │ ──── (+) ──▶ [Còi Buzzer 1000Hz] ──▶ GND.2
             │                     GPIO25 │ ──── (A) ──▶ [LED Xanh - NORMAL] ──▶ GND.1
             │                     GPIO26 │ ──── (A) ──▶ [LED Vàng - WARNING] ─▶ GND.1
             │                     GPIO27 │ ──── (A) ──▶ [LED Đỏ   - ALARM]  ──▶ GND.1
             │ 3V3 (Nuôi DHT22/ADC)    5V │ ──── VCC ──▶ Nuôi cuộn hút Relay & đường COM tải quạt
             │ GND.1 / GND.2 / GND.3      │ ──── Mass chung toàn mạch
             └────────────────────────────┘
```

| STT | Linh kiện / Nguồn | Chân linh kiện | Chân đích trên ESP32 | Màu dây (`diagram.json`) | Chức năng & Ghi chú kỹ thuật |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Cảm biến khói MQ-2** (`mq2_sim`) | `VCC` | `esp:3V3` *(Thực tế: `5V`)* | `red` (Đỏ) | Cấp áp chuẩn $3.3\text{V}$ cho cầu phân áp ADC trên Wokwi |
| 2 | **Cảm biến khói MQ-2** (`mq2_sim`) | `GND` | `esp:GND.1` | `black` (Đen) | Mass tham chiếu chung cho bộ ADC 12-bit |
| 3 | **Cảm biến khói MQ-2** (`mq2_sim`) | `SIG` (`AO`) | **`esp:34` (`GPIO34`)** | `yellow` (Vàng) | Ngõ vào Analog `ADC1_CH6` (không xung đột khi bật Wi-Fi) |
| 4 | **Cảm biến nhiệt ẩm DHT22** (`dht1`) | `VCC` | `esp:3V3` | `red` (Đỏ) | Nguồn nuôi logic $3.3\text{V}$ cho vi mạch DHT22 |
| 5 | **Cảm biến nhiệt ẩm DHT22** (`dht1`) | `GND` | `esp:GND.1` | `black` (Đen) | Mass chung với ESP32 |
| 6 | **Cảm biến nhiệt ẩm DHT22** (`dht1`) | `SDA` | **`esp:15` (`GPIO15`)** | `green` (Xanh lá) | Truyền dữ liệu số 1-Wire (Nhiệt độ °C & Độ ẩm %) |
| 7 | **Module Relay Quạt** (`relay`) | `VCC` | `esp:5V` | `red` (Đỏ) | Nguồn $5\text{V}$ nuôi cuộn hút từ trường của Relay |
| 8 | **Module Relay Quạt** (`relay`) | `GND` | `esp:GND.2` | `black` (Đen) | Mass chung cho mạch kích transistor của Relay |
| 9 | **Module Relay Quạt** (`relay`) | `IN` | **`esp:18` (`GPIO18`)** | `orange` (Cam) | Tín hiệu điều khiển đóng/ngắt Relay (`HIGH` = Bật quạt) |
| 10 | **Tiếp điểm tải Quạt** (`relay` ↔ `fan_sim`) | `COM` / `NO` | `esp:5V` / `fan_sim:A` | `red` / `blue` | Khi Relay đóng, nối nguồn `5V` từ `COM` qua `NO` tới Quạt (`fan_sim:C` về `GND.3`) |
| 11 | **Còi báo động** (`buzzer`) | `2` (`+`) / `1` (`-`) | **`esp:19` (`GPIO19`)** / `GND.2` | `purple` / `black` | Phát âm thanh cảnh báo xung PWM $1000\text{Hz}$ khi `DANGER` |
| 12 | **LED Xanh (An toàn)** (`led_green`) | `A` / `C` | **`esp:25` (`GPIO25`)** / `GND.1` | `green` / `black` | Sáng khi `SAFE` ($\text{Khói} < 300\text{ PPM}$ và $\text{Nhiệt} \le 55^\circ\text{C}$) |
| 13 | **LED Vàng (Cảnh báo)** (`led_yellow`) | `A` / `C` | **`esp:26` (`GPIO26`)** / `GND.1` | `gold` / `black` | Sáng khi `WARNING` ($300 \le \text{Khói} \le 600\text{ PPM}$) |
| 14 | **LED Đỏ (Nguy hiểm)** (`led_red`) | `A` / `C` | **`esp:27` (`GPIO27`)** / `GND.1` | `red` / `black` | Nhấp nháy khẩn cấp khi `DANGER` ($\text{Khói} > 600\text{ PPM}$ hoặc $\text{Nhiệt} > 55^\circ\text{C}$) |

---

### 2.3. Đặc tính điện, Tính toán dòng LED + Điện trở & Checklist chống sụp nguồn 3.3V

#### A. Bảng ngân sách công suất và đặc tính điện của toàn mạch
| Thành phần phần cứng | Điện áp hoạt động | Dòng tiêu thụ điển hình | Đường cấp nguồn & Giới hạn an toàn |
| :--- | :---: | :---: | :--- |
| **Vi điều khiển ESP32 (Wi-Fi + TLS 8883)** | $3.3\text{ V}$ | $\sim 80 - 160\text{ mA}$ (Đỉnh TX $\sim 240\text{ mA}$) | Cấp qua IC ổn áp LDO $3.3\text{V}$ trên DevKit (khả năng cấp tối đa $\sim 500 - 600\text{ mA}$) |
| **Mỗi chân GPIO của ESP32** | $3.3\text{ V}$ (Logic) | Khuyến nghị $< 20\text{ mA}$ (Trần $\le 40\text{ mA}$) | Chỉ cấp dòng tín hiệu nhỏ cho LED (qua trở) và chân `IN` của Module Relay |
| **Cảm biến nhiệt ẩm DHT22** | $3.3\text{ V}$ | $\sim 1.5\text{ mA}$ (Khi đo) / $50\,\mu\text{A}$ (Chờ) | Công suất rất nhỏ, lấy trực tiếp từ chân `3V3` của ESP32 hoàn toàn ổn định |
| **3 Đèn LED chỉ thị (Xanh / Vàng / Đỏ)** | $V_f \approx 2.0 - 2.2\text{ V}$ | **$\sim 5.5\text{ mA} / \text{LED}$** (Có trở $220\,\Omega$) | Tại mỗi thời điểm FSM chỉ bật tối đa 1 đèn LED $\rightarrow$ Tổng dòng LED chỉ $\sim 5.5\text{ mA}$ |
| **Còi Buzzer thụ động (Passive/Piezo)** | $3.3\text{ V}$ PWM | $\sim 10 - 15\text{ mA}$ | Nằm trong ngưỡng an toàn $< 20\text{ mA}$ của chân `GPIO19` |
| **Cuộn hút Module Relay 5V** | $5.0\text{ V}$ | $\sim 50 - 70\text{ mA}$ (Cuộn dây) | **Bắt buộc lấy từ chân `5V` (VIN)**; chân `GPIO18` chỉ kích cực Base/Opto tốn $\sim 2 - 5\text{ mA}$ |
| **Dây đốt cảm biến khói MQ-2 thực tế** | $5.0\text{ V}$ | $\sim 150\text{ mA}$ (Công suất đốt $\sim 750\text{ mW}$) | Trên mạch thật lấy từ nguồn `5V`, tuyệt đối không lấy từ đường LDO `3V3` để tránh sụt áp |

#### B. Công thức tính dòng điện LED và chọn điện trở hạn dòng
Khi nối chân Anode của LED vào chân GPIO ($3.3\text{ V}$) qua điện trở hạn dòng $R = 220\,\Omega$:
$$I_{\text{LED}} \approx \frac{V_{\text{GPIO}} - V_{f\_\text{LED}}}{R} = \frac{3.3\text{ V} - 2.1\text{ V}}{220\,\Omega} \approx 5.45\text{ mA}$$
* Nếu dùng $R = 220 - 330\,\Omega$: Dòng mỗi LED khoảng $3.6 - 5.5\text{ mA}$, đèn sáng rõ và thấp hơn nhiều so với ngưỡng khuyến nghị $20\text{ mA}$ của GPIO ESP32.
* Nếu không dùng điện trở hoặc nối trực tiếp cuộn dây Relay ($70\text{ mA}$) vào chân GPIO: Dòng kéo vượt ngưỡng $40\text{ mA}$ làm hỏng tầng khuếch đại ngõ ra của GPIO hoặc kéo tụt áp đường `3V3` khi ESP32 đang phát gói tin MQTT Wi-Fi, gây hiện tượng **Brownout Reset** (khởi động lại liên tục).

```text
  ┌─ ĐẤU NỐI ĐÚNG (An toàn, không sụp nguồn 3V3) ──────────────────────────────┐
  │ • GPIO18 (3.3V, ~3mA) ──▶ Chân IN Module Relay (Opto/Transistor)           │
  │ • Đường 5V (USB/VIN)  ──▶ Nuôi cuộn hút Relay (~70mA) & tải Quạt qua COM-NO│
  │ • GPIO25/26/27        ──▶ Anode LED ──▶ Điện trở 220Ω (~5.5mA) ──▶ GND     │
  └────────────────────────────────────────────────────────────────────────────┘
```

---

### 2.4. Bảng 6 lỗi nối chân phần cứng thường gặp và cách phòng tránh

| STT | Lỗi nối chân thường gặp | Hiện tượng lỗi xảy ra | Nguyên nhân & Cách khắc phục chuẩn trong đồ án |
| :---: | :--- | :--- | :--- |
| **1** | **Cắm chân Analog MQ-2 vào nhóm chân `ADC2`** (`GPIO0, 2, 4, 12..15, 25..27`) | Hàm `analogRead()` trả về `0` hoặc treo ngay khi gọi `WiFi.begin()`. | Trên chip ESP32, bộ chuyển đổi `ADC2` dùng chung phần cứng với khối thu phát Wi-Fi. **Cách khắc phục:** Bắt buộc nối cảm biến Analog MQ-2 vào nhóm chân thuộc **`ADC1`** (`GPIO32 - GPIO39`), cụ thể nhóm dùng **`GPIO34` (`ADC1_CH6`)**. |
| **2** | **Quên nối chung Mass (`GND`) giữa ESP32 và Module Relay / Cảm biến** | Relay đóng ngắt chập chờn, giá trị khói PPM nhảy loạn xạ. | Không có điểm điện thế $0\text{V}$ tham chiếu chung nên tín hiệu `IN` và `AO` bị trôi (floating). **Cách khắc phục:** Nối toàn bộ `GND` của MQ-2, DHT22, Relay, Buzzer và 3 LED về chung mạng `GND` của ESP32. |
| **3** | **Nối tải Quạt hút vào chân `NC` thay vì `NO` của Relay** | Lúc bình thường không có khói thì quạt chạy; lúc báo cháy thì quạt lại tắt. | Chân `NC` (Normally Closed) luôn đóng với `COM` khi chưa kích. **Cách khắc phục:** Nối dây dương của Quạt hút vào chân **`NO` (Normally Open - Thường mở)** của Relay. |
| **4** | **Nối trực tiếp cuộn dây Relay vào chân GPIO mà không qua Module Driver** | Chân GPIO bị cháy hoặc ESP32 tự reset khi bật quạt. | Cuộn dây từ của Relay ăn dòng $50 - 80\text{ mA}$ và sinh sức điện động cảm ứng ngược khi ngắt. **Cách khắc phục:** Dùng Module Relay có sẵn transistor kích, optocoupler cách ly và diode dập xung ngược (flyback diode). |
| **5** | **Đấu ngược cực đèn LED (`Anode` và `Cathode`)** | Đèn LED chỉ thị không sáng dù Serial Monitor báo trạng thái đúng. | LED là linh kiện bán dẫn chỉ dẫn dòng một chiều từ `A` sang `C`. **Cách khắc phục:** Chân `A` (Anode - chân dài) nối về `GPIO25, 26, 27`; chân `C` (Cathode - chân ngắn) nối về `GND`. |
| **6** | **Đọc giá trị thô của MQ-2/DHT22 mà không có bộ lọc và kiểm tra `NaN`** | Báo cháy giả khi có gai nhiễu điện áp hoặc văng lỗi JSON khi DHT22 đọc trượt. | Nhiễu ADC tức thời hoặc DHT22 trả về `NaN` (Not a Number). **Cách khắc phục:** Lọc trung bình trượt 10 mẫu (`SMOKE_SAMPLES = 10`) trong `docVaLocKhoi()` và kiểm tra `if (!isnan(t))` trước khi cập nhật. |

---

## 🧩 3. BẢN ĐỒ HÀM FIRMWARE (`main.cpp` CODE MAP ① → ⑦)

Mã nguồn [firmware_esp32/src/main.cpp](firmware_esp32/src/main.cpp) được tổ chức thành 7 khối hàm độc lập, rõ ràng:

```text
firmware_esp32/src/main.cpp:
  ① Khai báo Cấu hình & Biến FSM  ──▶ Định nghĩa chân GPIO, thông số HiveMQ SSL 8883, mảng lọc 10 mẫu & cờ Override
  ② docVaLocKhoi()                ──▶ Đọc ADC chân GPIO34, tính trung bình trượt 10 mẫu (SMOKE_SAMPLES=10) -> 0..1000 PPM
  ③ capNhatDenLED(state)          ──▶ Điều khiển 3 LED: SAFE (Xanh), WARNING (Vàng), DANGER (Đỏ nhấp nháy khẩn cấp)
  ④ dieuKhienThietBi(state)       ──▶ Tự động đóng/ngắt Relay Quạt (GPIO18) & Còi 1000Hz (GPIO19) khi không bị Override
  ⑤ callback(topic, payload, len) ──▶ Nhận lệnh Downlink JSON từ nhom12/baokhoi/cmd (FAN_ON, FAN_OFF, BUZZER_*, AUTO)
  ⑥ reconnect() & publishAlert()  ──▶ Duy trì kết nối TLS 8883 (thử lại mỗi 5s) & bắn gói tin khẩn cấp (<1s) khi cháy
  ⑦ setup() & loop()              ──▶ Khởi tạo GPIO, Wi-Fi kênh 6, TLS; vòng lặp 1s đọc cảm biến & 5s gửi Telemetry

Luồng thực thi trong loop():
  Bật nguồn ──▶ setup() ──▶ loop() chạy liên tục không chặn (non-blocking millis):
                              ├─▶ client.loop() ──▶ Nếu có lệnh từ Web/Node-RED ──▶ gọi ⑤ callback()
                              ├─▶ Chu kỳ 1000ms ──▶ Đọc DHT22 + gọi ②③④ ──▶ Nếu vừa vào DANGER ──▶ gọi ⑥ publishAlert()
                              └─▶ Chu kỳ 5000ms ──▶ Đóng gói JSON Telemetry ──▶ Publish lên nhom12/baokhoi/telemetry
```

### 3.1. Giải thích chi tiết logic bộ lọc trung bình trượt 10 mẫu (`docVaLocKhoi()`)
Trong `firmware_esp32/src/main.cpp`, nhóm dùng bộ lọc trung bình trượt kích thước $N = 10$ (`smokeSamples[10]`, khởi tạo bằng `0` trong `setup()`) cập nhật mỗi `1 giây` bằng cơ chế cộng dồn `smokeTotal` (độ phức tạp $O(1)$, không phải duyệt cộng lại cả mảng mỗi chu kỳ):
1. Đọc giá trị thô 12-bit: `rawADC = analogRead(34)` (`0..4095`).
2. Trừ mẫu cũ nhất rồi ghi đè mẫu mới: `smokeTotal = smokeTotal - smokeSamples[sampleIndex]; smokeSamples[sampleIndex] = rawADC; smokeTotal += rawADC;`.
3. Xoay chỉ số vòng: `sampleIndex = (sampleIndex + 1) % 10`.
4. Tính trung bình và quy đổi tuyến tính sang thang `0..1000 PPM`: `avgADC = smokeTotal / 10; ppm = map(avgADC, 0, 4095, 0, 1000);` (giới hạn trên `1000`).

* **Chống nhiễu 1 giây:** Nếu môi trường sạch (`0 PPM`) bị nhiễu nhảy vọt lên `4095` (`1000 PPM`) đúng 1 giây rồi về `0`, trung bình chỉ đạt `4095 / 10 ≈ 409` (`~100 PPM < 300 PPM`) nên hệ thống không báo giả.
* **Phản hồi khi khói thật duy trì liên tục:** Nếu khói tăng lên `1000 PPM` giữ liên tục từ giây thứ 1, trung bình tăng thêm `100 PPM/giây`: sau **3 giây** đạt `300 PPM` (tự bật quạt tản khói sớm), sau **7 giây** vượt `600 PPM` (bật còi và bắn cảnh báo khẩn). Giai đoạn 10 giây đầu khi mới cấp nguồn là thời gian nạp đầy cửa sổ 10 mẫu; nếu triển khai thực tế cần phản hồi nhanh hơn có thể giảm $N$ xuống `3–5` hoặc rút chu kỳ đọc xuống `200–500 ms`.

---

## 📡 4. QUY CHUẨN MẠNG & MQTT TOPICS (TẦNG 2 & 3)

### 4.1. Thông tin kết nối HiveMQ Cloud Broker
* **Broker Host:** `956cadb3d6604926bcb8c34835ece2f7.s1.eu.hivemq.cloud`
* **Port:** `8883` (Mã hóa SSL/TLS)
* **Username / Password:** `iot_t4_1315` / `iot_t4_1315`

### 4.2. Danh mục 3 Topics MQTT chuẩn hóa

| Topic | Hướng truyền | QoS | Chu kỳ / Điều kiện kích hoạt | Cấu trúc Payload JSON mẫu |
| :--- | :---: | :---: | :--- | :--- |
| `nhom12/baokhoi/telemetry` | **Uplink** (ESP32 $\rightarrow$ Broker $\rightarrow$ Node-RED) | `0` | Định kỳ mỗi **5 giây** | `{"smoke_ppm":440,"temp":35.8,"hum":56.0,"state":"WARNING","fan":1,"buzzer":0}` |
| `nhom12/baokhoi/alert` | **Uplink** (ESP32 $\rightarrow$ Broker $\rightarrow$ Node-RED/Bot) | `1` | **Tức thì (< 1 giây)** ngay khi chuyển sang `DANGER` | `{"alert":"FIRE_ALARM","smoke_ppm":780,"temp":62.0,"hum":42.0,"state":"DANGER"}` |
| `nhom12/baokhoi/cmd` | **Downlink** (Dashboard/Rule $\rightarrow$ Broker $\rightarrow$ ESP32) | `1` | Khi chuyển ngưỡng tự động hoặc người vận hành bấm nút | `{"cmd":"FAN_ON"}`, `{"cmd":"FAN_OFF"}`, `{"cmd":"AUTO"}`, `{"buzzer":1}` |

---

## 🚦 5. BẢNG QUY TẮC TỰ ĐỘNG HÓA (AUTOMATION RULES) & XỬ LÝ NGOẠI LỆ

| Cấp độ | Trạng thái | Điều kiện kích hoạt (Đa cảm biến) | LED | Quạt hút | Còi Buzzer | Xử lý tại Middleware & Application |
| :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **Rule 1** | **SAFE** | Khói $< 300\text{ PPM}$ và Nhiệt $\le 55^\circ\text{C}$ | 🟢 **Xanh** | TẮT *(hoặc giữ Manual)* | TẮT (`0`) | Edge-Trigger trả về `AUTO` (không đè nếu đang `Manual`), ghi `SYSTEM_ONLINE_SAFE` / `RECOVERY_SAFE` vào CSV |
| **Rule 2** | **WARNING** | $300 \le \text{Khói} \le 600\text{ PPM}$ và Nhiệt $\le 55^\circ\text{C}$ | 🟡 **Vàng** | **TỰ BẬT (`1`)** | TẮT (`0`) | Tự bật quạt hút thông gió sớm, không bật còi tránh gây hoảng loạn, ghi `WARNING_HIGH_SMOKE` vào CSV |
| **Rule 3A/3B** | **DANGER** | **Khói $> 600\text{ PPM}$** hoặc **Nhiệt $> 55^\circ\text{C}$** | 🔴 **Đỏ nháy** | **BẬT TỐI ĐA (`1`)** | **HÚ 1000Hz (`1`)** | Cưỡng bức `FAN_ON + buzzer:1`, **bắn tin nhắn Telegram khẩn cấp (< 1s)** chống spam Edge-Trigger, ghi `FIRE_ALARM_URGENT` |
| **Lỗi #1** | **OFFLINE** | Quá **20 giây** không nhận được gói Telemetry | — | — | — | Bộ đếm Watchdog bật thẻ đỏ **`🔴 MẤT KẾT NỐI (OFFLINE TIMEOUT > 20s)`**, gửi cảnh báo Telegram & ghi `OFFLINE_TIMEOUT` |
| **Lỗi #2** | **ANTI-JUNK** | Cảm biến DHT22 trả `NaN` hoặc JSON sai kiểu số | Giữ trạng thái | Giữ trạng thái | Giữ trạng thái | ESP32 giữ giá trị hợp lệ liền trước; Node-RED lọc `typeof smoke_ppm !== "number"` hủy gói rác, chống sập luồng |
| **An toàn #3** | **RBAC GATE** | Người dùng ở quyền `Viewer` bấm nút điều khiển | Giữ trạng thái | Giữ trạng thái | Giữ trạng thái | Chặn lệnh tại Middleware, hiện thông báo **`🔒 TỪ CHỐI LỆNH (CHỈ XEM)`** và ghi `AUTH_DENIED_VIEWER` vào CSV |

---

## 🚀 6. HƯỚNG DẪN CHẠY MÔ PHỎNG TỪ VS CODE & CHẠY ĐA MÁY

### Bước 1: Mở và chạy mô phỏng mạch ESP32 trực tiếp trong VS Code (PlatformIO + Wokwi Extension)
Khi báo cáo và demo trên lớp, nhóm khởi chạy mô phỏng trực tiếp ngay trong **Visual Studio Code** (không phụ thuộc trình duyệt web):
1. Cài đặt 2 tiện ích (Extensions) trong VS Code: **PlatformIO IDE** và **Wokwi Simulator**.
2. Biên dịch firmware (nếu có chỉnh sửa code `src/main.cpp`):
   ```bash
   cd firmware_esp32
   pio run
   ```
   *(File nhị phân `.pio/build/esp32dev/firmware.bin` và `firmware.elf` đã được biên dịch sẵn trong kho lưu trữ).*
3. Nhấp đúp file **[MO_MOHINH_WOKWI.bat](MO_MOHINH_WOKWI.bat)** (hoặc mở file **[firmware_esp32/diagram.json](firmware_esp32/diagram.json)** trong VS Code, nhấn `F1` chọn **Wokwi: Start Simulator**).
4. Nhờ cấu hình `"serialMonitor": {"display": "always"}` trong `diagram.json` và `WiFi.begin(ssid, password, 6)` trong `main.cpp`, cửa sổ **Wokwi Terminal** tự động bung ra ở nửa dưới màn hình VS Code và kết nối thẳng vào HiveMQ Cloud SSL cổng `8883`.

### Bước 2: Khởi chạy Node-RED Middleware + Web Dashboard (Tầng 3 & Tầng 4)
1. Nhấp đúp vào file **[CHAY_DASHBOARD.bat](CHAY_DASHBOARD.bat)** tại thư mục gốc.
2. Script tự động nạp cấu hình `nodered_settings.js`, kiểm tra thư viện `node-red-dashboard` và kết nối HiveMQ Cloud SSL `8883`.
3. Mở trình duyệt truy cập:
   * **Giao diện Web Dashboard (Tầng 4):** `http://localhost:1880/ui`
   * **Giao diện Luồng xử lý Node-RED (Tầng 3 & 4):** `http://localhost:1880`
   * **Tệp nhật ký sự kiện CSV thực tế:** [logs/event_history.csv](logs/event_history.csv)

*(Ngoài ra có thể chạy nhanh trình giả lập các kịch bản kiểm thử tự động bằng cách nhấp đúp file **[CHAY_GIA_LAP_ESP32.bat](CHAY_GIA_LAP_ESP32.bat)** và nhấn các phím từ `1` đến `6`, `p`)*.

---

## 📂 7. CẤU TRÚC THƯ MỤC KHO LƯU TRỮ (REPOSITORY STRUCTURE)

```text
IoT_HeThongBaoKhoi_Nhom12/
├── README.md                                  # Tài liệu tổng quan, sơ đồ chân Pinout, đặc tính điện, Code Map & hướng dẫn chạy
├── CHAY_DASHBOARD.bat                         # Khởi chạy Node-RED Tầng 3 + Tầng 4 (Portable trên mọi máy Windows)
├── CHAY_GIA_LAP_ESP32.bat                     # Khởi chạy trình giả lập ESP32 kiểm thử 6 kịch bản (tự cài paho-mqtt)
├── MO_MOHINH_WOKWI.bat                        # Mở trực tiếp sơ đồ mô phỏng Wokwi bên trong VS Code
├── esp32_simulator.py                         # Mã nguồn Python giả lập thiết bị ESP32 gửi/nhận MQTT TLS 8883
├── .gitignore                                 # Bảo vệ thông tin nhạy cảm (*.local.json, *_cred.json)
├── logs/
│   └── event_history.csv                      # Nhật ký sự kiện CSV thực tế ghi nhận từ Tầng 3 Middleware
├── firmware_esp32/                            # TẦNG 1 - Dự án PlatformIO & Wokwi VS Code (Tăng Gia Huy)
│   ├── platformio.ini                         # Cấu hình board esp32dev và thư viện phụ thuộc
│   ├── libraries.txt                          # Danh sách 4 thư viện chuẩn (DHT, Adafruit Sensor, PubSubClient, ArduinoJson)
│   ├── wokwi.toml                             # Liên kết Wokwi Extension tới firmware.bin và firmware.elf
│   ├── diagram.json                           # Sơ đồ đấu nối phần cứng Wokwi (tự mở Serial Monitor)
│   └── src/main.cpp                           # Mã nguồn Firmware C++ ESP32 (7 khối hàm chuẩn hóa)
├── middleware_nodered/                        # TẦNG 3 - Bản đóng gói độc lập luồng Middleware (Châu Phát Lộc)
│   ├── README.md
│   └── flows_template.json
├── application_dashboard/                     # TẦNG 3 + 4 - Luồng hợp nhất Node-RED & Dashboard (Lục Xuân Thịnh & Châu Phát Lộc)
│   ├── README.md
│   ├── nodered_settings.js
│   └── flows_dashboard_telegram.json
└── docs/                                      # Hồ sơ báo cáo kỹ thuật, Báo cáo Word, Slide 14 trang & Minh chứng E2E
    ├── Nhom12_DeTai04.docx                    # Báo cáo đồ án Word chốt cuối (đầy đủ 5 chương, phân công, tiến độ, mục lục tự động)
    ├── BaoCao_KetMon_IoT_Nhom12_14Slide.pptx  # Bộ Slide thuyết trình chốt cuối 14 trang
    ├── BAO_CAO_KY_THUAT_TONG_KET_NHOM12.md    # Báo cáo kỹ thuật tổng kết toàn bộ đồ án (Checklist #9)
    ├── BAO_CAO_KIEM_THU_E2E_TUAN_7_8.md       # Báo cáo kiểm thử tích hợp E2E & xử lý lỗi (Milestone M4)
    ├── BAO_CAO_NGHIEM_THU_CA_NHAN_SV1_HUY.md  # Hồ sơ nghiệm thu cá nhân SV1 Tăng Gia Huy (2001230313)
    ├── BAO_CAO_NGHIEM_THU_CA_NHAN_SV2_LOC.md  # Hồ sơ nghiệm thu cá nhân SV2 Châu Phát Lộc (2001230469)
    ├── BAO_CAO_NGHIEM_THU_CA_NHAN_SV3_THINH.md# Hồ sơ nghiệm thu cá nhân SV3 Lục Xuân Thịnh (2001230931)
    ├── SoDo_KienTruc_4Tang_Nhom12.png
    ├── Sodo_Wokwi_3LED_Huy.png
    ├── Ban_ve_Bo_tri_Layout_Thuc_te.jpg
    ├── MinhChung_MQTTX_Tuan4.png
    ├── MinhChung_NodeRED_Flow_Full.png
    ├── MinhChung_NodeRED_Flow_Connected_SV2.png
    ├── MinhChung_Dashboard_CapNhat.png
    ├── MinhChung_Dashboard_Offline_Timeout_SV2.png
    ├── MinhChung_Dashboard_Online_Safe_SV2.png
    ├── MinhChung_Downlink_Manual_FanOn_SV1.png
    ├── MinhChung_Downlink_Manual_FanOff_SV1.png
    ├── MinhChung_Wokwi_Downlink_Manual_SV1.png
    └── evidence_thinh/
```

---
*Bản quyền thuộc về Nhóm 12 - Học phần Internet of Things (0101101975 / IT4735) - Lớp 14DHTH05 - HUIT 2026.*
