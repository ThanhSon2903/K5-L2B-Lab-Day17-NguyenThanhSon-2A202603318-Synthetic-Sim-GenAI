# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đường vắng; xe bus nằm ngang giữa đường, người đi bộ (đồ tan) bước qua phía trước thân xe; nền là toà nhà đỏ và nhà dân.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 (1.00) khớp tốt; mask bus ôm cả gương, bánh; chỗ người đè lên bus mask tách đúng. Không có nhãn thừa.
- Cần cải thiện kịch bản: Đây là cảnh chuẩn nên dùng làm baseline; các cảnh sau cần biến thể (người vào/ra khỏi bus, không luôn đứng giữa thân xe).

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, tán cây thông che góc trên-trái bus; người đứng sát bánh trước bus, tường đá bên phải.
- Nhận xét nhãn: Bus vis 0.94, mask chừa đúng phần cây che; person #3 box kéo xuống dưới gầm, khớp. Người hơi tối nhưng nhãn vẫn đúng.
- Cần cải thiện kịch bản: Có vật che tự nhiên (cây) rất tốt; nên chủ động sinh thêm cảnh che khuất để vis không dồn ở 0.98–1.00.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đêm, ngã tư có đèn giao thông, cột đèn; bus ngang đường, người đi ngay trước thân xe; nửa dưới ảnh là mặt đường trống.
- Nhận xét nhãn: bus 0.99, person 1.00; box sát, không nhãn lỗi. Chữ nhãn người đè lên logo CARLA nhưng đó chỉ là vấn đề hiển thị overlay.
- Cần cải thiện kịch bản: Vật thể chỉ chiếm nửa trên khung hình; hạ pitch camera hoặc thêm đối tượng ở tiền cảnh để đỡ lãng phí diện tích.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, thân cây to che đầu trái bus; người đứng trên vỉa hè sát cây; ô tô đỏ ở xa bên phải.
- Nhận xét nhãn: Bus vis 0.93, mask chừa đúng thân cây; car #16 (1.00) box/class đúng; person #3 khớp. Ảnh có đủ 3 lớp, nhãn tốt.
- Cần cải thiện kịch bản: Mẫu tốt cho "che khuất + xe nền"; tăng tỉ lệ ảnh có xe thật ở nền thay vì chỉ bus + người.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đêm, bus rất sát camera, nghiêng, bánh trước tì lên mép vỉa hè (nhìn như lơ lửng), chậu hoa bên phải; người đứng giữa.
- Nhận xét nhãn: Bus 0.99 và person 1.00 đúng; nhưng có một vạch cyan rất mảnh dưới gầm bus, ngay sau chân người (nhãn car gần như vô hình) – nhãn nhiễu.
- Cần cải thiện kịch bản: Chặn spawn bus đè lên vỉa hè / nghiêng (kiểm tra va chạm và độ cao z); lọc nhãn có box quá nhỏ hoặc vis rất thấp.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, đường cong, nhà mái đỏ; bus ngang đường, người đang bước gần bánh trước.
- Nhận xét nhãn: bus 0.98, person 1.00; sạch, không nhãn thừa.
- Cần cải thiện kịch bản: Đúng nhưng lặp cấu trúc với ảnh 01, 03; thêm phương tiện hoặc người thứ hai cho đa dạng.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, toà nhà đỏ bên phải, cột đèn; xe tối màu ở mép trái; bus ngang, người đi gần bánh phải.
- Nhận xét nhãn: Car #12 vis 0.94 box/mask khớp. Có thêm box cyan mảnh (vis ~0.16) dưới gầm bus – xe bị bus che gần hết, nhãn rìa dễ gây nhiễu.
- Cần cải thiện kịch bản: Đặt ngưỡng vis tối thiểu (khoảng 0.3–0.4) hoặc diện tích tối thiểu khi xuất nhãn; hoặc gắn cờ occluded riêng.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Hầm/gầm cầu, tường gạch trắng cháy sáng bên phải, đèn neon, cột bê tông trái, mặt đường ướt phản chiếu; người đi gần bánh trước.
- Nhận xét nhãn: bus 0.99, person 1.00 đúng; có box cyan rất nhỏ vis 0.03 sát chân người – nhãn rác.
- Cần cải thiện kịch bản: Ánh sáng tương phản mạnh tốt cho đa dạng, nên giữ; nhưng lọc nhãn vis < 0.1.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm, toà nhà trắng có máy lạnh, ngã rẽ; bus hơi nghiêng (bánh trái thấp hơn bánh phải); người đi cạnh bus.
- Nhận xét nhãn: bus 0.99, person 1.00 đúng. Mask bus phủ cả vùng cửa sổ trong suốt (thấy nhà phía sau) – chấp nhận được nhưng cần có quy ước.
- Cần cải thiện kịch bản: Thống nhất quy ước nhãn cho kính xuyên thấu; kiểm tra tư thế nghiêng của bus.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm, khu dân cư, đường cong, cây bên phải; người đứng sát bánh trước bên trái bus, chân nằm trong bóng.
- Nhận xét nhãn: bus 0.98, person 1.00; box người trùm lên bánh xe nhưng mask người vẫn tách ổn. Không vấn đề.
- Cần cải thiện kịch bản: Bus luôn vuông góc với camera; thêm góc chéo (yaw ngẫu nhiên).

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đêm, cột đèn cao, cây thu vàng, tường gạch; bus ngang, người đi gần bánh phải. 
- Nhận xét nhãn: bus 0.99, person 1.00; box khít, không nhãn thừa.
- Cần cải thiện kịch bản: Bus luôn nằm cùng vị trí và cỡ trong khung; random khoảng cách và vị trí.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đêm, dãy nhà nhiều tầng bên phải; bus chiếm gần hết chiều ngang, người đứng sát bánh trước (trái), hơi đè lên thân bus.
- Nhận xét nhãn: bus 0.98, person 1.00; ranh giới mask người trên nền bus ổn; nhãn tốt.
- Cần cải thiện kịch bản: Bus gần chạm mép trái khung; thêm biến thiên khoảng cách để có bus nhỏ/xa.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, tường đá bên phải có chói đèn pha; ô tô phía sau bus ở mép trái bị che gần hết; người đi trước bus.
- Nhận xét nhãn: bus 0.99, person 1.00 đúng. Có 2 box car rất nhỏ ở mép trái bus (một ô nhỏ, một vạch mảnh dưới gầm) – xe bị che gần hết, vis rất thấp, dễ nhiễu.
- Cần cải thiện kịch bản: Lọc hoặc gắn cờ occluded cho nhãn rìa; giảm cảnh spawn xe ngay sau bus.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đèn đường, tường đá; xe thể thao đỏ ở mép phải khung hình, người đi bên trái bus.
- Nhận xét nhãn: Car #14 vis 0.97 box/mask đúng, box bị cắt theo mép khung là chính xác; bus 0.99, person 1.00. Tốt.
- Cần cải thiện kịch bản: Ảnh mẫu nên giữ; nhân rộng tình huống có xe nền ở rìa khung.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, tường đá, cây; bus sát tường, người đứng ở đầu bus ngay cạnh gương phải.
- Nhận xét nhãn: Bus 0.98, person 1.00; box người chồng lên gương bus nhưng vẫn đúng vì gương thuộc bus; nhãn sạch.
- Cần cải thiện kịch bản: Thêm trường hợp người đứng hẳn ngoài vùng bus để lớp person có mẫu không bị chồng. 

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm, vỉa hè có ghế đá, thùng rác, bụi hoa vàng; bus ngang; 2 người: người đồng phục gần bánh trước và phụ nữ áo xanh lá đứng trên vỉa hè phải.
- Nhận xét nhãn: person #3 và person #7 đều vis 1.00, box/mask đúng; bus 0.98. Đây là một trong hai ảnh của lô có người thứ hai. Nhãn tốt.
- Cần cải thiện kịch bản: Tăng số lượng và đa dạng người (áo, dáng, tư thế) – hiện 28/30 ảnh chỉ có đúng một người cùng skin.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đêm, tường gạch, mái ngói bên phải; bus nghiêng (bánh phải nhìn cao hơn trái), mặt đường ướt; người đứng sát bánh trái.
- Nhận xét nhãn: Bus 0.98, person 1.00; box người trùm bánh xe nhưng đúng; nhãn ổn. 
- Cần cải thiện kịch bản: Kiểm tra pose của bus (nghiêng / lơ lửng so với mặt đường).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, nhiều cây, hàng rào, mũi tên rẽ trên mặt đường; người bước ở giữa-dưới bus.
- Nhận xét nhãn: Bus 0.99, person 1.00; sạch, box/mask khít.
- Cần cải thiện kịch bản: Người nằm hẳn phía trước bus (chân vượt khỏi box bus) – kiểu này tốt cho lớp person, nên giữ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đêm, ngã tư đèn đỏ, nhà gạch đỏ; bus ngang, người đứng giữa thân bus, đường ướt.
- Nhận xét nhãn: Bus 0.99, person 1.00. Có 2 chấm xanh nhỏ trong cửa sổ bus (phản chiếu đèn giao thông) nằm trong mask bus, không ảnh hưởng.
- Cần cải thiện kịch bản: Giữ; có thể đa dạng hoá trạng thái đèn giao thông.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đêm, gầm cầu vượt dầm sắt/gỗ, ánh vàng ấm lọt qua cửa sổ bus; người đứng cạnh bánh trước.
- Nhận xét nhãn: bus 0.99, person 1.00 đúng; cửa sổ trong suốt thấy kết cấu cầu nên mask phủ cả vùng đó. Chữ nhãn bus bị dầm cầu che, khó đọc (chỉ là overlay).
- Cần cải thiện kịch bản: Cảnh nhiều chi tiết nền, nên giữ làm hard case; để chữ nhãn nằm ngoài khung để dễ review.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, cầu vượt phía sau, đèn giao thông; xe tối màu ở rìa trái bị bus và người che một phần; người đi trước bus.
- Nhận xét nhãn: bus 0.98, person 1.00, car #4 vis 0.58 box đúng ranh. Có thêm nhãn car #2 vis 0.00 dưới chân bus – xe hoàn toàn bị che, không nên xuất.
- Cần cải thiện kịch bản: Loại nhãn vis = 0 khỏi bộ dữ liệu; mức che khuất vừa phải (~0.5) như car #4 là hữu ích, nên giữ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Hầm/gầm cầu, trụ bê tông cắt ngang đầu trái bus, tường gạch trắng bên phải, ánh sáng vàng tối; người đi gần bánh trước.
- Nhận xét nhãn: bus vis 0.86 phù hợp mức bị trụ che; mask bám theo cạnh xiên của trụ; person 1.00 box ổn.
- Cần cải thiện kịch bản: Tốt cho học che khuất; giữ. 

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đêm, khu nhà gạch đỏ cạnh cầu, ghế đá, bụi cây, cửa kính xanh; ảnh sáng hơn đa số các ảnh khác; người đi trước bus.
- Nhận xét nhãn: bus 0.98, person 1.00; box/mask khít, nhãn sạch.
- Cần cải thiện kịch bản: Không có vấn đề lớn; có thể dùng làm ảnh tham chiếu cho độ sáng tốt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm rất tối; trụ bê tông lớn chia bus thành hai đoạn trái/phải; người đứng trong bóng trụ, gần như không nhìn thấy.
- Nhận xét nhãn: bus vis 0.66, một box bao cả hai đoạn, mask chừa đúng trụ. person #3 ghi vis 1.00 nhưng trong RGB chỉ là bóng đen sát trụ – nhãn đúng theo engine nhưng mắt người/mô hình khó thấy.
- Cần cải thiện kịch bản: Cảnh quá tối: tăng đèn/exposure hoặc gắn thẻ "low-visibility" và tách ra bộ test riêng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối, vạch qua đường lớn ở tiền cảnh, vòng xoay cỏ bên phải; ô tô đỏ ngay sau mũi bus; người đi gần bánh trước; cửa sổ bus đen.
- Nhận xét nhãn: bus 0.99, person 1.00; car #6 vis 0.46 hợp lý (xe bị bus che); car #2 vis 0.00 là vạch mảnh gần bánh trái – nhãn rác. Ảnh tối nên khó đối chiếu mask bằng mắt.
- Cần cải thiện kịch bản: Loại nhãn vis = 0; khoảng 40% khung hình phía dưới là vạch kẻ trống – camera nhìn xuống quá nhiều.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Gầm cầu vượt dầm ngổn ngang, ánh sáng ấm; bus ngang, người đứng gần bánh trước phải; có xe rất xa bên trái.
- Nhận xét nhãn: bus 0.99, person 1.00 đúng; có nhãn car #4 vis 1.00 chỉ vài pixel ở xa bên trái – quá nhỏ cho huấn luyện. Chữ nhãn bus bị dầm cầu che (overlay).
- Cần cải thiện kịch bản: Đặt ngưỡng kích thước tối thiểu hoặc đánh dấu ignore cho vật thể quá nhỏ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, bức tường đen ở tiền cảnh chiếm khoảng 1/3 bên trái khung hình, che đầu trái bus; người đứng trong bóng tường.
- Nhận xét nhãn: bus vis 0.80 phản ánh đúng mức che; person 1.00 thấy rõ trên overlay nhưng trong RGB gần như không thấy – nhãn hợp lệ nhưng cực khó.
- Cần cải thiện kịch bản: Ảnh vừa khó vừa ít thông tin (1/3 khung đen): giảm xác suất đặt camera sát/sau tường, hoặc tách làm hard-test.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, khu nhà bê tông, mặt đường sáng hơn; bus ngang, người đồng phục sát mũi bus, thêm một người áo caro xanh đứng xa sát mép phải khung hình.
- Nhận xét nhãn: person #3 và người thứ hai (box bị cắt ở mép phải, chữ nhãn cũng bị cắt) đều đúng; bus 0.98 đúng.
- Cần cải thiện kịch bản: Giữ; tăng tỉ lệ cảnh nhiều người, người nhỏ/xa.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm, đèn giao thông, cây tối; cột đèn đứng sát mũi bus; người đi gần bánh trước.
- Nhận xét nhãn: bus 0.98, person 1.00; cột đèn sát mũi bus không bị lẫn vào mask – tốt. Sạch.
- Cần cải thiện kịch bản: Không có vấn đề lớn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, tường đá bên phải bị đèn pha chói loá, có ánh đỏ đuôi xe dưới gầm bus; người bước gần bánh trước.
- Nhận xét nhãn: bus 0.98, person 1.00; một vạch cyan mảnh dưới gầm bus bên trái = xe bị bus che gần hết, nhãn nhiễu. Chói sáng không ảnh hưởng nhãn.
- Cần cải thiện kịch bản: Lọc nhãn xe bị che; xem lại nguồn sáng chói (đèn pha chiếu tường) vì có thể làm cháy ảnh.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:  
1. Kịch bản quá đồng nhất: 30/30 ảnh đều là bus #1 nằm ngang đường, camera cùng độ cao/góc, bus luôn chiếm 50–70% chiều rộng; chỉ một người (person #3, cùng skin) – chỉ 2/30 ảnh (08a6f0943 và e04b23dc) có người thứ hai. Toàn bộ ảnh là ban đêm hoặc trong hầm/gầm cầu.
2. Nhãn nhiễu cho xe bị che gần hết: Box car rất mảnh hoặc vis ≤ 0.16 xuất hiện ở các ảnh 05, 07, 08, 13, 21, 25, 30 (vis 0.00 ở 21 và 25), cộng một nhãn car vài pixel ở ảnh 26. Cần ngưỡng vis/diện tích khi xuất nhãn.
3. Cảnh quá tối hoặc bị vật lớn che: Ảnh 24 và 27 người gần như không thấy trong RGB dù vis = 1.00; ảnh 22, 24, 27 bus bị trụ/tường che (vis 0.66–0.86). Ngoài ra bus có vẻ nghiêng/lơ lửng ở 05, 09, 17 và mặt đường trống chiếm nhiều diện tích ở 03, 18, 25.
- Tình huống còn thiếu: Ban ngày, hoàng hôn, mưa, sương; bus ở góc chéo, nhìn từ đầu/đuôi hoặc ở xa; nhiều người với nhiều tư thế (đứng nhóm, chạy, ngồi, trẻ em, đi hai bên bus); người bị bus che gần hoàn toàn; xe đang chạy và xe nhiều loại (tải, xe máy, xe đạp); biển báo, đèn giao thông làm đối tượng; ảnh có bus rất gần/rất xa.
- Đề xuất kịch bản cho lần chạy sau: (1) random yaw, khoảng cách và chiều cao camera, thêm thời điểm trong ngày và thời tiết; (2) spawn 1–4 người với skin/tư thế khác nhau, một phần ở phía sau bus; (3) thêm xe và xe hai bánh chạy qua, giữ mức che khuất 0.3–0.7; (4) lọc nhãn vis < 0.1 hoặc box quá nhỏ, đồng thời gắn thẻ low-visibility cho cảnh tối để tách bộ test; (5) kiểm tra va chạm và độ cao của bus để không nghiêng/lơ lửng; (6) điều chỉnh pitch camera để mặt đường trống không chiếm quá nhiều khung hình. 
