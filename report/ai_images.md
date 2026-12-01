# Ảnh sinh bằng AI

## 1. Công cụ và quy trình sinh ảnh

- **Model:** Stable Diffusion XL Base 1.0 (SDXL).
- **Công cụ chạy:** Hugging Face Diffusers trên Google Colab.
- **Prompt:** Sử dụng các prompt mẫu tương ứng G1–G5 có sẵn trong `SCENARIO.md` / `GUIDE.md` của repository; sao chép prompt vào notebook Colab để sinh ảnh, không tự viết lại nội dung prompt trong báo cáo.
- **Góc nhìn:** Ảnh giao thông theo phong cách dashcam, bối cảnh đường phố Việt Nam.
- **Định dạng:** PNG.
- **Độ phân giải:** 768 × 432 pixel.
- **Số ảnh trong bộ dữ liệu hiện tại:** 25 ảnh, gồm 5 ảnh cho mỗi nhóm G1–G5. Gói bàn giao không kèm nhật ký riêng về số ảnh đã sinh rồi loại bỏ, vì vậy báo cáo thống kê 25 ảnh có trong bộ cuối cùng.

### Prompt đã sử dụng

| Nhóm | Prompt mẫu trong repository |
|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` |

## 2. Thống kê ảnh và bounding box

Bộ ảnh có 25 file PNG, chia đều 5 nhóm, mỗi nhóm 5 ảnh. File `ai_images/boxes.xml` có 25 phần tử ảnh, tên ảnh và kích thước khớp với các file PNG trong gói. XML sử dụng ba lớp theo taxonomy của bài: `person`, `car`, `bus`.

| Nhóm | Kịch bản | Số ảnh | Person | Car | Bus | Tổng box |
|---|---|---:|---:|---:|---:|---:|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ | 5 | 7 | 5 | 5 | 17 |
| G2 | Đêm mưa, người băng qua đường | 5 | 1 | 2 | 0 | 3 |
| G3 | Ngõ hẹp ban ngày, nhiều người và xe đỗ | 5 | 11 | 8 | 0 | 19 |
| G4 | Sương mù hoặc ngược sáng | 5 | 1 | 3 | 2 | 6 |
| G5 | Đường phố đông đúc giờ tan tầm | 5 | 16 | 71 | 0 | 87 |
| **Tổng** | | **25** | **36** | **89** | **7** | **132** |

### Số box theo từng ảnh

| Nhóm | Ảnh và số box |
|---|---|
| G1 | `g1_00.png`: 3; `g1_01.png`: 3; `g1_02.png`: 5; `g1_03.png`: 4; `g1_04.png`: 2 |
| G2 | `g2_00.png`: 1; `g2_01.png`: 1; `g2_02.png`: 1; `g2_03.png`: 0; `g2_04.png`: 0 |
| G3 | `g3_00.png`: 3; `g3_01.png`: 5; `g3_02.png`: 2; `g3_03.png`: 4; `g3_04.png`: 5 |
| G4 | `g4_00.png`: 0; `g4_01.png`: 1; `g4_02.png`: 3; `g4_03.png`: 1; `g4_04.png`: 1 |
| G5 | `g5_00.png`: 7; `g5_01.png`: 16; `g5_02.png`: 10; `g5_03.png`: 28; `g5_04.png`: 26 |

Kết quả rà cấu trúc XML: đủ 25/25 ảnh; tên và kích thước ảnh khớp; chỉ có ba lớp hợp lệ; các tọa độ box đều nằm trong biên ảnh và không có box rỗng. Có 3 ảnh không có box: `g2_03.png`, `g2_04.png` và `g4_00.png`; đây là các ảnh không thấy rõ đối tượng thuộc ba lớp được yêu cầu (một số phương tiện hai bánh không thuộc taxonomy `person/car/bus`).

## 3. Nhận xét chất lượng theo nhóm

### G1 – Trẻ em xuất hiện từ sau xe buýt

Nhóm có 5 ảnh và 17 box, gồm 7 person, 5 car và 5 bus. Các ảnh thể hiện đường khu dân cư Việt Nam, xe buýt/xe khách và người đi bộ ở gần phương tiện. Một số ảnh có xe buýt bị cắt ở mép khung hình hoặc người xuất hiện gần xe. Tuy nhiên, tình huống “trẻ em vừa bước ra từ phía sau xe buýt” chưa thể hiện nhất quán ở cả 5 ảnh; cần xem kỹ tuổi/tư thế người và quan hệ che khuất với xe buýt trước khi dùng làm ví dụ dương tính chuyên biệt cho G1.

### G2 – Đêm mưa, người băng qua đường

Nhóm có 5 ảnh và chỉ 3 box: 1 person và 2 car, không có bus. Điểm mạnh là ánh đèn đô thị và mặt đường ướt tạo được cảm giác ban đêm sau mưa. Điểm yếu là nhiều ảnh tập trung vào phản chiếu ánh sáng, bị nhòe/loá và không thể hiện rõ người đi bộ đang băng qua đường. `g2_00.png` còn có một xe buýt ở phía trái nhưng XML không có box bus, nên đây là dấu hiệu bỏ sót đối tượng. Box `person` trong `g2_01.png` bao một vùng tối thẳng đứng cạnh mép trái, không có hình dáng người rõ ràng; nhiều khả năng là false positive và cần xóa hoặc sửa sau khi kiểm tra ảnh gốc. `g2_02.png` chỉ có một xe nhỏ ở xa. `g2_03.png` và `g2_04.png` không có box; ảnh chủ yếu thể hiện mặt đường ướt/xe hai bánh, không thấy rõ đối tượng thuộc ba lớp mục tiêu. Đây là nhóm chưa đáp ứng tốt mục tiêu nhận diện người qua đường.

### G3 – Ngõ hẹp ban ngày

Nhóm có 5 ảnh và 19 box, gồm 11 person và 8 car. Các ảnh thể hiện tương đối rõ ngõ nhỏ, nhà phố, xe đỗ sát lề và người đi bộ; đây là nhóm phù hợp nhất với bối cảnh ngõ hẹp Việt Nam. Một số ảnh tập trung nhiều vào xe đỗ, số người nhìn thấy ít hơn. Box person ở `g3_02.png` khá hẹp theo chiều ngang nên cần rà lại độ sát của box với đối tượng nhỏ ở xa.

### G4 – Sương mù hoặc ngược sáng

Nhóm có 5 ảnh và 6 box, gồm 1 person, 3 car và 2 bus. Các ảnh thể hiện đường có sương mù, tầm nhìn giảm và một số phương tiện ở xa. Tuy nhiên, mật độ đối tượng khá thấp: `g4_00.png` không có đối tượng thuộc taxonomy; `g4_01.png` chỉ có một xe nhỏ ở xa với box rất nhỏ; `g4_02.png` có một xe con rõ, một xe nhỏ và một xe buýt ở mép trái; `g4_03.png` gán người điều khiển xe máy vào lớp `person` theo taxonomy của bài. `g4_04.png` có box `bus` bao một xe van/minibus ở mép phải; cần xác minh loại phương tiện, vì nếu đó là van thì nên gán `car` theo quy ước lớp của bài, không nên giữ `bus` chỉ vì xe có dáng hộp. Nhóm có giá trị bổ sung điều kiện tầm nhìn kém nhưng chưa đa dạng về số lượng đối tượng.

### G5 – Đường phố đông đúc giờ tan tầm

Nhóm có 5 ảnh và 87 box, gồm 16 person và 71 car; đây là nhóm có mật độ box cao nhất. Ảnh thể hiện đường phố đông, nhiều phương tiện và người tham gia giao thông. Tuy nhiên, nhiều đối tượng ở xa có kích thước nhỏ, nằm sát nhau hoặc bị che khuất; vì vậy nguy cơ bỏ sót, box chồng lấn hoặc box không ôm đúng một instance cao hơn các nhóm khác. Không có box bus trong nhóm dù prompt mẫu có nhắc đến bus; khi rà ảnh chưa thấy xe buýt rõ ràng tương ứng trong các khung hình, nhưng cần kiểm tra lại các phương tiện lớn ở xa để tránh bỏ sót. Có 3 box `person` ở `g5_03.png` có chiều rộng dưới 20 pixel; thêm 1 box person hẹp ở `g3_02.png`, nên phóng to kiểm tra riêng.

## 4. Lỗi và điểm cần rà soát trong ảnh/nhãn AI

1. **Prompt không bảo đảm đối tượng mục tiêu xuất hiện rõ:** thể hiện rõ nhất ở G2, nơi nhiều ảnh có mặt đường ướt và ánh đèn nhưng thiếu người đi bộ; G4 cũng có ảnh gần như trống.
2. **Độ nhòe và loá sáng:** một số ảnh G2 có vùng sáng lớn, phản chiếu mạnh và chi tiết đối tượng không rõ, làm việc đặt box khó chính xác.
3. **Mất cân bằng lớp:** toàn bộ XML có 89 car, 36 person nhưng chỉ 7 bus. G5 đóng góp 71/89 box car, trong khi G2 không có bus và G3/G5 cũng không có bus được gán nhãn.
4. **Đối tượng nhỏ hoặc ở xa:** có 4 box có chiều rộng dưới 20 pixel, gồm một person ở G3 và ba person ở G5; nên phóng to kiểm tra trước khi chốt.
5. **Nghi vấn nhãn sai/bỏ sót:** box person ở `g2_01.png` có dấu hiệu bao nhầm vùng tối/vật thể nền; `g2_00.png` có xe buýt nhìn thấy ở bên trái nhưng chưa được gán box bus; `g4_04.png` cần xác minh box bus có thực sự là xe buýt hay là xe van.
6. **Che khuất/cắt mép ảnh:** XML có 5 box bật `occluded` và 8 box bật `truncated`. Cần đối chiếu từng trường hợp với ảnh gốc để bảo đảm thuộc tính phản ánh đúng tình trạng nhìn thấy.

Các nhận xét trên là kết quả rà soát file ảnh và XML được cung cấp. Báo cáo không tự sửa hoặc xóa các box đang có; các trường hợp nghi vấn được ghi rõ để người gán nhãn xác nhận.

## 5. So sánh ảnh AI với ảnh CARLA

| Tiêu chí | Ảnh CARLA | Ảnh AI |
|---|---|---|
| Kiểm soát bối cảnh | Có thể cấu hình bản đồ, thời tiết, thời điểm và vị trí actor | Prompt dễ thay đổi chủ đề nhưng kết quả không luôn bám sát mô tả |
| Tính nhất quán hình học | Đối tượng trong mô phỏng có hình dạng và vị trí tương đối nhất quán | Có ảnh bị nhòe, méo chi tiết hoặc khó phân biệt vật thể |
| Đa dạng bối cảnh | Phụ thuộc bản đồ và tham số mô phỏng; lô đã review có nhiều ảnh xe buýt chiếm khung hình | Bổ sung được ngõ nhỏ, phố đông, sương mù và cảnh đêm mưa theo prompt |
| Nhãn | Lô CARLA có dữ liệu nhãn/overlay và metadata đi kèm | Box được gán thủ công, cần QC kỹ, đặc biệt ở cảnh đông và ảnh thiếu đối tượng |
| Tình huống nổi bật | Phù hợp phân tích quan hệ bus–person, che khuất và điều kiện mô phỏng | G5 bổ sung nhiều xe và cảnh phố đông; G3 bổ sung ngõ hẹp Việt Nam |

Ảnh CARLA có ưu thế về khả năng kiểm soát kịch bản và tính nhất quán của dữ liệu mô phỏng. Ảnh AI bổ sung được một số bối cảnh đời thường Việt Nam và các điều kiện đường phố đa dạng hơn. Ngược lại, ảnh AI không bảo đảm mọi đối tượng trong prompt đều xuất hiện, chất lượng hình học không đồng đều và nhãn phải được kiểm tra thủ công. Hai nguồn dữ liệu có thể bổ sung cho nhau nhưng không nên xem ảnh AI là nhãn chuẩn nếu chưa qua QC.

## 6. Kết luận và hướng cải thiện

Đã tạo được 25 ảnh AI theo 5 nhóm G1–G5, mỗi nhóm có 5 ảnh, và gán 132 bounding box cho ba lớp `person`, `car`, `bus`. File `ai_images/boxes.xml` có đủ 25 ảnh và vượt qua bước rà soát cấu trúc, tên ảnh, kích thước và giới hạn tọa độ.

Trước khi sử dụng bộ nhãn làm dữ liệu huấn luyện, cần ưu tiên:
- Kiểm tra và xử lý box person nghi nhầm trong `g2_01.png`; bổ sung box bus bị thiếu trong `g2_00.png` nếu xác nhận xe ở bên trái thuộc lớp bus.
- Cân nhắc sinh lại/bổ sung G2 với người đi bộ nhìn rõ đang qua đường trong mưa; tránh chỉ tạo mặt đường phản chiếu.
- Bổ sung ảnh có bus nhìn rõ cho các nhóm còn thiếu, đặc biệt G2, G3 và G5 nếu phù hợp kịch bản.
- Rà lại box của đối tượng nhỏ/xa trong G3 và G5, đồng thời kiểm tra các box bị cắt mép và thuộc tính `occluded`/`truncated`.
- Giữ nguyên ảnh và XML sau khi chốt QC để tên file, kích thước và annotation luôn đồng bộ.

Bộ dữ liệu hiện tại đáp ứng số lượng ảnh tối thiểu và đủ 5 nhóm kịch bản theo yêu cầu; chất lượng nội dung và độ cân bằng lớp vẫn cần được cải thiện trước khi coi là bộ nhãn hoàn chỉnh.
