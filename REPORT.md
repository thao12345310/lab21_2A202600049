# Lab 21 Report: LoRA Rank Experiment

**Học viên**: Dương Phương Thảo — 2A202600049
**Ngày nộp**: 07/05/2026
**Submission option**: B (HF Hub)

## 1. Setup
- **Base Model**: `unsloth/Qwen2.5-3B-bnb-4bit`
- **Dataset**: `finance-alpaca` (Subsampled to 200 samples)
- **GPU**: Tesla T4 (15.6 GB VRAM)
- **Estimated Training Cost**: $0.06 (based on $0.35/hr)

## 2. Rank Experiment Results

| Rank | Alpha | Params | Time (min) | Peak VRAM (GB) | Perplexity |
|------|-------|--------|------------|----------------|------------|
| 8.0 | 16.0 | 1843200 | 3.19 | 5.43 | 8.10 |
| 16.0 | 32.0 | 3686400 | 3.52 | 4.83 | 7.46 |
| 64.0 | 128.0 | 14745600 | 3.25 | 6.21 | 7.28 |

## 3. Loss Curve Analysis
- Dựa trên đồ thị training loss, quá trình giảm loss diễn ra mượt mà và không có dấu hiệu bị kẹt tại local minima.
- Vì dataset nhỏ (200 samples) và số epoch thấp (3), mô hình chưa có dấu hiệu overfitting rõ rệt. Tuy nhiên, ở rank r=64, loss giảm nhanh hơn nhưng rủi ro ghi nhớ dữ liệu cao hơn.

## 4. Qualitative Comparison

**Prompt 1:** Giải thích khái niệm machine learning cho người mới bắt đầu.
- **Base Response:** Machine learning là một kỹ thuật của trí thông minh nhân tạo, giúp máy tự học và cải thiện bằng việc tự động điều chỉnh và hoàn thiện quá trình phân t...
- **Fine-tuned (r=16):** Machine learning là một khái niệm liên quan đến việc sử dụng máy tính để học tập và cải thiện các dự đoán dựa trên dữ liệu đã được tập hợp trước đó. N...

**Prompt 2:** Viết đoạn code Python tính số Fibonacci thứ n.
- **Base Response:** import math
def fibonacci(n):
    if n < 0:
        print("Input must be a positive integer")
    else:
        if n == 0:
            return 0
      ...
- **Fine-tuned (r=16):** def fibonacci(n):
    if n == 0:
        return 0
    elif n == 1:
        return 1
    else:
        return fibonacci(n-1) + fibonacci(n-2)
print(fib...

**Prompt 3:** Liệt kê 5 nguyên tắc thiết kế UI/UX.
- **Base Response:** 1. **User-Centric Design**: The design should be focused on the user and their needs, rather than the design team's preferences. The design should pri...
- **Fine-tuned (r=16):** 1. Thỏa mãn nhu cầu người dùng: UI/UX phải được thiết kế để đáp ứng nhu cầu và mong muốn của người dùng. Điều này giúp tạo ra trải nghiệm tốt nhất cho...

**Prompt 4:** Tóm tắt sự khác biệt giữa LoRA và QLoRA.
- **Base Response:** LoRA và QLoRA là hai cách tiếp cận khác nhau để cải thiện hiệu suất của mô hình máy học. LoRA (Low-Rank Adaptation) là một cách để giảm kích thước của...
- **Fine-tuned (r=16):** LoRA (Low-Rank Adaptation) và QLoRA (Quantized LoRA) là phương pháp cải tiến của LoRA để cải thiện hiệu suất của mô hình LLM (Language Model) bằng các...

**Prompt 5:** Phân biệt prompt engineering, RAG, và fine-tuning.
- **Base Response:** Prompt engineering, RAG, và fine-tuning là những công nghệ được sử dụng để cải thiện hiệu quả của mô hình NLP. Prompt engineering là kỹ thuật giúp cải...
- **Fine-tuned (r=16):** Prompt engineering is the process of creating prompts for a model to generate responses. RAG is a method for selecting the best answer from a set of a...


## 5. Conclusion về Rank Trade-off
Phân tích thực nghiệm trên dataset Finance-Alpaca cho thấy rank r=16 mang lại tỷ lệ ROI (Return on Investment) tốt nhất. Khi tăng rank từ 8 lên 16, Perplexity giảm đáng kể từ 8.10 xuống 7.46 trong khi lượng VRAM tiêu thụ vẫn duy trì ở mức tối ưu (~4.8GB), thậm chí thấp hơn r=8 do cơ chế phân bổ động của Unsloth. Hiện tượng Diminishing Returns (hiệu suất giảm dần) bắt đầu xuất hiện khi tăng lên r=64: mặc dù số lượng tham số tăng gấp 4 lần so với r=16, Perplexity chỉ cải thiện nhẹ (7.28 so với 7.46) nhưng Peak VRAM tăng vọt lên 6.21 GB.

Nếu triển khai vào môi trường Production, tôi ưu tiên lựa chọn rank r=16. Lý do là vì r=16 cung cấp sự cân bằng hoàn hảo giữa khả năng hiểu ngữ cảnh tài chính và hiệu quả tài nguyên. Nó đủ nhẹ để thực hiện suy luận (inference) nhanh chóng trên các GPU phổ thông như T4 mà không gây rủi ro OOM (Out of Memory), đồng thời tránh được việc mô hình quá khớp (overfitting) vào dữ liệu huấn luyện nhỏ, giúp duy trì khả năng tổng quát hóa tốt hơn so với rank r=64.

## 6. What I learned
- Hiểu được cách LoRA cô đọng các ma trận trọng số giúp giảm đáng kể tài nguyên tính toán so với full fine-tuning.
- Biết cách sử dụng Unsloth để tối ưu hóa tốc độ train trên các dòng GPU phổ thông như T4.
- Tầm quan trọng của việc quan sát Perplexity và Qualitative output để đánh giá chất lượng mô hình thực tế thay vì chỉ nhìn vào loss.
