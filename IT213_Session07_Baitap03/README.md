# BÀI 3: Đọc hiểu & Dò lỗi - Khắc phục lỗi chia nhỏ văn bản sai cách (Bad Chunking Strategy)

**Phân tích lỗi sai & Hiện tượng:**
*   **Lỗi Chunk Size quá nhỏ (100 tokens):** Khối lượng 100 tokens là quá ngắn (chỉ khoảng 75 từ). Với đặc thù của Guideline bảo hành CRM, các câu điều kiện xử lý thường mang tính liên kết logic phức tạp và dài dòng (Ví dụ: *"Nếu khách mua máy trong 7 ngày đầu... và bị lỗi phần cứng phần mềm... thì quản lý sẽ thu hồi và đổi sang máy mới..."*). Việc chặt tài liệu làm các mảnh 100 token khiến các chuỗi logic này bị vỡ vụn hoàn toàn, không một khối chunk nào chứa đủ toàn vẹn cặp "Nguyên nhân - Hệ quả".
*   **Hiện tượng tại Ranh giới phân cắt (Boundary Phenomenon) và Mất mát ngữ nghĩa (Semantic loss):** Khi chia văn bản không có vùng gối nối phụ (Overlap/Min boundaries buffer), con dao cắt phân mảnh sẽ chém thẳng vào giữa một câu văn hay một đoạn văn. Ví dụ, Chunk 1 kết thúc ở *"Nếu thiết bị bị sọc màn hình sau 7 ngày mua thì"*, và Chunk 2 bắt đầu bằng *"được đổi mới hay sửa chữa"*. Khi đó, dữ liệu nhúng (Embedding) của từng chunk bị sai lệch hoàn toàn ngữ nghĩa gốc. Lúc user đưa câu hỏi, thuật toán Cosine Similarity không tìm thấy Chunk nào có độ tương đồng đủ cao nên LLM kết luận là "Tài liệu không đề cập".

**Giải pháp cấu hình Chunking tối ưu:**
1.  **Tăng kích thước Chunk (Chunk Size):** Nâng từ 100 lên khoảng **800 tokens**. Mức này đảm bảo một Chunk có thể bao hàm được 1-2 đoạn văn (paragraph) chứa trọn vẹn ngữ cảnh của một hay hai chính sách CRM liên tiếp.
2.  **Cấu trúc lại Tham số tối ưu theo chuẩn:** Trong constructor của `TokenTextSplitter` của Spring AI `(chunkSize, minChunkSizeChars, minChunkLengthToEmbed, maxNumChunks, keepSeparator)`, ta nâng `chunkSize = 800` để chứa đủ thông tin và quan trọng nhất là đưa `minChunkSizeChars = 350`. Thông số `minChunkSizeChars` đóng vai trò duy trì một giới hạn an toàn dưới cùng, hạn chế những mẫu chunk rác bị cắt vỡ quá ngắn ở cuối câu/cuối đoạn, từ đó đóng vai trò tương tự như việc bảo vệ sự liên tục và tránh đứt quãng ngữ nghĩa ở các ranh giới mép cắt.

**Mã nguồn Java đề xuất sau khi refactor:**

```java
@Service
public class DocumentIngestionService {
    @Autowired 
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        // Sử dụng cấu hình tối ưu để tránh semantic loss:
        // - chunkSize = 800: Đủ sức chứa cấu trúc ngữ nghĩa đầy đủ của rules/policies.
        // - minChunkSizeChars = 350: Đảm bảo các đoạn văn cắt ra không bị quá vụn ở ranh giới mép.
        // - minChunkLengthToEmbed = 5: Loại bỏ mảnh vụn siêu nhỏ rác.
        // - maxNumChunks = 10000: Hỗ trợ tài liệu dài 10,000 từ.
        // - keepSeparator = true: Giữ lại token phân trang để nối context mượt hơn.
        TokenTextSplitter splitter = new TokenTextSplitter(800, 350, 5, 10000, true);
        List<Document> splitDocs = splitter.apply(rawDocs);

        vectorStore.accept(splitDocs);
    }
}
```
