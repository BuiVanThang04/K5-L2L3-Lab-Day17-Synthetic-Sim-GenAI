# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt quay ngang 90° chắn cả 2 làn; người đi bộ (mẫu nhân vật lặp lại của cả lô) đi trọn dáng phía trước thân buýt. Thiếu hạt mưa, sương và xe khác so với kịch bản S-01.
- Nhận xét nhãn: Box `bus` (579×242, vis 0,986) và `person` (42×128, vis 1,000) sát mask, tách lớp đúng vùng chồng nhau; không có `car` nhìn thấy. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Giảm góc chắn ngang của buýt, thêm xe nền quanh giao lộ và lấy thêm frame người mới ló từ mép xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi đặt xe nặng — đuôi buýt leo vỉa hè trái và xuyên thẳng qua thân cây (thân cây lộ qua kính xe). Người đi bộ hiện trọn dáng phía trước đầu buýt; mặt đường bóng đèn nhưng không thấy mưa rơi như S-01.
- Nhận xét nhãn: Box `bus` (659×271, vis 0,938) khớp mask nhưng vùng kính có thân cây vẫn bị tô nhãn `bus`; box `person` (48×145, vis 1,000) sát dáng. Nên loại ảnh này khỏi tập sạch do lỗi xuyên cây.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm với vỉa hè/cây khi spawn buýt và tăng hiệu ứng mưa rơi thấy rõ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Buýt chắn ngang 90° trước ngã tư vắng, người đi bộ ở giữa đường trước thân xe. Không thấy mưa rơi, sương hay xe con nào dù S-01 yêu cầu mật độ tới 40 xe.
- Nhận xét nhãn: Box `person` (40×120, vis 0,999) và `bus` (569×240, vis 0,987) sát vật, không thiếu nhãn vật nhìn thấy. Giữ nguyên.
- Cần cải thiện kịch bản: Tăng mưa (42 → 60–70) kèm hạt mưa/vũng nước và bổ sung xe chạy trên nhánh giao lộ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi buýt lấn lên vỉa hè trái ngay sau thân cây; người đi bộ sát lề trái cạnh bánh sau; ô tô đỏ chạy rõ bên nhánh phải. Thiếu dấu hiệu mưa rơi so với S-01.
- Nhận xét nhãn: Đủ 3 lớp rõ nét (`car` 129×39 vis 1,000; `person` 44×123 vis 1,000; mask `bus` vis 0,926 tách đúng phần thân cây che). Giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Lùi vị trí buýt vào đúng lòng đường để không lấn vỉa hè và đổi mẫu người đi bộ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Buýt quá gần camera, quay ngang chắn hết đường khiến mũi xe chạm/cấn bồn hoa phải và đuôi lấn vỉa hè trái. Người lộ toàn thân ở giữa; xe con S-01 bị buýt chắn gần hết.
- Nhận xét nhãn: Box `car` chỉ còn dải 77×5 px dưới gầm buýt (vis 0,012), mắt thường gần như không thấy — nên lọc bỏ box `car` này khi huấn luyện; giữ `bus` và `person`.
- Cần cải thiện kịch bản: Tăng khoảng cách buýt (10–12 m → 13–15 m), kiểm tra va chạm bồn hoa và đặt xe con lệch khỏi lưng buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Buýt chắn ngang 90° trước dãy nhà tối, người đi bộ ở nửa phải vẫn là cùng một mẫu nhân vật. Đường vắng, không thấy mưa hay sương như S-01.
- Nhận xét nhãn: Box `person` (44×138, vis 1,000) và `bus` (628×255, vis 0,985) khớp mask, không có `car`. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con ở làn bên trái và đa dạng hóa trang phục/dáng người đi bộ.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có ô tô xanh đậm rõ ở mép trái và một xe nữa khuất gần hết sau gầm buýt (ánh đèn đỏ hắt dưới gầm). Người đi bộ rõ ở giữa; dấu hiệu mưa yếu so với S-01.
- Nhận xét nhãn: Giữ `bus`, `person` và `car` trái (207×71, vis 0,935). `car` thứ hai dưới gầm chỉ 82×18 px (vis 0,183) rất khó nhận dạng — nên gắn cờ rà soát hoặc lọc.
- Cần cải thiện kịch bản: Dịch xe phía sau buýt lệch ngang để lộ một phần thân thay vì chỉ lộ dải gầm dưới trục bánh.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Buýt bị đặt ngang 90° kẹt kín giữa hai vách hầm hẹp (phi thực tế), người đi bộ đứng sát mép tường tối bên trái. Trong hầm không có mưa rơi nhưng mặt đường phản xạ rất mạnh.
- Nhận xét nhãn: Giữ `bus` và `person` (49×138, vis 1,000). Box `car` dưới gầm chỉ 38×9 px (vis 0,031) không nhận ra bằng mắt — nên lọc bỏ.
- Cần cải thiện kịch bản: Không spawn kịch bản buýt chắn ngang 90° trong hầm hẹp; đổi sang xe chạy cùng/chếch làn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Buýt chắn ngang cạnh tòa nhà trắng, người đi bộ gần bánh trước bên phải. Đường khô ráo về mặt thị giác, thiếu mưa và xe nền so với S-01.
- Nhận xét nhãn: Box `person` (43×133, vis 1,000) và `bus` (614×275, vis 0,988) sát mask, không có `car`. Giữ nguyên.
- Cần cải thiện kịch bản: Lấy thêm frame khi người đi sang phía đầu buýt để có nền sáng tương phản khác với thân xe.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Bối cảnh đoạn đường cong có dải cỏ khác biệt hơn các đoạn thẳng, nhưng buýt vẫn chắn ngang 90° và người vẫn trùng mẫu cũ đứng trước bánh sau. Không thấy mưa hay xe khác.
- Nhận xét nhãn: Box `person` (45×129, vis 1,000) và `bus` (604×255, vis 0,980) chính xác, tách tốt vùng chồng bánh xe. Giữ cả hai.
- Cần cải thiện kịch bản: Cho xe con xuất hiện theo đoạn đường cong từ trái sang và bổ sung hiệu ứng mưa/sương.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Buýt xa hơn một chút nhưng bánh trước chạm mép vỉa hè phải; người đi bộ rõ ở giữa khung hình. Mặt đường có vệt phản sáng nhẹ nhưng không thấy hạt mưa như S-01.
- Nhận xét nhãn: Box `person` (38×115, vis 1,000) và `bus` (544×239, vis 0,989) sát vật; không có `car`. Giữ nguyên.
- Cần cải thiện kịch bản: Kiểm tra vị trí bánh xe với bó vỉa hè và lấy thêm biến thể khoảng cách 15–18 m.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buýt gần camera chiếm gần hết chiều ngang, người đi bộ trùng vị trí bánh sau bên trái. Cảnh vắng, thiếu xe nền và mưa so với S-01.
- Nhận xét nhãn: Box `person` (52×146, vis 1,000) tách mask tốt khỏi bánh xe tối màu; `bus` vis 0,978. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Đổi chiều di chuyển và mẫu trang phục người đi bộ, tăng khoảng cách camera–buýt để thấy thêm bối cảnh đường.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Buýt quay ngang 90° ngay trên đoạn dốc tường đá hẹp khiến đèn pha chiếu sát thẳng vào tường đá bên phải (rất phi thực tế). Không thấy mưa rơi; người đi bộ nhỏ và tối hơn trung bình.
- Nhận xét nhãn: Giữ `bus` và `person` (36×113, vis 1,000). Hai box `car` đều bị che nặng: 80×6 px (vis 0,028) nên lọc bỏ, còn 23×29 px (vis 0,265) ở mép trái quá tối nên cân nhắc lọc.
- Cần cải thiện kịch bản: Cấm spawn buýt quay ngang chắn đoạn dốc tường đá hẹp; dịch xe con lệch trái để lộ rõ thân xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đuôi buýt hơi lấn mép vỉa hè trái; người đi bộ rõ ở nửa trái; ô tô đỏ lộ rõ ở nhánh phải sát mép khung hình. Không thấy hạt mưa như S-01.
- Nhận xét nhãn: Đủ 3 lớp chất lượng tốt (`car` 181×59 chạm biên x = 960, vis 0,968; `person` 48×140 vis 1,000; `bus` vis 0,987). Giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Lấy thêm frame sớm hơn để có cả mẫu ô tô đỏ nằm trọn trong khung hình.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Buýt quay ngang sát tường đá phải, người đi bộ đứng ngay đầu xe buýt bên phải. Mặt đường bóng đèn nhưng thiếu hạt mưa và không thấy xe nền (dù `objects.json` có tới 30 xe bị che `null`).
- Nhận xét nhãn: Box `person` (38×122, vis 0,999) và `bus` (564×230, vis 0,981) sát dáng, không có `car` nhìn thấy. Giữ nguyên.
- Cần cải thiện kịch bản: Thêm người thứ hai ló dần từ sau đầu buýt để đúng mô tả che khuất của S-01.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Một trong chỉ 2 ảnh có 2 người nhìn thấy: người chính (mẫu lặp lại) trước đầu buýt và người thứ hai đứng lộ rõ trên vỉa hè phải. Buýt vẫn quay ngang chắn đường, thiếu mưa và `car`.
- Nhận xét nhãn: Hai box `person` (48×145 vis 0,999; 53×187 vis 1,000) và `bus` tách biệt rõ ràng. Giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Cho người thứ hai bước vào phía sau góc buýt để tạo mẫu bị che một phần thay vì lộ 100%.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buýt chắn ngang gần tường gạch, người đi bộ ở bên trái gần vạch vàng. Đường tối, thiếu dấu hiệu mưa rơi và hoàn toàn vắng xe khác so với S-01.
- Nhận xét nhãn: Box `person` (53×148, vis 1,000) sát dáng dù gần bánh sau; `bus` vis 0,984. Giữ nguyên.
- Cần cải thiện kịch bản: Tăng độ ướt/hạt mưa và bổ sung xe đi từ nhánh đường phía sau.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Buýt rất gần camera chiếm rộng khung hình, người đi bộ ở làn phải cạnh mũi tên đường. Phản sáng mặt đường khá rõ nhưng không thấy mưa hay sương như S-01.
- Nhận xét nhãn: Box `person` (52×163, vis 1,000) và `bus` (726×292, vis 0,986) rõ nét, tách mask chuẩn. Giữ nguyên.
- Cần cải thiện kịch bản: Đa dạng hóa khoảng cách buýt (10–18 m) và giảm tỷ lệ khung hình bị buýt che kín.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh giao lộ đèn đỏ thoáng hơn, mặt đường loang bóng ẩm rõ hơn, nhưng buýt vẫn quay ngang 90° giữa ngã tư và không có xe khác nào chạy qua.
- Nhận xét nhãn: Box `person` (27×126, vis 1,000) hẹp do dáng nhìn nghiêng nhưng ôm sát người; `bus` vis 0,988. Giữ nguyên.
- Cần cải thiện kịch bản: Tận dụng giao lộ mở để thêm xe con ở các làn cắt ngang và đổi góc đặt buýt tự nhiên hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt, đầu buýt quay ngang sát/cấn ngay trụ cầu bên phải (không hợp lý về giao thông). Người đi bộ rõ ở nửa phải; không thấy mưa rơi hay `car`.
- Nhận xét nhãn: Box `person` (41×128, vis 1,000) và `bus` (594×258, vis 0,986) sát mask. Giữ nhãn nhưng lưu ý bố cục buýt sát trụ cầu.
- Cần cải thiện kịch bản: Không đặt buýt quay ngang sát trụ cầu; lấy thêm cặp frame trong và ngoài gầm cầu để đa dạng ánh sáng.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đầu ô tô bật đèn pha ló rõ bên trái buýt, người đi bộ rõ gần vạch vàng; xe con thứ hai khuất gần hết sau gầm buýt. Không thấy mưa rơi như S-01.
- Nhận xét nhãn: Giữ `bus`, `person` và `car` trái (129×77, vis 0,580). `car` thứ hai chỉ 6×2 px (vis 0,001) vô nghĩa về mặt thị giác — cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ hướng bố trí xe bật đèn pha lộ một nửa thân như `car` trái, và áp ngưỡng lọc box siêu nhỏ ở pipeline xuất nhãn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Buýt bị đặt ngang 90° trong hầm hẹp, đuôi bị trụ/vách hầm trái che khuất và đầu xe sát tường phải (phi thực tế). Người đi bộ rõ ở nửa phải; không có mưa hay `car`.
- Nhận xét nhãn: Mask `bus` dừng đúng mép trụ hầm (vis 0,862), `person` (44×137, vis 1,000) sát dáng. Giữ nhãn làm ca che khuất một phần nhưng cảnh buýt kẹt hầm kém thực tế.
- Cần cải thiện kịch bản: Tránh spawn buýt chắn ngang trong hầm hẹp; chuyển cảnh che khuất bằng trụ cầu/hầm sang buýt chạy đúng chiều làn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới cầu khá sáng và đều ánh sáng, buýt chắn ngang sát hai mép đường, người đi bộ rõ ở gần giữa. Thiếu mưa rơi và xe khác so với S-01.
- Nhận xét nhãn: Box `person` (49×153, vis 1,000) và `bus` (683×282, vis 0,984) khớp mask, sạch nhãn. Giữ nguyên.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước/hai bên và thay đổi trang phục người đi bộ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi spawn/va chạm nghiêm trọng nhất cả lô** — trong hầm tối, xe buýt quay ngang 90° bị **xuyên thẳng qua trụ bê tông lớn giữa đường** (cả trục bánh sau biến mất bên trong thân trụ, thân xe bị chẻ đôi phi vật lý). Người đi bộ đứng ngay trước mặt tối của trụ bê tông nên gần như **chìm đen hoàn toàn, cực khó nhận ra bằng mắt thường** trong ảnh RGB; không có mưa hay xe khác như S-01.
- Nhận xét nhãn: Box `bus` (628×274, vis 0,660) phải kéo ngang phủ luôn phần trụ bê tông khổng lồ giữa hai nửa thân xe (chỉ mask là chừa trụ); `person` (53×150) báo `visibility = 1,000` nhưng gần như không đọc được trên RGB do mất tương phản. **Nên loại bỏ frame này khỏi tập huấn luyện** vì vừa lỗi hình học xuyên trụ vừa có nhãn `person` dạng "gần vô hình" gây nhiễu detector.
- Cần cải thiện kịch bản: Bắt buộc thêm kiểm tra va chạm (collision check) với kết cấu tĩnh và cấm spawn buýt chắn ngang qua trụ hầm/vạch phân cách; đặt người lệch khỏi bóng đen của trụ và có nguồn sáng tách nền.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Buýt chắn ngang ngay sau vạch sang đường, người đi bộ tối màu gần đầu buýt, ô tô đỏ ló ra phía phải đầu xe. Phản xạ đường ướt khá tốt nhưng không thấy mưa rơi.
- Nhận xét nhãn: Giữ `bus`, `person` (33×117, vis 1,000) và `car` đỏ (57×36, vis 0,457). Box `car` 3×3 px (vis 0,002) dưới gầm buýt không nhìn thấy — cần lọc bỏ.
- Cần cải thiện kịch bản: Tận dụng bối cảnh vạch sang đường để lấy thêm chuỗi người đi bộ sáng/tối màu băng qua trước đầu buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt có ánh sáng khá rõ, buýt chắn ngang đường và người đi bộ rõ ở giữa; có một xe con ở rất xa trên nhánh trái. Thiếu mưa rơi so với S-01.
- Nhận xét nhãn: Giữ `bus` và `person` (48×146, vis 1,000). Box `car` nhánh trái tuy `visibility = 1,000` nhưng chỉ **9×4 px**, quá nhỏ để nhận diện — cần lọc theo ngưỡng kích thước tối thiểu.
- Cần cải thiện kịch bản: Áp ngưỡng lọc box nhỏ (<15–20 px) và cho xe nhánh trái tiến gần camera hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Buýt quay ngang kẹt sát vách hầm tối bên trái (đuôi xe bị tường che/cấn) và đầu xe sát tường phải. Người đi bộ đứng ngay rìa bóng tối rất thấp tương phản; không thấy mưa hay `car`.
- Nhận xét nhãn: `bus` (vis 0,797) dừng đúng mép tường; `person` (29×131) ghi `vis = 1,000` nhưng trên RGB rất mờ tối — cần cân nhắc lọc hoặc giữ có kiểm soát làm ca thiếu sáng khó.
- Cần cải thiện kịch bản: Không đặt buýt quay ngang sát cửa hầm tối; lấy thêm frame người bước thêm ~1 m vào vùng có đèn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ảnh thứ hai trong lô có 2 người nhìn thấy: người chính ngay đầu buýt và người thứ hai đứng lộ hoàn toàn trên vỉa hè phải. Buýt vẫn chắn ngang 90°, thiếu mưa và `car`.
- Nhận xét nhãn: Hai box `person` (53×152 vis 1,000; 40×92 vis 0,999) và `bus` tách riêng rõ ràng. Giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Cho người thứ hai tiến ra sau góc buýt để tạo ca che khuất một phần như S-01 mô tả.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người đi bộ đi ngay trước bánh sau buýt, trang phục nâu tối hòa nhẹ vào vùng lốp đen; buýt quay ngang 90°, mặt đường chỉ phản sáng nhẹ dưới gầm, không thấy mưa hay `car`.
- Nhận xét nhãn: Box `person` (40×131, vis 1,000) và `bus` khớp mask, tách chuẩn người khỏi bánh xe. Giữ nguyên.
- Cần cải thiện kịch bản: Đa dạng hóa màu áo/trang phục (sáng, tối, áo mưa) và bổ sung xe chạy ở làn kế bên.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tương tự `#13`, buýt quay ngang 90° khiến đèn pha chiếu thẳng vào tường đá bên phải ở khoảng cách rất gần (phi thực tế). Người đi bộ rõ gần đầu buýt; xe con chỉ ló dải mảnh dưới gầm đuôi buýt.
- Nhận xét nhãn: Giữ `bus` và `person` (38×117, vis 1,000). Box `car` 81×11 px (vis 0,094) quá mảnh, khó nhận diện — nên lọc bỏ.
- Cần cải thiện kịch bản: Cấm đặt buýt quay ngang sát tường đá và dịch xe con lệch sang bên để thấy rõ phần thân/bánh xe.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. **Đặt xe buýt vuông góc 90° phi thực tế và lỗi xuyên vật thể (clipping):** Cả 30/30 ảnh đều đặt xe buýt quay ngang chắn kín đường, gây ra hàng loạt cảnh bất khả thi như xuyên cây (`#02`), cấn bồn hoa (`#05`), kẹt ngang tường hầm/chiếu đèn sát tường đá (`#08, #13, #20, #22, #27, #30`), và nặng nhất là **xuyên thẳng qua trụ bê tông hầm (`#24`)**.
  2. **Thiếu đa dạng đối tượng và lặp bố cục:** 30/30 ảnh lặp lại đúng **1 mẫu người đi bộ chính duy nhất** (cùng dáng/trang phục, luôn đứng phía trước buýt với `vis ≈ 1,0`) và **1 mẫu xe buýt quay đầu sang phải**; 28/30 ảnh chỉ có 1 người, chưa có ca người ló dần từ sau buýt như S-01 nêu.
  3. **Lệch kịch bản S-01 về thời tiết, mật độ và nhiều nhãn `car` nhiễu:** Không thấy hạt mưa rơi hay sương mù (dù S-01 đặt mưa 42, sương 12), chỉ có mặt đường phản sáng; 20/30 ảnh không có `car` nhìn thấy, và trong 14 box `car` có tọa độ thì 7 box có `vis < 0,20` (chỉ là mẩu gầm của xe con bị buýt chắn ngay phía sau) cộng ca quá nhỏ `9×4 px` (`#26`).
- **Tình huống còn thiếu:** Người đi bộ đa dạng (trẻ em, người mặc áo mưa/cầm ô, trang phục khác nhau) ở trạng thái **bị che một phần khi ló dần từ sau buýt** (`vis` 0,3–0,7); xe buýt đỗ hoặc chạy chếch làn tự nhiên; ô tô và xe hai bánh xuất hiện rõ quanh hai đầu buýt; cảnh mưa rơi nhìn thấy rõ và sương mù ngoài trời.
- **Đề xuất kịch bản cho lần chạy sau:** Giữ cấu hình camera S-01 làm mốc đối chứng, bổ sung **collision check** khi spawn để cấm buýt đâm cây/vỉa hè/tường/trụ hầm (đặc biệt tránh lỗi như `#02`, `#24`) và đổi góc yaw xe buýt sang đỗ sát lề hoặc chếch 15–45° thay vì 90°; random nhiều blueprint người đi bộ + vị trí ló dần từ sau mép buýt; tăng `rain` (60–80), `wetness`/`puddles`, `fog` (25–40) và thử thêm góc mặt trời ngoài −8°; tự động lọc các box quá nhỏ (<15–20 px) hoặc `vis < 0,10` (và kiểm tra tương phản tối như `#24`, `#27`) trước khi đưa vào huấn luyện.
- **Kiểm tra kỹ thuật nhãn:** Đã đối chiếu đủ 30 ảnh 960×540 với `labels_carla/objects.json` và mask: 76 box có tọa độ (30 `bus`, 32 `person`, 14 `car`) đều nằm trong khung ảnh và khớp mask; các đối tượng bị che hoàn toàn (`bbox_xywh: null`) không đưa vào thống kê box nhìn thấy.
