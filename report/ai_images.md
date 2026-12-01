# Ảnh sinh bằng AI

- Model / công cụ:
  Khảo sát các công nghệ sinh ảnh miễn phí tốt nhất tại thời điểm **01/12/2026** (thay cho `stable-diffusion-v1-5` đã cũ từ 2022), bài lab kết hợp 3 mô hình đầu bảng phù hợp cả chất lượng bối cảnh Việt Nam lẫn tính mở thương mại/tự vận hành:
  1. **Google Gemini Image Generation (Nano Banana)** — **8 ảnh** (`g1_01`, `g1_02`, `g2_01`, `g2_02`, `g3_01`, `g3_02`, `g4_01`, `g5_01`): Chất lượng chân thực và hiểu biết ngữ cảnh đường phố Việt Nam (biển hiệu tiếng Việt, xe buýt Hà Nội/TP.HCM, áo mưa, nón lá, phản chiếu đèn đêm mưa) tốt nhất hiện nay, sử dụng miễn phí theo hạn mức ngày (không cần thẻ tín dụng).
  2. **Tongyi-MAI/Z-Image-Turbo (Apache 2.0, 6B $S^3$-DiT)** — **16 ảnh**: gồm **2 ảnh** qua Hugging Face ZeroGPU Space (`g1_03`, `g4_02`) và **14 ảnh** chạy **local 100% miễn phí** bằng bản lượng tử hóa 4-bit NF4 `unsloth/Z-Image-Turbo-unsloth-bnb-4bit` (`diffusers 0.43.0`, 9 bước, 960×544, pipeline 2 giai đoạn tách `text_encoder` và `transformer` để chạy gọn trong 3,66 GB VRAM trên NVIDIA RTX 3050 Ti Laptop 4 GB, ~20 giây/ảnh).
  3. **black-forest-labs/FLUX.2-klein-4B (Apache 2.0, 4 bước chưng cất)** — **1 ảnh** (`g4_03`) qua Hugging Face ZeroGPU Space: Rất mạnh về tốc độ và tương phản ánh sáng ngược nắng gắt.

  | Giải pháp miễn phí (01/12/2026) | Nhóm / Giấy phép | Điểm mạnh nổi bật | Giới hạn thực tế khi chạy lô |
  |---|---|---|---|
  | **Google Gemini (Nano Banana / Nano Banana 2)** | Cloud miễn phí theo ngày | Đứng đầu chất lượng tổng thể, chữ & bối cảnh Việt Nam cực chuẩn | Giới hạn quota theo phiên/ngày (HTTP 429 khi sinh liên tục) |
  | **Qwen/Qwen-Image-2.1** | Open-weights (Qwen Research License) | Dẫn đầu open-weights trên Artificial Analysis (~1044–1049 Elo), chữ & bố cục 2K tốt | Không cho dùng thương mại; nặng hơn khi chạy GPU cá nhân |
  | **Tongyi-MAI/Z-Image-Turbo** | **Apache 2.0** (Open-weights) | Rất sắc nét, chỉ 8–9 bước; bản 4-bit NF4 chạy được trên GPU 4 GB VRAM | Đôi khi lẫn chữ/biển số kiểu Trung Quốc nếu prompt thiếu neo Việt Nam |
  | **FLUX.2 [klein] 4B / Cloudflare Workers AI** | **Apache 2.0** / 10k Neurons/ngày (GitHub, không cần thẻ) | Siêu nhanh (4 bước), ánh sáng chân thực | Ảnh ở 4 bước hơi mềm ở chủ thể nhỏ phía xa; HF ZeroGPU giới hạn giây GPU theo IP |
  | **Pollinations.ai** *(kiểm tra 01/12/2026)* | Không còn miễn phí vô điều kiện | Từng gọi URL trực tiếp không cần key | Hiện trả HTTP 503 (`Payment-Required`) / HTTP 401 (`Bearer` Pollen) |

- Prompt (ghi các prompt đã dùng):
  Các prompt đều cố định góc nhìn `forward-facing car windshield dashcam photograph`, tỷ lệ 16:9 (chuẩn hóa về `960×540` PNG), có lệnh loại trừ `no timestamp, no watermark, no overlay graphics`, và đa dạng hóa điều kiện ánh sáng/vùng miền:

  - **Nhóm G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ — 5 ảnh `g1_01`..`g1_05`):**
    - `g1_01` *(Gemini)*: `dashcam photo, Vietnamese residential street in Hanoi morning daylight, green-and-yellow Vietnamese city bus parked at right curb, schoolchild in uniform with backpack stepping out from behind the bus, silver sedan ahead left, tube houses, overhead wires, no timestamp`
    - `g1_02` *(Gemini)*: `dashcam photo, overcast afternoon HCMC school-zone street, blue-and-white city bus parked at left curb, Vietnamese schoolgirl with pink backpack stepping into the road near front corner of bus, white taxi passing right, no timestamp`
    - `g1_03` *(Z-Image-Turbo HF)*: `Photorealistic forward-facing car windshield dashcam photo on a Vietnamese suburban two-lane road in morning daylight, green-and-yellow Vietnamese city bus parked at right curb, schoolboy with backpack stepping out from behind front corner of parked bus partially hidden, silver sedan ahead left, no timestamp, no watermark`
    - `g1_04` *(Z-Image-Turbo 4-bit local)*: `Photorealistic forward-facing car windshield dashcam photograph on a tree-lined Vietnamese city street after rain, white-and-blue city bus parked at right curb, schoolchild in uniform with backpack stepping out from behind rear corner of bus partially hidden by bus body, white sedan on left lane, damp asphalt, no timestamp, no watermark`
    - `g1_05` *(Z-Image-Turbo 4-bit local)*: `Photorealistic forward-facing car windshield dashcam photograph on a sunny Vietnamese street near a school gate, yellow-and-green city bus stopped along right curb, schoolgirl stepping out from behind bus body onto crosswalk while a taxi drives past in left lane, no timestamp, no watermark`

  - **Nhóm G2 (Đêm mưa, người băng qua đường — 5 ảnh `g2_01`..`g2_05`):**
    - `g2_01` *(Gemini)*: `dashcam photo, Hanoi street at night, heavy rain, rain streaks in headlights, wet asphalt reflections, two Vietnamese pedestrians in raincoats and umbrellas crossing zebra crosswalk, oncoming sedan with headlights, distant city bus, no timestamp`
    - `g2_02` *(Gemini)*: `dashcam photo, Saigon boulevard at night in pouring rain, windshield wipers mid-sweep, solo pedestrian in bright yellow poncho raincoat crossing wet road ahead, Vietnamese city bus and cars with glowing taillights, no timestamp`
    - `g2_03` *(Z-Image-Turbo 4-bit local)*: `Photorealistic car windshield dashcam photograph in Hanoi at night during heavy rain, wet dark asphalt reflecting warm orange streetlights and red brake lights, visible rain streaks, two Vietnamese pedestrians in raincoats walking across zebra crosswalk ahead, city bus and sedan stopped ahead, no timestamp, no watermark`
    - `g2_04` *(Z-Image-Turbo 4-bit local)*: `Photorealistic car dashcam POV on a rainy night in Ho Chi Minh City, rain droplets on windshield edges, glowing shop signs reflected on soaked road, pedestrian holding dark umbrella crossing street in front of car with bright headlights and green city bus behind, no timestamp, no watermark`
    - `g2_05` *(Z-Image-Turbo 4-bit local)*: `Photorealistic dashcam night photograph in heavy rain in Vietnam, dark street illuminated by streetlights and car headlights, three pedestrians with umbrellas crossing wet intersection, city bus turning ahead and dark sedan in adjacent lane, wet pavement reflections, no timestamp, no watermark`

  - **Nhóm G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ — 5 ảnh `g3_01`..`g3_05`):**
    - `g3_01` *(Gemini)*: `dashcam photo, narrow Vietnamese urban alley (ngo/hem), overcast daytime, two compact cars parked tightly on right, four pedestrians walking along lane (one carrying grocery bags, one near parked car), motorbike rider passing left, overhead utility wires, no timestamp`
    - `g3_02` *(Gemini)*: `dashcam photo, sunny late-morning narrow Vietnamese residential alley, dark SUV parked left and white MPV parked right, three Vietnamese pedestrians walking near parked cars, motorbike rider passing, dappled tree shadows, no timestamp`
    - `g3_03` *(Z-Image-Turbo 4-bit local)*: `Photorealistic forward-facing car dashcam photograph driving slowly through a narrow Vietnamese residential alley in daytime, three compact cars parked tightly along right curb, four pedestrians walking along narrow lane, one motorbike rider ahead, overhead utility cables, tube houses, no timestamp, no watermark`
    - `g3_04` *(Z-Image-Turbo 4-bit local)*: `Photorealistic car dashcam POV in a narrow Vietnamese urban lane during overcast daytime, white sedan and silver van parked on left side, three pedestrians walking around parked vehicles with one partially occluded behind van, scooter rider approaching, no timestamp, no watermark`
    - `g3_05` *(Z-Image-Turbo 4-bit local)*: `Photorealistic car windshield dashcam photograph in a tight Vietnamese old-quarter side street in daytime, cars parked along both sides leaving narrow center gap, four pedestrians walking along lane carrying bags, helmeted motorbike rider passing, utility wires, no timestamp, no watermark`

  - **Nhóm G4 (Sương mù hoặc ngược sáng — 5 ảnh `g4_01`..`g4_05`):**
    - `g4_01` *(Gemini — sương mù)*: `dashcam photo, suburban Northern Vietnamese two-lane road in thick early-morning winter fog, visibility under 40m, Hanoi city bus and two cars ahead with glowing taillights and dim headlights, one pedestrian in dark jacket walking on right shoulder, no timestamp`
    - `g4_02` *(Z-Image-Turbo HF — ngược sáng)*: `Photorealistic forward-facing car windshield dashcam photograph on a Vietnamese urban street during intense golden sunset backlighting directly ahead, hazy sun flare, silhouetted city bus and two passenger cars with glowing brake lights, pedestrians crossing on crosswalk, no timestamp, no watermark`
    - `g4_03` *(FLUX.2-klein-4B HF — ngược sáng)*: `Photorealistic forward-facing car windshield dashcam photograph on a Vietnamese urban street during intense golden sunset backlighting directly ahead, hazy sun flare, silhouetted city bus and passenger cars with glowing red brake lights, two pedestrians crossing on crosswalk, no timestamp, no watermark`
    - `g4_04` *(Z-Image-Turbo 4-bit local — sương mù)*: `Photorealistic car windshield dashcam photograph on a Northern Vietnamese highway in dense early-morning fog, visibility under 35m, city bus and two cars ahead fading into thick gray mist with glowing red taillights, pedestrian walking on right roadside shoulder, no timestamp, no watermark`
    - `g4_05` *(Z-Image-Turbo 4-bit local — ngược sáng)*: `Photorealistic car windshield dashcam photograph on a Vietnamese city street facing strong blinding late-afternoon low sunset glare directly ahead, hazy sun flare washing out contrast, silhouetted city bus and two cars stopped ahead, pedestrian crossing in front as dark silhouette, no timestamp, no watermark`

  - **Nhóm G5 (Giờ tan tầm đông đúc — 5 ảnh `g5_01`..`g5_05`):**
    - `g5_01` *(Gemini)*: `dashcam photo, crowded Vietnamese city arterial street at late-afternoon rush hour, red-and-yellow Hanoi city bus in right lane, SUV, silver sedan, taxi, delivery van, helmeted motorbike riders, three pedestrians at roadside crosswalk, no timestamp`
    - `g5_02` *(Z-Image-Turbo 4-bit local)*: `Photorealistic forward-facing car dashcam photograph on a crowded Vietnamese city street during late-afternoon rush hour, two Vietnamese city buses in right and middle lanes, four passenger cars and taxis, helmeted motorbike riders, three pedestrians on sidewalk curb, no timestamp, no watermark`
    - `g5_03` *(Z-Image-Turbo 4-bit local)*: `Photorealistic car windshield dashcam photograph at a busy urban intersection in Hanoi during evening rush hour dusk, glowing headlights and streetlights, yellow-red city bus turning ahead, cars in adjacent lanes, motorbike riders and pedestrians crossing at crosswalk, no timestamp, no watermark`
    - `g5_04` *(Z-Image-Turbo 4-bit local)*: `Photorealistic car windshield dashcam photograph on a bustling Ho Chi Minh City boulevard during afternoon rush hour, overcast sky, city bus stopped near right lane, cars and taxis moving slowly ahead, motorbike commuters with helmets, pedestrians crossing near foreground crosswalk, no timestamp, no watermark`
    - `g5_05` *(Z-Image-Turbo 4-bit local)*: `Low eye-level car interior windshield dashcam photograph with black car dashboard and windshield wipers visible at bottom edge, crowded Vietnamese city street at late-afternoon rush hour, red-and-yellow city bus in right lane, cars and taxis ahead, helmeted motorbike riders, two pedestrians on left sidewalk, no timestamp, no watermark`

  **Bảng tổng hợp 25 ảnh giữ lại và số nhãn trong `ai_images/boxes.xml` (tổng 229 box: `104 person`, `102 car`, `23 bus`, `120 occluded`, `22 truncated`):**

  | File | Nhóm | Model | Số `person` | Số `car` | Số `bus` | Box `occluded` |
  |---|---|---|---:|---:|---:|---:|
  | `g1_01.png` | G1 | Gemini (Nano Banana) | 1 | 1 | 1 | 1 |
  | `g1_02.png` | G1 | Gemini (Nano Banana) | 7 | 1 | 1 | 7 |
  | `g1_03.png` | G1 | Z-Image-Turbo (HF ZeroGPU) | 2 | 2 | 1 | 2 |
  | `g1_04.png` | G1 | Z-Image-Turbo 4-bit (Local) | 2 | 3 | 1 | 3 |
  | `g1_05.png` | G1 | Z-Image-Turbo 4-bit (Local) | 1 | 4 | 1 | 1 |
  | `g2_01.png` | G2 | Gemini (Nano Banana) | 4 | 4 | 1 | 5 |
  | `g2_02.png` | G2 | Gemini (Nano Banana) | 6 | 2 | 1 | 4 |
  | `g2_03.png` | G2 | Z-Image-Turbo 4-bit (Local) | 4 | 6 | 1 | 5 |
  | `g2_04.png` | G2 | Z-Image-Turbo 4-bit (Local) | 9 | 5 | 1 | 6 |
  | `g2_05.png` | G2 | Z-Image-Turbo 4-bit (Local) | 4 | 4 | 2 | 8 |
  | `g3_01.png` | G3 | Gemini (Nano Banana) | 6 | 2 | 0 | 3 |
  | `g3_02.png` | G3 | Gemini (Nano Banana) | 4 | 2 | 0 | 2 |
  | `g3_03.png` | G3 | Z-Image-Turbo 4-bit (Local) | 6 | 3 | 0 | 3 |
  | `g3_04.png` | G3 | Z-Image-Turbo 4-bit (Local) | 3 | 4 | 0 | 4 |
  | `g3_05.png` | G3 | Z-Image-Turbo 4-bit (Local) | 4 | 8 | 0 | 7 |
  | `g4_01.png` | G4 | Gemini (Nano Banana) | 1 | 2 | 1 | 0 |
  | `g4_02.png` | G4 | Z-Image-Turbo (HF ZeroGPU) | 5 | 4 | 2 | 4 |
  | `g4_03.png` | G4 | FLUX.2-klein-4B (HF ZeroGPU) | 2 | 5 | 1 | 2 |
  | `g4_04.png` | G4 | Z-Image-Turbo 4-bit (Local) | 1 | 3 | 1 | 1 |
  | `g4_05.png` | G4 | Z-Image-Turbo 4-bit (Local) | 4 | 6 | 1 | 7 |
  | `g5_01.png` | G5 | Gemini (Nano Banana) | 13 | 5 | 1 | 14 |
  | `g5_02.png` | G5 | Z-Image-Turbo 4-bit (Local) | 3 | 8 | 2 | 11 |
  | `g5_03.png` | G5 | Z-Image-Turbo 4-bit (Local) | 3 | 6 | 1 | 6 |
  | `g5_04.png` | G5 | Z-Image-Turbo 4-bit (Local) | 4 | 7 | 1 | 7 |
  | `g5_05.png` | G5 | Z-Image-Turbo 4-bit (Local) | 5 | 5 | 1 | 7 |

- Số ảnh sinh ra: **31**            Số ảnh giữ lại: **25** (mỗi nhóm G1–G5 giữ 5 ảnh; đã loại bỏ **6 ảnh** không đạt):
  1. `g1_c05` (Z-Image-Turbo 4-bit): Trẻ em đi bộ ở mép vỉa hè bên phải trong khi xe buýt đỗ ở bên trái — không đạt tình huống bước ra từ sau xe buýt.
  2. `g2_c05` (Z-Image-Turbo 4-bit): Người mặc áo mưa đứng quay lưng sát rìa trái khung hình thay vì đang băng qua đường, kèm biển neon bị ngược chữ.
  3. `g3_c06` (Z-Image-Turbo 4-bit): Người đi bộ bên trái bị biến dạng nhẹ ở khuôn mặt/chân, tư thế bước gượng và biển số xe màu xanh kiểu Trung Quốc.
  4. `g4_c05` (Z-Image-Turbo 4-bit): Bố cục cầu vượt sương mù trùng lặp gần như hoàn toàn với `g4_04`, thiếu khung kính lái dashcam và người đi bộ phía xa quá mờ.
  5. `g5_c04` (Z-Image-Turbo 4-bit): Góc máy bị trôi lên cao giống camera cầu vượt/CCTV nhìn xuống nóc xe, sai góc nhìn dashcam.
  6. `g5_c05` (Z-Image-Turbo 4-bit): Góc máy hơi cao kiểu camera giao thông, chữ trên hông xe buýt bị lật gương và biến dạng.

- Lỗi thường gặp ở ảnh AI:
  - **Lệch góc nhìn camera (POV drift)**: Nếu không mô tả rõ mép tap-lô, cần gạt mưa hoặc kính lái xe con, model dễ sinh góc nhìn từ trên cao như camera giao thông (`g5_c04`, `g5_c05`) thay vì dashcam ngang tầm mắt lái xe.
  - **Lỗi chữ, biển hiệu và biển số xe**: Các model open-weights thiên văn hóa Đông Á (`Z-Image-Turbo`) hay sinh chữ giả dạng chữ Hán hoặc biển số nền xanh lam trên xe con (`g1_04`, `g3_05`, `g5_05`), hoặc chữ bị lật/nhòe; trong khi Gemini giữ chính tả tiếng Việt tốt hơn hẳn (`KHU VỰC TRƯỜNG HỌC`, `47A BUÝT HÀ NỘI`, `51G-987.65`) nhưng đôi chỗ vẫn sai dấu nhỏ ở biển phụ.
  - **Khó ép vị trí che khuất chính xác bằng prompt**: Khi yêu cầu trẻ em "bị thân xe buýt che một phần", model thường có xu hướng vẽ cả người nổi rõ phía trước xe (`g1_01`, `g1_02`) hoặc đặt đứng cạnh cửa lên xuống (`g1_03`, `g1_05`) thay vì che đúng tỷ lệ pixel như mong muốn.
  - **Dính/méo chi tiết nhỏ & hiện tượng phụ khi gán nhãn**: Người ở xa hoặc ngược sáng ở bản 4 bước (`g4_03`) hơi mềm nét chân/tay; một số ảnh `Z-Image-Turbo` lẫn chi tiết kiến trúc đèn lồng đỏ trên phố Việt; ngoài ra khi pre-label tự động bằng detector, phần nắp ca-pô/tap-lô xe ego ở đáy ảnh rất hay bị nhận nhầm thành `car` nếu không rà sửa thủ công.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:

  | Tiêu chí | Ảnh sinh bằng AI (GenAI) | Ảnh mô phỏng CARLA |
  |---|---|---|
  | **Độ chân thực & bối cảnh Việt Nam** | **Hơn hẳn**: tái tạo tự nhiên đường ngõ hẹp (`hẻm`), dây điện chằng chịt, xe máy, áo mưa, nón lá, biển hiệu Việt Nam và ánh sáng ngược nắng/mưa đêm thật | **Kém hơn**: Town03 lặp lại bối cảnh Âu-Mỹ, nhựa đường bóng đồng đều kiểu game, 30/30 ảnh chỉ có 1 mẫu xe buýt Fuso Rosa và gần như 1 mẫu người áo be |
  | **Đa dạng tình huống hiếm** | **Hơn hẳn**: dễ sinh đủ 5 nhóm nguy hiểm (trẻ em & xe buýt, đêm mưa nặng hạt, ngõ hẹp, sương mù/ngược sáng, giờ tan tầm) với chi phí thấp | **Kém hơn**: dễ hỏng kịch bản nếu không tinh chỉnh kỹ (lô S-01 bị 0/30 người khuất sau xe buýt, 4/30 ảnh rơi vào đường hầm làm mất mưa/sương) |
  | **Nhãn & chi phí gán nhãn** | **Kém hơn**: chỉ có ảnh RGB, phải tự gán box thủ công/bán tự động (`boxes.xml`), dễ sót người đi bộ xa hoặc lẫn phần xe ego, không có depth/instance mask | **Hơn hẳn**: tự động sinh pixel-exact `bbox_xywh`, `instance/`, `class/`, `visibility` miễn phí — chỉ cần lọc ngưỡng kích thước/che khuất |
  | **Kiểm soát hình học & chuỗi thời gian** | **Kém hơn**: khó khóa góc quay, khoảng cách mét chính xác hay chuỗi frame liên tiếp 10–30 FPS nhất quán về ID đối tượng | **Hơn hẳn**: kiểm soát chính xác tọa độ 3D, `yaw`, tốc độ, tỷ lệ `visibility` theo từng frame và truy vết ID liên tục |
  | **Giấy phép & Tái lập** | Cần kiểm tra điều khoản từng model/dịch vụ (ưu tiên Apache 2.0 như `Z-Image-Turbo`, `FLUX.2-klein-4B` cho thương mại); seed chỉ tái lập trên cùng phần cứng/phiên bản | Toàn bộ tài sản CARLA theo CC BY, tái lập 100% theo kịch bản và seed nếu không có lỗi spawn ngẫu nhiên |
