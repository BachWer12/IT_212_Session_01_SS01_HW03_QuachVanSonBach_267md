Prompt mới:
Hàm calculateVAT hiện tại tính thuế VAT 10% bằng cách nhân amount với 0.1. Tuy nhiên, khi amount <= 0 (hóa đơn có giá trị âm hoặc bằng 0), thuế vẫn được tính ra số âm hoặc 0, không hợp lệ về mặt nghiệp vụ. Hãy sửa lại code Java để kiểm tra điều kiện amount <= 0, nếu đúng thì trả về 0.0 và thêm một dòng comment giải thích cho người dùng. Giữ nguyên logic tính VAT cho trường hợp hợp lệ.

 Đoạn code Java sau khi AI sửa đổi:

 public class TaxCalculator {

    public static double calculateVAT(double amount) {
        // Nếu giá trị hóa đơn không hợp lệ (<= 0), trả về 0 để tránh sai số nghiệp vụ
        if (amount <= 0) {
            return 0.0;
        }
        // Tính thuế VAT 10% cho giá trị hợp lệ
        return amount * 0.1;
    }
}