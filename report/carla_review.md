# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bầu trời chập tối đúng độ cao mặt trời −8°, mặt đường có vệt loáng nhẹ của đèn pha nhưng hoàn toàn không thấy hạt mưa rơi (mưa 42 quá yếu). Xe buýt Fuso Rosa (`bus #1`) nằm ngang chắn qua vạch đôi vàng cách xe khoảng 11 m, người đi bộ (`person #3`, mặc đồ bảo hộ vàng đất) đi sang trái trước thân xe buýt; tuy nhiên **bánh trước xe buýt bị lơ lửng khỏi mặt đường** rất giả, và cả đại lộ trống trơn không thấy xe con phía trước hay xe lưu thông nào (sai lệch với mật độ tối đa 40 xe, 20 người của S-01).
- Nhận xét nhãn: Mask và box của `person #3` (`42×128 px`, `vis=1.00`) ôm rất sát người; mask `bus #1` (`579×242 px`, `vis=0.99`) chuẩn theo pixel nhưng cạnh phải của bounding box bị kéo rộng thêm khoảng 20 px ra ngoài mũi xe do tính cả cần gương chiếu hậu vươn dài. Các đối tượng bị che hoàn toàn sau xe buýt (`car #2` và 10 xe/3 người khác có `visibility=0.0`) đã được gán `bbox_xywh: null` hợp lý, không thiếu nhãn vật thể nhìn thấy.
- Cần cải thiện kịch bản: Bật `ground snap` (hoặc chạy vài tick vật lý trước khi chụp) để bánh trước xe buýt chạm mặt đường; dịch vị trí spawn `car #2` sang làn bên trái hoặc trước mũi xe buýt để không bị xe buýt che 100%, đồng thời tăng `precipitation` từ `42` lên `70–80` và `wetness` lên `80` để thấy rõ mưa đêm.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh đường cạnh tường chắn xám bên phải và dải phân cách bê tông bên trái dưới ánh đèn đường chập tối, mặt đường dưới gầm xe buýt có bóng nước phản chiếu khá tốt nhưng vẫn không thấy hạt mưa. **Lỗi vật lý nghiêm trọng:** phần đuôi xe buýt đâm xuyên thẳng qua thân cây xanh trồng trên dải phân cách trái (thân cây xuyên qua gầm và tán lá chọc ra trước cửa kính xe buýt, lốp sau lún vào bó vỉa). Chỉ thấy `bus #1` và `person #3` đi sang phải gần bánh trước; toàn bộ 30 `car` và 10 `person` phụ đều khuất hoàn toàn (`vis=0.0`).
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) tách chuẩn phần tán cây và thân cây che phía trước cửa sổ xe, box `person #3` (`48×145 px`, `vis=1.00`) ôm sát. Tuy nhãn đúng về mặt hình chiếu 2D nhưng bản thân frame bị lỗi xuyên vật thể 3D (tree clipping) nên nên loại bỏ khỏi tập huấn luyện thay vì giữ lại.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (`collision check`) với tĩnh vật cây cối/bó vỉa khi spawn xe buýt, dịch tâm xe buýt sang phải 1,5–2 m để nằm trọn trong lòng đường nhựa, và spawn thêm 1–2 xe chạy trên làn lân cận trong tầm nhìn camera.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư lớn nhiều làn có đèn tín hiệu và cầu cạn phía xa, trời chập tối hơi mù nhẹ, góc trái có vài vệt mưa mờ nhưng mặt đường giữa ngã tư lại xám phẳng như đường khô. `bus #1` chắn ngang vạch đôi vàng (bánh trước hơi hẫng nhẹ so với mặt nhựa), `person #3` (vẫn cùng một model nhân vật mặc đồ vàng đất như hai ảnh trước) băng sang trái ở giữa thân xe. Giữa ngã tư rộng nhưng hoàn toàn vắng bóng ô tô con và người đi bộ khác (thiếu xe con phía trước theo S-01).
- Nhận xét nhãn: Cả hai nhãn `bus #1` (`569×240 px`, `vis=0.99`) và `person #3` (`40×120 px`, `vis=1.00`) đều bám sát phần nhìn thấy, không dư thừa ngoài phần cần gương phải của xe buýt, không có box nhiễu hay bỏ sót vật thể. Nên giữ lại nhưng cần lưu ý nhân vật người đi bộ đang bị trùng lặp ngoại hình.
- Cần cải thiện kịch bản: Đổi ngẫu nhiên blueprint người đi bộ (`walker.pedestrian.*`) sang trang phục tối màu hoặc cầm ô cho hợp trời mưa, tăng `precipitation_deposits` lên `70` để mặt ngã tư có vũng nước loáng đèn giao thông, và bắt buộc có 1–2 xe chờ đèn đỏ ở làn cắt ngang.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đạt sát kịch bản S-01 hơn nhờ có thêm một ô tô thể thao màu đỏ sẫm (`car #16`) bật đèn pha xuất hiện ở nhánh đường bên phải phía trước mũi xe buýt. Tuy nhiên bối cảnh tường chắn xám bên phải lặp lại đoạn đường của ảnh 02, đuôi xe buýt chồm lên dải phân cách trái bị thân cây tiền cảnh che khuất một phần, còn `person #3` đang bước lên bậc dải phân cách trước bánh sau; hiệu ứng mưa vẫn rất mờ nhạt.
- Nhận xét nhãn: Đủ và chính xác cho cả 3 đối tượng nhìn thấy: `bus #1` (`533×230 px`, `vis=0.93`, cạnh trái box cắt đúng mép thân cây che đuôi xe), `person #3` (`44×123 px`, `vis=1.00`) và `car #16` (`129×39 px`, `vis=1.00`). Cả 3 đối tượng đều rõ nét, diện tích lớn, rất tốt để giữ lại huấn luyện.
- Cần cải thiện kịch bản: Dịch xe buýt lùi khỏi dải phân cách trái khoảng 1 m để đuôi xe không leo lên vỉa phân cách, thêm một người đi bộ thứ hai đang ló nửa người ở đầu xe buýt để bổ sung ca che khuất một phần (`partial occlusion`), và tăng độ ướt/hạt mưa trước đèn pha của `car #16`.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cảnh đường cạnh quảng trường lát gạch đỏ có các chậu hoa tròn bên phải, trời tối có mù nhẹ. Xe buýt đặt gần camera hơn (khoảng 9–10 m), mũi xe sát sạt chậu hoa trên vỉa hè phải và bánh trước hơi hẫng; `person #3` đi sang phải ở giữa đường. Xe con phía sau xe buýt (`car #4`) bị thân xe buýt che gần kín, chỉ lọt ánh đèn hậu đỏ xuống mặt đường và một khe gầm cực mỏng dưới bụng xe buýt.
- Nhận xét nhãn: Nhãn `bus #1` (`713×316 px`, `vis=0.99`) và `person #3` (`46×156 px`, `vis=1.00`) chuẩn xác, **nhưng xuất hiện nhãn nhiễu `car #4` (`77×5 px`, chỉ 55 pixel nhìn thấy, `vis=0.012`)** nằm kẹt sát khe gầm xe buýt ngay cạnh đùi người đi bộ. Box `car #4` này quá mảnh và bị che tới 98,8% nên **bắt buộc phải lọc bỏ** khi huấn luyện để tránh gây nhiễu detector. Quầy sạp màu đỏ ở xa bên phải vỉa hè là tĩnh vật, không phải xe nên không gán nhãn là đúng.
- Cần cải thiện kịch bản: Bổ sung ngưỡng lọc tự động `min_visible >= 0.15` và `min_area_px2 >= 400` khi xuất nhãn mô phỏng; đặt `car #4` lệch ra phía trước hoặc bên trái đuôi xe buýt để lộ ít nhất 30–50% thân xe, và hạ xe buýt tiếp đất chuẩn xác.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Góc đường cạnh ngôi nhà mái đỏ có hàng rào tối màu bên phải và tường bê tông dài bên trái; bên trái mặt đường có vũng nước phản chiếu ánh đèn đường khá chân thực nhưng phần đường chính giữa lại khô ráo, không thấy mưa rơi. `bus #1` chắn ngang sát vỉa hè phải, `person #3` đi sang phải đổ bóng dài dưới đèn pha xe gắn camera; không có bất kỳ xe con hay người phụ nào xuất hiện (sai phần mật độ và xe con phía trước của S-01).
- Nhận xét nhãn: Box và mask của `bus #1` (`628×255 px`, `vis=0.98`) và `person #3` (`44×138 px`, `vis=1.00`) đều sạch, sát vật (phần bóng đổ đậm dưới chân người đi bộ không bị lem vào mask `person`), không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Trải đều tham số `precipitation_deposits` (`70–85`) trên toàn mặt đường thay vì chỉ đọng nước cục bộ ở rìa trái, đổi hướng/trang phục người đi bộ sang quần áo sẫm màu để tăng độ khó ban đêm, và thêm xe lưu thông ở nhánh giao lộ bên trái.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường đôi có dải phân cách rộng bên trái và tòa nhà cong màu gạch bên phải; có 1 xe sedan xanh đen (`car #12`) chạy ở làn bên kia dải phân cách và 1 xe con (`car #7`) đỗ khuất ngay sau lưng xe buýt làm hắt ánh đèn trắng/đỏ xuống gầm xe. Đuôi `bus #1` bị chồm lên dải phân cách trái trông thiếu tự nhiên; `person #3` đi sang phải ở giữa làn; trời tối nhưng mặt đường gần như khô và không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`554×228 px`, `vis=0.99`), `person #3` (`38×119 px`, `vis=1.00`) và `car #12` ở rìa trái ảnh (`207×71 px`, `vis=0.94`, cắt nhẹ ở biên `x=0`) đều có box/mask chuẩn, nên giữ. Riêng **`car #7` dưới gầm xe buýt (`82×18 px`, `vis=0.183`, 885 px)** chỉ lộ mép cản dưới và bánh xe xuyên qua gầm xe buýt — tuy `vis=0.18` ở mức giáp ranh nhưng đặc trưng hình ảnh chỉ là khe gầm hẹp, **nên lọc bỏ** (đặt ngưỡng `min_visible >= 0.20`) để tránh nhận diện nhầm gầm xe buýt thành ô tô con.
- Cần cải thiện kịch bản: Đẩy vị trí `car #7` lùi sang trái hoặc tiến lên quá mũi xe buýt để tạo ca che khuất cạnh bên tự nhiên thay vì che khuất chỉ hở gầm, căn lại vị trí xe buýt không trèo lên dải phân cách và tăng cường độ mưa (`precipitation = 75`).

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Sai bối cảnh nghiêm trọng so với kịch bản "đêm mưa":** cảnh chụp bên trong đường hầm lát gạch trắng có đèn trần sáng trưng nên hoàn toàn không thể có mưa rơi hay bầu trời đêm −8°, dù mặt đường hầm lại có vũng nước loáng phản chiếu vạch xanh của xe buýt. Phi thực tế hơn, chiếc xe buýt dài (`bus #1`) bị kẹt xoay ngang 90° chắn kín lòng hầm hẹp (đuôi chạm cột trụ nâu bên trái, đầu sát tường gạch phải — ngoài đời xe buýt không thể quay ngang như vậy trong hầm). `person #3` đi sang phải gần bánh sau; phía sau đuôi xe buýt có ánh đèn hậu đỏ của `car #2` bị che gần hết.
- Nhận xét nhãn: `bus #1` (`606×260 px`, `vis=0.99`) và `person #3` (`49×138 px`, `vis=1.00`) có mask/box sát vật; tuy nhiên **`car #2` (`38×9 px`, `vis=0.031`, chỉ 185 px)** dưới cản sau xe buýt chỉ là một vệt gầm/lốp siêu mảnh gần như không phân biệt được bằng mắt thường, **cần lọc bỏ**.
- Cần cải thiện kịch bản: Loại trừ các waypoint nằm trong hầm kín của bản đồ Town03 khi sinh kịch bản trời mưa ban đêm; nếu muốn test cảnh trong hầm thì đặt xe buýt đỗ dọc hoặc nghiêng nhẹ theo làn (`yaw ≈ 0°–20°`) thay vì ép xoay ngang 90°.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu vực giao lộ rộng cạnh tòa chung cư trắng gắn nhiều cục nóng điều hòa bên phải, trời tối chập tối, rìa trái đường có độ bóng ẩm nhẹ nhưng vẫn không thấy mưa rơi hay sương mù rõ rệt. `bus #1` nằm ngang với bánh trước đè sát mép vỉa hè phải, `person #3` đi bộ sang phải qua vạch trắng; hoàn toàn không có xe con phía trước hay phương tiện phụ nào trong khung hình (0/2 xe con trong `objects.json` hiển thị, `vis=0.0`).
- Nhận xét nhãn: Box và mask của `bus #1` (`614×275 px`, `vis=0.99`) và `person #3` (`43×133 px`, `vis=1.00`) rất sạch và khít vật; các chi tiết tòa nhà/cục nóng điều hòa nhìn xuyên qua cửa kính xe buýt được gom đúng vào vùng thân xe buýt trong bounding box 2D, không sót nhãn vật thể nào.
- Cần cải thiện kịch bản: Bổ sung ít nhất 1–2 ô tô con đang di chuyển ở làn rộng bên trái của giao lộ, thay người đi bộ bằng model trẻ em hoặc người chạy vội qua đường, và tăng `precipitation` lên `75` kèm đèn pha xe đối diện gây lóa mặt đường ướt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua khu dân cư thấp tầng có bãi cỏ bên phải, trời chập tối nhưng mặt đường khô khốc và **lộ rõ lỗi đồ họa nối mảng đa giác hình tam giác** ở góc dưới bên trái mặt nhựa. Bánh trước của `bus #1` leo hẳn lên bó vỉa/mép cỏ bên phải với đèn pha chiếu vào bãi cỏ trông phi lý; `person #3` đi sang trái trước bánh sau, đường vắng bóng xe cộ khác (`car #2` có `vis=0.0`).
- Nhận xét nhãn: Mask và box của `bus #1` (`604×255 px`, `vis=0.98`, phần lốp trước lún vào bó vỉa được cắt chuẩn theo biên nhìn thấy) và `person #3` (`45×129 px`, `vis=1.00`) đều chính xác, không có box thừa hay vật thể quá nhỏ.
- Cần cải thiện kịch bản: Chỉ cho phép spawn xe buýt tại đoạn đường thẳng đủ bề rộng ≥ 2 làn (tránh khúc cua hẹp làm đầu xe leo lên bãi cỏ), bật độ ướt mặt đường (`wetness = 85`, `precipitation_deposits = 75`) để che bớt vết ghép texture mặt nhựa của Town03 và phản ánh đúng trời mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố có tường gạch đỏ, hàng cây và cột đèn hai bên dưới trời chập tối nhưng không thấy hạt mưa, mặt đường tiền cảnh lại **bị lỗi đổ bóng dạng ô bàn cờ vuông** rất giả tạo. **Lỗi vật lý rõ rệt:** cả bánh sau và đặc biệt là hai bánh trước của `bus #1` đều lơ lửng cao khỏi mặt nhựa đường; `person #3` đi sang trái ở giữa xe. Cả cảnh chỉ có tổng cộng 3 actor trong dữ liệu (`car #2` bị che 100%), thiếu hoàn toàn lưu lượng giao thông nền.
- Nhận xét nhãn: Box và mask của `bus #1` (`544×239 px`, `vis=0.99`) cùng `person #3` (`38×115 px`, `vis=1.00`) sát vật (cạnh phải box xe buýt nới nhẹ theo gương chiếu hậu), không thiếu nhãn. Tuy nhiên do xe buýt bay lơ lửng tạo khoảng sáng dưới lốp xe không tự nhiên nên chất lượng thị giác của frame thấp.
- Cần cải thiện kịch bản: Hạ trục Z của xe buýt bám sát mặt phẳng đường nghiêng (`align with road normal & ground snap`), tăng số lượng xe lưu thông tự do quanh vị trí camera (bán kính 30 m có tối thiểu 2–4 xe) và tăng hiệu ứng mưa/vũng nước để xóa hiện tượng ô bàn cờ trên mặt đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đại lộ đô thị nhiều làn cạnh tòa chung cư màu kem có ban công và cửa cuốn bên phải; góc phải đã thấy lấm tấm vài vệt mưa mờ nhưng mặt đường vẫn khá khô, chưa ra chất "đêm mưa". `bus #1` đặt khá gần (~9 m), lốp trước hơi lún nhẹ xuống mặt nhựa; `person #3` đi sang trái ngay trước hốc bánh sau màu đen làm phần quần và giày tối màu hơi tiệp vào lốp xe (tạo ca tương phản thấp khá thực tế). Dù `objects.json` ghi nhận 22 ô tô và 13 người phụ, tất cả đều có `visibility=0.0` nên đường phố trông vắng tanh.
- Nhận xét nhãn: `bus #1` (`680×302 px`, `vis=0.98`) và `person #3` (`52×146 px`, `vis=1.00`) được tách mask cực kỳ sạch ở vùng chân người chồng lên lốp sau xe buýt, box sát vật, nên giữ lại để huấn luyện trường hợp người đi bộ trùng nền tối của bánh xe.
- Cần cải thiện kịch bản: Đổi cơ chế spawn 20 xe / 10 người từ rải ngẫu nhiên toàn bản đồ sang spawn tập trung trên đúng tuyến đại lộ trong FOV của camera, tăng `precipitation` lên `75` và `wetness` lên `85` để mặt đường phản chiếu ánh đèn chung cư và đèn đường.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Không khí mù sương quanh đèn đường và vệt chói đèn pha xe buýt chiếu lên tường chắn xám bên phải khá chân thực, phía xa bên trái đuôi xe buýt có một ô tô tối màu (`car #17`) bật đèn đang tiến tới. Tuy nhiên bối cảnh tường chắn lặp lại ảnh 02/04, và **`bus #1` bị lỗi bay lơ lửng cả thân xe cách mặt đường khoảng 20–30 cm** rất phi vật lý, đầu xe cắm sát tường chắn; `person #3` đi sang trái trước thân xe.
- Nhận xét nhãn: `bus #1` (`533×216 px`, `vis=0.99`) và `person #3` (`36×113 px`, `vis=1.00`) chuẩn xác. Với hai xe con bị che khuất: **`car #17` ló ra ở rìa trái đuôi xe buýt (`23×29 px`, `vis=0.265`, 410 px) thấy rõ đầu xe và đèn pha nên giữ lại** làm mẫu che khuất một phần rất tốt; ngược lại **`car #2` (`80×6 px`, `vis=0.028`, 144 px)** chỉ là khe mảnh dưới cản sau xe buýt **cần lọc bỏ**.
- Cần cải thiện kịch bản: Sửa lỗi tọa độ độ cao Z khiến xe buýt bị treo lơ lửng trên dốc đường, xoay nhẹ xe buýt chéo góc `45°–60°` thay vì đâm vuông góc vào tường chắn, và áp bộ lọc loại bỏ các nhãn có `visibility < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần như trùng hệt vị trí tường chắn xám và nhánh rẽ phải của ảnh 04 (`1ec8b76a.png`), cũng có chiếc coupe đỏ (`car #14`) ở bên phải phía trước mũi xe buýt (khá khớp yêu cầu S-01 về xe phụ). Điểm bất hợp lý là đuôi `bus #1` lại chồm qua dải phân cách trái, **bàn chân của `person #3` hơi lơ lửng cách mặt đường vài cm** (bóng đổ tách rời khỏi đế giày), và trời gần như không thấy mưa rơi.
- Nhận xét nhãn: Cả 3 đối tượng nhìn thấy gồm `bus #1` (`615×263 px`, `vis=0.99`), `person #3` (`48×140 px`, `vis=1.00`) và `car #14` (`181×59 px`, `vis=0.97`, chạm biên phải `x+w=960`) đều có box và mask bám sát phần hiển thị, không có nhãn rác dưới gầm xe, đủ tiêu chuẩn giữ lại.
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu lặp lại tại cùng một tọa độ tường chắn này để tăng đa dạng địa điểm trên Town03, ép chân pedestrian khớp mặt phẳng đường (`navmesh ground snap`), và tăng mưa/vũng nước phản chiếu đèn hậu đỏ của `car #14`.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lặp lại lần thứ 4 cùng đoạn hành lang tường chắn xám bên phải và dải phân cách bê tông bên trái; mặt đường có vệt ướt phản chiếu dưới gầm xe nhưng không thấy hạt mưa. **Lỗi xuyên địa hình:** bánh sau của `bus #1` bị lún/cắt phẳng đáy vào khối bê tông dải phân cách trái; `person #3` đi sang trái ngay sát trước bánh trước màu đen (quần sẫm tiệp vào lốp xe). Toàn bộ 31 ô tô và 11 người phụ trong `objects.json` đều có `visibility=0.0`, khung hình vắng xe con.
- Nhận xét nhãn: Mask của `bus #1` (`564×230 px`, `vis=0.98`) cắt đúng ranh giới nơi lốp sau chìm vào dải phân cách và tách bạch với `person #3` (`38×122 px`, `vis=1.00`); không thiếu nhãn nào nhưng dữ liệu bị trùng bối cảnh nặng với ảnh 02, 04, 13, 14.
- Cần cải thiện kịch bản: Giới hạn tối đa 1–2 frame cho mỗi đoạn đường trong lô 30 ảnh, dịch xe buýt sang phải khỏi dải phân cách bê tông để không lún bánh sau, và đổi vị trí người đi bộ sang ló ra từ phía sau mũi xe buýt (`visibility ≈ 0.4–0.6`).

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố nhỏ hai làn khu dân cư có ghế công viên, thùng rác và hàng cây bụi bên phải; có vài vệt mưa mờ góc trái và vũng loáng dưới gầm xe. Đây là một trong số rất ít ảnh **xuất hiện người đi bộ thứ hai (`person #7`, nữ mặc áo xanh không tay)** bên cạnh `person #3`, giúp tăng đa dạng nhân vật; tuy nhiên `person #7` lại đứng đơ tư thế chữ A trên vỉa hè phải phía trước mũi xe chứ không khuất sau xe buýt như kịch bản S-01 mô tả, và xe buýt dài chắn kín hết cả con phố hẹp, không có ô tô con nào hiển thị.
- Nhận xét nhãn: Đầy đủ, chính xác cho cả 3 đối tượng: `bus #1` (`629×271 px`, `vis=0.98`), `person #3` (`48×145 px`, `vis=1.00`) và `person #7` (`53×187 px`, `vis=1.00`); cả 3 đều rõ ràng, không bị nhiễu, nên giữ lại tất cả.
- Cần cải thiện kịch bản: Gán animation bước đi/che ô cho người đi bộ phụ (`person #7`) và đặt vị trí xuất phát từ phía sau đầu xe buýt bước xuống lòng đường để tạo tình huống khuất tầm nhìn nguy hiểm đúng tinh thần S-01, đồng thời thay trang phục mùa hè không tay bằng áo khoác/áo mưa phù hợp đêm mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đại lộ rộng nhiều làn có tường gạch đỏ bên phải và cầu thép đỏ phía xa bên trái; trời tối âm u, phần đường bên trái có độ bóng ướt nhưng giữa đường lại **lộ rõ các đường ranh giới ô vuông shading mặt nhựa** khá giả và không thấy mưa rơi. `bus #1` chắn ngang vạch đôi vàng, `person #3` đi sang trái sát phía sau bánh sau; cả frame chỉ có đúng 3 đối tượng trong metadata (`car #2` khuất hoàn toàn `vis=0.0`), đại lộ rộng nhưng trống rỗng phi thực tế.
- Nhận xét nhãn: `bus #1` (`656×298 px`, `vis=0.98`, box mở rộng sang phải một chút theo gương chiếu hậu) và `person #3` (`53×148 px`, `vis=1.00`) đều có box và mask sát vật, không sót hay thừa nhãn nào.
- Cần cải thiện kịch bản: Tăng mật độ phương tiện thực tế trên đại lộ 4 làn (thêm 3–5 ô tô ở cả chiều đi và chiều ngược lại với đèn pha bật sáng), tăng `precipitation` lên `75` và làm mịn vật liệu mặt đường ướt để triệt tiêu lỗi sọc ô vuông.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường khu dân cư có hàng rào gỗ trắng bên phải và dải phân cách cao bên trái; có ánh đèn đường phản chiếu xuống lòng đường ẩm và vài vệt mưa mảnh gần bánh sau xe buýt. `bus #1` đặt rất gần camera (~9 m) làm đuôi xe chồm qua dải phân cách trái còn đầu xe đè sát làn rẽ phải; `person #3` (vẫn model quần áo vàng đất quen thuộc) bước sang trái ở làn giữa; toàn bộ 15 xe con và 12 người phụ trong `objects.json` đều bị che hoặc nằm ngoài vùng nhìn thấy (`vis=0.0`).
- Nhận xét nhãn: Mask và box của `bus #1` (`726×292 px`, `vis=0.99`) và `person #3` (`52×163 px`, `vis=1.00`) đều chính xác, bao khít phần nhìn thấy, không có nhãn rác nhỏ.
- Cần cải thiện kịch bản: Lùi khoảng cách xe buýt về đúng `11–13 m` hoặc chọn mẫu xe buýt ngắn hơn / đặt chéo góc để đuôi xe không chồm lên dải phân cách, bổ sung một ô tô đỗ ven hàng rào trắng bên phải và thay đổi ngoại hình/độ tuổi người đi bộ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có đèn tín hiệu đỏ và dãy nhà gạch đỏ sáng đèn cửa sổ hai bên tạo bối cảnh phố đêm khá đẹp, góc phải dưới có vũng nước phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi trên không trung. `bus #1` đỗ ngang đè lên vạch dừng trắng giữa ngã tư, `person #3` bước sang trái ở giữa xe; dù ở ngã tư trung tâm nhưng không thấy bất kỳ ô tô nào dừng chờ đèn đỏ (chỉ thấy ánh đèn mờ hắt dưới gầm xe từ `car #2` bị che 100%).
- Nhận xét nhãn: `bus #1` (`582×237 px`, `vis=0.99`) và `person #3` (`27×126 px`, `vis=1.00`, tư thế khép chân nên box hẹp ôm rất khít thân người) đều chuẩn xác; `car #2` không lộ pixel nào nên `bbox_xywh: null` là đúng.
- Cần cải thiện kịch bản: Đặt 2–3 ô tô dừng chờ đèn đỏ ở làn đối diện và làn bên phải ngã tư để cảnh giao lộ chân thực hơn, tăng `precipitation` lên `70–80` để thấy vệt mưa dưới ánh đèn giao thông và đèn cửa hiệu.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường chạy dưới gầm cầu cạn khung thép vàng, bên phải có trụ bê tông tròn to sát nhà gạch. **Nhiều điểm phi thực tế:** đầu xe và gương phải của `bus #1` đâm sát vào trụ bê tông tròn bên phải, trong khi **bánh sau và đuôi xe lại bay lơ lửng trên không** cách mặt đường bên trái một khoảng rõ rệt; mặt nhựa lộ vết ghép ô vuông và không hề có mưa (do nằm dưới gầm cầu cạn). `person #3` đi sang trái gần bánh trước, không thấy xe con nào (`vis=0.0`).
- Nhận xét nhãn: Về mặt kỹ thuật 2D, box và mask của `bus #1` (`594×258 px`, `vis=0.99`) cùng `person #3` (`41×128 px`, `vis=1.00`) bám đúng biên vật thể nhìn thấy và không bỏ sót đối tượng nào; tuy nhiên lỗi bánh sau bay lơ lửng làm giảm tính chân thực của mẫu.
- Cần cải thiện kịch bản: Tránh spawn xe buýt xoay ngang ngay sát chân trụ cầu cạn, bật cân bằng tiếp đất 4 bánh theo độ nghiêng mặt đường, và đặt thêm người đi bộ lấp ló sau trụ bê tông cầu cạn để tận dụng bối cảnh che khuất tự nhiên dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ rộng phía trước cầu cạn thép vàng; điểm cộng lớn là **có chiếc ô tô con màu xanh đen (`car #4`) bật đèn pha sáng rõ đang ló nửa thân ra từ phía sau đuôi xe buýt**, tạo bố cục giao thông đa phương tiện sát với mục tiêu của kịch bản S-01 nhất từ đầu lô đến giờ. Tuy nhiên `bus #1` vẫn đỗ chắn ngang vạch đôi vàng (bánh trước hơi hẫng nhẹ), `person #3` vẫn là nhân vật đồ vàng đất đi sang phải gần bánh sau, và hạt mưa gần như không thấy.
- Nhận xét nhãn: `bus #1` (`687×271 px`, `vis=0.98`), `person #3` (`54×154 px`, `vis=1.00`) và xe bị che một phần `car #4` (`129×77 px`, `vis=0.58`) đều có box/mask rất chuẩn, rất đáng giữ lại. Ngược lại, **nhãn `car #2` (`6×2 px`, chỉ 9 pixel, `vis=0.001`, trên ảnh overlay ghi `vis=0.00`)** nằm kẹt sát mép lốp sau xe buýt là nhiễu vi mô hoàn toàn vô nghĩa, **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng quy tắc lọc cứng loại bỏ mọi annotation có `visible_pixels < 100` hoặc `visibility < 0.15` để xóa sạch các điểm nhiễu kiểu `car #2` (`6×2 px`), đồng thời tăng hiệu ứng mưa rơi trước chùm đèn pha của `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh chụp bên trong đường hầm cong (cùng hầm với ảnh 08), có trụ bê tông lớn ở tiền cảnh bên trái che khuất khoảng 14% phần đuôi của `bus #1`. Giống ảnh 08, cảnh trong hầm đèn huỳnh quang sáng rõ nên **sai hoàn toàn yêu cầu thời tiết "đêm mưa"** của S-01, mặt đường hầm khô ráo, và xe buýt dài nằm chắn ngang lòng hầm hẹp là phi thực tế; `person #3` đi sang phải trước bánh trước, không có xe con nào hiển thị.
- Nhận xét nhãn: Mask và box của `bus #1` (`552×249 px`, `vis=0.86`, cạnh trái box dừng chuẩn xác tại mép cột bê tông tiền cảnh) và `person #3` (`44×137 px`, `vis=1.00`) đều sát phần nhìn thấy, không thiếu nhãn; xét riêng bài toán nhận diện vật bị cột che khuất một phần thì nhãn này sạch và dùng được, nhưng không đại diện cho kịch bản mưa đêm.
- Cần cải thiện kịch bản: Tách riêng kịch bản "trong hầm thiếu sáng/cột che khuất" khỏi kịch bản S-01 "đêm mưa ngoài trời", xoay xe buýt theo hướng lưu thông của làn hầm thay vì chắn ngang 90°, và đặt người đi bộ ló ra từ sau mép cột bê tông bên trái.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường hai làn hẹp chạy dưới gầm cầu sắt vàng, bên trái có ghế gỗ và hàng cây bụi, bên phải là nhà gạch đỏ cửa kính; làn trái có vệt ướt phản chiếu ánh sáng khá rõ nhưng không có hạt mưa rơi dưới gầm cầu. Do đường hẹp nên `bus #1` chắn kín từ làn trái sang tận vỉa hè phải khiến **bánh trước bị lún chìm một phần vào nền bê tông vỉa hè**; `person #3` đi sang phải qua vạch đôi vàng, không có bất kỳ xe con hay người phụ nào (`objects.json` chỉ có 3 instance, `car #2` `vis=0.0`).
- Nhận xét nhãn: `bus #1` (`683×282 px`, `vis=0.98`, mask cắt sát mép dưới lốp trước nơi lún xuống vỉa hè) và `person #3` (`49×153 px`, `vis=1.00`) đều khít vật, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Với đường 2 làn hẹp dưới gầm cầu, đổi kịch bản sang xe buýt đỗ dọc sát lề phải (`yaw ≈ 0°`) để không leo lún lên vỉa hè, đồng thời cho người đi bộ bước ra từ phía trước mũi xe buýt đang đỗ và thêm 1 xe con đi chiều ngược lại ở làn trái.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Ảnh lỗi nặng nhất trong cả lô 30 ảnh:** chụp trong hầm nhiều cột trụ bê tông (không đúng bối cảnh đêm mưa ngoài trời), trong đó **thân xe buýt `bus #1` đâm xuyên thẳng qua chính giữa một cột trụ bê tông khổng lồ** (nửa đuôi xe thò ra bên trái cột và lơ lửng khỏi mặt đường, nửa đầu xe thò ra bên phải cột). `person #3` đi sang trái ngay phía trước mặt cột bê tông tối đen nên gần như chìm nghỉm vào nền tối, rất khó nhận ra bằng mắt thường; không có xe con nào hiển thị.
- Nhận xét nhãn: Dù `person #3` (`53×150 px`, `vis=1.00`) có mask chuẩn (là ca cực tối/tương phản thấp), nhưng **`bus #1` (`628×274 px`, `vis=0.66`) bị cột bê tông cắt rời mask thành 2 mảnh tách biệt trong khi gộp chung thành 1 bounding box lớn chứa nguyên cây cột bê tông ở giữa**. Do đây là lỗi xuyên thấu hình học 3D phi vật lý nghiêm trọng, **nên loại bỏ hoàn toàn ảnh này** khỏi tập dữ liệu thay vì đưa vào huấn luyện.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm hình học (`bounding box / mesh overlap check`) với kiến trúc tĩnh trước khi chấp nhận frame, loại bỏ khu vực hầm nhiều cột khỏi vùng spawn xe buýt ngang, và bổ sung nguồn sáng đèn pha hợp lý khi test người đi bộ trong hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: **Ảnh tiệm cận kịch bản S-01 tốt nhất về ánh sáng và bố cục:** giao lộ khu dân cư đêm tối có sương mù mờ, mặt đường nhựa đen ướt bóng, có vạch kẻ người đi bộ (`zebra crosswalk`) rõ ràng ở tiền cảnh, `bus #1` chắn phía sau vạch sang đường, `person #3` băng sang phải trước xe buýt (tương phản tối khá thực tế), và một ô tô con màu đỏ (`car #6`) bật đèn pha đang ló đầu ra từ phía sau mũi xe buýt. Điểm trừ nhỏ là hạt mưa trên không vẫn mờ và `car #2` vẫn kẹt kín sau lốp sau xe buýt.
- Nhận xét nhãn: `bus #1` (`547×248 px`, `vis=0.99`), `person #3` (`33×117 px`, `vis=1.00`) và xe bị che một phần `car #6` (`57×36 px`, `vis=0.46`) đều bám rất sát vật, rất có giá trị huấn luyện — nên giữ cả 3. Riêng **nhãn `car #2` (`3×3 px`, vỏn vẹn 7 pixel, `vis=0.002`)** dính ở mép trái lốp sau xe buýt là nhiễu cực nhỏ, **phải lọc bỏ**.
- Cần cải thiện kịch bản: Phát huy bố cục giao lộ có vạch sang đường + xe phụ ló đầu như ảnh này cho các frame khác, nhưng lọc tự động các box có diện tích `< 400 px²` hoặc `visibility < 0.15`, tăng nhẹ hạt mưa (`precipitation = 70`) và thêm biến thể người đi bộ bị xe buýt che một phần.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại vị trí dưới gầm cầu cạn khung thép vàng giống hệt ảnh 20 (`a126bc19.png`), mặt đường lộ rõ các mảng shading vuông vức và không có mưa dưới gầm cầu. **Lỗi bay lơ lửng rất nặng:** toàn bộ bánh sau và gầm sau của `bus #1` treo lơ lửng cách mặt đường khoảng 25–30 cm còn bánh trước leo sát vỉa hè phải; `person #3` đi sang trái ở giữa đường; tít phía xa cuối đại lộ bên trái có một chấm xe nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (`654×279 px`, `vis=0.99`) và `person #3` (`48×146 px`, `vis=1.00`) có box/mask khít vật. Đáng chú ý, **`car #4` ở điểm tụ phía xa (`9×4 px`, chỉ 27 pixel) tuy không bị vật gì che nên có `visibility=1.00`, nhưng kích thước quá bé (nhỏ hơn nhiều ngưỡng 20×20 px)** — đây là ví dụ điển hình chứng minh không thể chỉ lọc theo `visibility` mà **bắt buộc phải lọc cả theo diện tích tối thiểu (`min_area_px2`)**.
- Cần cải thiện kịch bản: Sửa lỗi độ cao Z khi spawn xe buýt dưới gầm cầu cạn, tránh lặp lại góc máy giống ảnh 20, cho `car #4` tiến lại gần trong khoảng `20–35 m` để có kích thước đủ lớn, và thêm điều kiện lọc `min_area_px2 >= 400` khi xuất nhãn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối dẫn hẹp xuống hầm/dốc có khối tường chắn màu nâu đen chiếm gần 40% bên trái khung hình và tường chắn bên phải hắt đèn pha xe buýt; mặt đường đen bóng ướt khá giống đêm mưa nhưng vẫn thiếu hạt mưa rơi. **Lỗi xuyên tường & tương phản cực thấp:** khoảng 20% phần đuôi `bus #1` (ngay chữ `"CARLA"`) bị đâm xuyên/cắt cụt bởi bức tường nâu bên trái, còn `person #3` đứng sát bánh sau tối đen trong vùng bóng tối của góc tường nên gần như tàng hình trên ảnh RGB thường.
- Nhận xét nhãn: Mask và box của `bus #1` (`492×243 px`, `vis=0.80`, cắt thẳng theo mép tường trái) và `person #3` (`29×131 px`, `vis=1.00`) được máy sinh chính xác tuyệt đối tới từng pixel dù mắt người rất khó nhìn thấy `person #3` (ưu điểm lớn của nhãn mô phỏng trong vùng tối, có thể giữ làm ca hard-example thiếu sáng, dù tư thế xe buýt đâm xuyên tường trái là lỗi cần tránh).
- Cần cải thiện kịch bản: Bật kiểm tra va chạm để đuôi xe buýt không xuyên vào tường chắn trái, dịch người đi bộ ra vùng rìa chùm sáng đèn pha khoảng 1–2 m để vừa khó vừa không tối mù bất hợp lý, và bổ sung 1 xe con đi từ dốc xuống.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại đoạn đại lộ cạnh tòa chung cư màu kem của ảnh 12 (`6274601d.png`); trời chập tối, mặt đường hơi bóng ẩm ở tiền cảnh nhưng không thấy mưa rơi. Bánh sau của `bus #1` hơi hẫng khỏi mặt đường trong khi lốp trước lại lún nhẹ xuống mặt nhựa; ngoài `person #3` đi sang phải sát bánh trước, **có thêm người đi bộ thứ hai (`person #29`, nam mặc áo sơ mi kẻ caro và quần jean)** đứng quay lưng trên vỉa hè sát mép phải ảnh; không có xe con nào hiển thị (dù `objects.json` có 23 `car` với `vis=0.0`).
- Nhận xét nhãn: Cả 3 đối tượng gồm `bus #1` (`670×274 px`, `vis=0.98`), `person #3` (`53×152 px`, `vis=1.00`) và `person #29` (`40×92 px`, `vis=1.00`) đều có bounding box và mask chính xác, kích thước rõ ràng, không thừa hay sót nhãn — nên giữ cả 3.
- Cần cải thiện kịch bản: Khắc phục lỗi nghiêng trục làm bánh sau hẫng / bánh trước lún của xe buýt, đưa các nhân vật đa dạng trang phục như `person #29` vào vai người băng qua đường hoặc ló ra từ sau xe buýt thay vì chỉ đứng quay mặt vào tường trên vỉa hè, và spawn thêm ô tô trên các làn trống bên trái.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu với dải phân cách bê tông bên trái và cột đèn/tín hiệu màu trắng bên phải; mặt đường xám lì, khô ráo và không thấy hạt mưa, khác xa yêu cầu "đêm mưa" của S-01. **Lỗi va chạm tĩnh vật:** mũi xe và cần gương chiếu hậu phải của `bus #1` va sát/vướng vào cây cột đèn màu trắng bên phải; `person #3` bước sang phải trước bánh sau với bóng đổ tròn ngay dưới chân, không thấy xe con nào (chỉ có vệt đèn đỏ mờ dưới đuôi xe từ `car #2` bị che 100%).
- Nhận xét nhãn: `person #3` (`40×131 px`, `vis=1.00`) có box và mask sát vật; với `bus #1` (`598×245 px`, `vis=0.98`), do phần mặt gương chiếu hậu phải thò ra phía bên phải cây cột trắng nên bounding box 2D buộc phải bao trùm ngang qua cả cây cột trắng làm vùng rìa phải của box chứa nhiều pixel cột đèn và nền. Không thiếu nhãn vật thể nào.
- Cần cải thiện kịch bản: Dịch vị trí xe buýt lùi sang trái hoặc tiến/lùi dọc trục đường 2 m để mũi và gương xe không va vào cột đèn tín hiệu, tăng `precipitation` lên `75` và `wetness` lên `85`, đồng thời đặt lại `car #2` ở làn bên trái để lộ diện trong khung hình.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: **Lặp lại lần thứ 6** đoạn đường có tường chắn xám cao bên phải và dải phân cách bê tông bên trái (cùng đoạn với ảnh 02, 04, 13, 14, 15); đèn pha xe buýt chiếu chói trắng lên tường chắn, bên trái có vài vệt mưa mảnh nhưng làn phải lại lộ đường ghép mảng tối sáng vuông góc trên mặt nhựa. `bus #1` chắn ngang đâm sát tường chắn phải, `person #3` đi sang phải gần bánh trước; phía sau đuôi xe buýt, `car #2` chỉ lộ hai mẩu đáy lốp đen rất nhỏ dưới gầm.
- Nhận xét nhãn: `bus #1` (`539×226 px`, `vis=0.98`) và `person #3` (`38×117 px`, `vis=1.00`) có mask/box khít vật. Riêng **`car #2` (`81×11 px`, 428 pixel, `vis=0.094`)** bị xe buýt che hơn 90%, chỉ thấy hai mẩu đáy bánh xe dưới cản sau — nếu giữ lại sẽ làm mô hình học nhầm phần bóng tối gầm xe thành `car`, do đó **nên lọc bỏ** (áp ngưỡng `min_visible >= 0.15–0.20`).
- Cần cải thiện kịch bản: Phân bố lại điểm chụp đều khắp các khu phố khác nhau của Town03 thay vì dồn 6/30 ảnh vào một đoạn tường chắn, tránh đặt đầu xe buýt dí sát tường gây cháy sáng cục bộ, và dịch `car #2` ra khỏi vùng khuất 90% phía sau đuôi xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Spawn cứng nhắc gây lỗi vật lý, xuyên thấu địa hình và che khuất sai ý đồ:** Xe buýt luôn bị ép đặt xoay ngang ~90° cách camera 10–12 m bất chấp địa hình thực tế, gây hàng loạt lỗi **bánh xe bay lơ lửng khỏi mặt đường** (ảnh 01, 05, 11, 13, 20, 26), **đâm xuyên cây xanh, cột trụ bê tông hầm, tường chắn hoặc cột đèn** (ảnh 02, 24, 27, 29), leo/lún bánh lên dải phân cách và vỉa hè (ảnh 04, 07, 10, 15, 23), hoặc chắn ngang phi lý trong hầm kín (ảnh 08, 22, 24). Ngoài ra, "xe con phía trước" (`car #2`) luôn bị đặt cứng ngay phía sau xe buýt nên bị che 100% ở 24/30 ảnh, và ở 6 ảnh còn lại chỉ lọt khe gầm/lốp siêu mảnh gây nhiễu nhãn (`vis = 0.001–0.094` như box `3×3 px` ở ảnh 25 hay `6×2 px` ở ảnh 21).
  2. **Đơn điệu nghiêm trọng về con người, lặp bối cảnh và thiếu mật độ giao thông:** Cả **30/30 ảnh** đều dùng duy nhất một model người đi bộ chính (`person #3` mặc đồ bảo hộ vàng đất) đi ngang hoàn toàn trước xe buýt (`visibility = 1.00`), chỉ có 2/30 ảnh có thêm 1 người phụ trên vỉa hè (ảnh 16, 28) và **không có ảnh nào có người khuất một phần sau xe buýt** như kịch bản S-01 yêu cầu. Dù thông số đặt tối đa 40 xe và 20 người, có tới **22/30 ảnh hoàn toàn không thấy xe lưu thông nào** quanh xe buýt; đồng thời nền cảnh bị lặp lại dày đặc tại cùng một đoạn tường chắn xám (6/30 ảnh: 02, 04, 13, 14, 15, 30) và dưới gầm cầu/trong hầm (6/30 ảnh: 08, 20, 22, 23, 24, 26).
  3. **Hiệu ứng thời tiết "đêm mưa" thể hiện rất yếu và lỗi bề mặt đường:** Mức mưa `42` hầu như không thấy hạt mưa rơi trên ảnh, nhiều frame mặt đường trông khô xám và lộ vệt ghép ô bàn cờ / đa giác của bản đồ Town03 (ảnh 10, 11, 17, 20, 26, 30), thiếu vũng nước lớn phản chiếu đèn xe và giọt nước bám kính chắn gió như dashcam thật; đặc biệt có 3 ảnh chụp trong hầm có mái che (ảnh 08, 22, 24) nên hoàn toàn mất yếu tố trời mưa đêm.
- Tình huống còn thiếu:
  - **Ca che khuất một phần (`partial occlusion`, `visibility ≈ 0.2–0.7`) đối với người đi bộ:** Khoảnh khắc nguy hiểm nhất khi người đi bộ (nhất là **trẻ em thấp bé**, người mặc đồ tối màu, người che ô/mặc áo mưa) mới bước ló đầu hoặc nửa thân người ra từ phía sau mũi hoặc đuôi xe buýt đang đỗ.
  - **Bố cục xe buýt và mật độ giao thông sát thực tế (đặc biệt bối cảnh Việt Nam):** Xe buýt đỗ dọc sát lề đón trả khách thay vì chỉ chắn vuông góc giữa đường; cảnh giờ cao điểm đông đúc có nhiều ô tô, xe buýt, người lái xe hai bánh cùng xuất hiện; đường ngõ/phố hẹp có nhiều xe đỗ hai bên che tầm nhìn.
  - **Điều kiện quang học và thời tiết khắc nghiệt đa dạng:** Mưa lớn ban đêm kèm lóa đèn pha ngược chiều và nhòe kính lái, sương mù dày đặc làm giảm tương phản ở xa, hoặc nắng gắt ngược sáng làm tối sẫm bóng người bước ra từ sau xe lớn.
- Đề xuất kịch bản cho lần chạy sau:
  - **Ràng buộc vật lý & đa dạng hóa bố cục xe:** Bật kiểm tra va chạm hình học (`mesh/bbox collision check`) với cây, tường, cột trụ trước khi lưu frame; loại bỏ các waypoint trong hầm kín khỏi kịch bản mưa; dùng `ground raycast` và chạy ổn định vật lý `1–2 giây` để 4 bánh xe tiếp đất chuẩn. Phân bổ góc đặt xe buýt thực tế hơn: `60%` đỗ song song sát lề phải (`yaw ≈ 0°–15°`) và `40%` rẽ/quay đầu chéo góc tại giao lộ rộng (`yaw ≈ 40°–80°`); đặt xe con phụ ở làn kế bên hoặc phía trước mũi/đuôi xe buýt để lộ diện `30%–100%`.
  - **Đa dạng hóa tác nhân & thu chuỗi chuyển động che khuất:** Random hóa toàn bộ `walker.pedestrian.*` (bao gồm model trẻ em, người lớn nhiều màu trang phục tối/sáng, đi lẻ và đi theo nhóm 2–3 người) và chụp chuỗi liên tiếp từ lúc người đi bộ bắt đầu ló ra sau mép xe buýt (`visibility` tăng từ `0.25` lên `1.0`). Spawn phương tiện phụ tập trung trong bán kính `15–50 m` nằm trong FOV camera thay vì rải ngẫu nhiên toàn bản đồ, đồng thời giới hạn tối đa 1 frame cho mỗi vị trí địa lý để tránh lặp nền.
  - **Tăng cường tham số thời tiết & hậu xử lý lọc nhãn:** Nâng `precipitation` lên `70–85`, `precipitation_deposits` lên `70–85`, `wetness` lên `80–95`, đa dạng `fog_density` (`15–50`), bật đèn pha các xe phụ để tạo phản xạ lóa trên mặt nhựa ướt. Ở khâu xuất nhãn tự động, áp bộ lọc loại bỏ các box nhiễu bị che gần kín hoặc quá xa có `visibility < 0.15` hoặc diện tích `bbox < 400 px²` (trên độ phân giải `960×540`), và cân nhắc gán thuộc tính `occluded` rõ ràng cho các đối tượng có `0.15 <= visibility < 0.75`.
