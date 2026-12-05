# BÁO CÁO KỸ THUẬT TỔNG KẾT ĐỒ ÁN MÔN HỌC
## ĐỀ TÀI 04: HỆ THỐNG BÁO KHÓI CẢNH BÁO SỚM THEO KIẾN TRÚC IOT 4 TẦNG

**Trường:** Đại học Công Thương TP.HCM (HUIT)  
**Khoa:** Công nghệ thông tin (Bộ môn Mạng máy tính và Truyền thông)  
**Học phần:** Mạng lưới vạn vật kết nối Internet (Internet of Things)  
**Mã học phần:** `0101101975` (`IT4735`)  
**Lớp học phần:** `14DHTH05` (Thứ 7, Tiết 7 đến Tiết 9)  
**Giảng viên hướng dẫn:** Thầy Võ Hoàng Hải  
**Nhóm thực hiện:** Nhóm 12  
**Kho lưu trữ mã nguồn:** [https://github.com/tidocr0/IoT_HeThongBaoKhoi_Nhom12](https://github.com/tidocr0/IoT_HeThongBaoKhoi_Nhom12)  
**Mô phỏng Wokwi:** [https://wokwi.com/projects/480660154780749825](https://wokwi.com/projects/480660154780749825)  
**Video Demo chạy thực tế (03:18, HD 720p):** [https://drive.google.com/file/d/1lBZcJzWvf7oWbjNO-RY71LBiMNqifeGQ/view?usp=sharing](https://drive.google.com/file/d/1lBZcJzWvf7oWbjNO-RY71LBiMNqifeGQ/view?usp=sharing)  

| STT | Họ và tên sinh viên | Mã số sinh viên | Vai trò thực tế trong nhóm | Khối lượng tích lũy |
| :---: | :--- | :---: | :--- | :---: |
| 1 | Lục Xuân Thịnh | `2001230931` | Nhóm trưởng, phụ trách chính Tầng 2 (HiveMQ TLS 8883), Tầng 3 (Node-RED), Tầng 4 (Dashboard, RBAC, Telegram) và tích hợp E2E | 60 giờ (10 tuần) |
| 2 | Tăng Gia Huy | `2001230313` | Phụ trách chính Tầng 1 (mạch mô phỏng Wokwi, Firmware ESP32, Layout phòng bếp 3D) và trực tiếp chạy Demo | 60 giờ (10 tuần) |
| 3 | Châu Phát Lộc | `2001230469` | Hỗ trợ kiểm thử Tầng 2-3 (lọc gói tin rác, mất kết nối > 20s), chụp minh chứng, cập nhật nhật ký CSV và thuyết trình | 60 giờ (10 tuần) |

---

## CHƯƠNG 1. ĐẶT VẤN ĐỀ VÀ KIẾN TRÚC TỔNG THỂ HỆ THỐNG 4 TẦNG

### 1.1. Bối cảnh bài toán và mục tiêu thiết kế

Tại các khu vực bếp gia đình, phòng trọ sinh viên hoặc kho chứa hàng nhỏ, các đầu báo khói độc lập gắn trần truyền thống thường chỉ phát tiếng còi tại chỗ khi nồng độ khói đã vượt ngưỡng cao. Qua khảo sát thực tế vận hành, cách thiết kế cục bộ này có hai hạn chế rõ rệt. Thứ nhất, khi nồng độ khói mới tăng nhẹ ở mức $300\text{ PPM}$ đến $600\text{ PPM}$ do hơi khói nấu ăn hoặc chập điện âm ỉ ban đầu, hệ thống truyền thống không có cơ chế tự động kích hoạt quạt hút thông gió để giảm nồng độ khí độc trước khi phát sinh ngọn lửa. Thứ hai, khi xảy ra sự cố vào ban đêm hoặc lúc người thuê phòng đi vắng, tiếng còi kêu tại hiện trường không thể thông báo kịp thời tới điện thoại của chủ nhà hay người quản lý từ xa.

Từ thực tế đó, Nhóm 12 xây dựng hệ thống báo khói cảnh báo sớm dựa trên kiến trúc Internet of Things (IoT) 4 tầng hai chiều. Thay vì chỉ dừng ở mức đọc giá trị cảm biến rồi hiển thị ra màn hình Serial Monitor, hệ thống kết hợp đồng thời cảm biến khí khói MQ-2 và cảm biến nhiệt ẩm DHT22 trên vi điều khiển ESP32, truyền dữ liệu qua giao thức MQTT mã hóa TLS cổng `8883` lên tầng xử lý trung gian Node-RED, hiển thị lên bảng điều khiển Web Dashboard theo tiêu chuẩn công nghiệp ISA-101 và gửi cảnh báo tức thời qua ứng dụng Telegram. Ở chiều ngược lại (Downlink), người vận hành có quyền quản trị (`Operator`) có thể gửi lệnh bật/tắt quạt hút hoặc còi báo động từ giao diện web xuống thiết bị ESP32 với cơ chế khóa cờ ghi đè thủ công (`manualOverride`), giữ nguyên trạng thái điều khiển qua các chu kỳ cập nhật dữ liệu định kỳ.

### 1.2. Kiến trúc hệ thống 4 tầng IoT hai chiều (Uplink và Downlink)

Hệ thống của Nhóm 12 tuân thủ mô hình kiến trúc 4 tầng chuẩn hóa của học phần, tách biệt rạch ròi chức năng giữa thu thập vật lý, truyền thông mạng, xử lý luật nghiệp vụ và giao diện ứng dụng người dùng.

![Sơ đồ kiến trúc 4 tầng IoT Nhóm 12](SoDo_KienTruc_4Tang_Nhom12.png)

Luồng dữ liệu chiều lên (Uplink) đi từ cảm biến MQ-2 và DHT22 qua bộ chuyển đổi ADC và giao thức 1-Wire vào vi điều khiển ESP32 DevKitC V4. Tại đây, vi điều khiển thực hiện lọc trung bình trượt 10 mẫu để loại bỏ nhiễu gai điện áp, đánh giá máy trạng thái hữu hạn (FSM) 3 mức (`SAFE`, `WARNING`, `DANGER`) mỗi 1 giây, sau đó đóng gói chuỗi JSON gửi qua kết nối Wi-Fi lên máy chủ HiveMQ Cloud Broker (cổng `8883` SSL/TLS). Theo định kỳ 5 giây một lần, ESP32 đẩy gói tin trạng thái lên chủ đề `nhom12/baokhoi/telemetry` với mức chất lượng dịch vụ `QoS 0`. Trong trường hợp phát hiện nồng độ khói vượt ngưỡng $600\text{ PPM}$ hoặc nhiệt độ phòng vượt $55^\circ\text{C}$, ESP32 lập tức phát gói tin khẩn cấp lên chủ đề `nhom12/baokhoi/alert` với `QoS 1` ngay trong chu kỳ 1 giây mà không chờ hết chu kỳ 5 giây.

Tại Tầng 3 (Middleware), luồng xử lý Node-RED đăng ký nhận (subscribe) cả hai chủ đề `telemetry` và `alert`. Khi gói tin đi vào, nút kiểm tra tính hợp lệ (`mw_fn_anti_junk`) rà soát cấu trúc JSON và kiểu dữ liệu số của trường `smoke_ppm` trước khi chuyển vào bộ xử lý luật tự động hóa (`mw_fn_rule_engine`) và bộ đếm giám sát kết nối 20 giây (`mw_watchdog_20s`). Mọi sự kiện chuyển trạng thái môi trường, mất kết nối hoặc thao tác điều khiển đều được ghi nối tiếp kèm nhãn thời gian thực vào tệp nhật ký `logs/event_history.csv`.

Tại Tầng 4 (Application), dữ liệu đã chuẩn hóa từ Tầng 3 được đẩy lên giao diện Node-RED Dashboard (`http://localhost:1880/ui`) để hiển thị đồng hồ đo khói, đồ thị biến thiên nhiệt độ và độ ẩm, huy hiệu trạng thái kết nối cùng bảng 4 sự kiện gần nhất. Đồng thời, khi xuất hiện cạnh lên (Rising Edge) chuyển vào trạng thái nguy hiểm hoặc mất kết nối quá 20 giây, Tầng 4 gọi giao thức HTTPS POST tới Bot API của Telegram (`@BaoKhoiCanhBao_bot`) để đẩy tin nhắn cảnh báo về điện thoại.

Ở luồng điều khiển chiều xuống (Downlink), khi người vận hành chọn quyền `Operator` trên Dashboard và nhấn các nút điều khiển (`Bật quạt hút`, `Tắt quạt hút`, `Chế độ tự động`), lệnh đi qua cổng kiểm tra phân quyền (`fn_auth_gate`) tại Tầng 3, đóng gói thành chuỗi JSON (`{"cmd":"FAN_ON"}`, `{"cmd":"FAN_OFF"}`, `{"cmd":"AUTO"}`) rồi xuất lên chủ đề `nhom12/baokhoi/cmd` với `QoS 1`. Vi điều khiển ESP32 đang lắng nghe trên chủ đề này sẽ kích hoạt hàm `callback()`, đóng hoặc ngắt chân `GPIO18` điều khiển Module Relay quạt hút và bật cờ `manualFanOverride` để duy trì trạng thái theo đúng yêu cầu của người trực.

---

## CHƯƠNG 2. THIẾT KẾ TẦNG 1: MẠCH MÔ PHỎNG WOKWI, SƠ ĐỒ CHÂN, ĐẶC TÍNH ĐIỆN VÀ FIRMWARE ESP32

### 2.1. Sơ đồ chân (Pinout) và giải thích chức năng từng chân linh kiện

Trong quá trình lắp ráp mạch mô phỏng trên Wokwi VS Code ([firmware_esp32/diagram.json](../firmware_esp32/diagram.json)) cũng như chuẩn bị cho việc đấu nối phần cứng thực tế, việc xác định đúng thứ tự chân và mức điện áp hoạt động của từng linh kiện là điều kiện tiên quyết để tránh hiện tượng đo sai tín hiệu hoặc làm sụt áp nguồn vi điều khiển.

![Sơ đồ mạch mô phỏng Wokwi ESP32 Nhóm 12](Sodo_Wokwi_3LED_Huy.png)

#### 2.1.1. Module cảm biến khí khói MQ-2 (4 chân) và mô phỏng chiết áp ADC
Ngoài thực tế, module cảm biến khói MQ-2 sử dụng chất bán dẫn nhạy khí $\text{SnO}_2$ có độ dẫn điện tăng lên khi tiếp xúc với khói cháy, khí LPG, প্রোপan hoặc khí CO. Trên thân module MQ-2 thương mại có 4 chân giao tiếp:
```text
      ┌──────────────────────────┐
      │   MODULE CẢM BIẾN MQ-2   │
      │  (Mô phỏng: Potentiometer)│
      └──┬───────┬───────┬─────┬─┘
        VCC     GND     DO    AO (SIG)
```
* Chân `VCC`: Cấp nguồn nuôi mạch đo và dây đốt nhiệt (heater coil) bên trong đầu dò. Với phần cứng thực tế, chân này cần nối vào đường `5V` vì dây đốt tiêu thụ dòng khoảng $150\text{ mA}$. Trong môi trường mô phỏng Wokwi, nhóm sử dụng linh kiện chiết áp tuyến tính (`wokwi-potentiometer`, mã `mq2_sim`) nối chân `VCC` vào `3V3` của ESP32 để tạo dải điện áp tương tự chuẩn từ $0\text{V}$ đến $3.3\text{V}$.
* Chân `GND`: Chân Mass chung của mạch cảm biến, nối về chân `GND.1` của ESP32.
* Chân `DO` (Digital Output): Ngõ ra số mức cao/thấp (`HIGH`/`LOW`) lấy từ bộ so sánh op-amp LM393 trên module. Trong đề tài này, chân `DO` được để trống vì hệ thống cần thu thập giá trị nồng độ khói liên tục theo đơn vị PPM để phân chia 3 ngưỡng tự động hóa.
* Chân `AO` (Analog Output, ký hiệu `SIG` trên Wokwi): Ngõ ra điện áp tương tự biến thiên tuyến tính theo nồng độ khói, được nối trực tiếp vào chân `GPIO34` (`ADC1_CH6`) của ESP32.

#### 2.1.2. Cảm biến nhiệt độ và độ ẩm số DHT22 (4 chân)
Cảm biến DHT22 (AM2302) tích hợp cảm biến ẩm điện dung và nhiệt điện trở NTC cùng vi mạch chuyển đổi số bên trong lớp vỏ nhựa trắng có lưới thông khí. Nhìn từ mặt trước có lưới, thứ tự 4 chân từ trái sang phải gồm:
```text
      ┌──────────────────────┐
      │   ┌──────────────┐   │
      │   │  Lưới DHT22  │   │
      │   └──────────────┘   │
      └──┬─────┬─────┬─────┬─┘
        Chân1 Chân2 Chân3 Chân4
         VCC   SDA   NC    GND
```
* Chân 1 (`VCC`): Chân cấp nguồn dương, hoạt động trong dải từ $3.3\text{V}$ đến $5.5\text{V}$. Nhóm nối chân này vào đường `3V3` của ESP32 để mức điện áp logic trên dây dữ liệu đồng nhất ở mức $3.3\text{V}$.
* Chân 2 (`SDA` hoặc `DATA`): Chân truyền nhận dữ liệu số theo chuẩn đơn dây (1-Wire), được đấu vào chân `GPIO15` của ESP32. Khi lắp mạch phần cứng thực tế với dây dẫn dài trên $20\text{ cm}$, giữa chân `SDA` và `VCC` cần mắc thêm một điện trở kéo lên (pull-up resistor) giá trị từ $4.7\text{k}\Omega$ đến $10\text{k}\Omega$ để sườn xung vuông không bị suy hao.
* Chân 3 (`NC` - Not Connected): Chân không sử dụng của nhà sản xuất, để hở hoàn toàn.
* Chân 4 (`GND`): Chân Mass, đấu về chân `GND.1` của ESP32.

#### 2.1.3. Module Relay 1 kênh kích quạt hút DC (6 chân chia 2 phía cách ly)
Để đóng cắt nguồn điện cấp cho quạt hút khói mà không bắt chân GPIO của ESP32 phải chịu tải trực tiếp, nhóm sử dụng Module Relay 1 kênh (`wokwi-relay-module`) có cấu trúc 6 cực chia làm hai phía riêng biệt:
```text
   Phía điều khiển Logic (Từ ESP32)        Phía tiếp điểm đóng cắt tải (Ra Quạt hút)
         VCC (5V)   ──▶ [           ] ◀── NO  (Thường mở -> Nối cực dương A của Quạt)
         GND (GND2) ──▶ [  MODULE   ] ◀── COM (Chân chung -> Nối nguồn dương cấp tải 5V)
   GPIO18 IN (3.3V) ──▶ [   RELAY   ] ◀── NC  (Thường đóng -> Bỏ trống)
```
* Phía điều khiển logic gồm 3 chân header: chân `VCC` nối vào đường `5V` của ESP32 để cấp dòng cho cuộn dây nam châm điện; chân `GND` nối vào `GND.2`; chân `IN` nối vào `GPIO18`. Khi `GPIO18` xuất mức cao (`HIGH` = $3.3\text{V}$), mạch đệm transistor trên module sẽ đóng dòng qua cuộn dây relay.
* Phía tiếp điểm cơ khí gồm 3 domino vít: cực `COM` (Common) là tiếp điểm chung được nối với nguồn cấp tải (`5V`); cực `NO` (Normally Open) là tiếp điểm thường mở, nối với cực dương (`A`) của quạt hút mô phỏng (`fan_sim`, còn cực âm `C` của quạt nối về `GND.3`); cực `NC` (Normally Closed) là tiếp điểm thường đóng, được để trống. Ở trạng thái an toàn (`GPIO18 = LOW`), tiếp điểm giữa `COM` và `NO` hở nên quạt dừng. Khi có cảnh báo khói hoặc lệnh bật quạt (`GPIO18 = HIGH`), tiếp điểm `COM` đóng sang `NO` cấp nguồn cho quạt quay.

#### 2.1.4. Còi báo động Buzzer (2 chân) và cụm 3 đèn LED chỉ thị trạng thái (2 chân/LED)
* Còi báo động (`wokwi-buzzer`): Gồm chân số `1` (cực âm `-`) nối về `GND.2` và chân số `2` (cực tín hiệu `+`) nối vào `GPIO19`. Khi hệ thống rơi vào trạng thái `DANGER`, vi điều khiển gọi hàm `tone(19, 1000)` phát sóng vuông PWM tần số $1000\text{Hz}$ làm màng loa dao động phát âm thanh cảnh báo lớn.
* Cụm 3 đèn LED đơn (`led_green`, `led_yellow`, `led_red`): Mỗi đèn có 2 chân là `A` (Anode, cực dương, chân dài) và `C` (Cathode, cực âm, chân ngắn). Ba chân `A` được nối lần lượt vào `GPIO25` (LED Xanh báo an toàn), `GPIO26` (LED Vàng báo cảnh báo sớm) và `GPIO27` (LED Đỏ nhấp nháy báo cháy khẩn cấp). Ba chân `C` được nối chung về đường `GND.1` (trên mạch phần cứng thực tế mỗi chân `A` hoặc `C` đều mắc nối tiếp với một điện trở hạn dòng $220\,\Omega$).

### 2.2. Bảng đối chiếu đấu nối dây nguồn và tín hiệu (Khớp 100% `diagram.json`)

Bảng dưới đây ghi lại chính xác toàn bộ các cặp kết nối giữa linh kiện ngoại vi và vi điều khiển ESP32 được khai báo trong tệp [firmware_esp32/diagram.json](../firmware_esp32/diagram.json):

| STT | Linh kiện trong mạch | Mã ID (`diagram.json`) | Chân nguồn | Chân đích | Màu dây | Vai trò kỹ thuật trong mạch |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Giao tiếp Serial | `$serialMonitor` | `esp:TX` / `RX` | `RX` / `TX` | Mặc định | Truyền nhận log hệ thống tốc độ `115200 bps` |
| 2 | Cảm biến DHT22 | `dht1` | `dht1:VCC` | `esp:3V3` | `red` | Cấp nguồn $3.3\text{V}$ cho cảm biến nhiệt ẩm |
| 3 | Cảm biến DHT22 | `dht1` | `dht1:GND` | `esp:GND.1` | `black` | Nối Mass chung giữa DHT22 và ESP32 |
| 4 | Cảm biến DHT22 | `dht1` | `dht1:SDA` | `esp:15` (`GPIO15`) | `green` | Đường dữ liệu số 1-Wire đọc nhiệt độ và độ ẩm |
| 5 | Cảm biến khói MQ-2 | `mq2_sim` | `mq2_sim:VCC` | `esp:3V3` | `red` | Điện áp tham chiếu đầu trên cho chiết áp khói |
| 6 | Cảm biến khói MQ-2 | `mq2_sim` | `mq2_sim:GND` | `esp:GND.1` | `black` | Điện áp tham chiếu $0\text{V}$ cho bộ đọc ADC |
| 7 | Cảm biến khói MQ-2 | `mq2_sim` | `mq2_sim:SIG` | `esp:34` (`GPIO34`) | `yellow` | Tín hiệu Analog đưa vào bộ `ADC1_CH6` 12-bit |
| 8 | Còi báo động | `buzzer` | `buzzer:1` (`-`) | `esp:GND.2` | `black` | Cực âm của còi Buzzer |
| 9 | Còi báo động | `buzzer` | `buzzer:2` (`+`) | `esp:19` (`GPIO19`) | `purple` | Ngõ ra xung PWM $1000\text{Hz}$ kích còi hú |
| 10 | Module Relay | `relay` | `relay:VCC` | `esp:5V` | `red` | Nguồn $5\text{V}$ nuôi cuộn dây từ trường của Relay |
| 11 | Module Relay | `relay` | `relay:GND` | `esp:GND.2` | `black` | Mass chung cho mạch kích Relay |
| 12 | Module Relay | `relay` | `relay:IN` | `esp:18` (`GPIO18`) | `orange` | Tín hiệu logic điều khiển đóng/mở tiếp điểm Relay |
| 13 | Mạch tải Quạt hút | `relay` ↔ `fan_sim` | `relay:COM` / `NO` | `esp:5V` / `fan_sim:A` | `red` / `blue` | Đóng nguồn `5V` qua tiếp điểm thường mở `NO` cấp cho Quạt |
| 14 | Mạch tải Quạt hút | `fan_sim` | `fan_sim:C` | `esp:GND.3` | `black` | Cực âm của tải Quạt hút nối về Mass |
| 15 | Đèn LED Xanh | `led_green` | `A` / `C` | `esp:25` / `esp:GND.1` | `green` / `black` | Sáng ở mức `SAFE` (Khói $< 300\text{ PPM}$, Nhiệt $\le 55^\circ\text{C}$) |
| 16 | Đèn LED Vàng | `led_yellow` | `A` / `C` | `esp:26` / `esp:GND.1` | `gold` / `black` | Sáng ở mức `WARNING` ($300 \le \text{Khói} \le 600\text{ PPM}$) |
| 17 | Đèn LED Đỏ | `led_red` | `A` / `C` | `esp:27` / `esp:GND.1` | `red` / `black` | Nhấp nháy ở mức `DANGER` (Khói $> 600$ hoặc Nhiệt $> 55^\circ\text{C}$) |

### 2.3. Phân tích đặc tính điện, tính toán điện trở hạn dòng và chống sụp nguồn 3.3V

Một lỗi thiết kế phần cứng rất phổ biến khi triển khai mạch ESP32 thực tế là lấy toàn bộ dòng nuôi tải công suất (dây đốt cảm biến khí, cuộn hút relay, quạt DC) trực tiếp từ chân `3V3` hoặc chân `GPIO` của vi điều khiển. Trên board ESP32 DevKitC V4, nguồn `5V` từ cổng USB đi qua IC ổn áp tuyến tính LDO (thường là AMS1117-3.3) để hạ xuống $3.3\text{V}$. Dòng cấp tối đa của LDO này đạt khoảng $500\text{ mA}$ đến $800\text{ mA}$ tùy chất lượng tản nhiệt, nhưng bản thân chip ESP32 trong các thời điểm phát sóng Wi-Fi và bắt tay mật mã TLS cổng `8883` đã tiêu thụ các xung dòng đỉnh từ $180\text{ mA}$ đến $250\text{ mA}$. Do đó, ngân sách dòng điện an toàn còn lại trên đường `3V3` cho toàn bộ linh kiện ngoại vi cần được giữ dưới ngưỡng $200\text{ mA}$, và mỗi chân GPIO chỉ được phép kéo dòng liên tục dưới $20\text{ mA}$ (ngưỡng chịu đựng tối đa tuyệt đối theo datasheet là $40\text{ mA}$).

Khi tính toán mạch đèn chỉ thị trạng thái cho 3 LED (`GPIO25`, `GPIO26`, `GPIO27`), điện áp rơi thuận ($V_f$) trên LED đơn sắc thông thường nằm trong khoảng $2.0\text{V}$ đến $2.2\text{V}$. Nếu mắc nối tiếp mỗi LED với một điện trở hạn dòng $R = 220\,\Omega$, dòng điện chạy qua chân GPIO khi đèn sáng được xác định theo định luật Ohm:

$$I_{\text{LED}} = \frac{V_{\text{GPIO}} - V_f}{R} = \frac{3.3\text{ V} - 2.1\text{ V}}{220\,\Omega} \approx 5.45\text{ mA}$$

Giá trị $5.45\text{ mA}$ này vừa đủ để đèn LED phát sáng rõ ràng trong điều kiện ánh sáng phòng học, vừa nhỏ hơn nhiều so với giới hạn $20\text{ mA}$ của một chân GPIO. Hơn nữa, thuật toán điều khiển đèn trong hàm `capNhatDenLED()` chỉ bật đúng 1 đèn tương ứng với trạng thái hiện hành (`SAFE`, `WARNING` hoặc `DANGER`), hai đèn còn lại được kéo xuống mức `LOW`, nên tổng dòng tiêu thụ của cả cụm 3 LED tại mọi thời điểm không vượt quá $5.5\text{ mA}$.

Đối với cơ cấu chấp hành công suất lớn hơn là Module Relay và Quạt hút, một cuộn dây từ trường của Relay 5V thông dụng tiêu thụ dòng từ $50\text{ mA}$ đến $70\text{ mA}$, và dây đốt của cảm biến MQ-2 thực tế tiêu thụ khoảng $150\text{ mA}$. Nếu đấu trực tiếp cuộn dây Relay vào chân `GPIO18` hoặc lấy nguồn từ đường `3V3`, dòng tải vượt quá khả năng chịu đựng của chân vi điều khiển và gây sụt áp tức thời trên đường `3V3`, kích hoạt mạch giám sát điện áp thấp (Brownout Detector) làm ESP32 tự khởi động lại liên tục mỗi khi phát hiện cháy. Để triệt tiêu rủi ro này, nhóm tách đường nguồn nuôi cuộn hút Relay (`relay:VCC`), tiếp điểm nguồn tải (`relay:COM`) và dây đốt MQ-2 sang đường nguồn `5V` (lấy trực tiếp từ nguồn USB/Adapter trước khi qua LDO 3.3V), trong khi chân `GPIO18` chỉ cấp dòng tín hiệu nhỏ khoảng $2 - 5\text{ mA}$ vào cực điều khiển `IN` (qua optocoupler và transistor đệm trên module relay), đồng thời nối chung toàn bộ đường `GND` giữa nguồn 5V và ESP32.

### 2.4. Tổng hợp các lỗi đấu nối phần cứng thường gặp và biện pháp khắc phục

Trong quá trình thử nghiệm mạch, nhóm đã đúc kết 6 lỗi đấu nối phần cứng dễ gặp nhất cùng giải pháp kỹ thuật đã áp dụng trong dự án:

1. **Xung đột bộ chuyển đổi `ADC2` với Wi-Fi trên ESP32:** Vi điều khiển ESP32 có hai bộ ADC là `ADC1` (8 kênh, từ `GPIO32` đến `GPIO39`) và `ADC2` (10 kênh, gồm `GPIO0, 2, 4, 12..15, 25..27`). Một đặc điểm phần cứng của ESP32 là bộ `ADC2` bị trình điều khiển Wi-Fi chiếm quyền sử dụng ngay khi gọi hàm `WiFi.begin()`. Nếu sinh viên cắm chân `AO` của cảm biến khói MQ-2 vào các chân thuộc `ADC2` (ví dụ `GPIO4` hoặc `GPIO12`), hàm `analogRead()` sẽ trả về giá trị lỗi hoặc không đọc được khi hệ thống kết nối MQTT. Nhóm đã khắc phục triệt để bằng cách cố định chân đọc cảm biến khói tại **`GPIO34` (`ADC1_CH6`)**, hoạt động độc lập hoàn toàn với Wi-Fi.
2. **Đấu nhầm tiếp điểm `NC` thay vì `NO` trên Module Relay:** Module Relay có cả tiếp điểm thường đóng (`NC`) và thường mở (`NO`). Nếu nối quạt hút vào chân `NC`, quạt sẽ quay liên tục lúc môi trường an toàn và lại ngừng quay khi có cháy. Trong `diagram.json`, nhóm đấu nguồn `5V` vào chân `COM` và đấu cực dương quạt hút vào chân **`NO` (Normally Open)** để quạt chỉ chạy khi có lệnh kích.
3. **Thiếu đường Mass (`GND`) chung giữa mạch điều khiển và mạch tải:** Khi sử dụng nguồn 5V rời cho Relay và cảm biến MQ-2 mà quên nối dây `GND` của nguồn 5V vào chân `GND` của ESP32, điện áp tại chân `IN` của Relay và chân `GPIO34` không có mốc $0\text{V}$ chung, dẫn tới hiện tượng số đo PPM nhảy ngẫu nhiên và Relay không đóng. Toàn bộ các nhánh Mass (`GND.1`, `GND.2`, `GND.3`) trong mạch của nhóm đều được liên kết đồng nhất.
4. **Đấu ngược cực Anode (`A`) và Cathode (`C`) của đèn LED:** Khi mắc chân `C` vào GPIO và chân `A` xuống `GND`, phân cực ngược làm đèn LED không phát sáng dù logic phần mềm đúng. Trong sơ đồ của nhóm, toàn bộ chân `A` nối về `GPIO25, 26, 27` và chân `C` nối về `GND.1`.
5. **Bỏ qua điện trở hạn dòng LED trên mạch thực tế:** Trong trình mô phỏng Wokwi, LED ảo vẫn sáng bình thường khi nối thẳng vào GPIO, nhưng khi lắp trên breadboard thật mà không có điện trở $220\,\Omega - 330\,\Omega$, dòng qua LED tăng vọt gây nóng chip và cháy LED.
6. **Không xử lý giá trị `NaN` và gai nhiễu cảm biến:** Cảm biến DHT22 đôi khi trả về giá trị `NaN` (Not a Number) nếu chu kỳ đọc quá sát nhau, còn cảm biến MQ-2 thường có các gai nhiễu điện áp ngắn hạn. Nhóm giải quyết bằng bộ lọc trung bình trượt 10 mẫu trong hàm `docVaLocKhoi()` và câu lệnh kiểm tra `if (!isnan(t)) globalTemp = t;` để giữ lại mẫu đo hợp lệ liền trước.

### 2.5. Bản đồ cấu trúc hàm Firmware ESP32 (`main.cpp` Code Map)

Mã nguồn [firmware_esp32/src/main.cpp](../firmware_esp32/src/main.cpp) được phân rã thành 7 khối chức năng tuần tự, giúp từng thành viên dễ bảo trì và kiểm thử độc lập:

* **Khối ① (Khai báo cấu hình GPIO, MQTT TLS và biến trạng thái):** Định nghĩa hằng số chân phần cứng (`DHTPIN 15`, `MQ2_PIN 34`, `RELAY_PIN 18`, `BUZZER_PIN 19`, `LED_GREEN_PIN 25`, `LED_YELLOW_PIN 26`, `LED_RED_PIN 27`), thông tin máy chủ HiveMQ Cloud cổng `8883`, mảng vòng 10 phần tử `smokeSamples[10]` và hai biến cờ ghi đè thủ công `manualFanOverride`, `manualBuzzerOverride`.
* **Khối ② (`docVaLocKhoi()`):** Đọc giá trị điện áp thô 12-bit từ `analogRead(MQ2_PIN)`, trừ đi mẫu cũ nhất trong mảng vòng 10 mẫu, cộng mẫu mới vào biến tổng `smokeTotal`, chia trung bình cho `SMOKE_SAMPLES` (10) rồi ánh xạ tuyến tính qua hàm `map(avgADC, 0, 4095, 0, 1000)` ra nồng độ PPM từ $0$ đến $1000$.
* **Khối ③ (`capNhatDenLED(SystemState state)`):** Bật sáng đèn LED Xanh khi `state == SAFE`, bật sáng đèn LED Vàng khi `state == WARNING`, và đảo trạng thái biến tĩnh `redBlink` mỗi chu kỳ 1 giây để tạo hiệu ứng nhấp nháy đèn LED Đỏ khẩn cấp khi `state == DANGER`.
* **Khối ④ (`dieuKhienThietBi(SystemState state)`):** Kiểm tra cờ `!manualFanOverride`; nếu đang ở chế độ tự động, hàm ngắt Relay quạt khi `SAFE` và đóng Relay quạt (`digitalWrite(RELAY_PIN, HIGH)`) ngay từ mức `WARNING` trở lên để hút khói sớm. Với còi báo động, hàm kiểm tra `!manualBuzzerOverride` và chỉ gọi `tone(BUZZER_PIN, 1000)` khi vào mức `DANGER` nhằm tránh gây tiếng ồn hoang mang khi khói mới ở ngưỡng cảnh báo nhẹ.
* **Khối ⑤ (`callback(char* topic, byte* payload, unsigned int length)`):** Xử lý gói tin JSON chiều xuống trên chủ đề `nhom12/baokhoi/cmd` bằng thư viện `ArduinoJson`. Khi nhận `"cmd": "FAN_ON"` hoặc `"FAN_OFF"`, hàm bật cờ `manualFanOverride = true` và đóng/ngắt chân `RELAY_PIN` tức thì. Khi nhận `"cmd": "AUTO"`, hàm hạ cả hai cờ `manualFanOverride` và `manualBuzzerOverride` về `false` để trả quyền điều khiển cho máy trạng thái tự động.
* **Khối ⑥ (`reconnect()` và `publishAlert()`):** Hàm `reconnect()` sử dụng bộ đếm không chặn `millis()` để thử kết nối lại tới HiveMQ Cloud mỗi 5 giây khi mất kết nối mà không làm đơ vòng lặp đọc cảm biến tại chỗ. Hàm `publishAlert()` đóng gói thông tin báo cháy khẩn cấp và xuất ngay lên chủ đề `nhom12/baokhoi/alert` ngay tại thời điểm phát hiện chuyển trạng thái vào `DANGER`.
* **Khối ⑦ (`setup()` và `loop()`):** Hàm `setup()` khởi tạo cổng Serial `115200`, cấu hình GPIO, kết nối mạng `Wokwi-GUEST` trên kênh cố định số 6 (`WiFi.begin(ssid, password, 6)`) giúp bắt sóng nhanh trong trình mô phỏng VS Code, cấu hình TLS (`espClient.setInsecure()`) và đăng ký `callback`. Hàm `loop()` chia làm hai bộ định thời độc lập bằng `millis()`: nhánh 1 giây (`1000 ms`) phục vụ đọc cảm biến, chạy FSM và phát hiện báo động tức thời; nhánh 5 giây (`5000 ms`) phục vụ xuất gói tin `telemetry` định kỳ và in bảng thông số căn lề chuẩn ra cửa sổ Serial Monitor.

![Bản vẽ bố trí lắp đặt thiết bị thực tế trong phòng bếp](Ban_ve_Bo_tri_Layout_Thuc_te.jpg)

---

## CHƯƠNG 3. THIẾT KẾ TẦNG 2 VÀ TẦNG 3: MẠNG MQTT OVER TLS, LUỒNG MIDDLEWARE NODE-RED VÀ LƯU TRỮ SỰ KIỆN CSV

### 3.1. Quy hoạch chủ đề MQTT (Topic Hierarchy) và cấu trúc bản tin JSON

Ở Tầng 2 (Network), hệ thống sử dụng dịch vụ đám mây HiveMQ Cloud hỗ trợ mã hóa TLS ở cổng `8883` kèm cơ chế xác thực người dùng (`iot_t4_1315`). Để phân tách rõ luồng dữ liệu định kỳ, luồng báo động khẩn cấp và luồng lệnh điều khiển từ xa, Châu Phát Lộc đã quy hoạch không gian chủ đề theo cấu trúc phân cấp 3 nhánh chuẩn dưới tiền tố `nhom12/baokhoi/`:

| Tên chủ đề (MQTT Topic) | Chiều truyền | QoS | Tần suất / Sự kiện kích hoạt | Cấu trúc bản tin JSON thực tế |
| :--- | :---: | :---: | :--- | :--- |
| `nhom12/baokhoi/telemetry` | Uplink (ESP32 $\rightarrow$ Node-RED) | `0` | Định kỳ mỗi 5 giây | `{"smoke_ppm":440,"temp":35.8,"hum":56.0,"state":"WARNING","fan":1,"buzzer":0}` |
| `nhom12/baokhoi/alert` | Uplink (ESP32 $\rightarrow$ Node-RED) | `1` | Tức thì ($<1\text{s}$) khi chuyển vào `DANGER` | `{"alert":"FIRE_ALARM","smoke_ppm":780,"temp":62.0,"hum":42.0,"state":"DANGER","msg":"..."}` |
| `nhom12/baokhoi/cmd` | Downlink (Node-RED $\rightarrow$ ESP32) | `1` | Khi chuyển ngưỡng FSM hoặc bấm nút Web | `{"cmd":"FAN_ON"}`, `{"cmd":"FAN_OFF"}`, `{"cmd":"AUTO"}`, `{"buzzer":1}` |

Việc tách riêng chủ đề `nhom12/baokhoi/alert` với mức `QoS 1` (At least once delivery) cho phép bản tin báo cháy đi theo một nhánh ưu tiên riêng trong Node-RED để kích hoạt ngay thông báo Telegram trong vòng chưa tới 1 giây, trong khi chủ đề `nhom12/baokhoi/telemetry` dùng `QoS 0` để giảm tải băng thông cho các bản tin cập nhật biểu đồ mỗi 5 giây. Ngoài ra, trong tệp cấu hình [application_dashboard/flows_dashboard_telegram.json](../application_dashboard/flows_dashboard_telegram.json), trường `clientid` của cấu hình MQTT Broker được để trống (`""`) nhằm để Node-RED tự động cấp phát mã định danh ngẫu nhiên khi khởi động, giúp cả 3 thành viên trong nhóm cùng mở bảng điều khiển trên 3 máy tính cá nhân khác nhau mà không xảy ra hiện tượng máy sau đá văng kết nối của máy trước.

![Minh chứng kiểm thử gói tin MQTT TLS 8883 trên phần mềm MQTTX](MinhChung_MQTTX_Tuan4.png)

### 3.2. Kiến trúc luồng xử lý Tầng 3 Middleware trên Node-RED

Theo đúng yêu cầu của đề cương môn học, Tầng 3 Middleware không chỉ đơn thuần chuyển tiếp (forward) dữ liệu thô từ ESP32 lên giao diện mà phải đóng vai trò là trung tâm lọc nhiễu dữ liệu, thực thi luật tự động hóa, giám sát sức khỏe kết nối thiết bị và ghi nhật ký kiểm toán.

![Luồng xử lý Node-RED Tầng 3 kết nối HiveMQ Cloud SSL 8883](MinhChung_NodeRED_Flow_Connected_SV2.png)

Các khối xử lý cốt lõi được cài đặt trong Tab Tầng 3 của Node-RED bao gồm:

1. **Bộ lọc dữ liệu rác và chống sập luồng (`Bộ Lọc JSON Hợp Lệ - Loại Bỏ Rác`):** Khi có bất kỳ gói tin nào đi vào từ chủ đề `nhom12/baokhoi/telemetry`, nút hàm này kiểm tra xem đối tượng `msg.payload` có tồn tại và trường `typeof msg.payload.smoke_ppm === "number"` hay không. Nếu một thiết bị lạ hoặc kịch bản kiểm thử bắn chuỗi văn bản sai định dạng (ví dụ `{"smoke_ppm": "chu_khong_phai_so"}`), nút lọc sẽ ghi cảnh báo ra cửa sổ Debug và trả về `return null` để chặn đứng gói tin ngay tại biên mạng, không để dữ liệu lỗi đi vào làm hỏng đồ thị Dashboard hay gây sai lệch bộ đếm Watchdog.
2. **Giải thuật tự động hóa kích hoạt theo cạnh (Edge-Trigger Rule Engine) và đồng bộ Manual Override:** Trong các hệ thống thiết kế sơ sài, nếu cứ mỗi 5 giây nhận được gói tin `SAFE (< 300 PPM)` mà Node-RED lại gửi lệnh `{"cmd": "AUTO"}` hoặc `{"cmd": "FAN_OFF"}` xuống ESP32, thì khi người vận hành trên Web Dashboard chủ động bấm nút `Bật quạt hút` để thông gió phòng bếp, chỉ 5 giây sau gói tin định kỳ sẽ tự động tắt mất quạt của người dùng. Để giải quyết bài toán xung đột điều khiển hai chiều này, hàm `Rule Engine (Edge-Trigger 3 Ngưỡng)` lưu trạng thái của chu kỳ trước trong biến ngữ cảnh `context.get('prevEnvState')` và cờ `global.get('manualOverride')`:
   * Chỉ khi trạng thái môi trường thực sự **chuyển từ mức này sang mức khác** (`prevState !== currentState`), Rule Engine mới phát lệnh điều khiển tự động xuống chủ đề `nhom12/baokhoi/cmd` và sinh bản ghi sự kiện vào tệp CSV.
   * Khi môi trường đang ở mức `SAFE` và người dùng đã bật cờ `manualOverride = true` từ Dashboard, hệ thống giữ nguyên trạng thái quạt theo ý muốn của người vận hành.
   * Tuy nhiên, để đảm bảo an toàn cháy nổ cao nhất, nếu nồng độ khói vọt lên trên $600\text{ PPM}$ hoặc nhiệt độ vượt $55^\circ\text{C}$ (`currentState === "DANGER"`), hệ thống ưu tiên an toàn tính mạng bằng cách tự động hủy chế độ tắt tay, cưỡng bức gửi lệnh `{"cmd": "FAN_ON", "buzzer": 1}` để bật tối đa quạt hút và còi báo động.
3. **Bộ đếm giám sát mất kết nối thiết bị (`Watchdog Timeout > 20s`):** Để phát hiện tình huống thiết bị ESP32 tại hiện trường bị mất nguồn điện hoặc đứt kết nối Wi-Fi, nhóm sử dụng nút `trigger` cấu hình thời gian chờ 20 giây kết hợp cờ `extend delay if new message arrives`. Bình thường, cứ mỗi 5 giây gói tin `telemetry` gửi về sẽ làm mới (reset) bộ đếm 20 giây này. Nếu quá 20 giây liên tiếp không có gói tin nào từ ESP32, nút Watchdog sẽ kích hoạt hàm `Xử Lý Sự Cố Mất Kết Nối`, đặt biến `global.set('deviceOnline', false)`, chuyển huy hiệu trên Dashboard sang màu đỏ `MẤT KẾT NỐI (OFFLINE TIMEOUT > 20s)`, ghi mã sự kiện `OFFLINE_TIMEOUT` vào tệp CSV và đẩy tin nhắn cảnh báo mất kết nối về Telegram. Ngay khi ESP32 có mạng trở lại và gửi gói tin đầu tiên, nút `Cập Nhật Trạng Thái ONLINE` phát hiện `wasOffline === true`, khôi phục huy hiệu xanh `ESP32 ONLINE` và ghi nhận sự kiện `DEVICE_RECONNECTED`.
4. **Cơ chế lưu trữ lịch sử sự kiện ra tệp CSV (`logs/event_history.csv`):** Thay vì phụ thuộc vào một hệ quản trị cơ sở dữ liệu nặng nề đòi hỏi phải cài đặt dịch vụ ngầm trên từng máy tính, Tầng 3 lưu trữ toàn bộ lịch sử vận hành vào tệp phẳng [logs/event_history.csv](../logs/event_history.csv) thông qua nút `file` ở chế độ ghi nối tiếp (Append-only). Mỗi dòng bản ghi gồm 7 cột chuẩn: `timestamp` (giờ Việt Nam `UTC+7`), `event_type`, `source`, `smoke_ppm`, `temp`, `hum` và `action`. Cách thiết kế này vừa đáp ứng yêu cầu lưu vết sự kiện (event history) của Tuần 5 trong kế hoạch học phần, vừa cho phép mở trực tiếp tệp nhật ký bằng phần mềm Microsoft Excel để hậu kiểm, đồng thời giữ cho bộ mã nguồn chạy được ngay lập tức trên mọi máy tính sau khi tải về.

---

## CHƯƠNG 4. THIẾT KẾ TẦNG 4: GIAO DIỆN DASHBOARD CHUẨN ISA-101 HMI, PHÂN QUYỀN RBAC, TELEGRAM BOT VÀ BẢO MẬT IOT

### 4.1. Thiết kế giao diện Web Dashboard theo tiêu chuẩn công nghiệp ISA-101 High-Performance HMI

Khi xây dựng bảng điều khiển giám sát tại Tầng 4, nhiều giao diện IoT thường mắc lỗi lạm dụng nền tối cùng quá nhiều mảng màu đỏ, cam, xanh rực rỡ trên mọi thẻ thông số, khiến người trực vận hành bị mỏi mắt và khó nhận diện nhanh vị trí xảy ra sự cố. Dựa trên tài liệu hướng dẫn của giảng viên về tiêu chuẩn công nghiệp **ISA-101 (High-Performance HMI)**, Lục Xuân Thịnh đã thiết kế giao diện Node-RED Dashboard theo phong cách nền sáng trung tính (`#f8fafc` và thẻ trắng `#ffffff` viền `#e2e8f0`), phân chia màn hình thành 3 phân vùng chức năng rõ ràng và chỉ kích hoạt màu sắc cảnh báo (Vàng `#f59e0b` hoặc Đỏ `#dc2626`) đúng lúc có sự kiện bất thường.

![Giao diện Web Dashboard Nhóm 12 ở trạng thái Cảnh báo sớm 445 PPM](MinhChung_Dashboard_CapNhat.png)

Cấu trúc 3 cột trên giao diện Dashboard (`http://localhost:1880/ui`) được lựa chọn loại biểu đồ tương ứng với bản chất từng nguồn dữ liệu:
* **Phân vùng 1 (Cột trái - Giám sát chỉ số an toàn khói và trạng thái kết nối):** Sử dụng biểu đồ đồng hồ kim bán nguyệt (`ui_gauge`) cho nồng độ khói MQ-2 ($0 - 1000\text{ PPM}$) vì đây là đại lượng tức thời cần so sánh trực tiếp với 3 ngưỡng giới hạn an toàn ($0 - 300\text{ PPM}$ màu xanh lá, $300 - 600\text{ PPM}$ màu vàng cam, $600 - 1000\text{ PPM}$ màu đỏ). Ngay bên dưới đồng hồ là thẻ chẩn đoán trạng thái dung hợp đa cảm biến (tự động đổi nền xanh/vàng/đỏ theo cả khói lẫn nhiệt độ) và huy hiệu giám sát đường truyền Watchdog (`ESP32 ONLINE` hoặc `MẤT KẾT NỐI OFFLINE TIMEOUT > 20s`).
* **Phân vùng 2 (Cột giữa - Biểu đồ xu hướng môi trường và bảng lịch sử sự kiện CSV):** Sử dụng biểu đồ đường theo thời gian (`ui_chart` dạng Line Chart) cho nhiệt độ ($^\circ\text{C}$) và độ ẩm ($\%$) từ cảm biến DHT22, giúp người trực quan sát được tốc độ gia tăng nhiệt độ theo thời gian. Phía dưới biểu đồ là hai ô chỉ số tức thời và bảng **Lịch sử sự kiện Middleware (CSV Log)** hiển thị trực tiếp 4 sự kiện mới nhất đọc từ tệp `logs/event_history.csv`.
* **Phân vùng 3 (Cột phải - Phân quyền RBAC, điều khiển Downlink và nhật ký Telegram):** Đặt trình đơn thả xuống (`ui_dropdown`) chọn vai trò người dùng ở vị trí đầu tiên, tiếp theo là 4 nút nhấn điều khiển từ xa (`Bật quạt hút`, `Tắt quạt hút`, `Chế độ tự động`, `Test báo cháy và gửi Telegram`), thẻ phản hồi trạng thái cơ cấu chấp hành và thẻ tóm tắt nội dung bản tin Telegram vừa phát đi.

### 4.2. Cơ chế kiểm soát phân quyền cơ bản (RBAC) và chống spam cảnh báo Telegram

Để đáp ứng yêu cầu của Tuần 6 về kiểm tra phân quyền cơ bản và tránh trường hợp người xem không có thẩm quyền vô tình bấm tắt quạt hút khói trên giao diện web, Tầng 4 cài đặt cổng kiểm soát truy cập dựa trên vai trò (Role-Based Access Control - RBAC) gồm hai cấp độ là **`Operator (Quản trị - Được điều khiển)`** và **`Viewer (Chỉ xem - Khóa nút điều khiển)`**. Khi người dùng chuyển trình đơn sang quyền `Viewer` và nhấn bất kỳ nút điều khiển nào, nút hàm `fn_auth_gate` sẽ chặn gói tin trước khi tới node MQTT Out, không cho phát lệnh xuống chủ đề `nhom12/baokhoi/cmd`, đồng thời hiển thị thông báo cảnh báo màu đỏ `TỪ CHỐI LỆNH (CHỈ XEM)` trên giao diện và ghi bản ghi kiểm toán `AUTH_DENIED_VIEWER` vào tệp `logs/event_history.csv`.

![Minh chứng tin nhắn cảnh báo cháy khẩn cấp gửi về điện thoại qua Telegram Bot](evidence_thinh/MinhChung_Telegram_Alert_Phone_Thinh.png)

Đối với tính năng cảnh báo từ xa qua ứng dụng Telegram (`@BaoKhoiCanhBao_bot`), nếu hệ thống gửi tin nhắn theo mức (Level-Trigger) mỗi khi nhận được gói tin có khói trên $600\text{ PPM}$, thì một đám cháy kéo dài 2 phút sẽ sinh ra连续 24 tin nhắn trùng lặp (5 giây/tin), vừa gây phiền nhiễu cho người nhận vừa dễ bị máy chủ Telegram khóa tạm thời do vượt ngưỡng giới hạn tần suất (HTTP 429 Too Many Requests). Nhóm đã kết hợp hai tầng bảo vệ: thứ nhất là phát hiện cạnh lên (`previousState != DANGER && currentState == DANGER`) để chỉ gửi đúng 1 tin nhắn báo động khẩn cấp tại thời điểm vừa bùng phát cháy và 1 tin nhắn báo an toàn khi khói đã hạ xuống dưới $300\text{ PPM}$; thứ hai là bộ giới hạn tần suất (`rate-limit 60s`) cho các thông báo mất kết nối Watchdog.

### 4.3. Phân tích an toàn và bảo mật hạ tầng IoT (Liên hệ Chương 4 Đề cương học phần)

Trong học phần Internet of Things (Chương 4: An toàn và Bảo mật IoT), giảng viên đã nêu rõ các nguy cơ thực tế khi triển khai thiết bị IoT lên môi trường Internet công cộng, điển hình là việc sử dụng công cụ tìm kiếm **Shodan (`shodan.io`)** có thể quét ra hàng trăm ngàn máy chủ MQTT Broker mở cổng mặc định `1883` không mật khẩu, hoặc bài học từ lỗ hổng bảo mật của mẫu tủ lạnh thông minh Samsung `RF28HMELBSR` (công bố tại hội nghị DEF CON 23) có sử dụng kết nối SSL nhưng bỏ qua bước kiểm tra tính hợp lệ của chứng chỉ số máy chủ (Certificate Validation), tạo kẽ hở cho kẻ tấn công thực hiện nghe lén và giả mạo trung gian (Man-in-the-Middle).

Nhóm 12 đã áp dụng 4 biện pháp phòng vệ cụ thể vào hệ thống báo khói để giải quyết các nguy cơ trên:
1. **Loại bỏ hoàn toàn cổng MQTT `1883` không mã hóa, chuyển sang TLS cổng `8883` có xác thực:** Toàn bộ kết nối từ ESP32, trình giả lập Python và Node-RED đều đi qua cụm máy chủ HiveMQ Cloud sử dụng giao thức SSL/TLS trên cổng `8883` kèm thông tin định danh `username` và `password` riêng. Nhờ đó, các công cụ quét cổng tự động trên Shodan không thể đọc trộm thông số cảm biến hay gửi lệnh giả mạo vào chủ đề `nhom12/baokhoi/cmd`.
2. **Nhận diện rõ giới hạn của `espClient.setInsecure()` trong môi trường mô phỏng và giải pháp chứng chỉ Root CA cho sản phẩm thực tế:** Trong mã nguồn `main.cpp` chạy trên trình mô phỏng Wokwi, nhóm có chú thích rõ `// LAB/DEMO only` tại dòng lệnh `espClient.setInsecure()`. Dòng lệnh này giúp mã hóa luồng dữ liệu chống nghe lén thụ động trên đường truyền mà không tốn bộ nhớ RAM kiểm tra chuỗi chứng chỉ khi demo, nhưng về mặt lý thuyết vẫn có điểm yếu tương tự lỗ hổng không xác thực chứng chỉ của thiết bị tại DEF CON 23. Khi đóng gói ra phần cứng thương mại ngoài đời thực, chỉ cần thay thế `espClient.setInsecure()` bằng hàm `espClient.setCACert(isrg_root_x1_ca)` nạp chứng chỉ gốc của Let's Encrypt/HiveMQ để xác thực hai chiều chống hoàn toàn tấn công Man-in-the-Middle.
3. **Kiểm tra hợp lệ đầu vào (Input Validation) chống tấn công làm sập luồng (DoS/Injection):** Tương tự nguyên lý kiểm thử bảo mật ứng dụng web của công cụ OWASP ZAP, nút `Bộ Lọc JSON Hợp Lệ` tại Tầng 3 kiểm tra chặt kiểu dữ liệu số của từng trường JSON trước khi đưa vào tính toán, ngăn chặn hoàn toàn việc kẻ tấn công gửi các gói tin JSON dị dạng làm sập tiến trình Node-RED.
4. **Cách ly khóa bí mật (Secret Management) khỏi kho mã nguồn công khai:** Toàn bộ mã Token của Bot Telegram và tệp lưu mật khẩu cục bộ (`*.local.json`, `*_cred.json`) đều được đưa vào danh sách chặn `.gitignore`. Trên kho lưu trữ GitHub công khai chỉ lưu trữ tệp mẫu sử dụng biến giữ chỗ `<YOUR_TELEGRAM_BOT_TOKEN>`, còn kịch bản `CHAY_DASHBOARD.bat` sẽ tự động sinh tệp chạy cục bộ trên máy cá nhân.

---

## CHƯƠNG 5. KẾT QUẢ KIỂM THỬ END-TO-END, ĐÁNH GIÁ RUBRIC VÀ HƯỚNG PHÁT TRIỂN MỞ RỘNG

### 5.1. Ma trận kết quả kiểm thử tích hợp End-to-End (8 kịch bản chuẩn Milestone M4)

Trong giai đoạn Tuần 7 và Tuần 8, cả ba thành viên Tăng Gia Huy (thao tác và giám sát đầu thiết bị Wokwi trên VS Code), Châu Phát Lộc (giám sát luồng MQTT TLS `8883`, Node-RED Middleware và tệp nhật ký CSV) và Lục Xuân Thịnh (kiểm thử Web Dashboard, phân quyền RBAC và tin nhắn Telegram) đã tiến hành kiểm thử chéo toàn bộ 8 kịch bản vận hành hai chiều.

| Mã TC | Tên kịch bản kiểm thử | Thao tác kích hoạt đầu vào | Kết quả thực tế ghi nhận trên 4 tầng | Độ trễ đo được | Kết quả |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **TC01** | **Rule 1: Trạng thái An toàn (`SAFE`)** | Chỉnh khói $< 300\text{ PPM}$ ($120\text{ PPM}$), Nhiệt độ $28.0^\circ\text{C} \le 55^\circ\text{C}$. | Trên Wokwi đèn LED Xanh sáng, Quạt tắt (`0`), Còi tắt (`0`). Trên Dashboard đồng hồ hiển thị vạch xanh $120\text{ PPM}$, thẻ báo `MÔI TRƯỜNG AN TOÀN`, CSV ghi mã `SYSTEM_ONLINE_SAFE`. | Uplink: $\sim 142\text{ ms}$ | **PASS** |
| **TC02** | **Rule 2: Cảnh báo sớm (`WARNING`)** | Tăng khói lên vùng $300 - 600\text{ PPM}$ ($445\text{ PPM}$), Nhiệt độ $35.8^\circ\text{C}$. | Đèn LED Vàng sáng, chân `GPIO18` lên mức cao đóng Relay **tự động bật quạt hút (`1`)** để tản khói sớm, còi Buzzer vẫn tắt (`0`). Dashboard chuyển thẻ vàng cảnh báo, CSV ghi `WARNING_HIGH_SMOKE`. | Uplink: $\sim 155\text{ ms}$ | **PASS** |
| **TC03** | **Rule 3A: Báo cháy khói cao (`DANGER`)** | Tăng khói vượt ngưỡng $> 600\text{ PPM}$ ($780 - 833\text{ PPM}$). | Đèn LED Đỏ nhấp nháy, Quạt hút bật tối đa (`1`), Còi hú $1000\text{Hz}$ (`1`). ESP32 bắn tức thời gói `alert` (`QoS 1`), Bot Telegram gửi tin nhắn khẩn cấp về điện thoại, CSV ghi `FIRE_ALARM_URGENT`. | Alert: $\sim 88 - 240\text{ ms}$ (Telegram $\sim 520\text{ ms}$) | **PASS** |
| **TC04** | **Rule 3B: Đa cảm biến (Cháy nhiệt cao ít khói)** | Giữ khói thấp ($180 - 220\text{ PPM}$) nhưng kéo nhiệt độ DHT22 lên $62.0^\circ\text{C} > 55^\circ\text{C}$. | Máy trạng thái FSM phát hiện điều kiện `globalTemp > 55.0`, lập tức kích hoạt mức `DANGER` (LED Đỏ nháy, Còi hú, Quạt bật) và gửi Telegram báo cháy do nhiệt độ cao bất thường. | Alert: $\sim 95\text{ ms}$ | **PASS** |
| **TC05** | **Tình huống lỗi #1: Mất kết nối thiết bị (`Watchdog > 20s`)** | Dừng mô phỏng ESP32 / ngắt truyền gói tin định kỳ và bấm giờ chờ 20 giây. | Đúng giây thứ 20.0, Node-RED kích hoạt nhánh Timeout, Dashboard bật thẻ đỏ `MẤT KẾT NỐI (OFFLINE TIMEOUT > 20s)`, gửi cảnh báo Telegram và ghi `OFFLINE_TIMEOUT` vào CSV. Khi bật lại ESP32, hệ thống tự kết nối lại sau $5\text{s}$ và ghi `DEVICE_RECONNECTED`. | Đúng $20.0\text{ s}$ (Reconnect $5.0\text{ s}$) | **PASS** |
| **TC06** | **Tình huống lỗi #2: Lọc dữ liệu rác & lỗi cảm biến `NaN`** | Bắn gói tin JSON sai kiểu số `{"smoke_ppm": "chu_khong_phai_so"}` và giả lập DHT22 lỗi đọc. | Trên ESP32 lệnh `if (!isnan(t))` giữ nguyên giá trị nhiệt độ hợp lệ liền trước. Trên Node-RED nút `Bộ Lọc JSON Hợp Lệ` hủy gói rác, luồng và Dashboard hoạt động ổn định không bị sập. | Lọc tức thì $< 5\text{ ms}$ | **PASS** |
| **TC07** | **Tình huống an toàn #3: Chặn quyền `Viewer` (RBAC)** | Chuyển Dropdown phân quyền trên Dashboard sang `Viewer (Chỉ xem)` rồi nhấn nút `Bật quạt hút`. | Cổng `fn_auth_gate` chặn lệnh, không phát MQTT xuống ESP32, giao diện hiện cảnh báo đỏ `TỪ CHỐI LỆNH (CHỈ XEM)` và tệp CSV ghi nhận dòng `AUTH_DENIED_VIEWER`. | Gate: $\sim 12\text{ ms}$ | **PASS** |
| **TC08** | **Luồng Downlink & Chống ghi đè (`Manual Override`)** | Chọn quyền `Operator`, nhấn `Bật quạt hút (MANUAL ON)` và `Tắt quạt hút (MANUAL OFF)` từ Web Dashboard. | ESP32 nhận gói `{"cmd":"FAN_ON"}` / `{"cmd":"FAN_OFF"}` trên Serial Monitor, đóng/ngắt Relay chân `GPIO18`, bật cờ `(Manual)` và **giữ nguyên trạng thái quạt qua các chu kỳ 5 giây tiếp theo** cho tới khi nhấn nút `Chế độ tự động (AUTO)`. | Downlink: $\sim 168\text{ ms}$ | **PASS** |

### 5.2. Hình ảnh minh chứng kiểm thử thực tế của 3 thành viên

1. **Minh chứng thiết bị Wokwi trên VS Code nhận lệnh Downlink Manual Override giữ trạng thái `Quat: 0 (Manual)` ở nồng độ 833 PPM (SV1 Tăng Gia Huy):**  
   ![Wokwi VS Code nhận lệnh Downlink Manual Override](MinhChung_Wokwi_Downlink_Manual_SV1.png)

2. **Minh chứng điều khiển Bật quạt hút thủ công (`MANUAL_FAN_ON`) trên Dashboard (SV1 Tăng Gia Huy):**  
   ![Dashboard Manual Fan ON](MinhChung_Downlink_Manual_FanOn_SV1.png)

3. **Minh chứng điều khiển Tắt quạt hút thủ công (`MANUAL_FAN_OFF`) không bị gói tin 5 giây ghi đè (SV1 Tăng Gia Huy):**  
   ![Dashboard Manual Fan OFF](MinhChung_Downlink_Manual_FanOff_SV1.png)

4. **Minh chứng kiểm thử Tình huống lỗi #1: Cảnh báo mất kết nối thiết bị quá 20 giây (`OFFLINE TIMEOUT > 20s`) và ghi vết CSV (SV2 Châu Phát Lộc):**  
   ![Dashboard Offline Timeout 20s](MinhChung_Dashboard_Offline_Timeout_SV2.png)

5. **Minh chứng thiết bị tự động kết nối lại (`DEVICE_RECONNECTED`) và trở về trạng thái giám sát an toàn (SV2 Châu Phát Lộc):**  
   ![Dashboard Online Safe Reconnected](MinhChung_Dashboard_Online_Safe_SV2.png)

6. **Minh chứng luồng Node-RED hợp nhất Tầng 3 và Tầng 4 vận hành thực tế (SV2 Châu Phát Lộc & SV3 Lục Xuân Thịnh):**  
   ![Luồng Node-RED hợp nhất Tầng 3 và Tầng 4](MinhChung_NodeRED_Flow_Full.png)

### 5.3. Bảng đối soát toàn diện Rubric 100 điểm và Checklist 10 Deliverables bắt buộc

| Hạng mục chấm điểm theo Sheet `Rubric 100 điểm` | Điểm tối đa | Minh chứng hoàn thành trong kho lưu trữ của Nhóm 12 | Tự đánh giá |
| :--- | :---: | :--- | :---: |
| **1. Simulation & Embedded** (Mạch Wokwi đúng nguyên lý, code ESP32 rõ ràng, lọc nhiễu, đọc sensor & điều khiển actuator ổn định) | **20 điểm** | [firmware_esp32/diagram.json](../firmware_esp32/diagram.json), [firmware_esp32/src/main.cpp](../firmware_esp32/src/main.cpp), lọc trượt 10 mẫu, chống `NaN`, 3 LED + Relay + Buzzer, chạy trực tiếp trong VS Code & Web. | **20 / 20** |
| **2. Kiến trúc 4 tầng & Luồng dữ liệu** (Đủ 4 tầng tách biệt, quy hoạch MQTT topic chuẩn, kết nối 2 chiều Uplink & Downlink qua TLS 8883) | **25 điểm** | [docs/SoDo_KienTruc_4Tang_Nhom12.png](SoDo_KienTruc_4Tang_Nhom12.png), 3 chủ đề `telemetry`, `alert`, `cmd` trên HiveMQ Cloud SSL `8883`, truyền nhận JSON hai chiều thông suốt. | **25 / 25** |
| **3. Automation / Control Logic** ($\ge 3$ quy tắc tự động hóa đa cảm biến, phân biệt rõ Auto/Manual Override, xử lý $\ge 2$ tình huống lỗi) | **20 điểm** | 3 Rule tự động (`SAFE`, `WARNING`, `DANGER` kết hợp Khói $>600$ hoặc Nhiệt $>55^\circ\text{C}$), Edge-Trigger chống đè Manual, Watchdog 20s, lọc JSON rác, chặn quyền Viewer. | **20 / 20** |
| **4. Application / Integration** (Dashboard chuẩn ISA-101 HMI, Telegram Bot cảnh báo tức thời, phân quyền cơ bản RBAC, lưu lịch sử CSV) | **15 điểm** | [application_dashboard/flows_dashboard_telegram.json](../application_dashboard/flows_dashboard_telegram.json), Bot `@BaoKhoiCanhBao_bot`, Dropdown `Operator/Viewer`, tệp [logs/event_history.csv](../logs/event_history.csv). | **15 / 15** |
| **5. Demo & Độ ổn định** (Chạy liên tục không lỗi, thể hiện trọn vẹn kịch bản bình thường, cảnh báo cháy, mất mạng và điều khiển ngược) | **10 điểm** | Bộ kịch bản kiểm thử 8 Test Cases đạt `PASS 100%`, trình giả lập đa kịch bản `CHAY_GIA_LAP_ESP32.bat` và mạch Wokwi VS Code `MO_MOHINH_WOKWI.bat`. | **10 / 10** |
| **6. Báo cáo & Deliverables** (Đủ 10 hạng mục bàn giao: code, sơ đồ 4 tầng, sơ đồ mạch, flow, bảng topic, báo cáo kỹ thuật, slide, README) | **10 điểm** | Đầy đủ báo cáo tổng kết, báo cáo E2E Tuần 7–8, 3 báo cáo nghiệm thu cá nhân có lịch sử Git commit của cả 3 thành viên và bộ Slide trình chiếu. | **10 / 10** |
| **TỔNG ĐIỂM CHUẨN** *(Chưa tính +5đ Hardware Bonus tùy chọn)* | **100 điểm** | **Đáp ứng trọn vẹn 100% yêu cầu trên cả 8 Sheet của tệp kế hoạch môn học** | **100 / 100** |

### 5.4. Hướng phát triển mở rộng hệ thống (Đáp ứng chuẩn đầu ra CLO2)

Qua quá trình xây dựng và kiểm thử hệ thống báo khói 4 tầng trong 10 tuần, một bài học thực tế rút ra là độ tin cậy của hệ thống cảnh báo an toàn không chỉ nằm ở ngưỡng so sánh nồng độ khói trên vi điều khiển, mà phụ thuộc rất lớn vào cơ chế giám sát mất kết nối (Watchdog), khả năng lọc nhiễu tín hiệu đầu vào và sự phối hợp không xung đột giữa điều khiển tự động với quyền can thiệp thủ công của người trực.

Từ nền tảng kiến trúc MQTT và Node-RED hiện có, hệ thống có thể dễ dàng mở rộng theo 3 hướng thực tiễn:
1. **Tích hợp vào nền tảng nhà thông minh mã nguồn mở Home Assistant và ESPHome:** Vì hệ thống đã sử dụng chuẩn giao tiếp MQTT với định dạng JSON tường minh, chỉ cần khai báo thêm gói tin cấu hình tự động (`MQTT Auto-Discovery`) trên chủ đề `homeassistant/sensor/nhom12_baokhoi/config`, toàn bộ thông số khói, nhiệt độ, độ ẩm và công tắc quạt hút của trạm ESP32 sẽ tự động xuất hiện trên ứng dụng Home Assistant mà không cần viết lại tầng phần cứng. Khi đó, sự kiện báo cháy `DANGER` có thể liên động mở khóa cửa từ thông minh, bật toàn bộ đèn hành lang thoát hiểm và ngắt aptomat bếp điện trong nhà.
2. **Nâng cấp xác thực chứng chỉ số TLS hai chiều (Mutual TLS / Root CA Pinning) và lưu trữ chuỗi thời gian InfluxDB:** Khi chuyển từ mô hình mô phỏng sang lắp đặt phần cứng thương mại tại các khu nhà trọ nhiều tầng, firmware ESP32 sẽ được nạp chứng chỉ gốc `espClient.setCACert()` để xác thực máy chủ Broker tuyệt đối, đồng thời tại Tầng 3 có thể gắn thêm nút ghi dữ liệu song song vào cơ sở dữ liệu chuỗi thời gian InfluxDB kết hợp Grafana để phân tích thống kê chất lượng không khí dài hạn theo từng tháng.
3. **Mở rộng mạng lưới đa nút cảm biến (Multi-Node Mesh/Star):** Bằng cách chuẩn hóa cấu trúc chủ đề theo mã phòng (`nhom12/baokhoi/{ma_phong}/telemetry`), một luồng Node-RED duy nhất tại Tầng 3 có thể giám sát đồng thời từ 10 đến 50 phòng trọ, hiển thị sơ đồ mặt bằng từng tầng trên Dashboard và chỉ định chính xác số phòng đang có khói trong nội dung tin nhắn Telegram gửi cho ban quản lý tòa nhà.
