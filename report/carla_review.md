# Report review lô ảnh CARLA

Kịch bản tham chiếu: [SCENARIO.md](../SCENARIO.md) — S-01: người đi bộ băng qua đường trước xe buýt trong điều kiện chập tối/mưa. Đã đối chiếu từng ảnh RGB với overlay và metadata tại [labels_carla/README.md](../labels_carla/README.md), [objects.json](../labels_carla/objects.json). Nhận xét tập trung vào những gì thực sự nhìn thấy trong ảnh; các instance có `bbox_xywh: null` và visibility 0 là đối tượng bị che hoàn toàn theo quy ước dữ liệu, không tự xem là thiếu box.

## Review từng ảnh

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chạy ngang chiếm phần lớn khung hình; một người đi bộ xuất hiện ngay trước thân xe, toàn thân nhìn rõ. Bối cảnh đường đô thị lúc tối, mặt đường có phản chiếu ánh đèn nhưng không thấy hạt mưa rõ.
- Nhận xét nhãn: Overlay có bus (visibility 0.986) và person (1.00); mask và box bám khá sát hai đối tượng. Không thấy xe con đủ rõ để tạo box; các instance ẩn hoàn toàn có bbox null theo quy ước, không phải thiếu box.
- Cần cải thiện kịch bản: Giữ đây làm mẫu người đi bộ trước xe buýt, nhưng bổ sung frame người vừa ló ra từ đầu/đuôi xe buýt. Tăng dấu hiệu mưa thực tế như hạt mưa, nước bắn và vệt nước trên kính.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm ngang gần kín chiều rộng ảnh; người đi bộ ở phía phải, gần bánh trước. Cây ở tiền cảnh che một phần khu vực đầu xe; đèn đường và mặt đường phản chiếu tạo cảm giác ban đêm ẩm ướt.
- Nhận xét nhãn: Bus visibility 0.938 và person 1.00. Hai lớp chính được tô mask rõ; cần chú ý ranh giới mask bus tại vị trí tán cây giao với nóc xe. Không thấy xe khác đủ rõ để gán nhãn.
- Cần cải thiện kịch bản: Tạo thêm frame người đi bộ còn bị thân xe hoặc cây che một phần rồi mới bước ra. Giảm mức lặp lại góc nhìn ngang xe buýt và thể hiện mưa rõ hơn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt chắn ngang một đoạn giao lộ; người đi bộ đi qua phía trước khu vực bánh sau. Phía sau có đèn giao thông, cột đèn và nhà phố; ánh sáng chập tối, đường có vẻ ẩm nhưng không thấy mưa rơi rõ.
- Nhận xét nhãn: Bus visibility 0.987, person 0.999; box và mask đều ôm sát đối tượng, không thấy nhãn sai lớp. Không có xe con nhìn thấy rõ trong khung hình.
- Cần cải thiện kịch bản: Bổ sung xe đang tiến đến từ làn giao cắt và người đi bộ xuất hiện từ vùng khuất sau xe buýt. Tăng biến thiên vị trí người và khoảng cách xe buýt với camera.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt nằm ngang trên đường, người đi bộ ở gần bánh sau và bị tán cây/tiền cảnh làm bối cảnh phức tạp hơn. Một xe con nhỏ xuất hiện ở xa phía bên phải; khu vực có tường và nhà, ánh sáng ban đêm.
- Nhận xét nhãn: Overlay có bus (0.926), person (1.00) và car (1.00). Box xe con ở xa vẫn nhận diện được; mask bus cần được rà kỹ ở mép nóc gần tán cây, nhưng không thấy lỗi lớp rõ ràng.
- Cần cải thiện kịch bản: Giữ xe con xa làm ví dụ vật thể nhỏ theo phối cảnh; thêm các mức khoảng cách xe khác nhau và người đi bộ xuất hiện ở nhiều vị trí thay vì luôn đứng sát thân xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở rất gần camera và chiếm gần hết bề ngang; người đi bộ nằm trước thân xe. Vỉa hè có chậu cây, đường có vạch kẻ và phản chiếu nhẹ; không có dấu hiệu mưa rơi rõ.
- Nhận xét nhãn: Bus visibility 0.987 và person 0.999, nhãn chính tốt. Có một mảnh car chỉ còn dải 77×5 px, visibility 0.012; box này quá mỏng và khó cung cấp tín hiệu học đáng tin cậy, nên đưa vào nhóm rà soát/lọc.
- Cần cải thiện kịch bản: Giữ bus và person nhưng không nên dùng mảnh xe visibility 1.2% làm mẫu huấn luyện thông thường. Sinh thêm xe con lộ rõ hơn và các frame người đi bộ thực sự bước ra từ sau xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang đường trước khu nhà; một người đi bộ đi ngang trước thân xe. Cảnh tối, có đèn đường và mặt đường hơi phản sáng; giao thông nhìn thấy trong ảnh rất thưa.
- Nhận xét nhãn: Bus visibility 0.985 và person 1.00; mask/box của hai đối tượng chính khá sát. Không có xe con nhìn thấy rõ; các instance khác bbox null là các vật thể bị che hoàn toàn.
- Cần cải thiện kịch bản: Tăng số xe con xuất hiện ở nền và làn đối diện, đồng thời tạo các vị trí người đi bộ khác nhau: gần đầu xe, giữa thân xe và phía sau xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt và người đi bộ ở giữa khung hình; một xe con màu tối xuất hiện ở mép trái, một phương tiện khác chỉ lộ một dải nhỏ bên dưới thân xe buýt. Nền có nhà cao tầng và đèn giao thông.
- Nhận xét nhãn: Bus visibility 0.986, person 1.00; xe con bên trái có visibility 0.935 và box hợp lý. Box car còn lại chỉ 82×18 px, visibility 0.183, bị xe buýt che phần lớn; nên đánh dấu là ca occlusion khó và cân nhắc lọc khỏi tập train chính.
- Cần cải thiện kịch bản: Bổ sung chuỗi frame xe con dần lộ ra khỏi sau xe buýt để có nhãn ở nhiều mức visibility. Giữ xe bên trái làm mẫu xe nhìn rõ, không để các mảnh quá mỏng chiếm tỷ trọng lớn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong khu vực có mái/không gian giống hầm hoặc bãi đỗ xe, ánh sáng nhân tạo tương phản mạnh. Xe buýt chắn ngang; người đi bộ ở phía trái trước xe. Một xe con chỉ lộ một mảnh rất nhỏ gần cột/vùng bánh xe.
- Nhận xét nhãn: Bus visibility 0.986 và person 1.00, nhãn chính tốt. Car chỉ 38×9 px, visibility 0.031; box phản ánh một phần rất nhỏ của xe và không phù hợp làm mẫu car thông thường.
- Cần cải thiện kịch bản: Tách riêng kịch bản hầm/bãi đỗ xe khỏi kịch bản đường phố mở. Nếu giữ xe bị che, tạo thêm frame có ít nhất 20–30% thân xe lộ rõ để nhãn car có ích hơn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt đi ngang trước dãy nhà có nhiều cửa sổ và thiết bị điều hòa; người đi bộ ở phía trước thân xe, gần khu vực bánh trước. Đường khá sáng so với các ảnh tối khác; không thấy xe con rõ.
- Nhận xét nhãn: Bus visibility 0.988 và person 1.00; box và mask của hai lớp chính khớp hình thể. Không phát hiện đối tượng car nhìn thấy rõ nhưng bị bỏ nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con ở nền hoặc đi cắt ngang, đồng thời thay đổi hướng di chuyển và tư thế người đi bộ để tránh tập dữ liệu chỉ có một dáng người.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt và người đi bộ xuất hiện trên đoạn đường cong trong khu dân cư; hai bên có nhà thấp tầng, cây và bãi cỏ. Ánh sáng ban đêm, mặt đường có vùng phản sáng; không có xe khác nhìn thấy rõ.
- Nhận xét nhãn: Bus visibility 0.980 và person 1.00; hai nhãn chính được đặt đúng đối tượng. Không thấy box thiếu hoặc nhầm lớp ở các vật thể nhìn rõ.
- Cần cải thiện kịch bản: Tạo thêm góc camera theo đường cong và các phương tiện chạy ngược chiều. Cần tăng biến thiên thời tiết để phân biệt rõ ảnh mưa thật với ảnh chỉ có mặt đường phản sáng.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt nằm ngang trên đường, người đi bộ ở gần giữa thân xe; hậu cảnh có tường gạch, cây và đèn đường. Cảnh ban đêm nhưng tương đối dễ quan sát; không có xe con nổi bật.
- Nhận xét nhãn: Bus visibility 0.989 và person 1.00; box/mask ôm sát bus và người. Không có mảnh nhãn nhỏ bất thường trong overlay.
- Cần cải thiện kịch bản: Bổ sung người đi bộ ở nhiều khoảng cách và nhiều nhóm tuổi/trang phục; thêm xe con ở nền để tăng độ đa dạng class, tránh lặp lại cùng một bố cục bus-person.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất lớn trong khung hình, người đi bộ đi sát khu vực bánh sau; nền là các tòa nhà và cửa cuốn. Đường có vạch kẻ rõ, ánh sáng ban đêm tương đối đều.
- Nhận xét nhãn: Bus visibility 0.978 và person 1.00; nhãn chính rõ và không thấy sai lớp. Người nằm gần bánh xe nhưng box vẫn bao đủ phần nhìn thấy.
- Cần cải thiện kịch bản: Giảm tỷ lệ xe buýt chiếm khung hình ở một phần dữ liệu, tăng khoảng cách camera và thêm cảnh người đi bộ xuất hiện từ sau đầu/đuôi xe.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt ở giữa con đường hẹp, người đi bộ ở phía trước; tường cao bên phải và nhà/cây bên trái tạo cảm giác không gian bị giới hạn. Có hai xe con chỉ lộ một phần ở mép trái phía sau xe buýt.
- Nhận xét nhãn: Bus visibility 0.989 và person 1.00. Một xe con chỉ có box 80×6 px, visibility 0.028, rất khó học; xe còn lại cũng chỉ lộ một phần. Cần phân biệt box xe nhận diện được với các dải pixel quá mỏng.
- Cần cải thiện kịch bản: Tạo các frame xe con tiến ra khỏi vùng khuất theo từng bước, đồng thời giữ một số ca che khuất nặng riêng cho kiểm thử thay vì đưa tất cả vào tập train.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ đi qua phía trước; một xe con màu đỏ xuất hiện khá rõ ở phía bên phải. Có tường đá và cây ven đường, cảnh tối với mặt đường phản sáng.
- Nhận xét nhãn: Bus visibility 0.987, person 1.00 và car 0.97. Cả ba box đều bao đối tượng dễ nhận diện; đây là một trong các ảnh có ví dụ car rõ ràng và hữu ích nhất trong lô.
- Cần cải thiện kịch bản: Giữ ảnh làm mẫu có đủ ba class; sinh thêm xe con ở các vị trí khác nhau (trước bus, sau bus, làn đối diện) và thêm nhiều loại màu/kích thước xe.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn ngang đường gần bức tường cao; người đi bộ nằm sát mép phải, gần bánh trước. Khung cảnh tối, nền đơn giản và không có phương tiện khác nhìn thấy rõ.
- Nhận xét nhãn: Bus visibility 0.981 và person 0.999; box person vẫn nằm trong ảnh và bao đủ cơ thể dù ở gần mép phải. Không thấy lỗi nhãn nổi bật.
- Cần cải thiện kịch bản: Bổ sung trường hợp người đi bộ bị cắt một phần bởi mép ảnh để kiểm tra truncated; đồng thời thay đổi vị trí người thay vì luôn nằm ngay trước thân xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người đi bộ: một người ở gần bánh trước xe buýt và một người đứng trên vỉa hè cạnh ghế/bụi cây. Cảnh phố có chiếu sáng tốt hơn, thêm vật thể nền như ghế và thùng rác.
- Nhận xét nhãn: Overlay có bus visibility 0.978 và hai person visibility lần lượt 0.999/1.00. Cả hai người đều được gán nhãn riêng, box không gộp hai cá thể; đây là ví dụ tốt cho cảnh nhiều người.
- Cần cải thiện kịch bản: Giữ tình huống nhiều người, nhưng đa dạng hóa khoảng cách, hướng đi và mức che khuất. Có thể thêm một người đi bộ vừa ló ra sau xe buýt để tăng giá trị cho bài toán.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt nằm ngang trước hàng rào/tường gạch; người đi bộ ở phía trái, gần bánh sau. Đường và bối cảnh khu dân cư nhìn rõ, ánh sáng ban đêm; không thấy xe con trong khung.
- Nhận xét nhãn: Bus visibility 0.984 và person 1.00; mask và box của hai đối tượng chính khớp tương đối tốt. Không thấy nhãn thiếu cho vật thể giao thông rõ ràng.
- Cần cải thiện kịch bản: Thêm xe con hoặc người đi bộ ở phía đối diện, thay đổi góc camera và khoảng cách để tạo dữ liệu đa dạng hơn so với bố cục ngang lặp lại.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm phần lớn khung hình; người đi bộ băng qua ở gần giữa đường. Hậu cảnh có hàng rào trắng, cây và nhà thấp tầng; mặt đường có điểm phản chiếu ánh sáng.
- Nhận xét nhãn: Bus visibility 0.986 và person 1.00; hai mask/box rõ, không thấy đối tượng car nhìn rõ bị bỏ sót. Đây là ảnh tương đối sạch về nhãn nhưng bố cục vẫn giống nhiều ảnh khác.
- Cần cải thiện kịch bản: Tăng biến thiên vị trí người đi bộ và cho bus ở nhiều khoảng cách/góc nhìn. Thêm xe con và tình huống giao cắt để tránh dữ liệu quá đơn giản.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt đi ngang qua một giao lộ rộng; người đi bộ ở phía trước thân xe. Có đèn tín hiệu, đèn đường và dãy nhà hai bên; mặt đường phản sáng nhẹ, không thấy mưa rơi rõ.
- Nhận xét nhãn: Bus visibility 0.988 và person 1.00; box/mask của hai đối tượng chính bám tốt. Không có car nhìn rõ trong ảnh để đối chiếu.
- Cần cải thiện kịch bản: Khai thác giao lộ bằng cách thêm xe con đang đi qua, nhiều người qua đường và các trạng thái đèn tín hiệu khác nhau; bổ sung mưa rõ rệt hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt và người đi bộ nằm dưới kết cấu cầu/khung mái; người đi bộ ở phía phải, gần bánh trước. Bối cảnh đô thị khá chật, nhiều cột và công trình bao quanh; ánh sáng nhân tạo.
- Nhận xét nhãn: Bus visibility 0.986 và person 1.00; box và mask chính xác ở mức quan sát được. Không thấy xe con rõ; kết cấu phía trên không thuộc taxonomy nên không cần gán nhãn.
- Cần cải thiện kịch bản: Giữ một phần ảnh dạng dưới cầu làm tình huống ánh sáng phức tạp, nhưng cần tăng ảnh đường phố mở và các ca mưa để bám sát kịch bản S-01 hơn.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt chắn ngang dưới cầu vượt; người đi bộ ở phía trái thân xe và một xe con màu tối xuất hiện ở mép trái. Một xe khác gần như bị che hoàn toàn dưới xe buýt.
- Nhận xét nhãn: Bus visibility 0.985, person 1.00; car bên trái visibility 0.58 và box nhận diện được phần xe nhìn thấy. Car còn lại chỉ có box 6×2 px, visibility 0.001; nên loại khỏi tập huấn luyện thông thường hoặc để ở nhóm ca cực khó.
- Cần cải thiện kịch bản: Giữ xe con bên trái làm ví dụ che khuất vừa phải; loại/đánh dấu riêng box 6×2 px. Bổ sung chuỗi frame để xe bị che dần lộ ra với diện tích đủ lớn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt bị một cột lớn ở tiền cảnh che mất phần thân bên trái; người đi bộ ở phía trước xe. Bối cảnh giống hầm/bãi đỗ xe có đèn trần sáng và vùng bóng tối mạnh.
- Nhận xét nhãn: Bus visibility 0.862, thấp hơn các ảnh thông thường do cột che khuất; person visibility 1.00. Overlay cho thấy mask bus tách khỏi cột, box vẫn định vị được xe. Đây là ca occlusion hữu ích.
- Cần cải thiện kịch bản: Giữ làm mẫu che khuất bởi vật cản cố định; tạo thêm mức che 20%, 40%, 60% và kiểm tra mask bus không ăn sang cột.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt và người đi bộ nằm dưới kết cấu cầu/nhà có mái; người ở gần giữa thân xe, hai bên có vỉa hè và mặt tiền công trình. Ánh sáng nhân tạo khá đều, không thấy xe khác.
- Nhận xét nhãn: Bus visibility 0.984 và person 1.00; hai lớp được gán nhãn đầy đủ, box/mask rõ. Không có mảnh car nhỏ cần xử lý.
- Cần cải thiện kịch bản: Bổ sung các xe con đi qua nền và các hướng di chuyển khác nhau. Giữ một phần cảnh có mái để mô hình không chỉ học đường phố ngoài trời.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Một cột bê tông rất lớn che gần giữa xe buýt; chỉ thấy hai phần thân xe ở hai bên cột. Người đi bộ nằm trước cột và khá tối; bối cảnh là hầm có nhiều đèn trần.
- Nhận xét nhãn: Bus visibility 0.660, thấp nhất trong các bus đã rà; mask bus chỉ thể hiện phần nhìn thấy ở hai phía cột, còn person visibility 1.00. Đây là ví dụ che khuất mạnh, cần giữ riêng để kiểm tra chất lượng mask.
- Cần cải thiện kịch bản: Giữ ảnh làm hard case nhưng không trộn quá nhiều vào tập train cơ bản. Sinh thêm các mức che khuất trung gian và frame trước/sau khi người đi bộ đi qua cột.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt chắn ngang vạch qua đường; người đi bộ đứng ở phần phải thân xe. Một xe con lộ một phần ở mép phải, trong khi một xe khác chỉ còn vài pixel dưới gầm bus. Cảnh tối, mặt đường ướt và phản chiếu rõ.
- Nhận xét nhãn: Bus visibility 0.987 và person 1.00. Car bên phải visibility 0.457, box nhận diện được phần xe nhìn thấy; car còn lại chỉ 3×3 px, visibility 0.002, quá nhỏ để dùng làm nhãn train thông thường.
- Cần cải thiện kịch bản: Giữ xe con bên phải làm ca che khuất vừa; loại/đánh dấu riêng box 3×3 px. Tạo thêm người đi bộ đi trên vạch qua đường và xe nhường đường trong mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt và người đi bộ ở dưới cầu/khung mái; mặt đường có vùng phản chiếu, ánh đèn nhân tạo chiếu dọc hành lang. Một xe con rất nhỏ xuất hiện xa ở phía trái.
- Nhận xét nhãn: Bus visibility 0.987 và person 1.00; nhãn chính tốt. Box car chỉ 9×4 px dù visibility metadata là 1.00, kích thước quá nhỏ để phân loại ổn định nên cần cân nhắc bỏ theo ngưỡng kích thước.
- Cần cải thiện kịch bản: Giữ bus/person; lọc hoặc đánh dấu box car quá nhỏ. Bổ sung xe con ở xa với kích thước đủ lớn hơn và các cảnh ngoài trời có mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh rất tối trong hầm/lối đi có tường lớn che phía trái; xe buýt chỉ lộ từ giữa ảnh sang phải, người đi bộ ở sát mép cột/tường. Mặt đường có phản chiếu ánh sáng yếu.
- Nhận xét nhãn: Bus visibility 0.797 do bị tường/cột che; person visibility 1.00. Overlay cho thấy mask bus tách khỏi vật cản và box người riêng biệt. Cần lưu ý độ tương phản thấp nhưng không thấy nhầm class.
- Cần cải thiện kịch bản: Giữ làm ca ánh sáng yếu và che khuất, đồng thời tạo thêm ảnh có độ sáng trung gian để tránh tập dữ liệu chỉ có hai cực sáng/tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt nằm ngang trước tòa nhà; có một người đi bộ gần đầu xe và một người khác ở xa phía bên phải trên vỉa hè. Cảnh đô thị ban đêm, ánh sáng tương đối rõ.
- Nhận xét nhãn: Bus visibility 0.980; hai person visibility 1.00 và 0.999. Cả hai cá thể được gán box riêng, kể cả người ở xa; không thấy lỗi bỏ sót đối tượng rõ ràng.
- Cần cải thiện kịch bản: Giữ tình huống hai người ở hai khoảng cách; bổ sung thêm nhóm 3–4 người và các trường hợp một người bị bus che một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang đoạn đường giao nhau; người đi bộ ở phía trước gần bánh sau. Có đèn tín hiệu và đường nhánh phía sau; ánh sáng tối nhưng người và xe vẫn phân biệt được.
- Nhận xét nhãn: Bus visibility 0.982 và person 1.00; mask/box của hai đối tượng chính khớp tốt. Không thấy xe con đủ rõ trong ảnh.
- Cần cải thiện kịch bản: Thêm xe con chạy cắt ngang và nhiều trạng thái đèn giao thông; tăng số frame người đi bộ đang chuyển động qua vạch thay vì chỉ một tư thế.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt ở sát bức tường đá bên phải; người đi bộ ở gần bánh trước. Một xe con chỉ còn dải nhỏ dưới phần sau xe buýt; đường có phản chiếu ánh sáng và bối cảnh ban đêm.
- Nhận xét nhãn: Bus visibility 0.985 và person 1.00; nhãn chính rõ. Car chỉ có box 81×11 px, visibility 0.094, phần nhìn thấy quá ít để làm mẫu car thông thường; nên đánh dấu/lọc theo ngưỡng visibility.
- Cần cải thiện kịch bản: Tạo thêm xe con lộ rõ hơn ở hai bên bus và chuỗi frame xe thoát khỏi vùng che. Giữ ảnh này như hard case riêng nếu cần đánh giá khả năng phát hiện vật thể bị che.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục lặp và xe buýt chiếm diện tích lớn:** phần lớn ảnh đều là góc nhìn ngang xe buýt, xe chiếm hơn nửa khung hình và thường chỉ có một người đi bộ đứng/đi ngay trước thân xe. Vị trí camera, góc xe và dáng người chưa đa dạng.
  2. **Điều kiện mưa chưa được thể hiện rõ:** nhiều ảnh có ánh sáng ban đêm và mặt đường phản chiếu, nhưng hạt mưa, nước bắn, màn mưa trên kính và gạt mưa không thể hiện rõ. Một số ảnh lại giống hầm hoặc bãi đỗ xe có mái hơn là đường phố mở.
  3. **Ít phương tiện/người nhìn thấy rõ và có các box xe quá nhỏ:** metadata của 30 ảnh có 30 bus, 32 person và 14 car nhìn thấy. Có 7 box car có visibility dưới 0.2; ngoài ra có một box car chỉ 9×4 px. Các mảnh này quá ít pixel để làm mẫu huấn luyện thông thường. Có 457/533 instance không có bbox vì bị che hoàn toàn; theo quy ước `bbox_xywh: null`, đây không phải lỗi thiếu nhãn, nhưng làm số đối tượng hữu ích thấp hơn tổng actor trong mô phỏng.
- Tình huống còn thiếu:
  - Người đi bộ thực sự xuất hiện từ phía sau đầu/đuôi xe buýt rồi dần bước vào vùng nhìn thấy; hiện tại phần lớn người đã lộ gần như toàn thân.
  - Trẻ em, người cao tuổi, nhóm nhiều người, người đi bộ ở nhiều khoảng cách và tư thế; các ca che khuất một phần ở nhiều mức visibility.
  - Mưa nhìn thấy rõ, nước bắn từ bánh xe, vệt nước trên kính, đèn pha gây lóa, sương/mưa làm giảm tương phản; cần phân biệt ảnh mưa với ảnh chỉ có mặt đường bóng.
  - Nhiều xe con xuất hiện rõ ở làn đối diện/giao lộ, các xe có kích thước và khoảng cách khác nhau; tăng cảnh đường phố mở thay vì tập trung nhiều vào khu vực có mái/hầm.
- Đề xuất kịch bản cho lần chạy sau:
  1. Giữ chủ đề bus che khuất người đi bộ nhưng tạo chuỗi frame liên tiếp: người ở sau bus (không có bbox), ló ra 10–20%, 30–50%, rồi lộ rõ. Ghi rõ ngưỡng visibility để giữ ca khó riêng và lọc các box chỉ còn vài pixel khỏi tập train chính.
  2. Chạy nhiều seed và thay đổi có kiểm soát khoảng cách bus, góc bus so với camera, vị trí người đi bộ và hướng di chuyển. Bổ sung người ở hai phía đầu/đuôi xe, trên vạch qua đường và ở vỉa hè.
  3. Tạo các mức thời tiết riêng: đường khô, đường ướt, mưa vừa, mưa lớn; trong nhóm mưa cần thấy dấu hiệu mưa/nước bắn thực tế. Bổ sung một số cảnh sương mù và lóa đèn nhưng không để toàn bộ ảnh quá tối.
  4. Tăng mật độ xe con và người đi bộ ở một phần kịch bản, nhưng vẫn giữ một số frame đơn giản để cân bằng. Ưu tiên xe con có diện tích đủ lớn để box có giá trị học.
  5. Khi QC nhãn, giữ box theo phần nhìn thấy; instance bị che hoàn toàn để bbox null. Đánh dấu rà soát riêng các box visibility thấp hoặc kích thước quá nhỏ, không coi chúng tương đương với nhãn đầy đủ.

