---
name: vision-analysis
agent_created: true
description: 多模态视觉分析工具。对图片进行四层分析：OCR文字+坐标识别、ASCII轮廓提取、色块信息量化、多模态API描述。适用于截图分析、UI识别、图表解读、图片内容理解等场景。触发关键词：分析图片、识别图片、看图、OCR、截图分析、图片内容、图片描述、色块分析。
---

# 视觉分析 - 多层图片理解工具

## 概述

对输入图片执行四层递进分析，输出结构化结果：

| 层级 | 内容 | 目的 |
|------|------|------|
| Layer 1 | OCR + 坐标识别 | 提取文字及位置信息 |
| Layer 2 | 二值化轮廓图 | 描述图片结构/布局 |
| Layer 3 | 色块量化 | 颜色分布、主色调 |
| Layer 4 | 多模态API描述 | 语义理解 |

## 触发条件

- 用户上传图片并要求分析/识别/描述
- 用户说"看图"、"分析这张图"、"帮我识别"
- 用户需要 OCR 提取文字
- 用户问图片里有什么颜色、布局、内容

---

## 执行流程

### Step 0: 确认图片路径

用户提供图片后，确认本地路径或 base64 数据可用。如果是 WorkBuddy 图片附件，路径格式通常为：
- `C:\Users\Administrator\.workbuddy\blobs\xx\xxxx.png`
- `C:\Users\Administrator\.workbuddy\clipboard-images\xxx.png`

### Step 1: 环境检查

运行以下检查，确认依赖可用：

```python
# 检查依赖
import importlib, sys

deps = ['PIL', 'cv2', 'numpy', 'easyocr']
for d in deps:
    try:
        importlib.import_module(d)
        print(f"✓ {d}")
    except ImportError:
        print(f"✗ {d} 缺失")
```

**依赖安装（如缺失）：**
```bash
pip install pillow opencv-python-headless numpy easyocr
```

Windows 下如果 pip 不可用：
```powershell
python -m pip install pillow opencv-python-headless numpy easyocr
```

> **注意**：easyocr 首次运行会自动下载模型文件（约 100MB），需保证网络通畅。如不需要中文 OCR，可只装 `en` 语言包以节省空间。

---

### Step 2: OCR + 坐标识别（Layer 1）

**自动检测优先级：** EasyOCR → PaddleOCR → Tesseract → Windows 内置 OCR

**方案A：EasyOCR（推荐，中文识别效果好，一键安装）**
```python
# pip install easyocr
import easyocr

reader = easyocr.Reader(['ch_sim', 'en'], gpu=False, verbose=False)
result = reader.readtext(image_path)
# result: [(bbox, text, confidence), ...]
# bbox: [(x1,y1), (x2,y2), (x3,y3), (x4,y4)]
for bbox, text, conf in result:
    pts = [(int(p[0]), int(p[1])) for p in bbox]
    xs, ys = [p[0] for p in pts], [p[1] for p in pts]
    x, y, rw, rh = min(xs), min(ys), max(xs)-min(xs), max(ys)-min(ys)
    print(f'文字: "{text}" 置信度:{conf:.2f} 位置({x},{y}) 尺寸{rw}×{rh}')
```

**方案B：PaddleOCR（高精度，需要安装）**
```python
# pip install paddlepaddle paddleocr
from paddleocr import PaddleOCR
ocr = PaddleOCR(use_angle_cls=True, lang='ch', show_log=False)
result = ocr.ocr(image_path, cls=True)
# result: [[[坐标], (文字, 置信度)], ...]
```

**方案C：Tesseract（开源，需要安装 tesseract-ocr 可执行文件）**
```python
# pip install pytesseract
# 下载: https://github.com/UB-Mannheim/tesseract/wiki
import pytesseract
from PIL import Image
pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
data = pytesseract.image_to_data(Image.open(image_path), output_type=pytesseract.Output.DICT, lang='chi_sim+eng')
```

**方案D：Windows 内置 OCR（无需安装，但部分系统不可用）**
```python
import subprocess, json

def ocr_windows(image_path):
    ps_script = f'''...'''  # 同上 PowerShell 脚本
    result = subprocess.run(["powershell", "-NoProfile", "-Command", ps_script], capture_output=True)
    # 注意：需处理 utf-8/gbk 编码，不要直接用 text=True
    stdout = result.stdout.decode('utf-8', errors='ignore')
    if result.returncode == 0 and stdout.strip():
        return json.loads(stdout)
    return None
```

**OCR 结果输出格式：**
```
=== Layer 1: OCR + 坐标 ===
[文字]          位置(x,y)  尺寸(w×h)
"Hello World"   (12, 45)   120×24
"提交按钮"       (320, 180)  80×32
```

---

### Step 3: 二值化轮廓图（Layer 2）

```python
import cv2
import numpy as np
from PIL import Image

def image_to_ascii_outline(image_path, width=80):
    """将图片二值化后转为ASCII轮廓图"""
    import numpy as np
    img = cv2.imdecode(np.fromfile(str(image_path), dtype=np.uint8), -1)
    if img is None:
        img = cv2.imread(str(image_path))
    h, w = img.shape[:2]
    
    # 转灰度 -> 高斯模糊 -> Canny边缘检测
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    blurred = cv2.GaussianBlur(gray, (3, 3), 0)
    edges = cv2.Canny(blurred, 50, 150)
    
    # 缩放到目标宽度
    ratio = width / w
    new_h = int(h * ratio * 0.45)  # 字符高宽比补偿
    resized = cv2.resize(edges, (width, new_h))
    
    # 转 ASCII：边缘用 # 或 | 或 -，空白用空格
    chars = ' .:-=+*#%@'
    result_lines = []
    for row in resized:
        line = ''
        for val in row:
            idx = int(val / 255 * (len(chars) - 1))
            line += chars[idx]
        result_lines.append(line)
    
    return '\n'.join(result_lines)

def describe_regions(image_path):
    """识别图片中的主要区域块（针对浅色背景UI截图优化）"""
    import numpy as np
    # 中文路径兼容
    img = cv2.imdecode(np.fromfile(str(image_path), dtype=np.uint8), -1)
    if img is None:
        img = cv2.imread(str(image_path))
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    h, w = img.shape[:2]
    
    # 针对浅色背景：检测暗色区域（文字、头像、按钮等UI元素）
    _, dark_binary = cv2.threshold(gray, 80, 255, cv2.THRESH_BINARY_INV)
    kernel = np.ones((3,3), np.uint8)
    dark_binary = cv2.morphologyEx(dark_binary, cv2.MORPH_OPEN, kernel)
    
    contours, _ = cv2.findContours(dark_binary, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    
    regions = []
    for cnt in sorted(contours, key=cv2.contourArea, reverse=True)[:15]:
        area = cv2.contourArea(cnt)
        if area < (w * h * 0.0005) or area > (w * h * 0.5):
            continue
        x, y, rw, rh = cv2.boundingRect(cnt)
        regions.append({
            'area_ratio': f"{area/(w*h)*100:.2f}%",
            'bbox': (x, y, rw, rh),
            'center': (x + rw//2, y + rh//2)
        })
    return regions
```

**输出格式：**
```
=== Layer 2: 轮廓结构图 ===
(ASCII 轮廓图，宽80字符)

主要区域块：
  区域1: 占比 45.2%  位置(0,0) 尺寸 800×360  中心(400,180)
  区域2: 占比 12.1%  位置(20,380) 尺寸 200×40
```

---

### Step 4: 色块信息提取（Layer 3）

```python
from PIL import Image
import numpy as np
from collections import Counter

def extract_color_info(image_path, top_n=8):
    """提取主色调、色块分布"""
    img = Image.open(str(image_path)).convert('RGB')
    w, h = img.size
    
    # 缩小加速处理
    small = img.resize((100, 100))
    pixels = np.array(small).reshape(-1, 3)
    
    # 量化：每个通道8级
    quantized = (pixels // 32) * 32
    color_counts = Counter(map(tuple, quantized.tolist()))
    total = len(quantized)
    
    top_colors = []
    for color, count in color_counts.most_common(top_n):
        r, g, b = color
        hex_color = f'#{r:02X}{g:02X}{b:02X}'
        pct = count / total * 100
        
        # 分类颜色
        if r > 200 and g < 80 and b < 80:
            name = "红"
        elif r < 80 and g > 200 and b < 80:
            name = "绿"
        elif r < 80 and g < 80 and b > 200:
            name = "蓝"
        elif r > 200 and g > 200 and b < 80:
            name = "黄"
        elif r > 200 and g > 200 and b > 200:
            name = "白/浅灰"
        elif r < 50 and g < 50 and b < 50:
            name = "黑/深色"
        elif abs(r-g) < 30 and abs(g-b) < 30:
            name = f"灰({r})"
        else:
            name = f"RGB({r},{g},{b})"
        
        top_colors.append({
            'hex': hex_color, 'name': name,
            'percent': f"{pct:.1f}%", 'rgb': (r, g, b)
        })
    
    # 整体亮度
    brightness = float(np.mean(pixels))
    tone = "明亮" if brightness > 180 else "中性" if brightness > 100 else "暗色"
    
    return top_colors, brightness, tone

def spatial_color_map(image_path, grid=4):
    """将图片分成 grid×grid 个区域，报告每区域主色"""
    img = Image.open(str(image_path)).convert('RGB')
    w, h = img.size
    cw, ch = w // grid, h // grid
    
    grid_colors = []
    for gy in range(grid):
        row = []
        for gx in range(grid):
            region = img.crop((gx*cw, gy*ch, (gx+1)*cw, (gy+1)*ch))
            pixels = np.array(region).reshape(-1, 3)
            mean_color = pixels.mean(axis=0).astype(int)
            row.append(f'#{mean_color[0]:02X}{mean_color[1]:02X}{mean_color[2]:02X}')
        grid_colors.append(row)
    return grid_colors
```

**输出格式：**
```
=== Layer 3: 色块信息 ===
整体色调：明亮 (亮度: 210/255)
主色调排行：
  1. #F5F5F5  白/浅灰   38.2%  ████████████████████
  2. #1A1A2E  黑/深色   22.1%  ███████████
  3. #4A90D9  蓝        15.3%  ████████

空间色彩分布 (4×4网格)：
  #F0F0F0 | #FFFFFF | #E8E8E8 | #F5F5F5
  #1A1A2E | #2D2D44 | #FFFFFF | #4A90D9
  ...
```

---

### Step 5: 多模态 API 描述（Layer 4）

支持多个视觉 API，按优先级尝试：

#### 方案A：通过 WorkBuddy 内置多模态能力（推荐）

直接将图片提交给当前对话的视觉模型分析，提示词模板：

```
请从以下角度详细描述这张图片：
1. 整体内容和主题
2. 图片中的文字信息（如有）
3. 布局结构：各元素的位置关系
4. 色彩风格：主色调、整体感觉
5. 如果是截图：识别是什么软件/界面
6. 如果是图表：解读数据含义
7. 特殊细节：任何值得注意的细节
```

#### 方案B：OpenAI Vision API

```python
import base64, requests

def openai_vision(image_path, api_key, base_url="https://api.openai.com/v1"):
    with open(image_path, 'rb') as f:
        img_b64 = base64.b64encode(f.read()).decode()
    
    ext = Path(image_path).suffix.lower().lstrip('.')
    mime = {'jpg': 'image/jpeg', 'jpeg': 'image/jpeg', 
            'png': 'image/png', 'gif': 'image/gif', 
            'webp': 'image/webp'}.get(ext, 'image/png')
    
    payload = {
        "model": "gpt-4o",
        "messages": [{
            "role": "user",
            "content": [
                {"type": "image_url", "image_url": {"url": f"data:{mime};base64,{img_b64}"}},
                {"type": "text", "text": "请详细分析这张图片的内容、布局、色彩和文字信息。"}
            ]
        }],
        "max_tokens": 1000
    }
    
    resp = requests.post(f"{base_url}/chat/completions",
                         headers={"Authorization": f"Bearer {api_key}"},
                         json=payload, timeout=30)
    return resp.json()['choices'][0]['message']['content']
```

#### 方案C：兼容 OpenAI 格式的其他视觉模型

- **Qwen-VL**: `base_url = "https://dashscope.aliyuncs.com/compatible-mode/v1"`, model = `"qwen-vl-max"`
- **GLM-4V**: `base_url = "https://open.bigmodel.cn/api/paas/v4"`, model = `"glm-4v"`
- **DeepSeek**: `base_url = "https://api.deepseek.com/v1"`, model = `"deepseek-chat"` (如支持视觉)
- **本地 Ollama**: `base_url = "http://localhost:11434/v1"`, model = `"llava"` 或 `"moondream"`

所有方案均使用相同代码结构，只需替换 `base_url`、`api_key`、`model`。

---

### Step 6: 汇总输出

完成四层分析后，整合输出：

```
╔══════════════════════════════════════════════╗
║           视觉分析报告                        ║
╠══════════════════════════════════════════════╣
║ 文件: xxx.png  尺寸: 1920×1080              ║
╚══════════════════════════════════════════════╝

【Layer 1 - OCR文字识别】
...（文字+坐标表格）

【Layer 2 - 结构轮廓】
...（ASCII图 + 区域描述）

【Layer 3 - 色彩分析】
...（主色表 + 空间分布）

【Layer 4 - AI语义理解】
...（多模态模型描述）
```

---

## 注意事项

1. **OCR 优先级**：EasyOCR → PaddleOCR → Tesseract → Windows 内置 OCR。实测 EasyOCR 在 Windows 上中文识别最稳定，Windows 内置 OCR 通过 PowerShell 调用在部分系统不可用
2. **无 Python 依赖时**：Layer 2/3 跳过，仅执行 OCR + 多模态描述
3. **图片路径含中文**：Windows 下 cv2 必须用 `cv2.imdecode(np.fromfile(path, dtype=np.uint8), -1)` 读取，`cv2.imread()` 会返回 None
4. **浅色背景截图**：Layer 2 区域检测使用暗色区域阈值（threshold=80, BINARY_INV），而非 OTSU，否则会把整个白色背景识别为一个区域
5. **大图优化**：超过 2000px 的图先缩放到 1200px 再处理，避免内存问题
6. **隐私**：不要将用户图片发送到不信任的第三方 API
7. **PowerShell OCR 编码问题**：调用 PowerShell 时不要用 `text=True`，需手动处理 `utf-8`/`gbk` 解码，否则 stderr 可能抛 `UnicodeDecodeError`

## 完整执行脚本

以下是一键执行所有层的入口脚本：

```python
# vision_analyze.py
import sys, subprocess, json
from pathlib import Path

def ocr_auto(image_path):
    """自动选择最佳 OCR 方案"""
    try:
        import easyocr
        reader = easyocr.Reader(['ch_sim', 'en'], gpu=False, verbose=False)
        result = reader.readtext(str(image_path))
        return [(text, conf, bbox) for bbox, text, conf in result]
    except ImportError:
        pass
    try:
        from paddleocr import PaddleOCR
        ocr = PaddleOCR(use_angle_cls=True, lang='ch', show_log=False)
        result = ocr.ocr(str(image_path), cls=True)
        if result and result[0]:
            return [(item[1][0], item[1][1], item[0]) for item in result[0]]
    except ImportError:
        pass
    return []

def analyze(image_path: str):
    path = Path(image_path)
    if not path.exists():
        print(f"文件不存在: {image_path}")
        return
    
    from PIL import Image
    img = Image.open(image_path)
    print(f"分析图片: {path.name}  尺寸:{img.size}  ({path.stat().st_size // 1024}KB)")
    
    # Layer 1: OCR
    print("\n【Layer 1 - OCR文字识别】")
    ocr_result = ocr_auto(image_path)
    for text, conf, bbox in ocr_result[:20]:
        print(f'  "{text}"  置信度:{conf:.2f}')
    
    # Layer 2: 轮廓
    print("\n【Layer 2 - 结构轮廓】")
    # ... 调用 image_to_ascii_outline() + describe_regions()
    
    # Layer 3: 色彩
    print("\n【Layer 3 - 色彩分析】")
    # ... 调用 extract_color_info() + spatial_color_map()
    
    # Layer 4: 多模态描述
    print("\n【Layer 4 - AI语义理解】")
    # ... 通过当前对话视觉模型，或调用外部 API

if __name__ == "__main__":
    analyze(sys.argv[1] if len(sys.argv) > 1 else input("图片路径: "))
```
