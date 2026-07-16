## BÀI 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

### 1. Phân tích lỗ hổng của prompt thô sơ hiện tại
Prompt thô sơ của thực tập sinh (*"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"*) thất bại vì các nguyên nhân sau:
*   **Thiếu thành phần Vai trò (Role) và Ngữ cảnh (Context):** AI không biết mình cần tư duy như một Tech Lead để dọn dẹp hệ thống. Nó nhìn nhận đoạn code một cách cô lập và thuần toán học, không hiểu được hệ thống đang chạy trong môi trường nghiệp vụ E-commerce.
*   **Thiếu thông tin ánh xạ nghiệp vụ (Mapping Glossary):** AI hoàn toàn "mù tịt" về ý nghĩa của các biến vô nghĩa `a`, `b`, `c`. Do đó, nó chỉ có thể giải thích chung chung theo kiểu *"biến a nhân với 0.9 nếu b bằng 1"*, thay vì dịch sang ngôn ngữ nghiệp vụ là *"giảm giá 10% cho khách hàng hạng Silver"*.
*   **Không quy định Ràng buộc định dạng (Constraints & Format):** Không chỉ định rõ tiêu chuẩn tài liệu hóa (Javadoc) khiến AI sinh ra các đoạn văn giải thích dông dài, tự do, lập trình viên không thể tận dụng tính năng hiển thị tài liệu tự động của các IDE (như IntelliJ, Eclipse).

---

### 2. Nội dung Prompt tối ưu mới (Áp dụng cấu trúc 5 thành phần)

```text
[VAI TRÒ]
Hãy đóng vai trò là một Technical Lead kiêm Chuyên gia kỹ thuật phân tích nghiệp vụ hệ thống (System Artifact Expert) có hơn 10 năm kinh nghiệm xử lý mã nguồn cũ (Legacy Code).

[MỤC TIÊU]
Nhiệm vụ của bạn là giải mã luồng nghiệp vụ, tái cấu trúc đặt tên lại các biến vô nghĩa để làm sạch mã nguồn, đồng thời sinh tài liệu Javadoc đạt chuẩn và ghi chú nội bộ (inline comments) cho phương thức `cD` dưới đây.

[NGỮ CẢNH]
Đoạn mã này nằm trong module tính toán chiết khấu hóa đơn thuộc phân hệ Checkout của hệ thống E-commerce. Lập trình viên cũ đã nghỉ việc và để lại đoạn mã thô chưa được tài liệu hóa, gây rủi ro phát sinh lỗi hệ thống (Regression Bug) khi bảo trì.

[RÀNG BUỘC ÁNH XẠ NGHIỆP VỤ & KỸ THUẬT]
1. Ánh xạ biến (Business Dictionary Mapping): Bạn bắt buộc phải đổi tên các biến vô nghĩa sang tiếng Anh kỹ thuật tường minh dựa trên từ điển nghiệp vụ sau:
   - Biến `a`: Tổng giá trị đơn hàng gốc trước chiết khấu (Original Order Amount).
   - Biến `b`: Hạng thành viên của khách hàng (Membership Rank). Trong đó: `b = 1` tương ứng với hạng Bạc (Silver), `b = 2` tương ứng với hạng Vàng (Gold). Các giá trị khác không được hưởng chiết khấu thành viên.
   - Biến `c`: Trạng thái áp dụng Voucher miễn phí vận chuyển (Is Free Shipping Voucher Applied).
2. Tiêu chuẩn viết mã: 
   - Không làm thay đổi logic toán học gốc của hàm.
   - Sử dụng ngôn ngữ Java 17 chuẩn.
   - Sinh cấu trúc Javadoc chuẩn hóa (bao gồm các thẻ @param, @return, @throws nếu có).
   - Thêm comment inline giải thích tường minh tại các khối rẽ nhánh điều kiện phức tạp.

[ĐỊNH DẠNG ĐẦU RA]
Chỉ trả về duy nhất một khối mã nguồn (code block Java) hoàn chỉnh đã được refactor tên biến, đính kèm Javadoc và comment inline đầy đủ. Không viết thêm văn bản giải thích dông dài bên ngoài.

[MÃ NGUỒN GỐC CẦN XỬ LÝ]
public double cD(double a, int b, boolean c) {
    double d = a;
    if (b == 1) {
        d = a * 0.9;
    } else if (b == 2) {
        d = a * 0.8;
    }
    if (c) {
        d = d - 30000;
    }
    return d < 0 ? 0 : d;
}

package com.techshop.payment.validator;

/**
 * Lớp dịch vụ hỗ trợ tính toán chiết khấu và tổng giá trị đơn hàng cuối cùng.
 * Đảm bảo tối ưu hóa quyền lợi khách hàng dựa trên phân hạng thành viên và voucher đính kèm.
 *
 * @author System Artifact Expert
 * @version 1.0 (Refactored from Legacy cD method)
 * @since Java 17
 */
public class DiscountCalculator {

    /** Giá trị giảm trừ cố định (VND) của Voucher miễn phí vận chuyển */
    private static final double FREE_SHIPPING_DISCOUNT = 30000.0;
    
    /** Định mức chiết khấu 10% áp dụng cho khách hàng hạng Bạc (Silver) */
    private static final double SILVER_DISCOUNT_RATE = 0.9;
    
    /** Định mức chiết khấu 20% áp dụng cho khách hàng hạng Vàng (Gold) */
    private static final double GOLD_DISCOUNT_RATE = 0.8;

    /**
     * Tính toán tổng số tiền cuối cùng khách hàng phải thanh toán sau khi áp dụng
     * các chương trình chiết khấu thành viên và mã giảm giá vận chuyển.
     *
     * @param originalOrderAmount       Tổng giá trị hóa đơn gốc trước khi giảm giá (đơn vị: VND)
     * @param membershipRank            Mã phân hạng thành viên của khách hàng (1: Silver, 2: Gold, các mã khác: Khách hàng phổ thông)
     * @param isFreeShippingApplied    Cờ trạng thái xác định khách hàng có áp dụng Voucher miễn phí vận chuyển hay không
     * @return finalAmount              Tổng số tiền cuối cùng sau chiết khấu, đảm bảo không âm (>= 0.0)
     */
    public double calculateFinalOrderAmount(double originalOrderAmount, int membershipRank, boolean isFreeShippingApplied) {
        // Khởi tạo số tiền thanh toán bằng giá trị hóa đơn gốc
        double finalAmount = originalOrderAmount;

        /*
         * RẼ NHÁNH 1: Kiểm tra hạng thành viên để áp dụng chiết khấu đặc quyền (RBAC Loyalty)
         * - Hạng 1 (Silver): Giảm 10% trên tổng giá trị hóa đơn gốc.
         * - Hạng 2 (Gold): Giảm 20% trên tổng giá trị hóa đơn gốc.
         */
        if (membershipRank == 1) {
            finalAmount = originalOrderAmount * SILVER_DISCOUNT_RATE;
        } else if (membershipRank == 2) {
            finalAmount = originalOrderAmount * GOLD_DISCOUNT_RATE;
        }

        /*
         * RẼ NHÁNH 2: Áp dụng trừ khấu hao chi phí vận chuyển nếu khách hàng sở hữu voucher hợp lệ
         * Giảm trừ trực tiếp một lượng cố định là 30.000 VND vào tổng tiền hiện tại.
         */
        if (isFreeShippingApplied) {
            finalAmount = finalAmount - FREE_SHIPPING_DISCOUNT;
        }

        /*
         * KIỂM SOÁT BIÊN AN TOÀN DỮ LIỆU:
         * Phòng ngừa trường hợp giá trị đơn hàng nhỏ hơn tiền voucher giảm giá dẫn đến số tiền bị âm.
         * Nếu finalAmount < 0, cưỡng chế hệ thống trả về mức sàn bằng 0 để tránh lỗi hạch toán kế toán.
         */
        return finalAmount < 0 ? 0.0 : finalAmount;
    }
}