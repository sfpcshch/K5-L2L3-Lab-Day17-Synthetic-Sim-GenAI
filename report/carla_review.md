# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh phố rộng nhiều làn xe gần tòa nhà gạch đỏ bên trái; ánh sáng chập tối/đêm có đèn đường chiếu sáng mặt đường ẩm phản chiếu nhẹ (`lum=95.5`), nhưng **không thấy hạt mưa hay sương mù rõ** so với S-01 (mưa 42, sương 12). Xe buýt trắng-xanh Mitsubishi Fuso Rosa chắn ngang 60,3% chiều ngang ảnh ở làn trước mặt, thân xe hơi sáng gắt do đèn pha xe ego chiếu trực diện. Người đi bộ mặc áo khoác be đứng hoàn toàn ở phía trước thân xe buýt, quay nghiêng sang trái; không có xe con hay người khuất sau xe buýt lọt vào khung hình dù `objects.json` ghi nhận 14 actor bị che khuất hoàn toàn (`11 car`, `3 person`).
- Nhận xét nhãn: `bus #1` (`579×242`, `vis=0.986`) và `person #3` (`42×128`, `vis=1.0`) có mask và box ôm sát đối tượng, đúng lớp; 14 actor phía sau có `bbox_xywh=null` (`vis=0.0`) nên không vẽ nhãn sai. Toàn khung hình chỉ còn 2 box hiển thị, thiếu hẳn ca che khuất bán phần để học.
- Cần cải thiện kịch bản: Dịch `person #3` hoặc thêm 1 người đi bộ thứ hai xuất phát từ phía sau đầu/đuôi xe buýt (đạt `visibility` khoảng 0,30–0,70), xoay góc đặt xe buýt lệch ~15°–30° thay vì nằm vuông góc 90° chắn hết nền sau, đồng thời tăng `precipitation_deposits` và hiệu ứng hạt mưa trước đèn pha.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hai làn kẹp sát bức tường chắn bê tông cao bên phải và vỉa hè cây xanh bên trái; mặt đường có vệt ướt phản chiếu đèn đường rõ hơn, nhưng vẫn thiếu hạt mưa rơi và sương mù như S-01. **Lỗi vật lý nghiêm trọng**: một cây xanh trên vỉa hè bên trái xuyên thẳng vào phần đuôi trên của xe buýt (`bus #1` chiếm 68,6% bề ngang ảnh, đầu xe sát bức tường phải). Người đi bộ mặc áo be đi sát đầu xe buýt về phía phải, hoàn toàn lộ thiên; có tới 39 actor (`29 car`, `10 person`) bị thân xe buýt che mất 100%.
- Nhận xét nhãn: `bus #1` (`659×271`, `vis=0.938`) bị tán lá cây cắt xuyên qua vùng mask nhưng bbox tổng vẫn chuẩn; `person #3` (`48×145`, `vis=1.0`) ôm sát người. Không sót vật thể hiển thị nào, nhưng giá trị huấn luyện giảm vì cảnh xe buýt xuyên cây là phi thực tế.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision check) khi spawn xe buýt và dời vị trí đặt xe ra khỏi lề có cây/tường chắn sát; giảm bề ngang chiếm chỗ của xe buýt bằng cách tăng khoảng cách từ 10–12 m lên 14–18 m hoặc đặt đỗ dọc lề đường để không che hết 39 actor phía sau.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư đô thị rộng có trụ đèn tín hiệu đỏ phía xa và cầu vượt khung thép bên phải, ánh sáng dịu (`lum=97.6`), mặt đường bóng nhẹ nhưng thiếu mưa rơi và lớp sương mù 12 theo S-01. Xe buýt Fuso Rosa chắn ngang 59,3% chiều ngang khung hình ngay giữa giao lộ; cùng một nhân vật áo be đứng hơi mờ/hòa màu ở giữa thân xe buýt, quay mặt sang phải, không bị che khuất. Không thấy xe con nào lộ diện (5 xe phía sau bị che hoàn toàn).
- Nhận xét nhãn: `bus #1` (`569×240`, `vis=0.987`) và `person #3` (`40×120`, `vis=0.999`) chính xác, mask tách sạch chân và đầu người trên nền thân xe. Tỉ lệ nhiễu nhãn thấp nhưng mật độ hiển thị quá thưa (chỉ 2 object) so với ngân sách 40 xe / 20 người.
- Cần cải thiện kịch bản: Bổ sung xe con đang dừng chờ đèn đỏ ở làn đối diện/làn bên phải nằm ngoài vùng che của xe buýt, thay đổi ngoại hình/trang phục người đi bộ (áo tối màu, áo mưa) và bật đèn sương mù + hạt mưa rơi để khớp thông số S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường hai chiều ánh sáng tối hơn (`lum=71.6`), có tường đá bên phải và tòa nhà cao tầng phía sau, không thấy mưa hay sương mù rõ rệt. Xe buýt (55,5% bề ngang) đỗ lệch trái sát gốc cây vỉa hè; `person #3` đứng bên trái sát đuôi xe buýt, hơi bị thân cây bên trái khung hình làm tối nền nhưng vẫn lộ 100%. Điểm tích cực là có thêm một xe con tối màu (`car #16`) xuất hiện ở làn bên phải phía trước đầu xe buýt; tuy nhiên vẫn còn 34 actor bị che khuất hoàn toàn sau xe buýt.
- Nhận xét nhãn: `bus #1` (`533×230`, `vis=0.926`, giảm nhẹ do tán lá cây phía trên che một góc), `person #3` (`44×123`, `vis=1.0`) và `car #16` (`129×39`, `vis=1.0`) đều có box và mask cực kỳ sát, đúng lớp. Đây là một trong số ít frame có cả 3 lớp (`bus`, `person`, `car`) hiển thị sạch sẽ.
- Cần cải thiện kịch bản: Đưa `person #3` di chuyển từ sau đuôi hoặc đầu xe buýt ló ra một nửa thay vì đứng hẳn phía trước; giảm độ tối quá mức của góc cây bên trái bằng ánh sáng đèn đường hợp lý và bật hiệu ứng mưa S-01.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu quảng trường/bùng binh có bồn hoa và nhà phố phía sau, thiếu mưa rơi và sương mù S-01. Xe buýt đặt rất gần và lệch trái nên chiếm tới **74,3% chiều ngang ảnh**; góc cản trước bên phải của xe buýt chạm/cấn sát vào bồn hoa trên vỉa hè. `person #3` đứng ở nửa phải phía trước xe buýt, hoàn toàn không bị che; ngoài ra phía xa bên phải có một bốt điện thoại đỏ nhưng dưới gầm xe buýt lại lấp ló gầm/lốp một xe con khác.
- Nhận xét nhãn: `bus #1` (`713×316`, `vis=0.987`) và `person #3` (`46×156`, `vis=0.999`) chuẩn xác. **Vấn đề nhãn rõ rệt** ở `car #4`: box kích thước `77×5 px` tại `[444, 295]` chỉ có `55 pixel` và `visibility=0.012` (một dải mảnh dưới gầm xe buýt, mắt thường hầu như không nhận ra là ô tô). Nên **lọc bỏ** `car #4` khi huấn luyện detector 2D để tránh học nhiễu vệt gầm xe.
- Cần cải thiện kịch bản: Lùi khoảng cách xe buýt xa hơn camera (12–15 m) để không choán 74% khung hình và tránh đụng bồn hoa lề đường; áp dụng ngưỡng lọc post-process `visibility >= 0.10` và `min_side >= 12 px` cho nhãn tự động.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường phố hai chiều buổi tối/chập tối có cột đèn chiếu sáng bên trái và dãy nhà mái ngói thấp bên phải (`lum=73.1`), mặt đường hơi ướt nhưng không thấy hạt mưa hay sương mù S-01. Xe buýt Fuso Rosa (65,4% chiều ngang) nằm ngang kín hai làn; cùng mẫu người đi bộ áo be đứng gần đầu xe phía trước, không che khuất. 10 actor (`8 car`, `2 person`) bị che khuất hoàn toàn sau thân xe.
- Nhận xét nhãn: `bus #1` (`628×255`, `vis=0.985`) và `person #3` (`44×138`, `vis=1.0`) khớp hoàn toàn với mask, không bị nhãn rác hay box quá nhỏ; tuy nhiên thiếu hoàn toàn lớp `car` và thiếu tình huống che khuất bán phần của người đi bộ.
- Cần cải thiện kịch bản: Thu nhỏ góc chắn của xe buýt (cho xe buýt chếch góc hoặc đỗ sát lề phải) để lộ dòng xe tự do ở làn bên trái, bổ sung thêm người đi bộ thứ hai đang bước từ sau đầu xe buýt ra.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Khung cảnh khá gần với khu vực frame 01 (cùng tòa nhà gạch đỏ bên phải, đường rộng nhiều làn, đèn phanh đỏ hắt dưới gầm xe buýt). Đã thấy độ bóng mặt đường khá tốt nhưng vẫn thiếu hạt mưa rơi và sương mù S-01. Có tới 2 xe con lộ diện: một sedan tối màu (`car #12`) đang tiến từ mép trái và một xe con bị che dưới gầm xe buýt (`car #7`); người đi bộ vẫn mặc bộ đồ be quen thuộc đứng ngay trước phần giữa xe buýt.
- Nhận xét nhãn: `bus #1` (`554×228`, `vis=0.986`), `person #3` (`38×119`, `vis=1.0`) và `car #12` (`207×71`, `vis=0.935`, cắt một phần ở mép trái ảnh) đều rất chuẩn. Riêng `car #7` (`82×18 px`, `vis=0.183`, `885 px`) chỉ lộ phần bánh và gầm dưới gầm xe buýt: nên **cân nhắc lọc bỏ hoặc gắn cờ occluded nặng** vì chiều cao chỉ 18 px và không thấy thân xe đặc trưng.
- Cần cải thiện kịch bản: Cho `car #12` chạy lệch pha thời gian để không lặp bố cục y hệt nhiều frame khác ở Town03; dịch chuyển xe buýt tiến hoặc lùi nửa thân xe để `car #7` và một người đi bộ phụ lộ khoảng 40–60% diện tích thay vì chỉ hở bánh xe dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Sai lệch bối cảnh thời tiết S-01**: ảnh chụp bên trong đường hầm tường gạch men trắng có dãy đèn trần chiếu sáng rực rỡ (`lum=101.7`), hoàn toàn không có mưa, mây hay sương mù tác động lên khung cảnh dù S-01 đặt mưa 42, mây 66, sương 12 và mặt trời −8°. Xe buýt quay ngang chiếm 63,1% bề ngang lòng hầm gần trụ bê tông trái; người đi bộ áo be đứng ở phần đuôi trái phía trước xe buýt, phản chiếu sàn hầm bóng loáng.
- Nhận xét nhãn: `bus #1` (`606×260`, `vis=0.986`) và `person #3` (`49×138`, `vis=1.0`) sát mask. Tuy nhiên `car #2` (`38×9 px`, `vis=0.031`, `185 px`) chỉ là một vệt mảnh 9 px ngay sát chân người đi bộ dưới đuôi xe buýt — rất dễ gây lỗi cho detector nên **phải lọc bỏ**.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn kịch bản người băng ngang trước xe buýt nằm trong đường hầm/gầm cầu kín (vì triệt tiêu điều kiện thời tiết S-01 và phi thực tế khi người đi bộ băng ngang trong hầm ô tô); lọc mọi box có `vis < 0.15` hoặc `h < 15 px`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố hai bên là khối nhà trắng hiện đại nhiều cửa sổ và điều hòa gắn tường (`lum=102.7`, khá sáng so với mốc chập tối `sun −8°`), mặt đường khô ráo hơn, thiếu hạt mưa và sương mù. Xe buýt Fuso Rosa (64,0% bề ngang) chắn trước mặt, phản chiếu mảng nhà trắng lên kính cửa sổ tạo cảm giác hơi giả. Người đi bộ áo be đứng gần đầu xe phía trước, không có xe con nào hiển thị (6 actor phía sau bị che).
- Nhận xét nhãn: `bus #1` (`614×275`, `vis=0.988`) và `person #3` (`43×133`, `vis=1.0`) được gán nhãn chặt chẽ, đúng lớp. Không có box quá nhỏ hay lỗi thiếu nhãn, nhưng độ đa dạng đối tượng rất thấp.
- Cần cải thiện kịch bản: Giảm độ sáng đèn đường/phơi sáng để đúng bầu không khí chập tối −8°, tăng tham số mưa/vũng nước (`wetness`, `precipitation`), bổ sung phương tiện ở làn bên và thay đổi blueprint người đi bộ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc đường cong ngoại ô tối hơn (`lum=69.7`) với ngôi nhà mái dốc và hàng cây tối bên phải; vạch kẻ đường cong rõ nhưng mặt đường ít phản chiếu mưa, thiếu hạt mưa và sương mù. Xe buýt (62,9% chiều ngang) nằm ngang trên đoạn đường cong, góc hơi xa lề hơn một chút nhưng vẫn chắn hết tầm nhìn phía sau. Người đi bộ áo be đứng phía trước nửa trái thân xe, tương phản khá thấp ở phần quần tối.
- Nhận xét nhãn: `bus #1` (`604×255`, `vis=0.98`) và `person #3` (`45×129`, `vis=1.0`) ôm khít biên ảnh. Không có đối tượng thừa hay nhãn quá nhỏ (chỉ 3 actor bị che khuất hoàn toàn phía sau).
- Cần cải thiện kịch bản: Giữ mức ánh sáng tối tự nhiên như frame này vì hợp `sun −8°`, nhưng cần bật hiệu ứng mưa/sương rõ ràng hơn, đổi mẫu người đi bộ sang quần áo khác và đặt thêm 1–2 xe chạy hướng ngược lại trên đoạn đường cong.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố buổi tối với hàng rào gạch bên phải và cây lá vàng/nâu mùa thu bên vỉa hè, cột đèn bật sáng (`lum=87.5`), vỉa hè ẩm bóng nhẹ nhưng không thấy mưa rơi hay sương mù. Xe buýt chiếm 56,7% bề ngang nằm ngang chặn đường; cùng người đi bộ áo be quen thuộc bước ngang phía trước nửa phải thân xe. Chỉ có 1 xe bị che khuất sau xe buýt (mật độ quá vắng so với 40 xe / 20 người của S-01).
- Nhận xét nhãn: `bus #1` (`544×239`, `vis=0.989`) và `person #3` (`38×115`, `vis=1.0`) chuẩn xác, không bị sót hay nhiễu box. Tuy nhiên cảnh quá đơn giản (chỉ 2 object, không có xe con, không có che khuất).
- Cần cải thiện kịch bản: Tăng tỷ lệ xe con và người đi bộ spawn gần camera ego (trong bán kính 40 m thay vì rải đều toàn bản đồ Town03), cho người đi bộ phụ xuất hiện ở mép đầu hoặc đuôi xe buýt để tạo ca che khuất bán phần.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố cao tầng với dãy gara cửa cuốn bên phải và ánh sáng đèn đường khá gắt chiếu lên hông xe buýt (`lum=102.7`, trắng sáng gắt ở nóc xe). Không thấy hạt mưa hay sương mù rõ rệt. Xe buýt đặt khá gần camera nên choán **70,8% bề ngang**, che hoàn toàn 34 actor (`21 car`, `13 person`) phía sau; người đi bộ áo be đứng gần bánh sau ở phía trước thân xe.
- Nhận xét nhãn: `bus #1` (`680×302`, `vis=0.978`) và `person #3` (`52×146`, `vis=1.0`) có box và mask cực kỳ chính xác. Dù có tới 34 actor ở gần hiện trường, toàn bộ đều bị bức tường xe buýt che mất (`vis=0.0`), làm lãng phí mật độ cảnh đã sinh.
- Cần cải thiện kịch bản: Giảm kích thước chiếm chỗ của xe buýt (lùi khoảng cách hoặc xoay góc 30°–45°) để một phần trong số 34 actor phía sau lộ diện ở trạng thái bán che khuất (`vis` 0,2–0,7), đồng thời giảm cường độ đèn pha ego để tránh cháy sáng thân xe trắng.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường phố tối (`lum=74.3`) có tường đá bên phải phản chiếu quầng đèn pha rất mạnh của xe buýt lên mảng tường. Mặt đường ướt nhẹ, không có hạt mưa rơi. Xe buýt (55,5% chiều ngang) nằm ngang ở giữa đường; người đi bộ áo be đứng phía trước nửa phải xe. Phía rìa trái ngay sau đuôi xe buýt có một xe con phía xa ló đèn pha (`car #17`), và dưới gầm đuôi xe buýt lấp ló một phần bánh của xe khác (`car #2`).
- Nhận xét nhãn: `bus #1` (`533×216`, `vis=0.989`) và `person #3` (`36×113`, `vis=1.0`) chuẩn. `car #17` (`23×29 px`, `vis=0.265`, `410 px`) ló khoảng 1/4 đầu xe ngay mép đuôi xe buýt — **nên giữ** vì là ca `car` bị che khuất có ích và đủ lớn (>20×20 px). Ngược lại, `car #2` (`80×6 px`, `vis=0.028`, `144 px`) chỉ là vệt mảnh 6 px dưới gầm xe buýt nên **cần lọc bỏ**.
- Cần cải thiện kịch bản: Đặt lọc `visibility >= 0.10` và `height >= 15 px` để tự động loại `car #2`; bổ sung thêm người đi bộ đang băng qua ở vùng sau đuôi xe buýt (gần vị trí `car #17`) để đúng kịch bản S-01 có người khuất sau xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh rất giống `1ec8b76a.png` (cùng đoạn đường tường đá bên phải và tòa nhà tối phía sau, chỉ khác góc xoay camera nhẹ sang phải và bỏ tán cây bên trái). Ánh sáng tối vừa phải (`lum=74.1`), mặt đường hơi ướt nhưng thiếu hạt mưa và sương mù. Có xe buýt (64,1% bề ngang), người đi bộ áo be ở nửa trái trước xe, và xe con thể thao đỏ (`car #14`) lộ rõ ở làn phải phía trước đầu xe buýt; 30 actor khác bị che hoàn toàn.
- Nhận xét nhãn: `bus #1` (`615×263`, `vis=0.987`), `person #3` (`48×140`, `vis=1.0`) và `car #14` (`181×59`, `vis=0.968`) đều có mask và bbox chính xác, rõ nét, không có nhãn rác. Tuy nhiên, đây là cặp cảnh lặp gần như trùng khu vực với frame 04.
- Cần cải thiện kịch bản: Tránh lấy nhiều frame ở cùng một vị trí tường đá lặp lại trên Town03; dịch `person #3` sang vị trí bị che một phần bởi đầu xe buýt hoặc `car #14`, và tăng lượng hạt mưa trên khung hình.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lặp lại đúng đoạn đường kẹp tường chắn bê tông bên phải giống frame 02 (`097fbf54.png`) nhưng lùi xa hơn một chút nên không bị cây đâm xuyên xe buýt. Đèn đường tạo vệt sáng trên mặt đường ướt khá tốt (`lum=87.8`), nhưng vẫn thiếu hạt mưa và sương mù. Xe buýt (58,8% bề ngang) chắn ngang trước mặt; `person #3` đứng ngay trước mũi xe buýt, quay mặt về phía trước. Có tới **41 actor** (`30 car`, `11 person`) bị che khuất hoàn toàn phía sau.
- Nhận xét nhãn: `bus #1` (`564×230`, `vis=0.981`) và `person #3` (`38×122`, `vis=0.999`) gán nhãn sạch, ôm sát cơ thể. Nhược điểm lớn là toàn bộ 41 actor còn lại đều `vis=0.0` (không đóng góp bất kỳ mẫu che khuất nào).
- Cần cải thiện kịch bản: Đổi map hoặc tọa độ spawn để không lặp lại đoạn tường chắn cụt này; cho xe buýt đỗ chéo góc và mở khe hở ở đầu/đuôi xe để vài xe con và người đi bộ phía sau lộ ra bán phần (`vis` 0,25–0,75).

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố tối vừa (`lum=96.1`) có ghế đá công viên và thùng rác trên vỉa hè bên phải, thiếu mưa rơi và sương mù. Xe buýt (65,5% chiều ngang) chắn ngang trước mặt; `person #3` (áo be) đứng trước phần đầu xe buýt. Điểm khác biệt đáng chú ý là **có người đi bộ thứ hai (`person #7`)** mặc áo xanh lá sát nách đứng trên vỉa hè bên phải, nhưng người này đứng hoàn toàn tách biệt ngoài lề đường (không hề bị che khuất sau xe buýt như mô tả S-01).
- Nhận xét nhãn: `bus #1` (`629×271`, `vis=0.978`), `person #3` (`48×145`, `vis=0.999`) và `person #7` (`53×187`, `vis=1.0`) đều có box và mask cực chuẩn, đặc biệt đã có đa dạng nhân vật hơn ở `person #7`. Dù vậy cả hai người đều `vis ≈ 1.0`.
- Cần cải thiện kịch bản: Cho `person #7` hoặc `person #3` di chuyển từ phía sau mũi xe buýt bước ra lòng đường để tạo ca che khuất bán phần thực thụ thay vì đứng yên trên vỉa hè; giữ sự đa dạng về trang phục/dáng người như `person #7` cho toàn bộ lô.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố tối hơn (`lum=88.2`) với tường gạch và hàng cây tối bên phải, phía xa bên trái lờ mờ khung cầu sắt. Mặt đường có độ bóng nhẹ nhưng vẫn thiếu hạt mưa và sương mù S-01. Xe buýt (68,3% chiều ngang) nằm rất gần và chiếm phần lớn khung hình; người đi bộ áo be đứng gần phần đuôi phía trước thân xe. Chỉ có 1 xe bị che khuất sau xe buýt, cảnh rất vắng.
- Nhận xét nhãn: `bus #1` (`656×298`, `vis=0.984`) và `person #3` (`53×148`, `vis=1.0`) đúng lớp, sát mask, không có nhiễu nhãn. Tương tự đa số frame, thiếu hoàn toàn lớp `car` hiển thị và thiếu người khuất sau xe buýt.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy xung quanh camera ego, giữ xe buýt cách 12–16 m thay vì quá gần, và thay đổi nhân vật chính sang trang phục đa dạng (trẻ em, người mặc áo mưa, cầm ô).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố có hàng rào gỗ trắng và hàng cây xanh hai bên vỉa hè, đèn đường chiếu sáng rõ (`lum=96.9`), không thấy hạt mưa rơi hay sương mù. Xe buýt chiếm tới **75,6% chiều ngang ảnh** (rộng nhất trong 30 ảnh!), gần như dựng thành một bức tường trắng che kín toàn bộ 26 actor (`14 car`, `12 person`) phía sau. Người đi bộ áo be đi ngang ở phần trước bên phải, hoàn toàn lộ thiên.
- Nhận xét nhãn: `bus #1` (`726×292`, `vis=0.986`) và `person #3` (`52×163`, `vis=1.0`) có mask và box ôm sát, nhưng giá trị thông tin của frame thấp vì xe buýt quá to che sạch bối cảnh và không tạo ra tương tác đa đối tượng.
- Cần cải thiện kịch bản: Đặt giới hạn tỷ lệ chiều ngang tối đa của xe buýt (ví dụ 35%–55% bề ngang ảnh) bằng cách lùi camera/xe buýt ra 13–18 m và đặt góc chéo; đưa người đi bộ ra sau mép đầu xe để sinh nhãn che khuất bán phần.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đô thị buổi tối (`lum=72.7`) với dãy nhà gạch cổ bên phải và đèn giao thông đỏ phía xa (gần giống khu vực ngã tư ở `1351ff43.png`). Thấy ánh phản chiếu nhẹ trên nhựa đường nhưng không thấy mưa rơi hay sương mù. Xe buýt (60,6% bề ngang) chắn ngang ngã tư; người đi bộ áo be đứng thẳng người ở chính giữa phía trước thân xe, không bị che khuất; 4 xe bị che hoàn toàn.
- Nhận xét nhãn: `bus #1` (`582×237`, `vis=0.988`) và `person #3` (`27×126`, `vis=1.0` — box hẹp hơn do người đứng xoay ngang thân) chính xác và sạch sẽ. Không có nhãn rác hay thiếu sót, nhưng cấu trúc cảnh trùng lặp gần như hoàn toàn với các frame ngã tư khác.
- Cần cải thiện kịch bản: Cho các phương tiện từ nhánh ngã tư trái/phải tiến vào khung hình (không bị che bởi xe buýt), thêm vạch người đi bộ rõ nét và tạo mưa đêm nặng hạt kèm nhòe đèn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường đi qua gầm cầu vượt khung thép giàn lớn (rất giống đoạn cầu vượt ở `d5f2d73a.png`), ánh sáng vàng-xanh khá rõ (`lum=90.9`), mặt đường có vệt sáng ẩm nhưng không thấy hạt mưa. Xe buýt (61,9% chiều ngang) nằm ngang sát một trụ cầu bê tông bên phải; đầu xe buýt sát trụ cầu, `person #3` (áo be) đứng ngay phía trước khu vực bánh trước xe buýt. 14 actor bị che khuất hoàn toàn sau xe buýt.
- Nhận xét nhãn: `bus #1` (`594×258`, `vis=0.986`) và `person #3` (`41×128`, `vis=1.0`) được khoanh sát, đúng lớp. Cần lưu ý mép đầu xe buýt gần sát trụ cầu nhưng chưa bị cắt mask như một số frame hầm khác.
- Cần cải thiện kịch bản: Khi đặt cảnh dưới cầu vượt, cho người đi bộ xuất hiện từ phía sau trụ cầu hoặc phía sau đuôi xe buýt để tạo che khuất tự nhiên; thay đổi kiểu dáng xe buýt/xe khách và trang phục người đi bộ để tránh lặp y hệt các frame khác.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Khung cảnh ngã tư gần cầu sắt giống frame 03 và frame 19 (`lum=94.6`), vẫn thiếu hạt mưa rơi và sương mù S-01. Xe buýt rất lớn (71,6% chiều ngang) nằm chắn phía trước; `person #3` đứng ở bên trái phía trước thân xe. Điểm đáng chú ý là có một sedan tối màu (`car #4`) lộ ra ở phía sau đuôi xe buýt bên trái (bị đuôi xe buýt che một phần mũi xe), đồng thời một góc nhỏ của một xe khác (`car #2`) lấp ló gần bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (`687×271`, `vis=0.985`), `person #3` (`54×154`, `vis=1.0`) và `car #4` (`129×77`, `vis=0.580`) đều tốt, trong đó `car #4` là mẫu xe bị che khuất bán phần giá trị. **Lỗi nhãn nghiêm trọng ở `car #2`**: kích thước chỉ `6×2 px` tại `[307, 294]`, `9 pixel` và `visibility=0.001` — hoàn toàn không thể nhìn thấy bằng mắt thường, chỉ là nhiễu sub-pixel dưới gầm xe buýt nên **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng bộ lọc cứng `visibility >= 0.10` và diện tích `>= 20×20 px` (hoặc ít nhất `>= 250 px`) để loại bỏ tuyệt đối các nhãn rác kiểu `car #2` (`6×2 px`); dịch người đi bộ về phía đầu xe hoặc sau đuôi xe gần `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Sai lệch kịch bản thời tiết S-01**: cảnh nằm trong đường hầm cong ốp gạch trắng có dãy đèn trần sáng (`lum=71.0`), hoàn toàn không thể hiện được mưa 42 hay sương 12. Vách/trụ bê tông đường hầm bên trái che khuất một góc phần đuôi của xe buýt (`bus #1` chiếm 57,5% bề ngang, `vis=0.862`). Người đi bộ áo be đứng gần bánh trước phía trước xe buýt; 19 actor phía sau bị che khuất 100%.
- Nhận xét nhãn: `bus #1` (`552×249`, `vis=0.862`) có mask tách chuẩn đường biên chéo của trụ tường hầm che phần đuôi xe, bbox bao đúng phần nhìn thấy; `person #3` (`44×137`, `vis=1.0`) sát người. Nhãn chính xác về mặt hình học nhưng kịch bản trong hầm ít giá trị cho bài toán đêm mưa ngoài trời.
- Cần cải thiện kịch bản: Chặn spawn kịch bản người băng ngang trong tunnel (chỉ dùng tunnel nếu mục tiêu là ca ánh sáng nhân tạo riêng, không gán chung kịch bản mưa ngoài trời S-01); tách riêng ca che khuất bởi trụ cầu/tường hầm thành nhóm kịch bản phụ nếu cần.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất trong toàn bộ 30 ảnh (`lum=114.0`, gần như không phải đêm tối `sun −8°`), trước dãy cửa hàng gạch đỏ có mái kính sáng rực bên phải và ghế công viên bên trái. Mặt đường ẩm phản chiếu tốt nhưng không có hạt mưa hay sương mù. Xe buýt đặt gần choán 71,1% chiều ngang; người đi bộ áo be đứng chính giữa phía trước thân xe, hoàn toàn lộ thiên; chỉ có 1 xe bị che sau xe buýt.
- Nhận xét nhãn: `bus #1` (`683×282`, `vis=0.984`) và `person #3` (`49×153`, `vis=1.0`) được khoanh khít và đúng lớp. Tuy nhiên độ sáng quá cao và bố cục chỉ có 2 đối tượng khiến ảnh không đại diện cho điều kiện "đêm mưa nguy hiểm".
- Cần cải thiện kịch bản: Kiểm tra lại phơi sáng camera (`exposure_mode` / `iso`) và cường độ đèn chiếu sáng đô thị xung quanh để độ sáng trung bình thực sự mang tính chập tối/đêm (`lum` ~35–65 thay vì 114); đặt thêm xe cộ và người đi bộ ẩn sau mũi xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi sinh dữ liệu nghiêm trọng nhất lô**: cảnh ở trong đường hầm tối (`lum=51.2`), một trụ cột bê tông lớn giữa hầm **đâm xuyên cắt đôi thân xe buýt Fuso Rosa** (`bus #1`, `vis=0.660`), khiến nửa đuôi xe lòi ra bên trái trụ và nửa đầu xe nằm bên phải trụ một cách phi vật lý! Đáng chú ý hơn, `person #3` đứng ngay trước mặt trụ bê tông tối đen, màu áo be tối gần như hòa lẫn vào bóng trụ cột, rất khó nhận ra bằng mắt thường.
- Nhận xét nhãn: Về mặt kỹ thuật, mask của `bus #1` (`628×274`, `vis=0.660`) tách làm hai mảnh trái/phải của trụ cột và bbox vẫn bao trùm cả chiều dài xe; `person #3` (`53×150`, `vis=1.0`) bám sát người. Tuy nhiên, đây là **mẫu lỗi hình học nặng (collision/clipping)** — không nên đưa ảnh vật thể xuyên xuyên tường/cột vào tập huấn luyện chuẩn nếu không muốn mô hình học ngữ cảnh sai lệch.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra bounding box 3D của xe buýt không giao cắt với tĩnh vật (static mesh: cột hầm, cây, tường) trước khi chụp frame; loại bỏ vị trí spawn trong đường hầm và thêm nguồn sáng hắt/đèn pha thực tế hơn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch kẻ người đi bộ (zebra crosswalk) rõ ràng và bầu không khí **đêm thực thụ** (`lum=39.6`, tối, tự nhiên hơn hẳn các frame quá sáng), dù vẫn thiếu hạt mưa rơi và sương mù rõ nét. Xe buýt (57,0% bề ngang) đỗ ngang qua vùng ngã tư phía sau vạch sang đường; `person #3` mặc áo tối hơn trong bóng tối, đang bước ngay trên vạch qua đường trước mũi xe buýt; phía trước bên phải đầu xe buýt còn lộ một sedan đỏ (`car #6`).
- Nhận xét nhãn: `bus #1` (`547×248`, `vis=0.987`), `person #3` (`33×117`, `vis=1.0`) và `car #6` (`57×36`, `vis=0.457`) đều rất giá trị — đặc biệt `car #6` bị đầu xe buýt che một nửa tạo ca occlusion tốt. **Lỗi nhãn rác ở `car #2`**: box `3×3 px` tại `[294, 283]` chỉ có `7 pixel` (`vis=0.002`) dưới gầm xe buýt — mắt thường không thể thấy, **cần lọc bỏ ngay**.
- Cần cải thiện kịch bản: Giữ kiểu bối cảnh ngã tư có vạch sang đường và độ tối tự nhiên như frame này làm chuẩn cho S-01, nhưng cần bổ sung hiệu ứng mưa/đèn pha chiếu sáng mặt đường ướt, đặt thêm người đi bộ thứ hai khuất nửa người sau xe buýt và lọc bỏ `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Trở lại vị trí gầm cầu vượt khung thép giàn giống `a126bc19.png` (`lum=97.6`), ánh sáng vàng trên trần cầu vượt và vệt bóng trên đường, nhưng không thấy mưa hay sương mù. Xe buýt (68,1% bề ngang) nằm ngang sát gần trụ cầu bên phải; người đi bộ áo be đứng trước phần giữa thân xe buýt. Phía xa tít trên đoạn đường bên trái có một chấm xe nhỏ xíu (`car #4`).
- Nhận xét nhãn: `bus #1` (`654×279`, `vis=0.987`) và `person #3` (`48×146`, `vis=1.0`) chuẩn. Tuy nhiên `car #4` (`9×4 px` tại `[113, 230]`, `27 pixel`) dù có `visibility=1.0` nhưng **quá nhỏ** (dưới ngưỡng 20×20 px rất xa), chỉ là vài pixel mờ ở chân cầu vượt — **nên lọc bỏ** khỏi nhãn phát hiện 2D vì không đủ đặc trưng hình dạng xe.
- Cần cải thiện kịch bản: Ngoài lọc theo `visibility`, bắt buộc thêm bộ lọc **kích thước tối thiểu** (ví dụ `width >= 15` hoặc `area >= 300 px`) để bỏ các xe quá xa như `car #4`; đa dạng hóa góc đường thay vì quay lại cùng đoạn gầm cầu vượt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất trong lô 30 ảnh (`lum=30.8`), nằm tại cửa hầm/tường chắn cao hai bên, vách tường nâu bên trái tối đen che mất khoảng 20% phần đuôi xe buýt (`bus #1`, `vis=0.797`). Mặt đường ướt phản chiếu nhẹ vùng sáng đầu xe ego. `person #3` đứng ngay sát mép tường tối và bánh sau xe buýt, toàn thân chìm trong vùng tối nên độ tương phản cực thấp; 12 actor phía sau bị che hoàn toàn.
- Nhận xét nhãn: `bus #1` (`492×243`, `vis=0.797`) và `person #3` (`29×131`, `vis=1.0`) ôm sát mask; đây là ca khó tự nhiên cho nhận diện người trong ánh sáng yếu. Tuy nhiên việc tường hầm bên trái sát rạt vào hông xe buýt và thiếu đèn pha rọi trực diện khiến cảnh hơi gượng ép.
- Cần cải thiện kịch bản: Nếu giữ ca ánh sáng cực yếu để thử thách detector ban đêm, cần bật đèn pha xe ego và đèn hậu/đèn hông xe buýt chân thực hơn, đồng thời mở rộng khoảng không bên trái để tránh xe buýt kẹt sát tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố trước khu nhà cao tầng có dãy cửa cuốn giống khu vực frame 12 (`lum=96.0`), không thấy hạt mưa hay sương mù. Xe buýt (69,8% bề ngang) chắn phía trước; `person #3` (áo be) đứng ngay phía trước mũi xe buýt. Điểm cộng là xuất hiện **người đi bộ thứ hai (`person #29`)** mặc áo sơ mi kẻ sọc, quần tối màu và đội mũ đứng ở vỉa hè sát mép phải ảnh, giúp đa dạng ngoại hình người hơn. Tuy nhiên, có tới 35 actor bị che mất 100% sau xe buýt và `person #29` đứng xa lề không bị che khuất.
- Nhận xét nhãn: `bus #1` (`670×274`, `vis=0.98`), `person #3` (`53×152`, `vis=1.0`) và `person #29` (`40×92`, `vis=0.999`) đều rất chính xác, box gọn và đúng lớp. Không có lỗi nhãn rác.
- Cần cải thiện kịch bản: Đưa các nhân vật đa dạng như `person #29` vào vai trò người băng ngang từ phía sau xe buýt (thay vì lặp 30/30 lần cùng một nhân vật áo be `person #3`), và tăng kích thước/khoảng hở quanh xe buýt để giảm số actor bị che lãng phí (35 actor).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đường rộng có dải phân cách cỏ và cột đèn giao thông phía xa (`lum=86.0`), ánh sáng tương đối đều, mặt đường chỉ hơi bóng nhẹ, không thấy hạt mưa hay sương mù S-01. Xe buýt (62,3% bề ngang) chắn ngang hai làn; người đi bộ áo be đứng gần bánh sau phía trước thân xe. Có 10 actor bị che hoàn toàn phía sau, không thấy bất kỳ xe con nào lộ diện.
- Nhận xét nhãn: `bus #1` (`598×245`, `vis=0.982`) và `person #3` (`40×131`, `vis=1.0`) được gán nhãn chuẩn xác, không bị sót hay nhiễu box. Tuy nhiên nội dung cảnh lặp lại motif "1 xe buýt + 1 người đứng trước thân xe" quá đơn điệu.
- Cần cải thiện kịch bản: Cho người đi bộ bước từ phía sau xe buýt ra với một phần cơ thể còn bị thân/đuôi xe che (`vis` ~0,4–0,7), thêm xe con di chuyển cùng hoặc ngược chiều ở hai bên xe buýt, và tăng mật độ hạt mưa rơi.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lại lặp lại đoạn đường có bức tường chắn bê tông bên phải giống frame 02 và frame 15 (`lum=85.8`), mặt đường ẩm phản chiếu đèn đường nhưng thiếu mưa rơi và sương mù. Xe buýt (56,1% chiều ngang) nằm ngang trước tường chắn; người đi bộ áo be đứng ngay trước bánh trước xe buýt. Phía sau xe buýt có tới **34 actor** (`25 car`, `9 person`) bị che khuất 100%, chỉ ló một vệt bánh/gầm xe con (`car #2`) dưới gầm đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`539×226`, `vis=0.985`) và `person #3` (`38×117`, `vis=1.0`) sát mask. `car #2` (`81×11 px` tại `[295, 278]`, `428 px`, `vis=0.094`) chỉ thấy lốp và khe gầm mảnh dưới đuôi xe buýt — độ nhìn thấy dưới 10% và chiều cao 11 px nên **nên lọc bỏ** để tránh nhiễu mô hình.
- Cần cải thiện kịch bản: Không đặt xe buýt chắn ngang ngay trên đoạn đường hẹp sát tường chắn vốn che kín 34 actor phía sau; áp dụng ngưỡng lọc `visibility >= 0.15` và kiểm tra độ đa dạng map/nhân vật toàn lô.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không đạt kịch bản che khuất và đa dạng đối tượng (30/30 ảnh)**: Tất cả 30/30 ảnh đều chỉ dùng đúng **1 mẫu xe buýt** (Mitsubishi Fuso Rosa trắng-xanh) đặt gần như vuông góc chắn ngang 51,2%–75,6% bề ngang khung hình, và 30/30 ảnh đều lặp lại đúng **1 nhân vật `person #3` mặc đồ be** đứng hoàn toàn ở **phía trước** xe buýt (`visibility = 0.999–1.0` ở 100% người đi bộ nhìn thấy, kể cả 2 người phụ ở `8a6f0943.png` và `e04b23dc.png`). Mục tiêu cốt lõi của S-01 là *"người khuất sau xe buýt bước ra"* hoàn toàn vắng mặt (0/30 ảnh có `person` bị che bán phần), trong khi tới **457 lượt actor** ở 30 frame bị thân xe buýt che mất 100% (`bbox_xywh=null`, có frame mất tới 39–41 actor như `097fbf54.png`, `72f550e0.png`).
  2. **Nhiễu nhãn tự động dưới gầm xe buýt & lỗi va chạm/vật lý (12/30 ảnh có vấn đề nghiêm trọng)**: Có **8/30 ảnh** sinh ra nhãn `car` quá nhỏ (`<20 px`) hoặc `visibility < 0.1` ló khe gầm xe buýt hoặc chấm xa (ví dụ `car #2` `6×2 px, vis=0.001` ở `a3cc7d29.png`; `3×3 px, vis=0.002` ở `cac46a37.png`; `38×9 px, vis=0.031` ở `40394169.png`; `77×5 px, vis=0.012` ở `2b359456.png`; `80×6 px, vis=0.028` ở `659549ba.png`; `81×11 px, vis=0.094` ở `f49a4e3a.png`; `9×4 px` ở `d5f2d73a.png`; và `82×18 px, vis=0.183` ở `3c3a5540.png`). Ngoài ra có **5/30 ảnh** lỗi đặt xe buýt xuyên/kẹt tĩnh vật (`ba18d40f.png` cột hầm xuyên cắt đôi xe buýt, `097fbf54.png` cây xuyên đuôi xe, `2b359456.png` đụng bồn hoa, `aa16401a.png` và `dc597ecd.png` kẹt tường hầm).
  3. **Sai lệch thời tiết và ánh sáng so với S-01, lặp bối cảnh Town03**: Dù S-01 yêu cầu chập tối (`sun −8°`), mưa 42, mây 66, sương 12, phần lớn ảnh thiếu hạt mưa rơi rõ rệt và sương mù khí quyển; độ sáng phân bố quá sáng ở nhiều frame phố/hầm đèn sáng (`lum` tới `101.7–114.0` ở `b5167bd2.png`, `4cdef839.png`, `40394169.png`, trung bình cả 120 ảnh QC là `83.0`). Nhiều vị trí ở Town03 lặp lại nhiều lần (tường chắn phải, gầm cầu vượt, hầm đèn trắng, ngã tư gạch đỏ), và **4/30 ảnh** đặt trong hầm kín (`40394169`, `aa16401a`, `ba18d40f`, `dc597ecd`) làm vô hiệu hóa thời tiết S-01.

- Tình huống còn thiếu:
  - **Ca che khuất bán phần thực thụ (`visibility` 0,25–0,70)**: Trẻ em hoặc người đi bộ vừa bước ló ra từ sau đầu/đuôi xe buýt đang đỗ sát lề (tương ứng **G1** của phần AI).
  - **Đêm mưa nặng hạt thực tế**: Hạt mưa rơi dày trước đèn pha, vũng nước lớn phản chiếu đèn đường/đèn xe, người đi bộ mặc áo mưa hoặc cầm ô che khuất một phần thân trên (**G2**).
  - **Ngõ/đường hẹp ban ngày nhiều xe đỗ & người đi bộ đan xen**: Môi trường đô thị Việt Nam chật hẹp, nhiều ô tô đỗ dọc hai bên che khuất tầm nhìn và nhiều người đi bộ/người đi xe hai bánh (**G3**).
  - **Điều kiện suy giảm tầm nhìn mạnh (sương mù đặc & ngược sáng chói)**: Xe buýt và xe con phía trước mờ dần trong sương mù dày hoặc ngược sáng hoàng hôn/đèn pha đối diện (**G4**).
  - **Giao thông giờ cao điểm đa dạng phương tiện**: Nhiều xe buýt, xe con, xe tải nhỏ và nhiều người đi bộ cùng xuất hiện trong khung hình ở khoảng cách trung bình (**G5**), khắc phục tình trạng `18/30` ảnh chỉ có đúng `1 bus + 1 person` lộ diện (và tổng cộng `20/30` ảnh không có bất kỳ xe con nào lộ diện).

- Đề xuất kịch bản cho lần chạy sau:
  1. **Môi trường & Bản đồ**: Xoay vòng nhiều bản đồ đô thị/ngoại ô (`Town01`, `Town03`, `Town05`, `Town10HD`) và **loại bỏ waypoint trong đường hầm kín** khỏi kịch bản mưa ngoài trời.
  2. **Thời tiết & Ánh sáng chuẩn S-01 v2**: Cố định hoặc random theo dải có kiểm soát: `sun_altitude_angle ∈ [-10, -2]` (chập tối/đêm), tắt bớt đèn đường/giảm auto-exposure để `mean luminance` đạt ~35–65; `precipitation ∈ [55, 85]`, `precipitation_deposits ∈ [60, 90]`, `wetness ∈ [70, 100]`, `fog_density ∈ [20, 45]` (hoặc tách thêm batch sương mù 60–80 và mưa nặng hạt).
  3. **Bố trí xe buýt & Kiểm tra va chạm**: Kiểm tra collision với static props/cây/tường trước khi chụp; đặt xe buýt đa dạng góc quay (`yaw ±15°..45°` hoặc đỗ sát lề phải thay vì luôn chắn ngang 90°), giữ khoảng cách 12–18 m để bề ngang xe buýt chiếm 35%–55% khung hình, vừa đủ chắn tầm nhìn một phần vừa chừa không gian cho xe xung quanh lộ diện.
  4. **Đa dạng người đi bộ & Che khuất theo chuỗi**: Ngẫu nhiên hóa blueprint người đi bộ (bao gồm trẻ em, nhiều màu áo tối/sáng, người cầm ô), cho người chính xuất phát từ **phía sau** xe buýt và lưu chuỗi 3–5 frame liên tiếp từ lúc mới ló nửa người (`visibility ∈ [0.25, 0.70]`) đến lúc bước hẳn ra đường.
  5. **Mật độ xe & Hậu xử lý nhãn tự động**: Spawn `40 xe, 20 người` tập trung trong bán kính 15–55 m quanh ego camera để tăng số object hiển thị; trong pipeline sinh nhãn, áp dụng bộ lọc tự động loại bỏ các box nhiễu có `visibility < 0.12` hoặc kích thước `< 16 px` ở cả hai chiều (hoặc diện tích `< 250 px`), tránh rác gầm xe như `car #2` (`6×2 px`).
