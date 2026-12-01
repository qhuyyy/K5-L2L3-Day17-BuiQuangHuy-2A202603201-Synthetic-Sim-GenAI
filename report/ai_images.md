# Ảnh sinh bằng AI

- Model / công cụ:
  - **Gemini** (Google, app Gemini, để chế độ tự động nên app tự chọn model tạo ảnh, giao diện không ghi tên model cụ thể; ảnh ra 1344×756 (16:9), có logo Gemini nhỏ ở góc phải dưới): 10 ảnh giữ lại, gồm cả G2, phần lớn G4, 1 ảnh G3 và 1 ảnh G5.
  - **OpenAI ImageGen**: 10 ảnh lấy từ bộ 20 ảnh tham khảo (`Lab17_20_anh_tham_khao.zip`), dùng cho G1, G3, G5 vì Gemini không ra được cảnh trẻ em sau xe buýt và thiếu ảnh giờ tan tầm.
  - Lần đầu thử **Stable Diffusion 1.5** trên Colab (T4) với 5 prompt gợi ý trong SCENARIO, nhưng bỏ toàn bộ (lý do ở dưới).
  - Bảng nguồn từng ảnh:

    | Ảnh | Nguồn | File gốc |
    |---|---|---|
    | g1_00 – g1_03 | OpenAI ImageGen | g1_ref_01 – g1_ref_04 |
    | g2_00, g2_01, g2_02, g2_03 | Gemini | dashcam_03, 01, 05, 02 |
    | g3_00, g3_01, g3_02 | OpenAI ImageGen | g3_ref_01, 02, 04 |
    | g3_03 | Gemini | dashcam_09 |
    | g4_00, g4_01, g4_02, g4_03 | Gemini | dashcam_12, 13, 15, 14 |
    | g5_00, g5_01, g5_02 | OpenAI ImageGen | g5_ref_02, 04, 03 |
    | g5_03 | Gemini | dashcam_17 |

- Prompt (ghi các prompt đã dùng):
  - Gemini: một prompt gồm luật chung cho mọi ảnh ("Photorealistic dashcam photo taken from inside a car, camera at driver eye level… 16:9 landscape, no text overlay, setting is Vietnam…") và danh sách cảnh cho từng nhóm, ví dụ:
    - G2: "pedestrian with an umbrella crossing at a zebra crossing in front of the car, wet road reflections", "person in a raincoat crossing between stopped cars, bus ahead with lights on", "dark street with few street lights, pedestrian crossing in the rain".
    - G3: "alley with two cars parked, a person on a motorbike, children playing".
    - G4: "highway in dense fog, a bus and cars ahead with tail lights on, person walking on the roadside", "rural road in fog, a bus coming from the opposite direction, a cyclist on the roadside", "mountain road in thick fog…", "city street at sunrise with strong backlight…".
    - G5: "rush hour in light rain, people in raincoats on motorbikes, cars and a bus around".
  - OpenAI ImageGen: prompt đầy đủ của từng ảnh nằm trong [prompts_imagegen.txt](prompts_imagegen.txt).
  - SD 1.5 (đã bỏ): đúng 5 prompt gợi ý trong SCENARIO.md, 768×432.
- Số ảnh sinh ra: SD 1.5: 25; Gemini: 17; OpenAI ImageGen (bộ tham khảo): 20 → tổng 62.            Số ảnh giữ lại: 20 (Gemini 10, ImageGen 10, SD 1.5 0), mỗi nhóm 4 ảnh.
- Lý do loại:
  - SD 1.5: không theo được prompt. G1 không có xe buýt nào chắn trẻ em, G2 gần như không có người băng qua đường (1 ảnh chỉ toàn đèn nhòe, không có vật gì), G4 không có xe buýt và người, G5 phần lớn nhìn từ trên cao xuống. Xe dính vào nhau, mặt người nhòe.
  - Gemini: dashcam_08 gần như trùng dashcam_07. Các ảnh ngõ và chợ quá đông (07, 10) và ảnh giờ tan tầm nhiều xe máy (16) bị bỏ để ưu tiên ảnh ít vật thể, dễ gán nhãn.
  - Chọn ảnh rõ, vật thể không quá nhỏ, không bị biến dạng.
- Lỗi thường gặp ở ảnh AI:
  - SD 1.5: người và xe méo, xe dính vào nhau, chữ biển hiệu vô nghĩa, góc nhìn sai (từ trên cao), bỏ qua chi tiết quan trọng trong prompt (xe buýt, người băng qua).
  - Gemini và ImageGen: ảnh trông thật hơn nhiều nhưng vẫn có chữ trên biển hiệu và biển số hơi lạ; ảnh quá "đẹp", bố cục như ảnh chụp có chủ đích hơn là khung hình dashcam thật; Gemini có logo nhỏ ở góc phải dưới. Gemini không tạo được cảnh trẻ em bước ra từ sau xe buýt.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: đúng bối cảnh Việt Nam (nhà ống, xe máy, dây điện, xe buýt Hà Nội), đa dạng thời tiết và ánh sáng (mưa thật trên kính, sương mù, ngược sáng), người và xe đa dạng, thấy được những cảnh CARLA thiếu như mưa rơi và trẻ em sau xe buýt.
  - Kém: không có nhãn sẵn, phải tự vẽ box; không điều khiển chính xác được vị trí, khoảng cách, độ che như mô phỏng; không có mask, depth; không tạo lại đúng ảnh được (Gemini không có seed); dễ có chi tiết sai mà khó phát hiện, và giấy phép sử dụng phụ thuộc vào công cụ.
- Gán nhãn: dùng YOLO11x (COCO) vẽ box nháp cho `person`, `car` (gộp cả truck), `bus`, bỏ xe máy, xe đạp và box quá nhỏ; sau đó rà và sửa tay từng ảnh trên CVAT (sửa lớp sai như xe buýt bị nhận thành car, xoá box thừa, chỉnh box lệch), rồi bật `occluded` cho vật bị che (soát lại từng box bị che bằng ảnh phóng to). Kết quả: 157 box (91 `person`, 53 `car`, 13 `bus`), 37 box có `occluded`, lưu ở `ai_images/boxes.xml`.
