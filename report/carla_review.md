# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, có đèn đường, đường rộng có vạch vàng đôi, nhà gạch đỏ bên trái. Xe buýt nằm ngang giữa đường, người đi bộ đi ngang qua trước thân xe. Đường chỉ hơi ẩm chứ không thấy mưa rơi, cũng không có chiếc xe con nào. Bố cục thì đúng S-01 nhưng xe buýt trông gần hơn nhiều so với 10–12 m, và thiếu mưa, thiếu xe phía trước.
- Nhận xét nhãn: Box và mask của bus và người đều ôm sát. Box bus hơi rộng sang phải vì tính cả gương chiếu hậu. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt xa ra đúng 10–12 m, thêm một xe con chạy phía trước trong làn của mình, tăng mưa lên để thấy rõ vệt mưa và vũng nước.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi khá rõ: cái cây trên vỉa hè mọc xuyên qua thân xe buýt, nhìn qua cửa sổ còn thấy cả gốc cây bên trong xe. Bánh sau sát mép vỉa hè, bên phải là tường. Đường có phản chiếu đèn nhưng không thấy mưa rơi. Người đứng gần bánh trước, sát tường.
- Nhận xét nhãn: Mask bus đã chừa phần cành lá phía trước (vis 0.94), về mặt nhãn thì không sai, nhưng bản thân cảnh đã sai nên nhãn cũng không còn ý nghĩa.
- Cần cải thiện kịch bản: Nên bỏ ảnh này. Khi spawn xe buýt cần kiểm tra xem có đè lên cây, cột hay nhà không.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, có nhiều cột đèn và đèn đỏ phía sau xe buýt. Có chút sương, đường khô, không mưa. Người đi ngang khoảng giữa thân xe. Ngã tư mà không có xe nào chờ đèn, nhìn rất vắng, không giống mật độ 40 xe như kịch bản.
- Nhận xét nhãn: Box bus và người đều sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Ở ngã tư nên cho vài xe dừng chờ đèn và thêm một người đứng chờ qua đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ảnh tối hơn, đèn đường bị lóa. Có cây trên vỉa hè che một phần đuôi xe buýt. Người đứng cạnh bánh sau, sát mép vỉa hè, chưa thực sự bước ra giữa đường. Có một xe đỏ ở xa bên phải nhưng nằm ở làn khác chứ không phải chạy phía trước mình.
- Nhận xét nhãn: Xe đỏ có nhãn car và box sát. Mask bus đã trừ phần thân cây che (vis 0.93), đúng. Box người sát.
- Cần cải thiện kịch bản: Ảnh nên giữ. Có thể thêm vài frame người đứng sau gốc cây bị che một nửa, và đưa xe đỏ vào làn phía trước.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt quá gần, chiếm gần hết chiều ngang ảnh. Đầu xe lấn lên khu lát gạch có mấy chậu hoa. Vật màu đỏ sau đầu xe là ki-ốt, không phải xe. Đường hơi ẩm, không mưa. Người đứng giữa hai bánh xe.
- Nhận xét nhãn: Bus và người sát. Có một box car rất mỏng nằm dưới gầm xe buýt (vis 0.01), chỉ là chút bánh xe phía sau nhìn qua gầm, box này nên bỏ.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa hơn. Nên lọc mấy box có visibility gần bằng 0 hoặc quá nhỏ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời tối, sương khá rõ làm mờ hàng cây và tường bên trái. Đường tối, không có vũng nước, không mưa. Người đi ngang phía đầu xe. Không có xe nào khác. Bố cục gần giống y hệt ảnh 01 và 03.
- Nhận xét nhãn: Box bus và người sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Bớt các frame có bố cục giống nhau. Nên thêm mưa và xe con, và cho xe buýt quay đầu sang trái ở một số frame.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có một chiếc sedan màu tối ở mép trái, bị cắt mất một phần do nằm ở rìa ảnh. Dưới gầm xe buýt có ánh đèn đỏ hắt ra, chắc có xe đỗ phía sau. Đường ướt, có phản chiếu đỏ. Người đi ngang giữa thân xe.
- Nhận xét nhãn: Sedan bên trái ghi vis 0.94, nhưng thực ra đã bị cắt ở mép ảnh, nên visibility chỉ tính phần bị che chứ không tính phần bị cắt. Có một box car nhỏ dưới gầm xe buýt (vis 0.18), chỉ thấy bánh xe, nên lọc.
- Cần cải thiện kịch bản: Nên thêm thông tin xe bị cắt mép ảnh vào nhãn. Cho xe phía sau ló ra ở đầu hoặc đuôi xe buýt để có ca che khuất rõ ràng hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm: có trụ bê tông to bên trái, tường gạch men trắng và đèn trần rất sáng. Như vậy không còn là đêm mưa ngoài đường nữa, trong hầm thì mưa không rơi được. Vậy mà mặt đường vẫn ướt bóng. Đuôi xe buýt sát trụ, đầu xe gần chạm tường.
- Nhận xét nhãn: Có một box car nhỏ dưới gầm xe (vis 0.03), nên bỏ. Bus và người sát.
- Cần cải thiện kịch bản: Không chọn vị trí trong hầm để sinh cảnh này.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đầu xe buýt cắm thẳng vào tòa nhà trắng bên phải, mất luôn phần mũi xe, bánh trước leo lên vỉa hè. Đường hơi ẩm, có sương. Người đi ngang giữa thân xe. Không có xe khác.
- Nhận xét nhãn: Box và mask vẫn khớp với phần nhìn thấy, nhưng hình xe buýt bị tường cắt cụt nên không thật.
- Cần cải thiện kịch bản: Bỏ ảnh này. Cần kiểm tra va chạm khi đặt xe buýt và đặt xe vào giữa lòng đường.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư có bãi cỏ, cây to, nhà gỗ, đường cong, sương khá dày. Xe buýt nằm vắt qua mép đường, đầu xe gần bãi cỏ. Người đi ngay trước bánh sau. Cảnh nền khác hẳn phần lớn các ảnh còn lại, tốt cho độ đa dạng.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh. Nên thêm vài xe đỗ dọc đường và thêm mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng rộng, bên phải có cây lá vàng và tường gạch, có cột đèn to. Đầu xe buýt chạm mép cỏ. Đường hơi loang ướt nhưng không mưa. Người đi giữa thân xe. Đường hoàn toàn trống, không giống kịch bản đông xe.
- Nhận xét nhãn: Box người hơi nhỏ nhưng vẫn sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số xe và người xuất hiện gần xe mình, chứ không chỉ rải khắp bản đồ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt gần, bên phải là dãy chung cư cao tầng có cửa cuốn. Người đi ngay trước bánh sau, áo nâu lẫn vào lốp đen nên khá khó nhìn. Đường sáng và khô, không mưa.
- Nhận xét nhãn: Box người vẫn sát dù nền rối, box bus sát.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa. Thêm người mặc áo sáng màu hoặc áo mưa để đa dạng hơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đầu xe buýt cắm vào tường đá bên phải. Trên tường có một quầng sáng tròn rất chói, trông giả. Đuôi xe nằm trên vỉa hè trái. Người đi ngang giữa thân xe.
- Nhận xét nhãn: Có một xe ở mép trái sau đuôi xe buýt, chỉ thấy một góc (vis 0.27); có thể giữ nhưng nên đánh dấu bị che. Box car mỏng dưới gầm xe (vis 0.03) nên bỏ.
- Cần cải thiện kịch bản: Sửa vị trí đặt xe buýt. Giảm độ chói của đèn pha khi chiếu vào tường gần.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bên phải có một xe thể thao màu đỏ, là một trong số ít ảnh thấy rõ xe con. Bên trái có cột đèn. Người đi ngang giữa thân xe buýt. Đường tối và khô.
- Nhận xét nhãn: Xe đỏ được gán car, box ôm trọn xe. Bus và người đều sát.
- Cần cải thiện kịch bản: Giữ ảnh. Nên có thêm xe con chạy ngay phía trước trong làn của mình.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đầu xe buýt áp sát tường đá. Người đứng ở góc đầu xe, như vừa bước ra từ sau đầu xe buýt, khá gần với tình huống S-01 muốn có. Mặt đường ướt và phản chiếu đèn rõ nhất trong cả lô.
- Nhận xét nhãn: Box người và bus sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh. Nên có thêm chuỗi frame người còn khuất một nửa sau đầu xe rồi mới ló ra dần.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm một người thứ hai, nữ, áo xanh lá, đứng trên vỉa hè bên phải cạnh ghế và thùng rác. Người chính đứng trước bánh trước. Bánh xe buýt đè lên bậc vỉa hè. Đường hơi loang sáng, không mưa.
- Nhận xét nhãn: Cả hai người đều có box sát, box bus sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh. Nên đa dạng mẫu người như vậy nhiều hơn: nam, nữ, trẻ em, quần áo khác nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt hơi xoay chéo, đuôi gần mình hơn đầu, trông tự nhiên hơn các ảnh khác. Người đứng trước bánh sau. Đường hơi ướt, bên phải có tường gạch và nhà mái ngói. Gần như không có xe khác.
- Nhận xét nhãn: Box bus và người sát.
- Cần cải thiện kịch bản: Nên cho góc xoay của xe buýt thay đổi ngẫu nhiên ở mọi frame như ảnh này.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất gần, gần như chắn hết khung ảnh. Trên đường có mũi tên rẽ và vũng nước phản chiếu đèn. Bên phải có hàng rào gỗ và bụi cây. Người đi ngang phía đầu xe.
- Nhận xét nhãn: Box bus và người sát.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa. Giữ kiểu mặt đường ướt như ảnh này cho các ảnh khác.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt nằm giữa ngã tư có đèn đỏ, hai bên là nhà gạch. Có vũng nước và hơi nước dưới gầm xe. Người đi ngang giữa thân xe. Ngã tư nhưng không có xe nào dừng đèn.
- Nhận xét nhãn: Box người khá hẹp vì người đang đi nghiêng, nhưng vẫn sát. Box bus sát.
- Cần cải thiện kịch bản: Thêm xe dừng đèn đỏ và người chờ ở góc ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu cạn, đầu xe buýt lẫn vào trụ cầu bên phải. Đường hơi loang sáng. Người đứng ở góc đầu xe. Dưới cầu thì mưa không rơi, nên lệch với S-01.
- Nhận xét nhãn: Box bus tính cả gương, chồng lên trụ cầu. Box người sát.
- Cần cải thiện kịch bản: Tránh đặt xe buýt dưới gầm cầu và sát trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có một sedan màu tối bật đèn ở phía sau bên trái xe buýt, ánh đèn hắt xuống mặt đường ướt. Người đi trước bánh sau. Đây là ca xe bị xe buýt che một phần, loại khó mà lô này đang thiếu.
- Nhận xét nhãn: Sedan bị che khoảng một nửa (vis 0.58), box ôm đúng phần thấy. Có một box car nhỏ xíu với vis bằng 0, là box rác, nên bỏ.
- Cần cải thiện kịch bản: Lọc các box có vis bằng 0. Tăng số ảnh có xe bị che một phần như chiếc sedan này.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm: trụ bê tông nghiêng che đuôi xe buýt, tường gạch men, đèn huỳnh quang trên trần. Đầu xe sát tường. Người đứng trước bánh trước. Không đúng bối cảnh đêm mưa ngoài trời.
- Nhận xét nhãn: Mask bus đã chừa phần trụ che (vis 0.86), đúng. Box người sát.
- Cần cải thiện kịch bản: Không chọn vị trí trong hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng hơn hẳn các ảnh khác, ánh vàng giống chiều tối hoặc trời âm u, không hợp với chập tối như kịch bản. Đầu xe buýt cắm vào mặt tiền cửa hàng kính xanh, bánh trước nằm trên vỉa hè. Bên trái có bụi cây và ghế.
- Nhận xét nhãn: Box bus và người sát.
- Cần cải thiện kịch bản: Sửa vị trí đặt xe. Giữ ánh sáng đồng đều giữa các ảnh trong lô.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ xe ngầm rất tối. Có một trụ to che giữa thân xe buýt. Người đứng trước trụ nhưng gần như không nhìn ra vì quá tối.
- Nhận xét nhãn: Mask bus bị tách làm hai phần quanh trụ, đúng (vis 0.66). Người có vis 1.00, tức là không bị vật gì che, nhưng mắt thường gần như không thấy. Visibility không phản ánh chuyện bị tối.
- Cần cải thiện kịch bản: Có thể giữ làm ca khó, nhưng nên ghi chú là người chìm trong bóng tối. Nên chuyển cảnh ra ngoài trời có mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh rất tối, có vạch kẻ qua đường, người đang đi trên vạch phía đầu xe. Có xe đỏ bật đèn phía sau bên phải xe buýt, đường ướt phản chiếu ánh đỏ. Đây là ảnh đúng tinh thần S-01 nhất trong lô.
- Nhận xét nhãn: Xe đỏ bị che một phần (vis 0.46), box hợp lý. Có một box car tí xíu dưới gầm xe, nên bỏ. Người khó nhìn vì tối, nhưng box vẫn sát.
- Cần cải thiện kịch bản: Giữ ảnh. Sinh thêm nhiều ảnh ở vị trí này, có mưa rơi rõ và có xe con phía trước.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới gầm cầu cạn, đầu xe sát nhà bên phải. Người đi ngang thân xe. Đường loang sáng, không mưa.
- Nhận xét nhãn: Có một box car rất nhỏ ở xa bên trái, nhỏ đến mức gần như không nhìn ra xe, nên bỏ. Bus và người sát.
- Cần cải thiện kịch bản: Tránh đặt xe dưới gầm cầu. Bỏ những box quá nhỏ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất lô, trong một ngõ hẹp. Mảng tường tối bên trái che đuôi xe buýt, còn đầu xe thì cắm vào tường bên phải. Người đứng sát tường trái, gần như chìm hẳn vào bóng tối.
- Nhận xét nhãn: Mask bus chừa đúng phần tường che (vis 0.80). Người có vis 1.00 dù nhìn bằng mắt rất khó thấy.
- Cần cải thiện kịch bản: Sửa vị trí đặt xe. Có thể giữ làm ca khó hoặc bỏ, nhưng nên ghi chú về độ tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có thêm một người thứ hai đứng xa trên vỉa hè bên phải, trước tòa nhà. Người chính đứng ở góc đầu xe buýt. Đường sáng, khô, không mưa.
- Nhận xét nhãn: Cả hai người đều có box sát, box bus sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh. Nên cho người thứ hai đứng khuất sau xe buýt như kịch bản mô tả.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bên trái có đèn tín hiệu và hàng cây, đầu xe buýt sát cột đèn bên phải. Đường trống và khô. Người đi ngang phía đuôi xe.
- Nhận xét nhãn: Box bus và người sát.
- Cần cải thiện kịch bản: Thêm xe con phía trước và thêm mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Gần giống ảnh 13: đầu xe cắm vào tường đá bên phải, trên tường có quầng đèn chói, bên trái có cột đèn và hàng rào. Người đứng phía đầu xe. Đường khô.
- Nhận xét nhãn: Có một box car mỏng dưới gầm xe (vis 0.09), nên bỏ. Bus và người sát.
- Cần cải thiện kịch bản: Bỏ ảnh vì trùng với ảnh 13 và bị lỗi va chạm. Nên chọn frame cách xa nhau hơn để tránh trùng.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Không thấy mưa rơi ở ảnh nào. Có vài ảnh mặt đường ướt và phản chiếu đèn (15, 18, 19, 25), còn lại đường gần như khô.
  2. Xe buýt bị đặt sai chỗ: cắm vào nhà, tường hoặc trụ, hay bị cây mọc xuyên qua (02, 09, 13, 20, 23, 27, 30), một số nằm trong hầm hoặc dưới gầm cầu nơi không có mưa (08, 20, 22, 24, 26). Xe buýt cũng thường quá gần, trông gần hơn nhiều so với 10–12 m.
  3. Các ảnh rất giống nhau: lúc nào cũng cùng một xe buýt trắng, nằm ngang, đầu quay sang phải, và cùng một người áo nâu đi ngang qua phía trước. Ngoài ra có khá nhiều box rác nằm dưới gầm xe buýt, chỉ thấy bánh xe hoặc nhỏ không nhìn ra.
- Tình huống còn thiếu: người khuất sau xe buýt hoặc mới ló ra một nửa (người chính lúc nào cũng thấy rõ hoàn toàn); xe con chạy ngay phía trước xe mình; đường đông xe như kịch bản; trẻ em, người cầm ô hoặc mặc áo mưa; xe buýt quay đầu sang trái hoặc nằm chéo.
- Đề xuất kịch bản cho lần chạy sau:
  1. Đặt xe buýt đúng 10–12 m, cho góc xoay ngẫu nhiên và cả hai hướng đầu xe. Kiểm tra không đè lên nhà, cây, trụ. Không chọn vị trí trong hầm hay dưới cầu.
  2. Tăng mưa và độ ướt mặt đường để thấy rõ mưa. Giữ ánh sáng chập tối đồng đều (tránh ảnh sáng như 23).
  3. Thêm cảnh người đi ra từ sau xe buýt, ghi lại nhiều frame từ lúc còn bị che đến lúc lộ hẳn. Thêm nhiều mẫu người khác nhau.
  4. Luôn có một xe con phía trước trong làn của mình, và cho xe, người xuất hiện gần xe mình nhiều hơn.
  5. Lọc nhãn: bỏ box có visibility gần 0 hoặc quá nhỏ; ghi chú thêm khi xe bị cắt ở mép ảnh hoặc người đứng trong chỗ quá tối (24, 25, 27).
