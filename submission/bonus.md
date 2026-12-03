# Bonus — "Đêm giả" có thay được đêm thật không?

Theo lần chạy này, **chưa thể dùng đêm giả để thay đêm thật**. C (D19-v1 thêm 27 khung ban ngày làm tối bằng `lam_toi`) đạt recall người trên lát tối 0.298, chỉ hơn A (0.290) 0.008 và thấp hơn B (0.323, thêm 27 khung pool thật) 0.025; mAP50 lát tối của C là 0.296, so với A 0.299 và B 0.305, còn recall chung lát tối là 0.346, so với A 0.336 và B 0.355. Một lý do hợp lý là `lam_toi` chỉ giảm sáng, nó không tạo ra đèn đường hay đèn pha, và cũng không mang vào cảnh hoặc phiên quay mới như các khung pool. 
