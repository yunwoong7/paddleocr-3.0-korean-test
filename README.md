<h2 align="center">
PaddleOCR 3.0 Korean Test
</h2>

<div align="center">
  <img src="https://img.shields.io/badge/python-3.10+-aff.svg"/>
  <img src="https://img.shields.io/badge/paddlepaddle-3.0.0-blue.svg"/>
  <img src="https://img.shields.io/badge/paddleocr-3.0.0-orange.svg"/>
  <a href="https://colab.research.google.com/github/yunwoong7/paddleocr-3.0-korean-test/blob/main/notebooks/PaddleOCR_3_0_Test.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>
</div>
Testing PaddleOCR 3.0 lineup (PP-OCRv5, PP-StructureV3, PaddleOCR-VL) for Korean text recognition.

<div align="center">
<img src="https://raw.githubusercontent.com/PaddlePaddle/PaddleOCR/main/docs/images/Banner.png" width="80%">
</div>

## PaddleOCR 3.0 Lineup

| Model | Description | Speed | Korean |
|-------|-------------|-------|--------|
| PP-OCRv5 | Text recognition, 109 languages | Fast | Good |
| PP-StructureV3 | Document layout analysis | Medium | Poor |
| PaddleOCR-VL | VLM-based document parsing | Slow (GPU required) | Excellent |

## Requirements

- Python 3.10+
- PaddlePaddle 3.0.0
- PaddleOCR 3.0.0
- CUDA 11.8+ (for GPU)

## Installation
```shell
# Check CUDA version
nvcc --version

# GPU version (CUDA 12.x)
python -m pip install paddlepaddle-gpu -i https://www.paddlepaddle.org.cn/packages/stable/cu126/
pip install "paddleocr[all]"

# CPU version
pip install paddlepaddle
pip install "paddleocr[all]"
```

## PP-OCRv5

PP-OCRv5 is the core OCR engine with 109 language support.
```python
from paddleocr import PaddleOCR

ocr = PaddleOCR(
    lang="korean",
    use_doc_orientation_classify=False,
    use_doc_unwarping=False,
    use_textline_orientation=False
)

result = ocr.predict(input="test_image.jpg")

for res in result:
    res.print()
    res.save_to_img("output")
    res.save_to_json("output")
```

<div align="center">
<img src="results/pp_ocrv5/test_image_3/test_image_3_ocr_res_img.jpg" width="80%">
</div>


Output:
```shell
['전세차량 계약서', '2000학년도 가을현장학습을 실시항에 있어 버스 전세차량을 다음과 같이 계약 체결한', ...]
```

## PP-StructureV3

PP-StructureV3 analyzes document layout and converts to Markdown/JSON.
```python
from paddleocr import PPStructureV3

structure = PPStructureV3(
    lang="korean",
    use_doc_orientation_classify=False,
    use_doc_unwarping=False
)

result = structure.predict(input="test_image.jpg")

for res in result:
    res.print()
    res.save_to_img("output")
    res.save_to_markdown("output")
```

> ⚠️ Korean document recognition is not good. Recommended for English/Chinese documents.

## PaddleOCR-VL

PaddleOCR-VL is a 0.9B Vision-Language Model for document understanding.
```python
from paddleocr import PaddleOCRVL

ocr_vl = PaddleOCRVL()  # No lang parameter needed

result = ocr_vl.predict(input="test_image.jpg")

for res in result:
    res.print()
    res.save_to_img("output")
    res.save_to_markdown("output")
```

<div align="center">
<img src="results/paddleocr_vl/test_image_4/test_image_4_layout_det_res.jpg" width="80%">
</div>

**Features:**

- Auto-detection of header, table, text regions
- Table conversion to HTML format
- 109 language auto-recognition
- CPU: ~10 min/image → **GPU required**

## Test Results Summary

| Model | Speed | Korean Recognition | Table Handling |
|-------|-------|-------------------|----------------|
| PP-OCRv5 | ⚡ Fast | ✅ Good | Text only |
| PP-StructureV3 | 🔵 Medium | ❌ Poor | Structure analysis |
| PaddleOCR-VL | 🐢 Slow | ✅ Excellent | HTML conversion |

## References

- [PaddleOCR GitHub](https://github.com/PaddlePaddle/PaddleOCR)
- [PaddleOCR 3.0 Technical Report](https://arxiv.org/abs/2507.05595)
- [PaddleOCR-VL Technical Report](https://arxiv.org/abs/2510.14528)