# Thị trường robot servo và tiềm năng áp dụng RL

Tài liệu khảo sát thị trường phục vụ định vị sản phẩm: một robot humanoid servo giá rẻ (nền tảng 18
servo có sẵn) được bổ sung lớp AI/RL. Câu hỏi trả lời ở đây là: hiện ai đang làm gì với robot servo
nhỏ, ai đã thực sự chạy RL trên đó, và khoảng trống nào còn để chiếm.

## 0. Ranh giới dữ liệu — đọc trước

Tài liệu này trộn hai loại thông tin và **luôn đánh dấu rõ loại nào**:

| Loại | Ý nghĩa |
|---|---|
| **[REPO]** | Kiểm chứng trực tiếp từ mã nguồn/tài liệu trong `SlimeVRX/microduck`, `SlimeVRX/Open_Duck_Mini`, `SlimeVRX/MiniPlan-V6`. Có đường dẫn file kèm theo. |
| **[NGOÀI REPO]** | Kiến thức thị trường bên ngoài, thu từ trang chủ nhà sản xuất / repo công khai của họ. **Không** kiểm chứng được từ ba repo trên, cần đối chiếu lại nguồn gốc trước khi dùng cho tài liệu đối ngoại, báo giá hay bảng so sánh chính thức. |

Chỉ có **ba** dự án robot servo có bằng chứng trực tiếp trong repo, và cả ba đều xoay quanh **BDX
Droid mini của Disney**. Mọi sản phẩm khác (Robi, PLEN2, ROBOTIS MINI, AiNex, Zeroth Bot,
Berkeley Humanoid Lite…) là **[NGOÀI REPO]**. Không có thông số kỹ thuật hay giá nào của nhóm đó
được suy diễn hay ước lượng trong tài liệu này; số nào không tra được thì ghi "cần kiểm chứng".

---

## 1. Ba dự án có bằng chứng trong repo (ground truth)

### 1.1 Open Duck Mini v2 — bản mở của BDX, pipeline RL đầy đủ nhất

**[REPO]** `SlimeVRX/Open_Duck_Mini`

| | |
|---|---|
| Hình dáng | Bản thu nhỏ BDX Droid của Disney, **~42 cm** khi chân duỗi hết (`README.md` dòng 11–13) |
| Chi phí | **BOM dưới $400** (`README.md` dòng 12) |
| Actuator | Servo bus **Feetech STS3215** (`docs/sim2real.md` dòng 21; `experiments/v2/configure_motors.py` dùng `FeetechSTS3215IO`) |
| Compute | Raspberry Pi Zero 2W (runtime nằm ở repo `Open_Duck_Mini_Runtime` bên ngoài) |

Điểm đáng giá nhất không phải phần cứng mà là **lịch sử tiến hoá của lớp điều khiển**, hiếm dự án
hobby nào ghi lại được đầy đủ như vậy:

1. **Walk engine cổ điển (PlaCo / ZMP).** `experiments/placo/bdx_walk.py` dựng `placo.HumanoidRobot`
   với `HumanoidParameters` — chiều cao CoM, độ nâng chân, `zmp_margin`, `foot_zmp_target_x/y`. Đây
   là gait sinh bằng IK + ZMP, không học gì cả.
2. **Thử rộng thuật toán RL.** `experiments/RL/new/train.py` (dòng 7–8) import `TQC` từ
   `sb3_contrib` và `A2C, PPO, SAC, TD3` từ `stable_baselines3`, chọn bằng `match` — tức là đã quét
   qua cả họ off-policy và on-policy trên cùng một môi trường Gymnasium.
3. **Chuyển sang MuJoCo Playground + imitation reward kiểu BDX.** `README.md` dòng 54–65 và
   `docs/sim2real.md` dòng 33–41: chuyển sang framework Open Duck Playground, dùng
   **imitation reward mô tả trong bài BDX của Disney**, với reference motion sinh từ walk engine
   tham số hoá (`Open_Duck_reference_motion_generator` → `polynomial_coefficients.pkl`). Nói cách
   khác walk engine cổ điển ở bước 1 **không bị bỏ đi** — nó trở thành nguồn dữ liệu bắt chước cho RL.
4. **Định danh động cơ bằng BAM.** `docs/sim2real.md` dòng 19–31: dùng [BAM] của Rhoban để nhận
   dạng tham số servo (damping, kp, frictionloss, armature, forcerange) rồi đưa vào MJCF. Tài liệu
   nói thẳng lý do: nếu mô hình động cơ trong sim lệch thực tế thì policy sẽ không chạy, hoặc chạy
   một cách hỗn loạn.
5. **Sim2real thật.** Có policy ONNX công bố ngay trong repo (`BEST_WALK_ONNX.onnx`,
   `BEST_WALK_ONNX_2.onnx`, `README.md` phần Updates) và script chạy trên robot thật.

[BAM]: https://github.com/Rhoban/bam

**Kết luận cho chiến lược:** đây là bản thiết kế tham chiếu cho *toàn bộ con đường* từ servo rẻ đến
policy RL chạy được trên phần cứng thật, kèm bài học quan trọng nhất: **nút thắt sim2real trên robot
servo giá rẻ là mô hình động cơ, không phải thuật toán RL.**

### 1.2 microduck — bản thương mại hoá, RL đã là mặc định

**[REPO]** `SlimeVRX/microduck` (bản thương mại của Pollen Robotics)

| | |
|---|---|
| Hình dáng | **~25 cm, 800 g** (`README.md` dòng 25–27) |
| Actuator | **15 servo**, bus Dynamixel, driver trong `robotd/` (`README.md` dòng 26) |
| Compute | **Rockchip RK3566**, vòng điều khiển **50 Hz** (`README.md` dòng 25–27) |
| Policy | Huấn luyện bằng **MuJoCo + PPO**, xuất **ONNX** ở repo `microduck_rl`; repo này chỉ *nạp* policy (`README.md` dòng 32–34) |

Khác biệt cốt lõi so với Open Duck Mini v2: ở đây RL **không còn là thí nghiệm**. Câu mở đầu README
mô tả robot là "a tiny biped robot that moves using reinforcement learning policies", và thư mục
`policies/` chứa các ONNX riêng cho từng kỹ năng — `alpha_walking`, `alpha_stand`, `alpha_sitstand`,
`alpha_ground_pick`, `ball_kick_left/right`, `roller`, `roller_crouch`, `roulade`. Mỗi kỹ năng là
một policy, không phải một macro chuyển động.

Phần "It does things" (`README.md` dòng 36–66) liệt kê những gì đã chạy: đi (lái bằng gamepad), lăn
(gắn bánh xe, nạp "bộ não khác"), nhặt đồ, **tự đứng lên sau khi bị đẩy đổ**, ngồi, sút bóng, kêu.
"Tự đứng lên" là mốc đáng chú ý — đây là loại hành vi mà chuyển động scripted trên servo rẻ gần như
không làm nổi vì phụ thuộc trạng thái tiếp đất.

Hướng mở rộng đã ghi trong repo nhưng chưa thiết kế xong (`docs/ideas/autonomous_behavior.md`):

- **Bộ não tự chủ 16 trạng thái** (dòng 12–20): Chill, LookAround, Wander, TurnInPlace, Zoomies,
  Startle, Stretch, Ruffle, Preen, Sneeze, Dance, GroundPick, Nap, BallPlay, Petted, Held — dựng
  trên một **mô hình năng lượng/tâm trạng**, bộ nhớ khám phá kiểu novelty-grid, tránh vật cản bằng
  ToF, phản ứng âm thanh.
- **Detector chạy trên NPU** (dòng 73–76): RK3566 có **NPU 0.8 TOPS INT8** (`rknpu2` /
  `rknn-toolkit2`); một mô hình lớp **YOLOv8n/11n** ở đầu vào 320 dự kiến ~20–40 ms → **15–30 Hz**,
  để CPU rảnh cho vòng điều khiển.

Lưu ý đọc đúng: đây là *ý tưởng chưa có design doc* theo đúng quy ước `docs/ideas/` của repo, không
phải tính năng đã có.

**Kết luận cho chiến lược:** microduck là mốc "state of the art thương mại" ở phân khúc này —
robot ~25 cm, RL nhiều kỹ năng, hạ tầng cập nhật OTA. Muốn định vị "chỉ sau microduck" thì đây
chính là đường chuẩn để so.

### 1.3 MiniPlan-V6 — tầng hạ tầng phần cứng giá rẻ, chưa có RL

**[REPO]** `SlimeVRX/MiniPlan-V6` (`README.md` dòng 1–19)

| | |
|---|---|
| Loại | Bo mạch điều khiển servo **MiniPlan V670** + gói nguồn Robot Power Package V320 |
| Servo | Tới **20 servo** (16 PWM + 4 GPIO) |
| MCU | **ESP-WROOM-02** (Espressif), 4 MB flash, tương thích Arduino IDE |
| I/O | USB-to-TTL onboard, cổng i2c, cổng TTL |
| Kích thước | L49 × W43 × H11.6 mm |
| Nguồn | 8.4 V / 250 mAh, 3 cell Lithium Ion Capacitor, ra danh định 10C (2.5 A), tối đa 15C (3.75 A) |
| Công cụ | **MiniPlan Motion Editor** — biên tập chuỗi chuyển động (video trong README) |

Trong repo **không có bất kỳ dấu vết RL nào**: không sim, không policy, không ONNX. Cấu trúc repo là
firmware ESP8266 Arduino + mô hình 3D (`3D Mould Part/`) + driver USB-UART + flasher Windows. Toàn
bộ chuyển động đi qua Motion Editor, tức là **keyframe scripted**.

**Kết luận cho chiến lược:** MiniPlan đại diện chính xác cho tầng mà thị trường robot servo hobby
đang đứng — phần cứng rẻ, đủ kênh servo cho một humanoid, và một trình biên tập chuyển động bằng
tay. Đây vừa là điểm yếu vừa là cơ hội, xem §4.

### 1.4 Ba dự án đặt cạnh nhau

| | Open Duck Mini v2 **[REPO]** | microduck **[REPO]** | MiniPlan V670 **[REPO]** |
|---|---|---|---|
| Vai trò | Bản mở của BDX | Bản thương mại của BDX | Bo điều khiển servo |
| Kích thước | ~42 cm | ~25 cm, 800 g | bo 49 × 43 mm |
| Số servo | Feetech STS3215 (bus) | 15 (Dynamixel) | tới 20 kênh |
| Compute | Raspberry Pi Zero 2W | RK3566, 50 Hz | ESP-WROOM-02 |
| Sim | MuJoCo (Playground) | MuJoCo | — |
| Thuật toán | PPO/SAC/TD3/A2C/TQC → Playground + imitation | PPO | — |
| Deploy | ONNX | ONNX | firmware Arduino |
| Trạng thái RL | Nghiên cứu mở, sim2real chạy được | **Sản phẩm, đa kỹ năng** | **Không có** |
| Giá | BOM < $400 | thương mại (xem trang bán) | rẻ (bo + pin) |

Trục chính rất rõ: **cùng một hình dáng robot (BDX mini), ba mức chín của lớp điều khiển.** Và bậc
thang giá thì ngược lại: bo servo rẻ nhất lại là bậc *không* có RL.

---

## 2. Thị trường rộng hơn — [NGOÀI REPO], cần kiểm chứng

Mọi mục trong phần này lấy từ nguồn công khai bên ngoài (trang chủ nhà sản xuất, repo GitHub công
khai, trang bán lẻ). **Không mục nào kiểm chứng được từ ba repo trên.** Giá và thông số ở phân khúc
này thay đổi theo lô/thị trường, nên trước khi dùng cho tài liệu đối ngoại phải tra lại nguồn gốc.

### 2.1 Robi (DeAgostini / thiết kế Tomotaka Takahashi)

- **Mô hình kinh doanh:** robot lắp ráp theo kỳ báo — tạp chí *Weekly Robi*, hoàn thiện robot sau
  **70 số** (Nhật Bản, phát hành từ 2012–2013, có tái phát hành). Đây là điểm đáng học nhất: bán
  robot như một **hành trình lắp ráp trả góp**, không phải một hộp kit.
- **Thông số (cần kiểm chứng):** cao khoảng **34 cm**, khoảng **1 kg** kể cả pin, **20 servo /
  20 DOF** (servo Futaba, bo điều khiển Vstone), có nhận dạng giọng nói và cảm biến phát hiện
  người, pin Li-ion 7.4 V.
- **AI/RL hiện tại:** không có RL. Chuyển động là **motion scripted nạp sẵn** (chương trình nằm
  trên microSD), tương tác chủ yếu qua nhận dạng giọng nói theo từ khoá và IR remote.
- **Tiềm năng RL:** *thấp về mặt sửa được máy có sẵn* — hệ đóng, không có compute đủ để chạy
  policy, không có IMU/feedback đủ giàu để làm observation tốt. *Cao về mặt bài học sản phẩm*:
  Robi chứng minh có thị trường rất lớn cho robot humanoid servo ~30 cm mang tính "companion", và
  giá trị cảm nhận đến từ tính cách và hành vi, không đến từ thông số.

### 2.2 PLEN2 (PLEN Project Company)

- **Định vị:** "humanoid in được bằng máy in 3D, mã nguồn mở đầu tiên trên thế giới"; bán dưới
  dạng kit gồm bo điều khiển + servo + phụ kiện, dữ liệu 3D của thân máy phát hành miễn phí.
- **Thông số (cần kiểm chứng, theo trang chủ):** cao **~20 cm**, **~450 g**, **18 khớp/18 DOF**
  (bo hỗ trợ tối đa 24), bản Arduino dùng **ATmega32U4 @16 MHz**, cảm biến **IMU 6 trục**, RS485
  ×2, WiFi + Bluetooth 4.0, pin NiMH 6 V 750 mAh, thời lượng ~20–25 phút. Có thêm một bản ROS
  (dual-core 500 MHz, lập trình Python).
- **AI/RL hiện tại:** không có RL. Hệ sinh thái là **MotionEditor (web) + ControlServer** —
  tức là lại **keyframe scripted**, đúng như MiniPlan.
- **Tiềm năng RL:** **trung bình đến cao về mặt kỹ thuật, và rất đáng chú ý vì trùng cấu hình**.
  18 DOF, ~20 cm, ~450 g, đã có IMU 6 trục, đã có dữ liệu 3D mở để dựng URDF/MJCF. Rào cản duy
  nhất là compute: ATmega32U4 không chạy nổi mạng neural, nên cần đưa policy sang một SBC
  (Pi Zero 2W / Radxa Zero 3W) hoặc bản ROS. **Đây là hình mẫu gần nhất với nền tảng 18 servo của
  chúng ta.**
- **Cảnh báo:** thời lượng pin ~20–25 phút và servo micro là hai giới hạn sẽ đập vào mặt ngay khi
  bắt đầu huấn luyện trên máy thật — RL cần rất nhiều lần đổ.

### 2.3 ROBOTIS MINI (trước đây DARWIN-MINI)

- **Thông số (cần kiểm chứng, theo ROBOTIS/RobotShop):** **16 DOF** với **16 servo Dynamixel
  XL-320**, controller **OpenCM9.04-C** (ARM Cortex-M3), cao **~269 mm**, **~667 g**, khung in 3D
  được, kết nối smartphone qua BT-210/BT-410. Giá bán lẻ niêm yết ở tầm **$540–$620** (thay đổi
  theo nơi bán, cần tra lại).
- **AI/RL hiện tại:** không có RL trong sản phẩm. Công cụ là **R+ Task / R+ Motion** —
  lập trình logic + biên tập chuyển động.
- **Tiềm năng RL:** **cao**. Servo Dynamixel có phản hồi vị trí/tải, hệ sinh thái ROS/Dynamixel SDK
  sẵn có, và cùng họ actuator với microduck. Điểm yếu là **giá**: ở mức $500+ nó không còn là "robot
  servo giá rẻ", nên đây là đối thủ định vị giáo dục hơn là mục tiêu giá.

### 2.4 Hiwonder AiNex (và các dòng humanoid servo Trung Quốc tương tự)

- **Thông số (cần kiểm chứng, theo Hiwonder):** humanoid biped chạy **ROS** trên **Raspberry Pi**,
  **20 DOF (starter) / 24 DOF (standard)** với servo bus thông minh, camera HD, kích thước
  ~193 × 135 × 415 mm, app WonderROS, servo có phản hồi điện áp/vị trí.
- **AI/RL hiện tại:** **thị giác thì có, RL thì không.** Marketing tập trung vào
  **inverse kinematics tự cân bằng** + OpenCV (bám màu, nhận diện mặt). Chuyển động đi qua IK và
  action group, không phải policy học được.
- **Tiềm năng RL:** **cao và là đối thủ trực tiếp đáng lo nhất.** Đã có Pi + ROS + servo bus có
  phản hồi + URDF; chỉ thiếu đúng một lớp: sim + RL. Ai đó ở phía họ chỉ cần quyết định làm.

### 2.5 Nhóm mở đã có RL (để biết mặt bằng nghiên cứu)

- **Zeroth Bot / Zeroth-01 (K-Scale Labs & cộng đồng)** — humanoid in 3D mã nguồn mở "end-to-end
  (sim2real, RL)", **BOM bắt đầu từ $350**, có SDK (PyKOS/KOS) và môi trường sim; repo
  `ksim-gym-zbot` là pipeline RL huấn luyện whole-body control kèm SysID actuator và xuất policy
  ra robot thật. Trạng thái được nêu là public alpha. *(cần kiểm chứng)*
- **Berkeley Humanoid Lite** — humanoid mã nguồn mở với gearbox cycloidal in 3D, **tổng phần cứng
  dưới $5,000**, có locomotion controller huấn luyện bằng RL trong IsaacLab và **zero-shot sim2real**.
  *(cần kiểm chứng)* Đây là mốc học thuật, không phải mốc giá.

Đọc hai mục này cùng §1: **RL trên humanoid nhỏ giá rẻ đã được chứng minh là làm được** ở nhiều
nhóm độc lập. Cái chưa có là một *sản phẩm* làm điều đó trên tầng phần cứng servo rẻ nhất.

### 2.6 Bức tranh chung của [NGOÀI REPO]

| Sản phẩm | Cỡ / DOF | Mục đích | AI/RL hiện tại | Tiềm năng RL |
|---|---|---|---|---|
| Robi | ~34 cm / 20 DOF | companion, đồ chơi theo kỳ | scripted + voice keyword | thấp (hệ đóng) |
| PLEN2 | ~20 cm / 18 DOF | giáo dục, hobby mở | scripted (MotionEditor) | **cao** (thiếu compute) |
| ROBOTIS MINI | ~27 cm / 16 DOF | giáo dục | scripted (R+ Motion) | cao (giá đắt) |
| Hiwonder AiNex | ~41 cm / 20–24 DOF | giáo dục, ROS | IK + thị giác OpenCV | **cao** (đối thủ gần nhất) |
| Zeroth Bot | nhỏ / in 3D | nghiên cứu mở | **RL, sim2real** | đã làm |
| Berkeley Humanoid Lite | humanoid / in 3D | nghiên cứu | **RL, zero-shot sim2real** | đã làm |

Mẫu chung: **phân khúc thương mại/giáo dục thì scripted; phân khúc nghiên cứu thì RL. Chưa ai nối
hai đầu lại trên phần cứng rẻ.**

---

## 3. Khung đánh giá "tiềm năng áp dụng RL"

Sáu tiêu chí dưới đây rút ra từ chính bằng chứng ở §1 (đặc biệt là `docs/sim2real.md` của
Open Duck Mini v2 và `robotd/` của microduck), dùng để chấm bất kỳ nền tảng servo nào.

1. **Khối lượng và kích thước.** Nhẹ và nhỏ thì đổ không hỏng, và một chu kỳ thử là vài giây. Robot
   ~25 cm / 800 g (microduck **[REPO]**) đổ hàng trăm lần vẫn sống; đây là điều kiện tiên quyết
   thực tế của RL trên máy thật, không phải chi tiết phụ.
2. **Chuyển động quasi-static.** Robot chậm, biên độ nhỏ, momen quán tính thấp thì sai số mô hình
   động cơ không nổ ra thành mất ổn định. Ngược lại, càng dynamic thì càng phải mô hình actuator
   chính xác — đúng lý do Open Duck Mini v2 phải dùng BAM.
3. **Chất lượng mô hình actuator.** Đây là **nút thắt số một**, được nói thẳng trong
   `docs/sim2real.md` (dòng 23) **[REPO]**: sim mà mô phỏng động cơ sai thì policy không chạy,
   hoặc chạy hỗn loạn. Servo hobby có backlash, ma sát, giới hạn nhiệt và độ trễ — phải nhận dạng
   (BAM, hoặc SysID kiểu Zeroth Bot), không được đoán.
4. **Độ giàu của observation.** Cần tối thiểu vị trí khớp + IMU; tốt hơn thì có cảm biến bàn chân
   (Open Duck Mini v2 dùng cả ba). Bo chỉ xuất PWM một chiều, không đọc lại được gì, gần như
   không thể làm RL — đây chính là hạn chế cấu trúc của MiniPlan V670 **[REPO]**.
5. **Có chỗ chạy policy ở tần số điều khiển.** microduck cần **50 Hz trên RK3566** **[REPO]**.
   MCU 16 MHz (PLEN2 bản Arduino) hay ESP-WROOM-02 (MiniPlan) **[REPO]** không phải chỗ chạy mạng
   neural — phải có một SBC bên cạnh, hoặc gửi policy sang một compute ngoài.
6. **Có đường sim2real thật.** Phải có URDF/MJCF, có randomization, và có đường xuất policy
   (ONNX là đường cả hai dự án **[REPO]** đều chọn). Không có bước xuất này thì kết quả sim mãi
   là demo.

Chấm nhanh theo khung trên:

| Nền tảng | (1) nhẹ/nhỏ | (2) quasi-static | (3) mô hình actuator | (4) observation | (5) compute | (6) sim2real | Kết luận |
|---|---|---|---|---|---|---|---|
| microduck **[REPO]** | ✔ | ✔ | ✔ (đã sản phẩm hoá) | ✔ | ✔ RK3566 | ✔ ONNX | đã xong |
| Open Duck Mini v2 **[REPO]** | ✔ | phần nào | ✔ BAM | ✔ | ✔ Pi Zero 2W | ✔ ONNX | đã xong |
| MiniPlan V670 **[REPO]** | ✔ | ✔ | ✘ chưa nhận dạng | ✘ PWM một chiều | ✘ ESP8266 | ✘ | **khoảng trống** |
| PLEN2 **[NGOÀI REPO]** | ✔ | ✔ | ✘ | ~ (có IMU 6 trục) | ✘ (bản Arduino) | ✘ | khả thi nếu ghép SBC |
| AiNex **[NGOÀI REPO]** | ~ | ✔ | ✘ | ✔ servo có phản hồi | ✔ Pi + ROS | ✘ | khả thi ngay, rủi ro cạnh tranh |

Đọc bảng theo cột: **cột (3) và (6) trống ở tất cả nền tảng thương mại rẻ.** Đó không phải trùng
hợp — đó là hai việc tốn công nhất và không nhìn thấy được trên bao bì sản phẩm.

---

## 4. Khoảng trống và cơ hội tiên phong

**Khoảng trống lớn nhất: đưa lớp RL/hành vi lên nền phần cứng servo rẻ.**

Thị trường hiện chia hai nửa không giao nhau:

- **Nửa rẻ, đông người dùng** (MiniPlan **[REPO]**, PLEN2, Robi, phần lớn kit humanoid servo
  **[NGOÀI REPO]**): giá thấp, cộng đồng lớn, nhưng chuyển động **100% scripted bằng tay**. Ai cũng
  có một Motion Editor; không ai có một policy.
- **Nửa có RL** (microduck, Open Duck Mini v2 **[REPO]**; Zeroth Bot, Berkeley Humanoid Lite
  **[NGOÀI REPO]**): có sim, có policy, có sim2real — nhưng đều gắn với một thiết kế cơ khí riêng
  và một BOM cao hơn hẳn tầng bo servo.

Chưa ai đứng ở giữa. Nền tảng **18 servo giá rẻ + lớp RL** là chỗ trống đó, và nó trống vì lý do
kỹ thuật rất cụ thể chứ không phải vì chưa ai nghĩ ra: phải làm cả nhận dạng actuator (tiêu chí 3)
lẫn đường sim2real (tiêu chí 6), là hai việc mà cả hai nửa thị trường đều đã có sẵn hoặc đều không
cần.

Đường ngắn nhất, xếp theo thứ tự bằng chứng đã có:

1. **Ghép compute vào tầng rẻ.** Giữ bo servo và cơ khí giá rẻ, thêm một SBC lớp Pi Zero 2W /
   Radxa Zero 3W chạy policy, để MCU làm đúng việc lái servo. Cả hai dự án **[REPO]** đều đi theo
   sơ đồ này (Pi Zero 2W; RK3566).
2. **Nhận dạng động cơ trước khi huấn luyện bất cứ thứ gì.** Chạy BAM (hoặc quy trình SysID tương
   đương) cho đúng loại servo đang dùng, rồi đưa tham số vào MJCF. Open Duck Mini v2 **[REPO]** đã
   công bố kết quả cho Feetech STS3215 — nếu dùng cùng servo thì **bước đắt nhất đã được làm sẵn**.
   Đây là lý do mạnh nhất để chọn STS3215 cho nền tảng 18 servo.
3. **Đừng ném walk engine cổ điển đi.** Tái dùng đúng bài của Open Duck Mini v2 **[REPO]**: dùng
   walk engine PlaCo/ZMP để sinh reference motion, rồi huấn luyện bằng imitation reward kiểu BDX.
   Con đường này nhanh hơn reward shaping từ đầu và đã có bằng chứng chạy trên robot thật.
4. **Bán bằng hành vi, không bằng thông số.** Bài học từ Robi **[NGOÀI REPO]** và từ mục
   "It does things" của microduck **[REPO]**: giá trị cảm nhận nằm ở "nó tự đứng lên khi bị đẩy
   đổ", không nằm ở số DOF. Lớp hành vi tự chủ (mô hình năng lượng/tâm trạng, 16 trạng thái —
   `docs/ideas/autonomous_behavior.md` **[REPO]**) là phần khách hàng thật sự nhìn thấy, và nó **chưa
   được làm xong ngay cả ở microduck**. Đây là chỗ có thể vượt lên chứ không chỉ đi sau.
5. **Rào cản phòng thủ là dữ liệu và định danh actuator, không phải thuật toán.** PPO là công khai.
   Tham số servo cho từng lô hàng rẻ, reference motion cho từng hình dáng robot, và footage
   duck's-eye-view để huấn luyện detector (`docs/ideas/autonomous_behavior.md` dòng 81–83
   **[REPO]** nói thẳng: "data is the project, not the model") là những thứ đối thủ không copy
   trong một đêm.

**Rủi ro cần theo dõi:** Hiwonder AiNex **[NGOÀI REPO]** đã có sẵn Pi + ROS + servo bus có phản
hồi. Họ đang thiếu đúng một lớp — cùng lớp mà chiến lược này định xây. Lợi thế thời gian là hữu
hạn.

---

## 5. Việc cần làm để tài liệu này dùng được cho quyết định

Ba việc, theo thứ tự giá trị:

1. **Kiểm chứng lại toàn bộ phần [NGOÀI REPO]** từ trang chủ nhà sản xuất tại thời điểm ra quyết
   định — nhất là giá và tình trạng còn bán của Robi, PLEN2, ROBOTIS MINI. Đây là số duy nhất trong
   tài liệu này không tự chứng minh được.
2. **Tra thị trường Việt Nam/châu Á**, hoàn toàn thiếu ở đây: giá servo bus (STS3215 và tương
   đương) theo lô, và giá bán lẻ thực tế của các kit humanoid servo tại địa phương. Chiến lược giá
   rẻ đứng hoặc sụp ở con số này.
3. **Chấm nền tảng 18 servo hiện có theo khung §3**, đặc biệt tiêu chí (3) và (4): servo đang dùng
   có đọc lại được vị trí/tải không, và đã có ai nhận dạng nó chưa. Câu trả lời quyết định lộ trình
   ở §4 mất một bước hay ba bước.
