# Ảnh sinh bằng AI

- **Model / công cụ:**
  - ImageGen tích hợp trong Codex cho 21 ảnh (`g1_04.png` và các nhóm G2–G5, kích thước `1672×941 px`; giao diện không trả về mã model/seed).
  - Gemini Image Generator (`gemini-3.1-flash-image`) để sinh lại 4 ảnh nhóm G1 (`g1_01.png`, `g1_02.png`, `g1_03.png`, `g1_05.png`, kích thước `1376×768 px`) nhằm khớp đúng kịch bản trẻ em bước/ló ra từ sau góc xe buýt đang đỗ.
- **Số ảnh sinh ra:** 29 ảnh trả về thành công (25 ảnh đợt đầu + 4 ảnh sinh lại cho G1; ngoài ra có 4 lần gọi G1 đầu tiên bị lỗi kiểm duyệt không trả ảnh). **Số ảnh giữ lại:** 25 ảnh (5 nhóm G1–G5, mỗi nhóm 5 ảnh). **Số ảnh đã loại:** 4 ảnh G1 đợt đầu vì vẽ trẻ đi cạnh người lớn trên vỉa hè thay vì bước ra từ sau góc xe buýt xuống đường.
- **Lỗi thường gặp ở ảnh AI:**
  - Chữ trên biển hiệu, biển số và bảng tuyến xe buýt thường sai chính tả hoặc biến dạng (ví dụ bảng tuyến phụ trên `g1_03.png`, `g1_05.png`, biển hiệu cửa hàng ở `g1_02.png`).
  - Khó điều khiển chính xác mức độ che khuất: ở G1, dù đã sinh lại để trẻ bước ra ngay mép xe buýt xuống làn đường, phần lớn ảnh trẻ vẫn hiện gần trọn thân (chỉ `g1_01.png` và `g1_04.png` có mép xe buýt che một phần vai/lưng).
  - Các đối tượng ở xa trong ảnh giờ tan tầm (`G5`) và ảnh sương mù dày (`G4`) bị mờ hoặc hòa vào nền (như xe buýt trong sương ở `g4_01.png`), dễ gây nhầm ranh giới khi gán nhãn.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:** Bối cảnh đường phố Việt Nam sát thực tế (nhà ống, ngõ hẹp, xe buýt Hà Nội, mật độ xe máy/ô tô giờ tan tầm), đa dạng người đi bộ (trẻ em, người mặc áo mưa, cầm ô, người lái xe hai bánh), có hạt mưa rơi, sương mù và ngược sáng nhìn thấy rõ, không bị lỗi vật lý đặt xe buýt quay ngang 90° hay xuyên cây/trụ hầm như lô CARLA.
  - **Kém CARLA:** Không có nhãn tự động kèm `instance mask`, `class mask` hay chỉ số `visibility` chính xác từ bộ render nên phải gán và rà soát box thủ công; khó kiểm soát chính xác tọa độ/khoảng cách/tỷ lệ che khuất theo tham số lặp lại được; vẫn có lỗi chi tiết chữ và hình dạng nhỏ ở hậu cảnh.

## Tóm tắt 5 nhóm ảnh giữ lại

| Nhóm | Số ảnh | Quan sát chính |
|---|---:|---|
| G1 | 5 | Trẻ em đeo cặp sách bước/ló ra từ góc đầu hoặc góc đuôi xe buýt đang đỗ xuống lòng đường trên phố dân cư Việt Nam (`g1_01`–`g1_05`), có xe con đỗ đối diện và ánh sáng đa dạng (âm u, nắng chiều, sau mưa, sáng sớm). |
| G2 | 5 | Đêm hoặc chập tối mưa rơi rõ, phản xạ đèn trên mặt đường ướt, người đi bộ mặc áo mưa hoặc cầm ô băng qua đường cạnh xe buýt và ô tô. |
| G3 | 5 | Ngõ hẹp ban ngày, ô tô/van/xe tải nhỏ đỗ sát tường, nhiều người đi bộ và người lái xe hai bánh di chuyển trong không gian hẹp. |
| G4 | 5 | Sương mù dày (`g4_01`), sương nhẹ (`g4_02`), ngược sáng chói (`g4_03`, `g4_04`) và đường thị trấn vùng núi có sương (`g4_05`), đều có xe buýt, ô tô và người ven đường. |
| G5 | 5 | Phố đô thị giờ tan tầm đông đúc, nhiều lớp `person`/`car`/`bus` chồng lấp mạnh, kết hợp người qua đường, xe buýt, ô tô và người đi xe máy. |

## Gán nhãn (`ai_images/boxes.xml`)

- Tổng cộng **193 box** trên đủ 25 ảnh: **`person`: 119**, **`car`: 53**, **`bus`: 21**.
- Trong đó **104 box** bật `occluded="1"` (vật bị che một phần bởi xe/người khác, ô, hoặc phần yếm xe hai bánh) và **10 box** bật `truncated="true"` (vật chạm mép khung hình).
- Quy ước tuân thủ [GUIDE.md](../GUIDE.md): không gán xe máy/xe đạp; box `person` trên người đi xe hai bánh chỉ bám phần người nhìn thấy, tách khỏi phần thân/bánh xe; mỗi vật một box riêng; bỏ qua vật quá nhỏ (<20×20 px).
- Đã kiểm tra trực quan toàn bộ 25 ảnh chồng box và xác thực bằng `scripts/label_ai.py --resume ai_images/boxes.xml` (`simkit.cvat.parse_xml` đạt, định dạng CVAT for images 1.1, tên task `Day17-ai-images`).

## Prompt (các prompt thực tế đã dùng)

### g1_01.png (Gemini Image Generator)

Photorealistic 16:9 landscape forward-facing dashcam photograph mounted inside a car with subtle hood edge at the bottom, overcast morning daylight on a Vietnamese residential street with narrow tube houses and trees. A blue-and-white Vietnamese city bus is parked along the right curb. A Vietnamese school child wearing a backpack is cautiously stepping out from behind the front-left corner of the parked bus onto the asphalt lane, half-emerging from behind the bus edge. A silver sedan is parked along the left side of the road. Natural street photography, safe everyday scene, no text overlays, borders, or watermarks.

### g1_02.png (Gemini Image Generator)

Photorealistic 16:9 landscape forward-facing dashcam photograph mounted inside a car with subtle hood edge at the bottom, warm late afternoon sunlight filtering through street trees on a Hanoi residential street. A blue-and-yellow Hanoi city bus is stopped at a right-side bus stop. A schoolboy in a white shirt, dark shorts, and backpack is stepping out from behind the rear-left corner of the parked bus into the road lane. A dark grey sedan is parked on the left side. Natural street photography, safe everyday scene, no text overlays, borders, or watermarks.

### g1_03.png (Gemini Image Generator)

Photorealistic 16:9 landscape forward-facing dashcam photograph mounted inside a car with subtle hood edge at the bottom, soft overcast daylight right after light rain with glossy wet asphalt reflections on a Vietnamese neighborhood street. A blue Hanoi bus is parked along the right side of the street. A child wearing a light jacket and backpack is emerging from behind the front corner of the parked bus onto the wet street. A dark hatchback is parked on the left side. Natural street photography, safe everyday scene, no text overlays, borders, or watermarks.

### g1_04.png (Codex ImageGen)

Use case: photorealistic-natural. One landscape road-safety dataset photo. Forward-facing dashcam mounted inside a car at driver eye level, windshield unobstructed, camera looking down road in Vietnam. A child cautiously stepping out from behind the front corner of a stationary city bus at the curb on a Vietnamese residential street, one parked compact car. No collision or injury. Dry daylight, bus near a school gate, child just stepping into view. Authentic unposed street photography with Vietnamese narrow buildings and realistic textures. Natural anatomy, physically coherent perspective and traffic. All visible people and vehicles individually distinguishable, ordinary varied composition. No borders, collage, annotations, text overlays or watermark.

### g1_05.png (Gemini Image Generator)

Photorealistic 16:9 landscape forward-facing dashcam photograph mounted inside a car with subtle hood edge at the bottom, hazy early morning daylight on a Vietnamese residential street. A blue Vietnamese city bus is parked along the left side of the road. A school child with a backpack is stepping out from behind the rear-right corner of the parked bus toward the center lane. A black sedan is parked along the right curb. Natural street photography, safe everyday scene, no text overlays, borders, or watermarks.

### g2_01.png – g2_05.png (Codex ImageGen)

Khung prompt chung: `Forward-facing dashcam mounted inside a car at driver eye level, windshield unobstructed, camera looking down road in Vietnam. Vietnamese city street at night in visible rain, a pedestrian crossing the road, wet road reflections, one bus and one car ahead.` kết hợp biến thể từng ảnh:
- `g2_01.png`: Moderate rain, pedestrian in pale raincoat crosses under streetlamp.
- `g2_02.png`: Heavy rain, pedestrian with umbrella, car headlights reflected on asphalt.
- `g2_03.png`: Dusk rain on Hanoi street, pedestrian half occluded by bus corner.
- `g2_04.png`: Night rain, two pedestrians walking across marked crossing, bus left, car right.
- `g2_05.png`: Night after downpour with continuing light rain, pedestrian near curb, bus farther ahead.

### g3_01.png – g3_05.png (Codex ImageGen)

Khung prompt chung: `Forward-facing dashcam mounted inside a car at driver eye level, windshield unobstructed, camera looking down road in Vietnam. Narrow Vietnamese residential alley in daytime, parked cars and several walking people, realistic constrained road space.` kết hợp biến thể từng ảnh:
- `g3_01.png`: Overcast morning, two pedestrians, parked hatchback left, van right.
- `g3_02.png`: Sunny midday, three pedestrians beside parked sedan near shopfront.
- `g3_03.png`: Soft afternoon, two pedestrians partly occluded by a parked van.
- `g3_04.png`: Cloudy daylight, small delivery truck and compact car, two pedestrians ahead.
- `g3_05.png`: Early morning, three people, two parked cars staggered along alley.

### g4_01.png – g4_05.png (Codex ImageGen)

Khung prompt chung: `Forward-facing dashcam mounted inside a car at driver eye level, windshield unobstructed, camera looking down road in Vietnam. Vietnamese road with bus and cars ahead and a pedestrian on roadside, challenging fog or backlight.` kết hợp biến thể từng ảnh:
- `g4_01.png`: Dense morning fog, pedestrian close enough to identify, bus faint farther ahead.
- `g4_02.png`: Thin fog, one pedestrian beside bus stop, two cars ahead.
- `g4_03.png`: Low sun backlighting bus and one pedestrian emerging from bus corner.
- `g4_04.png`: Golden late afternoon glare, two people near road edge, bus and sedan.
- `g4_05.png`: Mountain-town road in mist, bus right, car left, pedestrian walking near curb.

### g5_01.png – g5_05.png (Codex ImageGen)

Khung prompt chung: `Forward-facing dashcam mounted inside a car at driver eye level, windshield unobstructed, camera looking down road in Vietnam. Busy Vietnamese urban street at evening rush hour, city buses, cars, motorcycles and pedestrians, plausible traffic geometry.` kết hợp biến thể từng ảnh:
- `g5_01.png`: Overcast rush hour, one bus and three cars, two pedestrians at crossing.
- `g5_02.png`: Late afternoon crowded intersection, two buses and two cars, three pedestrians.
- `g5_03.png`: Dusk traffic queue, bus right, cars left, two pedestrians partly occluded.
- `g5_04.png`: Busy market street, one bus and delivery van and cars, three people at curb.
- `g5_05.png`: Evening avenue, bus at stop and cars in queue, four pedestrians near crossing.
