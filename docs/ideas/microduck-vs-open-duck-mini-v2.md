# microduck vs Open Duck Mini v2 — vì sao chuyển động của microduck "sống" hơn

Tài liệu này trả lời một câu hỏi cảm nhận bằng bằng chứng mã nguồn: hai robot cùng
dòng dõi (BDX Droid mini của Disney), cùng số bậc tự do, cùng công thức
MuJoCo → PPO → ONNX — nhưng chuyển động của microduck đọc ra như một con vật, còn Open
Duck Mini v2 đọc ra như một robot đang đi rất tốt.

Quy ước dẫn nguồn:

- `[MD]` = kiểm chứng trực tiếp trong repo `SlimeVRX/microduck`.
- `[ODM]` = kiểm chứng trực tiếp trong repo `SlimeVRX/Open_Duck_Mini`.
- `[SUY LUẬN]` = lập luận kỹ thuật của tôi, không phải trích dẫn.

**Một cảnh báo về phạm vi so sánh, cần đọc trước mọi kết luận.** Repo
`SlimeVRX/Open_Duck_Mini` chứa phần cơ khí, sim, pipeline huấn luyện và các script chạy
thử (`experiments/`); runtime thật của dự án nằm ở một repo khác
(`Open_Duck_Mini_Runtime`) **không có trong ba repo tôi được phép kiểm chứng**. Vì vậy mọi
so sánh ở tầng runtime dưới đây là so sánh với những gì `Open_Duck_Mini` cho thấy, và có
thể lạc hậu so với runtime hiện tại của họ. Ngược lại, phần sim/nhận dạng động cơ của ODM
v2 thì mạnh hơn những gì microduck để lộ ra trong repo.

---

## 0. Câu trả lời ngắn

Khác biệt **không** nằm ở "microduck dùng RL còn ODM v2 thì không" — cả hai đều dùng RL,
cùng thuật toán họ PPO, cùng đích ONNX `[MD][ODM]`. Khác biệt nằm ở bốn chỗ, xếp theo mức
độ tôi tin là quan trọng:

1. **Hợp đồng quan sát (observation contract) của microduck chứa lệnh tư thế đầu và
   thân.** Policy được huấn luyện để *biết* đầu đang được yêu cầu nhìn đâu, nên đầu và
   chân là một chuyển động chứ hai lớp cộng lên nhau.
2. **Một thư viện policy chuyên biệt + một scheduler ưu tiên**, không phải một policy đi
   duy nhất. Đá bóng, nhặt đồ, ngồi/đứng, lăn — mỗi thứ là một mạng riêng cùng hợp đồng,
   chuyển qua nhau trong cùng một tick.
3. **Đường cảm biến đồng bộ tuyệt đối**: IMU nằm *trên chính bus Dynamixel* và được đọc
   trong **cùng một transaction** với 15 servo. Không có fusion trên host, không có lệch
   thời gian giữa "robot đang nghiêng thế nào" và "khớp đang ở đâu".
4. **Toàn bộ tầng phi-locomotion được viết theo nguyên tắc "mọi thứ là slew, không phải
   snap", và mọi tín hiệu phái sinh từ *một* con số.** Đây chính là chỗ sinh ra cảm giác
   "có linh hồn", và nó là kỹ thuật, không phải phép màu.

---

## 1. Phần cứng: gần như giống nhau, trừ ba chi tiết quyết định

| | microduck `[MD]` | Open Duck Mini v2 `[ODM]` |
|---|---|---|
| Kích thước / khối lượng | ~25 cm, 800 g (`README.md`) | ~42 cm (`README.md`) |
| Servo | 15× Dynamixel (điều khiển qua `Xl330Controller`, `duck-control/src/bus.rs`) | Feetech STS3215 (`docs/sim2real.md`, `experiments/v2/configure_motors.py`) |
| Bố trí ID | chân phải 10–14, chân trái 20–24, cổ/đầu/mỏ 30–34 (`duck-control/src/model.rs`) | chân phải 10–14, chân trái 20–24, cổ/đầu 30–33 (`configure_motors.py`) |
| Bậc tự do đầu | 4 (`neck_pitch, head_pitch, head_yaw, head_roll`) + **mỏ** | 4 (`neck_pitch, head_pitch, head_yaw, head_roll`) |
| IMU | LSM6DSV16X trên board `imu_to_dxl` v2, **nằm trên bus Dynamixel**, ID 200 (`duck-control/src/imu.rs`, `model.rs`) | BNO055 (`docs/assembly_guide.md`) |
| Compute | RK3566, có NPU 0.8 TOPS (`README.md`, `docs/ideas/autonomous_behavior.md`) | Raspberry Pi Zero 2W (theo asset/BOM trong repo) |
| Cảm biến khác | ToF (daemon `tofd`, 15 Hz depth), camera, loa/mic (`robotd/src/theremin.rs`, `kinematics/src/head.rs`) | — (không thấy trong repo) |

Ba chi tiết đáng nói:

**(a) Nhỏ hơn là một lợi thế vật lý, không phải hạn chế.** 25 cm/800 g so với 42 cm: mô men
quán tính quanh mọi trục nhỏ hơn nhiều, nên cùng một servo bus giá rẻ có thể đổi hướng
nhanh hơn, và sai số một bước không kịp lớn thành cú ngã. `[SUY LUẬN]` Đây là lý do
microduck *dám* có các kỹ năng phi-tựa-tĩnh (lăn vòng, đá bóng): biên độ an toàn của nó
rộng hơn.

**(b) IMU trên bus servo là một quyết định kiến trúc, không phải tiện tay.** Trích
`duck-control/src/imu.rs`:

> One IMU, one code path. The board rides the Dynamixel bus and its 12-byte block is fetched
> in the same `sync_read` as the servos, so there is no separate sensor to poll and no fusion
> to run on the host — the chip's SFLP block ships a game-rotation quaternion and estimates
> its own gyro bias.

Block ở địa chỉ 124 dài 12 byte — **trùng đúng địa chỉ và độ dài** với block
`present_pwm/current/velocity/position` của servo, nên IMU chỉ là "thiết bị thứ 16" trong
cùng một `sync_read` (`bus.rs`). Hệ quả `[SUY LUẬN]`: vector trọng lực đưa vào policy và vị
trí khớp đưa vào policy là *cùng một thời điểm*. Với một IMU I2C riêng chạy trên host, hai
nửa observation lệch nhau vài millisecond và biến động theo tải hệ thống — chính loại
nhiễu mà một policy học từ sim không biết cách chịu, và nó lộ ra dưới dạng bước chân hơi
"lưỡng lự". `[SUY LUẬN]` Tôi cho đây là một trong hai lý do vật lý lớn nhất của cảm giác
mượt.

**(c) Bus được thiết kế theo ngân sách thời gian, không phải theo tiện lợi.** Một tick =
đúng **một** `sync_read` (16 thiết bị) + **một** `sync_write` goal position; pin và nhiệt độ
bị đẩy sang một transaction riêng ~1 Hz vì chúng nằm ngoài block 12 byte, và tác giả ghi rõ
lý do: bắt servo trả lời một read 22 byte mỗi tick tốn nhiều thời gian bus hơn là hai
transaction (`bus.rs`). Timeout đọc bị chặn ở 30 ms để một thiết bị mất tích chỉ gây "hiccup
có biên" chứ không treo vòng lặp. Và một read lỗi **không** làm policy dừng tick đó —
robotd đi tiếp trên sample tốt cuối cùng, vì "một transaction Dynamixel bị rơi là chuyện
bình thường" nên nó *phải vô hình* (`robotd/src/main.rs`).

> `[SUY LUẬN]` Đây là loại chi tiết không ai thấy trong video nhưng quyết định video trông
> thế nào: mỗi tick bị bỏ ở 50 Hz là 20 ms robot không được sửa dáng.

---

## 2. Hợp đồng quan sát — khác biệt lớn nhất

**microduck** `[MD]` (`duck-control/src/obs.rs`), `obs[1,61] → actions[1,14]`:

```
0..3     gyro (trunk frame, rad/s)
3..6     projected gravity (trunk frame, unit vector)
6..20    14 vị trí khớp − home pose        (mỏ bị loại)
20..34   14 vận tốc khớp                    (mỏ bị loại)
34..48   14 action trước đó                 (mỏ bị loại)
48..51   vx, vy, vyaw
51..55   neck_pitch, head_pitch, head_yaw, head_roll   ← ĐÂY
55..57   body x, y   (luôn 0, không bound trong training)
57       body z
58       body roll
59       body pitch
60       body yaw    (luôn 0, không bound trong training)
```

**Open Duck Mini v2** `[ODM]` (`experiments/v2/onnx_AWD_mujoco.py`):

```python
obs = np.concatenate([
    projected_gravity,   # 3
    dof_pos,             # 16
    dof_vel,             # 16
    feet_contacts,       # tiếp xúc bàn chân — microduck KHÔNG có
    prev_action,
    commands,            # lệnh vận tốc
])
```

Hai nhận xét, và nhận xét thứ hai là mấu chốt:

- ODM v2 **có** thứ microduck không có: cảm biến tiếp xúc bàn chân. Về lý thuyết đó là tín
  hiệu pha bước đi tốt nhất người ta có. Không được nói ODM v2 "thiếu feedback".
- Nhưng lệnh của ODM v2 là **lệnh vận tốc**. Đầu là một thứ được điều khiển *bên ngoài*
  policy — repo còn có hẳn cờ `--zero_head` trong các script chạy thử `[ODM]`. Ở microduck,
  **bốn khớp đầu và tư thế thân là một phần của lệnh mà policy quan sát**: policy biết nó
  đang được yêu cầu ngoái đầu sang trái trong lúc bước, và đã học cách dùng chân, hông,
  thân để giữ thăng bằng *cho* cái ngoái đầu đó.

Và microduck khai thác chính điều đó bằng động học ngược: `robot.look(x, y, z)` gọi
`HEAD_FK.look_at(...)` (`kinematics/src/head.rs`), biến một **điểm trong không gian** thành
bốn góc khớp, ghi vào intent slot, rồi bốn góc ấy chảy vào observation ở index 51..55
(`robotd/src/main.rs`). Nghĩa là "nhìn vào cái cốc kia rồi đi tới" là *một* lệnh gửi vào
*một* mạng — không phải một animation đầu phát trên một gait.

> `[SUY LUẬN]` Đây là lời giải thích cơ học cho chữ "có chủ đích" mà bạn cảm nhận. Con vật
> nhìn trước, rồi thân theo; robot scripted thì thân đi theo lịch và đầu diễn riêng. Sự
> khớp pha giữa gaze và bước đi chỉ có thể xuất hiện nếu gaze nằm *trong* observation.

Hai chi tiết trung thực cần giữ: `body x/y/yaw` luôn bằng 0 và **không được bound trong
training** — tư thế thân chưa phải là thứ commandable hoàn chỉnh `[MD]`. Và cả hai hệ đều
có `prev_action` + vận tốc khớp trong observation, tức cả hai đều có "trí nhớ ngắn" chống
giật `[MD][ODM]`.

---

## 3. Một thư viện kỹ năng, không phải một gait

`policies/README.md` `[MD]` — **mọi** policy đều cùng một hợp đồng `obs[1,61] → actions[1,14]`,
và robotd kiểm tra hình dạng ấy **lúc load**, "rather than discovering it mid-stride":

`alpha_walking`, `alpha_stand`, `alpha_sitstand`, `alpha_ground_pick`, `ball_kick_left`,
`ball_kick_right`, `roller`, `roller_crouch`, `roulade`.

Scheduler chọn mạng mỗi tick theo thứ tự ưu tiên (`robotd/src/control.rs`):

```
skill windows ← advance / expire (roulade window, kick timer, ground-pick phase, sit↔stand rise)
command       ← lệnh đã được làm mượt, mã hoá lại cho kỹ năng đang chạy
net           ← roulade > kick > ground pick > sit/rise > stand-by-magnitude > walk
action        ← ONNX
targets       ← home pose + action_scale × action
filters       ← low-pass bậc một trên đầu và chân
```

Ba chi tiết làm cho việc chuyển mạng **không** nhìn thấy được — và đây là phần tôi nghĩ
người xem video cảm nhận rõ nhất mà không gọi tên được:

- **`last_action` là *raw* và được chia sẻ giữa mọi mạng** (`control.rs`): policy được huấn
  luyện để quan sát output của chính nó, chứ không phải lệnh actuator suy ra từ output đó.
  Nên khi quyền điều khiển nhảy từ `walk` sang `ball_kick_left`, mạng mới nhận được đúng
  "câu trước" của mạng cũ. Không có cú giật ở đường ranh.
- **Mỗi kỹ năng có action scale và tỉ lệ gain riêng**: `standing_gain_ratio = 0.8` (đứng thì
  mềm hơn), `roulade_action_scale = 1.0`, `ground_pick_gain_ratio`, `kick_duration = 0.5 s`,
  `roulade_duration = 1.0 s` — con số lăn một vòng *đo trên máy thật* `[MD]`.
- **Low-pass phải khớp với training**: `head_lowpass = 0.5`, `legs_lowpass = 0.7`, và
  comment nói thẳng "it must match training or transfer degrades". Filter khởi tạo từ thực
  tế (`previous: None` ở tick đầu) để nó không "kéo dáng lên từ 0".

ODM v2 `[ODM]` ở tầng này là một thư viện nghiên cứu: `experiments/RL/new/train.py` quét
SAC/TD3/A2C/TQC/PPO, `experiments/placo/bdx_walk.py` là walk engine ZMP cổ điển,
`onnx_AWD_mujoco_motor_control.py` có cả module RMA/adaptation (`rma_decimation = 5`,
"10 hz if control_decimation = 4"). Đó là chiều sâu *khoa học* — nhưng là một bài toán
locomotion, chạy bằng script, không phải một tập kỹ năng được đóng gói cho một daemon chọn
giữa chúng trong 20 ms.

> `[SUY LUẬN]` Sự phong phú hành vi mà bạn thấy không đến từ một policy giỏi hơn. Nó đến từ
> việc *có nhiều policy* và một lớp có quyền chuyển giữa chúng mà không phá tính liên tục.

---

## 4. Tầng "linh hồn": đây là nơi kỹ thuật biến thành cảm giác

Tôi sẽ không nói robot có ý thức. Tôi sẽ chỉ ra rằng repo có một *nguyên tắc thiết kế* được
áp dụng nhất quán, và nguyên tắc ấy đúng là cái tạo ra ảo giác sống: **mọi chuyển tiếp đều
là một hằng số thời gian, và mọi kênh biểu cảm đều phái sinh từ cùng một con số.**

Bằng chứng, tất cả `[MD]`:

- **Mỏ nằm ngoài policy.** Khớp mỏ (index 9) bị cắt khỏi cả observation và action
  (`obs.rs`, `model.rs`) — 15 khớp nhưng 14 action. Mỏ do runtime điều khiển, tầm
  −5°…+30°.
- **Mỏ hát theo hằng số thời gian của hàm quai người**: `CHORALE_MOUTH_TAU_S = 0.09`, kèm lý
  do "a vowel is a step — `ah` opens the mouth to 0.90 and `mm` to 0.02 — and a servo asked
  to jump between them on a 20 ms tick twitches rather than sings" (`robotd/src/main.rs`).
- **Theremin ToF — một con số ra ba đầu ra.** Khoảng cách bàn tay → *closeness* → điều khiển
  đồng thời cao độ, âm lượng **và** độ mở mỏ. Comment trong `robotd/src/theremin.rs` nói
  đúng điều bạn cảm nhận, ngược lại:

  > Not three tunings of the same thing but literally one number, because a duck whose mouth
  > opens on a different curve from its pitch reads as a mouth animation playing over a sound
  > rather than as an animal making one.

  Và khi frame depth mất: "Rate mismatch is a fade, not a gate" — nốt tắt dần chứ không bị
  chặt đứt.
- **Ngã được *dự đoán*, không phải phát hiện** (`duck-control/src/fall.rs`): từ projected
  gravity và gyro, tính đạo hàm `ġz = −(ωx·gy − ωy·gx)`, ngoại suy trong một cửa sổ
  lookahead, có tilt gate + hướng lật + debounce. Mục tiêu là **giảm gain trước khi robot
  chạm đất**. Rồi limp-fall "rides the robot down", và thời điểm kết thúc cú limp được đọc
  **từ gyro chứ không hẹn giờ**, vì "the falls are not all the same length" và kết thúc sớm
  thì lại đáp cứng (`main.rs`).
- **Ngã là một *báo cáo*, không phải một *luật*** (`duck-control/src/safety.rs`): robot đã ngã
  vẫn tiếp tục được điều khiển, con người vẫn nắm quyền — vì "a robot that yields the moment
  gravity misreads a lean is a robot that keeps sitting down while someone handles it". Đó
  chính là lý do bạn có thể bế nó lên mà nó không "chết".
- **Mất kết nối thì đứng yên, không phải mềm nhũn**: deadman 500 ms *chỉ* zero hoá twist,
  không zero hoá gì khác — "Stop is not limp" (`safety.rs`).
- **Vào và ra khỏi hoạt động cũng là chuyển động có nhịp**: `HOME_RAMP = 2 s` từ limp sang
  đứng ("slow enough that a robot going from limp to standing does not snap"),
  `SHUTDOWN_SIT = 4 s` cho cú ngồi tắt máy, và điện áp pin được EMA hoá (`α = 0.1`, ~10 s)
  vì "the raw voltage sags several tenths of a volt on every step".
- **Lớp an toàn giữ *handle ghi duy nhất* tới robot** — policy, arbiter, client đều không
  giữ `RobotIo`, bất biến này được **borrow checker** ép, "rather than by a rule someone has
  to remember when adding the eighth skill the night before a demo" (`safety.rs`). `[SUY LUẬN]`
  Đây là lý do các kỹ năng mạo hiểm (lăn, đá) có thể được thêm vào mà robot không trở nên
  nguy hiểm — và do đó vì sao tập hành vi của nó *dày* lên được.
- **Và còn một tầng chưa bật**: bộ não tự chủ 16 trạng thái (Chill, LookAround, Wander,
  Zoomies, Startle, Stretch, Preen, Sneeze, Nap, BallPlay, Petted, Held…) với model
  energy/mood, novelty grid, và detector hạng YOLO trên NPU 0.8 TOPS
  (`docs/ideas/autonomous_behavior.md`). Hiện là *ideas*, không phải code đang chạy.

> `[SUY LUẬN]` Tổng kết mục này: "linh hồn" ở đây = **temporal coherence** (không có snap ở
> bất kỳ đâu, kể cả lúc bật/tắt/ngã) + **cross-modal coherence** (mỏ, tiếng, đầu cùng phái
> sinh từ một biến) + **responsiveness** (phản ứng nằm trong vòng 50 Hz có phản hồi, không
> phải phát lại một file) + **personality cues** ở đúng những chỗ động vật cũng có: nhìn
> trước khi đi, mỏ mở theo tiếng, mềm người trước khi đáp.

---

## 5. Vòng đời phần mềm: microduck tích luỹ *kỹ năng*, ODM v2 tích luỹ *nghiên cứu*

| | microduck `[MD]` | Open Duck Mini v2 `[ODM]` |
|---|---|---|
| Runtime | daemon Rust `robotd`, 50 Hz, socket IPC, intent slots có timestamp + `ArcSwap`, state publish với buffer 256 (~5 s), client chậm bị mất frame chứ **không** backpressure vào vòng điều khiển | script Python chạy tay trong `experiments/` |
| Policy | artefact có version, hình dạng được validate lúc load, `MODEL_API` bump khi hợp đồng sensor/actuator đổi | file ONNX truyền vào script |
| Cập nhật | có updaterd/OTA có health gate (`updater-design.md` được trích trong code) | — |
| Sim / nhận dạng động cơ | không lộ ra trong repo này (nằm ở `microduck_rl`) | **mạnh hơn**: BAM cho STS3215 (damping, kp, frictionloss, armature, forcerange), MuJoCo Playground, imitation reward kiểu BDX, reference motion generator |
| Log | có ngân sách: per-tick log ở 50 Hz = ~4.3M dòng/ngày sẽ *evict* đúng những log support cần | — |

`[SUY LUẬN]` Đây là khác biệt về *loại dự án*, và nó giải thích phần còn lại. ODM v2 là một
dự án nghiên cứu locomotion mã nguồn mở xuất sắc — nếu bạn muốn hiểu vì sao một gait
transfer được từ sim sang thật, đọc `docs/sim2real.md` của họ. microduck là một sản phẩm:
một daemon phải sống suốt ngày trên tay khách, nên nó phải có safety authority, deadman,
fall prediction, OTA, ngân sách log, ngân sách bus — và *chính những ràng buộc sản phẩm ấy*
đã buộc nó xử lý tính liên tục thời gian ở mọi đường ranh. Tính liên tục đó là cái bạn đọc
ra thành "sống".

---

## 6. Nếu muốn chép cho nền tảng 18 servo của bạn — 5 điều, theo đúng thứ tự

1. **Đưa lệnh tư thế đầu (và thân) vào observation và huấn luyện với chúng.** Rẻ nhất, tác
   động lớn nhất. Đầu điều khiển ngoài policy là thứ khiến robot trông như hai máy khác nhau.
2. **Đồng bộ IMU với đọc khớp.** Nếu không đặt được IMU trên bus servo, hãy đọc nó trong
   cùng tick, cùng thời điểm, và đừng chạy fusion nặng trên host.
3. **Nhiều policy nhỏ + một scheduler ưu tiên + `prev_action` raw dùng chung.** Đây là cách
   mua sự phong phú hành vi mà không cần một policy siêu việt.
4. **Không có snap ở bất kỳ đâu.** Mỗi chuyển tiếp là một hằng số thời gian: bật nguồn, tắt
   máy, đổi kỹ năng, mất tín hiệu, ngã. Low-pass phải khớp với low-pass lúc training.
5. **Một biến, nhiều kênh biểu cảm.** Mỏ/tiếng/đầu phái sinh từ cùng một con số thì khán giả
   đọc ra "một con vật"; ba đường tuning riêng thì đọc ra "animation".

`[SUY LUẬN]` Điều 1, 3, 4, 5 **không** cần phần cứng đắt hơn. Chúng cần một hợp đồng
observation và một runtime tôn trọng thời gian. Đó cũng chính là chỗ trống mà tài liệu
`market-analysis-servo-robots.md` chỉ ra: các nền servo rẻ chưa ai làm tầng này.
