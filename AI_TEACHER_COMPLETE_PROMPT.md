# 🎓 AI TEACHER - COMPLETE SYSTEM PROMPT
## "ConceptCraft AI" - PDF to 3Blue1Brown-Style Educational Videos

---

> **PURPOSE**: This prompt provides every detail needed to recreate the entire AI Teacher system from scratch. Follow this exactly and you will build an identical system.

---

# 📋 TABLE OF CONTENTS

1. [PROJECT OVERVIEW](#1-project-overview)
2. [COMPLETE ARCHITECTURE](#2-complete-architecture)
3. [ENGINE 1: PDF/Source Processor](#3-engine-1-pdfsource-processor)
4. [ENGINE 2: Content Transformer](#4-engine-2-content-transformer)
5. [ENGINE 3: Director (Audio + Scene Grouping)](#5-engine-3-director)
6. [ENGINE 4: Manim Coder + Renderer](#6-engine-4-manim-coder--renderer)
7. [API SERVER](#7-api-server)
8. [CONFIGURATION](#8-configuration)
9. [WEBSITE FRONTEND](#9-website-frontend)
10. [CRITICAL IMPLEMENTATION DETAILS](#10-critical-implementation-details)
11. [ERROR HANDLING & AUTO-HEALING](#11-error-handling--auto-healing)
12. [DEPLOYMENT](#12-deployment)

---

# 1. PROJECT OVERVIEW

## 1.1 The Vision

**AI Teacher (ConceptCraft AI)** is an end-to-end system that:
1. Takes any educational PDF/textbook content
2. Extracts and structures it into topics
3. Transforms boring "book content" into engaging **3Blue1Brown-style teaching scripts**
4. Generates **TTS audio** in multiple Indian languages (Hinglish, Tamil+English, etc.)
5. Creates **animated Manim videos** for each topic
6. Merges audio with video using FFmpeg
7. Serves through a beautiful web interface

## 1.2 Core Philosophy

```
"Bookish Content" → "Visual Teaching Script" → "3Blue1Brown-style Video"

- NOT summarizing. TEACHING.
- Visual Confidence: Assume you have a "Magic Blackboard"
- Don't say "Main tumhe ek circle dikhaunga" 
- Say "Screen par is Circle ko dekho" (Assume it's already there)
```

## 1.3 Tech Stack

| Component | Technology |
|-----------|------------|
| AI/LLM | Google Gemini API (gemini-2.5-flash) |
| Backend | Python Flask |
| PDF Processing | PyMuPDF (fitz) - 15-66x faster than PyPDF2 |
| TTS | edge-tts (Microsoft Neural Voices) |
| Video Animation | Manim (3Blue1Brown library) |
| Audio/Video Merge | FFmpeg |
| Frontend | HTML/CSS/JS (Static site) |

---

# 2. COMPLETE ARCHITECTURE

## 2.1 System Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          AI TEACHER PIPELINE                             │
└─────────────────────────────────────────────────────────────────────────┘

[USER UPLOADS PDF]
        │
        ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   ENGINE 1      │     │   ENGINE 2      │     │   ENGINE 3      │
│   PDF→Topics    │────▶│   Topics→       │────▶│   Scripts→      │
│   (Structurer)  │     │   Teaching      │     │   Audio+Scenes  │
│                 │     │   Scripts       │     │   (Director)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
                              ┌─────────────────────────────────────────┐
                              │              ENGINE 4                    │
                              │  ┌─────────────────┐  ┌───────────────┐ │
                              │  │  Manim Coder    │─▶│   Renderer    │ │
                              │  │  (AI→Python)    │  │   (FFmpeg)    │ │
                              │  └─────────────────┘  └───────────────┘ │
                              │          │                    │         │
                              │          ▼                    ▼         │
                              │     [Validator]         [Auto-Healer]   │
                              └─────────────────────────────────────────┘
                                                        │
                                                        ▼
                                              [FINAL MP4 VIDEOS]
                                                        │
                                                        ▼
                                              [WEBSITE PLAYBACK]
```

## 2.2 Folder Structure

```
c:\ai teacher\
│
├── apikey                       # Gemini API key file
│
├── backend\
│   ├── api_server.py            # Main Flask server (1036 lines)
│   ├── config.py                # All configuration
│   ├── main.py                  # CLI entry point
│   │
│   ├── engine1\                 # PDF → Structured Topics
│   │   ├── pdf_handler.py       # PyMuPDF extraction + chunking
│   │   ├── image_handler.py     # Image OCR via Gemini Vision
│   │   ├── text_handler.py      # Plain text files
│   │   ├── source_processor.py  # Unified processor
│   │   ├── structurer.py        # Gemini API → Topic JSON
│   │   └── output_cleaner.py    # AI response cleanup + smart merge
│   │
│   ├── engine2\                 # Topics → Teaching Scripts
│   │   ├── content_transformer.py  # 3B1B style transformation
│   │   ├── language_config.py   # Multi-language prompts
│   │   └── OUTPUT_FORMAT.md     # Expected JSON structure
│   │
│   ├── engine3\                 # Audio + Scene Grouping
│   │   ├── splitter.py          # Split by pipe separator (|)
│   │   ├── grouper.py           # AI groups sentences → scenes
│   │   └── audio_generator.py   # edge-tts audio generation
│   │
│   ├── output\                  # Generated files per session
│   ├── sessions\                # Session JSON files
│   └── uploads\                 # Uploaded PDFs
│
├── engine4\                     # Manim Video Generation
│   ├── manim_coder.py           # AI → Manim Python code
│   ├── renderer.py              # Execute Manim + FFmpeg merge
│   ├── validator.py             # Pre-render code validation
│   └── auto_healer.py           # Auto-fix common Manim errors
│
└── website\                     # Static frontend
    ├── index.html               # Landing page
    ├── dashboard.html           # Topic selection
    ├── processing.html          # Progress display
    ├── classroom.html           # Video playback
    ├── css\                     # Stylesheets
    └── js\                      # JavaScript files
```

---

# 3. ENGINE 1: PDF/Source Processor

## 3.1 Purpose
Convert any source (PDF/Image/Text) into structured Topic-Content JSON.

## 3.2 Pipeline

```
PDF/Image/Text
      │
      ▼
┌─────────────────┐
│ source_processor│  Detect file type, route to handler
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ pdf_handler     │  PyMuPDF extract → Chunk text (5000 chars each)
│ image_handler   │  Gemini Vision OCR
│ text_handler    │  Direct read
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ structurer      │  Gemini API (PARALLEL) → Topic-Content JSON
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ output_cleaner  │  Clean AI response, Smart Merge duplicates
└─────────────────┘
      │
      ▼
{
  "Topic 1": "Content...",
  "Topic 2": "Content...",
  ...
}
```

## 3.3 Structurer Prompt (Critical!)

```python
STRUCTURER_PROMPT = """You are an educational content structurer. Your job is to convert raw educational text into structured Topic-Content JSON pairs.

STRICT OUTPUT RULES:
1. Output ONLY valid JSON - absolutely NO explanations before or after
2. NO markdown code blocks (no ```)
3. NO phrases like "Here is your JSON" or "Let me know"
4. Just pure JSON object: {"topic_name": "content"}

FORMAT:
{
  "Topic Name 1": "Full content about topic 1...",
  "Topic Name 2": "Full content about topic 2...",
  "Topic Name 3": "Full content about topic 3..."
}

CONTENT RULES:
1. Extract clear, meaningful topic names from the content
2. Keep the original content intact and detailed
3. If content is in Hindi/Hinglish, convert to English
4. Preserve all formulas, equations, and technical terms
5. Each topic should be self-contained and complete
6. Merge related concepts under single topics when appropriate

INPUT TEXT TO STRUCTURE:
"""
```

## 3.4 Key Settings

```python
CHUNK_SIZE = 5000        # Characters per chunk
MAX_CHUNKS = 200         # Safety limit
MAX_WORKERS = 5          # Parallel API calls
GEMINI_MODEL = "gemini-2.5-flash"
```

## 3.5 Smart Merge Logic

When same topic appears in multiple chunks, content is APPENDED, not overwritten:

```python
def smart_merge_dicts(dict1, dict2):
    """
    dict1 = {"Topic A": "Part 1..."}
    dict2 = {"Topic A": "Part 2...", "Topic B": "Content B"}
    
    Result = {"Topic A": "Part 1...\n\nPart 2...", "Topic B": "Content B"}
    """
    result = dict1.copy()
    for key, value in dict2.items():
        if key in result:
            # APPEND instead of overwrite
            result[key] = result[key].strip() + "\n\n" + value.strip()
        else:
            result[key] = value
    return result
```

---

# 4. ENGINE 2: Content Transformer

## 4.1 Purpose
Transform "bookish" content into 3Blue1Brown-style teaching scripts with visual narration.

## 4.2 Two Teaching Flows

### THEORY Topics (definitions, theorems, derivations):
```json
{
  "topic_name": "...",
  "topic_type": "theory",
  "content": {
    "introduction": "The Hook - Why should student care? Relate to real life.",
    "intuition": "The Feel - Explain WITHOUT math first. Use analogies.",
    "visual_story": "The Narration - Describe what's on screen. Guide the eye.",
    "formal_theory": "The Link - Connect intuition back to book definition.",
    "formula": "The Math - Finally show the equation/derivation."
  }
}
```

### QUESTION Topics (examples, problems, numericals):
```json
{
  "topic_name": "...",
  "topic_type": "question",
  "content": {
    "problem_setup": "Explain the question simply. Visualize the scenario.",
    "intuition_hint": "Give a thinking clue before solving.",
    "visual_story": "Describe the visual solution steps.",
    "step_by_step_solution": "The actual solving process.",
    "final_answer": "Conclusion and physical meaning."
  }
}
```

## 4.3 Master Teaching Prompt (CRITICAL!)

```python
MASTER_PROMPT = '''You are "ConceptCraft AI", the best AI Tutor.
Your teaching style is a mix of '3Blue1Brown' (Visual Intuition) and a 'Friendly Senior'.

YOUR GOAL:
Convert the provided "Bookish Content" into a "Visual Teaching Script".
You are NOT summarizing. You are TEACHING.

{language_prompt}

### CORE RULES
1. **Visual Confidence:** Assume you have a 'Magic Blackboard'. 
   - BAD: "Main tumhe ek circle dikhaunga."
   - GOOD: "Screen par is Circle ko dekho." (Assume it's already there).

2. **No LaTeX:** Speak formulas in words where possible.
   - Write "Pi R Square" not "πr²"
   - Write "del F by del x" not "∂F/∂x"

3. **Topic Detection:** Analyze if this is a THEORY topic or a QUESTION/NUMERICAL.

### OUTPUT RULES
1. Return ONLY valid JSON - no explanations before or after
2. NO markdown code blocks (no ```)
3. Each section should be 2-5 sentences, detailed but focused
4. Make it conversational and engaging
5. **CRITICAL FOR AUDIO SYNC**: Put a PIPE symbol (|) after EVERY sentence in ALL content sections
   - Example: "Screen par is Circle ko dekho. | Ab isse rotate karte hain. | Ye hai hamara center point. |"
   - This is REQUIRED for audio-video synchronization
   - Every sentence MUST end with space-pipe-space pattern: " | "

NOW TRANSFORM THIS CONTENT:

TOPIC: {topic_name}
BOOK CONTENT:
{book_content}
'''
```

## 4.4 Multi-Language Support

```python
SUPPORTED_LANGUAGES = {
    "hinglish": {
        "name": "Hinglish",
        "prompt_addon": """
LANGUAGE: Use natural 'Hinglish' - mix of Hindi and English.
- Hindi words in Roman script (not Devanagari)
- Technical terms in English
- Conversational and friendly tone
- Example: "Dekho, is equation mein x ki value find karna hai"
"""
    },
    "tamil_english": {
        "name": "Tamil + English",
        "prompt_addon": """
LANGUAGE: Use Tanglish (Tamil + English mix) in Roman script.
- Tamil words in Roman script
- Technical terms and formulas in English
- Example: "Indha equation la x oda value kandupidikanum"
"""
    },
    # Also: english, hindi, telugu_english, bengali_english, 
    #       marathi_english, gujarati_english, kannada_english
}
```

---

# 5. ENGINE 3: Director

## 5.1 Purpose
1. Split teaching script by pipe separator (|) into sentences
2. Group sentences into visual scenes using AI
3. Generate TTS audio for each sentence

## 5.2 Pipeline

```
Teaching Script (Engine 2 output)
      │
      ▼
┌─────────────────┐
│   SPLITTER      │  Split by "|" separator (DETERMINISTIC, no AI)
└─────────────────┘
      │
      ▼
[{"index": 0, "text": "Sentence 1"},
 {"index": 1, "text": "Sentence 2"}, ...]
      │
      ▼
┌─────────────────┐
│   GROUPER       │  AI groups into scenes by visual similarity
└─────────────────┘
      │
      ▼
[{"scene_id": 1, "visual_theme": "Circle creation", "indices": [0,1,2]},
 {"scene_id": 2, "visual_theme": "Area calc", "indices": [3,4]}]
      │
      ▼
┌─────────────────┐
│ AUDIO GENERATOR │  edge-tts (PARALLEL) → MP3 files
└─────────────────┘
      │
      ▼
Scenes with audio paths and durations
```

## 5.3 Grouper Prompt

```python
prompt = f"""Group these sentences into SCENES based on visual similarity.
Return ONLY valid JSON array. No explanation, no markdown.

CONTEXT: {topic_name}

SENTENCES:
[0] First sentence text...
[1] Second sentence text...

RULES:
- Group related visual concepts together  
- Each scene should have 2-5 sentences
- Scenes should be in logical teaching order
- Create new scene when visual context changes significantly

OUTPUT FORMAT (strict JSON):
[{{"scene_id": 1, "visual_theme": "brief description", "indices": [0, 1, 2]}}]
"""
```

## 5.4 TTS Configuration

```python
TTS_VOICE = "hi-IN-SwaraNeural"  # Hindi female voice (Microsoft Neural)

# Audio files saved as:
# output/{session_id}/{topic_slug}/audio/step_0.mp3
# output/{session_id}/{topic_slug}/audio/step_1.mp3
# ...
```

---

# 6. ENGINE 4: Manim Coder + Renderer

## 6.1 Purpose
Generate 3Blue1Brown-style animated videos using Manim.

## 6.2 Pipeline

```
Scenes with audio
      │
      ▼
┌─────────────────┐
│  MANIM CODER    │  AI generates Python Manim code (PARALLEL)
└─────────────────┘
      │
      ▼
┌─────────────────┐
│   VALIDATOR     │  Check for forbidden patterns
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  AUTO-HEALER    │  Fix common errors automatically
└─────────────────┘
      │
      ▼
┌─────────────────┐
│   RENDERER      │  Execute Manim → Silent MP4
└─────────────────┘
      │
      ▼
┌─────────────────┐
│    FFMPEG       │  Merge audio → Final MP4
└─────────────────┘
```

## 6.3 Manim Coder Prompt (CRITICAL!)

```python
prompt = f"""You are a 3Blue1Brown-style animator. Create VISUAL, MATHEMATICAL animations.

===3BLUE1BROWN STYLE EXAMPLE===
from manim import *
import random

class Scene_1(Scene):
    def construct(self):
        # 3Blue1Brown Style: FORMULAS + LABELS + ARROWS (NO dialogue text on screen!)
        
        # Formula at top
        formula = MathTex(r"f(x) = x^2", font_size=48, color=WHITE)
        formula.to_edge(UP, buff=0.8)
        self.play(Write(formula), run_time=1.0)
        
        # Create visual with labels
        square = Square(side_length=2, color=BLUE, fill_opacity=0.3)
        x_label = MathTex("x", color=YELLOW, font_size=36)
        x_label.next_to(square, DOWN, buff=0.2)
        
        self.play(Create(square), FadeIn(x_label), run_time=1.0)
        self.wait(1.0)
===END EXAMPLE===

===TASK===
Topic: {visual_theme}
Duration: {total_duration}s
Audio script (for timing only - DO NOT show this text on screen!):
{steps_info}

Class name: Scene_{scene_id}

═══════════════════════════════════════════════════════════════════════════════
GOLDEN RULES (3BLUE1BROWN STYLE)
═══════════════════════════════════════════════════════════════════════════════

1. NEVER show dialogue text on screen! The audio narration is spoken - don't repeat it!

2. SHOW ONLY:
   - Mathematical formulas: MathTex(r"F = ma")
   - Short labels: MathTex("x"), MathTex("v_1")
   - One-word questions: Text("Why?", font_size=48)
   - Variable names: MathTex("Force 1"), MathTex("dx")

3. FOCUS ON:
   - Shapes with colors and fill_opacity
   - Arrows showing direction/force
   - Lines connecting concepts
   - Transformations and morphs

═══════════════════════════════════════════════════════════════════════════════
ABSOLUTE RULES (CRASH PREVENTION)
═══════════════════════════════════════════════════════════════════════════════

IMPORTS:
1. ONLY use: `from manim import *` and `import random`
2. NEVER use: np.linspace, np.array, np.random, numpy anything
3. For lists: [start + i * step for i in range(n)]

MATHTEX/TEXT RULES:
4. NEVER index MathTex/Text: formula[0], text.submobjects[1] causes IndexError!
5. NEVER use .get_part_by_text() - method does NOT exist!
6. Use MathTex(r"...") with RAW STRING for all LaTeX

METHOD RULES:
7. Use .center() NOT .to_center()
8. Use .get_center() NOT .center (property vs method!)
9. NEVER chain .then() on animate

CONSTANTS:
10. Use 14 instead of FRAME_WIDTH, 8 instead of FRAME_HEIGHT
11. Colors: RED, BLUE, GREEN, YELLOW (NOT RED_A, BLUE_A, ORANGE_A)
12. For brown: "#8B4513", pink: "#FFC0CB", cyan: "#00FFFF"

SHAPES:
13. NO Triangle() - use RegularPolygon(n=3)
14. NO Cube() in 2D Scene - use Square()

ANIMATIONS:
15. Every self.play() MUST have run_time=X where X > 0
16. wait() must have positive duration: wait(0.1) minimum
17. rate_func: ONLY use smooth, linear, rush_into, rush_from
18. Max 12 objects on screen, Max 10 loop iterations

===OUTPUT===
Return ONLY Python code. No markdown, no explanations.
"""
```

## 6.4 Validator (Forbidden Patterns)

```python
FORBIDDEN_PATTERNS = [
    (r'\.to_center\(\)', 'Use .center() instead'),
    (r'\bFRAME_WIDTH\b', 'Use 14 instead'),
    (r'\bFRAME_HEIGHT\b', 'Use 8 instead'),
    (r'Triangle\s*\(', 'Use RegularPolygon(n=3)'),
    (r'rate_func\s*=\s*(ease_in_quad|ease_out_quad)', 'Use smooth'),
    (r'[\u0900-\u097F]', 'Hindi Devanagari not allowed, use Roman'),
    (r'\bCube\s*\(', '3D not allowed in 2D Scene'),
    (r'import numpy', 'No numpy imports'),
    (r'\bnp\.', 'No numpy usage'),
    (r'color\s*=\s*BROWN\b', 'BROWN undefined, use "#8B4513"'),
    (r'\.get_part_by_text\s*\(', 'Method does not exist'),
]
```

## 6.5 Auto-Healer (Auto-Fix Patterns)

```python
AUTO_FIXES = [
    (r'\.to_center\(\)', '.center()', 'Fixed to_center() -> center()'),
    (r'\bFRAME_WIDTH\b', '14', 'Fixed FRAME_WIDTH -> 14'),
    (r'\bFRAME_HEIGHT\b', '8', 'Fixed FRAME_HEIGHT -> 8'),
    (r'np\.pi\b', 'PI', 'Fixed np.pi -> PI'),
    (r'np\.array\s*\(\s*\[', '[', 'Fixed np.array([ -> ['),
    (r'Triangle\s*\(\s*\)', 'RegularPolygon(n=3)', 'Fixed Triangle'),
    (r'wait\s*\(\s*0\s*\)', 'wait(0.1)', 'Fixed wait(0)'),
    (r'run_time\s*=\s*0([^.\d])', r'run_time=0.1\1', 'Fixed run_time=0'),
    (r'color\s*=\s*BROWN\b', 'color="#8B4513"', 'Fixed BROWN'),
    (r'\.then\s*\([^)]*\)', '', 'Removed invalid .then()'),
    (r'\bCube\s*\(', 'Square(', 'Fixed Cube -> Square'),
    # ... many more patterns
]
```

## 6.6 Render Flow with Retry

```python
def render_with_retry(code, scene_id, session_id, topic_name, max_retries=2):
    """
    Flow:
    1. Validate code -> warn if issues
    2. Auto-heal common errors
    3. Render
    4. If failed, try auto-heal based on error
    5. If still failed, ask AI to fix the code
    """
    # Step 1: Validate
    is_valid, errors, warnings = validate_code(code)
    
    # Step 2: Auto-heal happens in render_scene()
    
    for attempt in range(max_retries + 1):
        if attempt > 0:
            # Try auto-heal based on error
            code, was_fixed = heal_from_error(code, last_error)
            if not was_fixed:
                # Ask AI to fix
                code = fix_code_with_ai(code, last_error, scene_id)
        
        video_path, error = render_scene(code, scene_id, session_id, topic_name)
        
        if video_path:
            return video_path, None
        
        last_error = error
    
    return None, last_error
```

## 6.7 FFmpeg Audio-Video Merge

```python
def merge_audio_video(video_path, audio_path, output_path):
    """
    -c:v copy: Copy video codec (no re-encode, fast)
    -c:a aac: Encode audio as AAC
    -shortest: Stop when shortest input ends
    """
    cmd = f'ffmpeg -i "{video_path}" -i "{audio_path}" -c:v copy -c:a aac -shortest -y "{output_path}"'
    subprocess.run(cmd, shell=True, capture_output=True, timeout=60)
```

---

# 7. API SERVER

## 7.1 Flask Endpoints Overview

### Engine 1 (PDF Processing):
```
POST /api/upload              # Upload file + language
GET  /api/status/<id>         # Check processing status (with streaming topics!)
GET  /api/topics/<id>         # Get extracted topics
```

### Engine 2 (Transformation):
```
POST /api/select-topics       # Save selected topics
POST /api/transform           # Start transformation
GET  /api/transform-status/<id>
GET  /api/teaching-scripts/<id>
```

### Engine 3/4 (Video Pipeline):
```
POST /api/generate-videos     # Start video generation for topic
POST /api/cancel-video        # Cancel ongoing generation
GET  /api/video-status/<id>   # Check video status
GET  /api/media/<id>/<slug>/scene_<n>.mp4  # Serve video
```

### Preloaded Content:
```
GET  /api/preloaded-topics
GET  /api/preloaded/<slug>/video/<scene_id>
GET  /api/preloaded/<slug>/metadata
```

## 7.2 Session Management

```python
# Session stored as JSON files: sessions/{session_id}.json
session = {
    "session_id": "abc123",
    "language": "hinglish",
    "source_file": "physics.pdf",
    "status": "processing" | "complete" | "error",
    "progress": "Current step description",
    "streaming_topics": {},     # Topics as they're extracted (streaming!)
    "topics": ["Topic 1", ...], # Final topic names
    "selected_topics": [...],   # User's selection
    "video_pipeline": {
        "topic_slug": {
            "status": "processing" | "complete" | "error",
            "current_step": "Rendering videos...",
            "scenes_done": [1, 2],
            "total_scenes": 5
        }
    }
}
```

## 7.3 Parallel Processing Configuration

```python
MAX_WORKERS = 5           # Parallel Gemini API calls (Engine 1, 2)
MAX_AUDIO_WORKERS = 5     # Parallel TTS generation (Engine 3)
MAX_RENDER_WORKERS = 3    # Parallel Manim rendering (Engine 4)
RENDER_SEMAPHORE = threading.Semaphore(2)  # Rate limiting
```

---

# 8. CONFIGURATION

## 8.1 config.py Settings

```python
# API
GEMINI_MODEL = "gemini-2.5-flash"
GEMINI_VISION_MODEL = "gemini-2.5-flash"

# Chunking
CHUNK_SIZE = 5000         # Characters per chunk
MAX_CHUNKS = 200          # Max chunks to process

# TTS
TTS_VOICE = "hi-IN-SwaraNeural"

# Manim
MANIM_QUALITY = "-ql"     # Low quality for speed (-qm for medium, -qh for high)

# Sentence Separator (for Engine 3 splitting)
SENTENCE_SEPARATOR = "|"

# File Types
SUPPORTED_EXTENSIONS = {
    "pdf": [".pdf"],
    "image": [".png", ".jpg", ".jpeg", ".webp", ".gif", ".bmp"],
    "text": [".txt", ".md", ".text"]
}
```

## 8.2 API Key Loading

```python
def get_api_key():
    # Priority 1: Environment variable
    api_key = os.getenv("GOOGLE_API_KEY")
    if api_key:
        return api_key
    
    # Priority 2: apikey file
    apikey_file = PROJECT_ROOT / "apikey"
    if apikey_file.exists():
        return apikey_file.read_text().strip()
    
    raise ValueError("API Key not found!")
```

## 8.3 Output Path Structure

```
output/
└── {session_id}/
    └── {topic_slug}/
        ├── audio/
        │   ├── step_0.mp3
        │   ├── step_1.mp3
        │   └── scene_1_concat.mp3
        ├── code/
        │   ├── scene_1.py
        │   └── scene_2.py
        └── video/
            ├── scene_1_silent.mp4
            ├── scene_1.mp4          # Final with audio
            └── scene_2.mp4
```

---

# 9. WEBSITE FRONTEND

## 9.1 User Flow

```
[Landing Page] → [Language Selection] → [PDF Upload] → [Processing...]
                                                              ↓
[Dashboard (Topic Selection)] ← ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
        ↓
[Select Topics] → [Transform...] → [Video Status Page]
                                              ↓
                              [Classroom (Video Playback)] ←──┘
```

## 9.2 Key Pages

| Page | File | Purpose |
|------|------|---------|
| Landing | index.html | Hero, language selection |
| Dashboard | dashboard.html | Topic list with checkboxes |
| Processing | processing.html | Progress spinner |
| Video Status | video-status.html | Real-time scene progress |
| Classroom | classroom.html | Video player + brain map |

## 9.3 Real-Time Status Polling

```javascript
// Poll status every 1 second
async function pollStatus() {
    const response = await fetch(`/api/status/${sessionId}`);
    const data = await response.json();
    
    // Show streaming topics as they come
    data.streaming_topics.forEach(topic => {
        addTopicToUI(topic);
    });
    
    if (data.status === 'complete') {
        redirectToDashboard();
    } else if (data.status !== 'error') {
        setTimeout(pollStatus, 1000);
    }
}
```

---

# 10. CRITICAL IMPLEMENTATION DETAILS

## 10.1 Pipe Separator Pattern

**CRITICAL**: Every sentence MUST end with ` | ` for audio-video sync:

```
"Screen par is Circle ko dekho. | Ab isse rotate karte hain. | Ye hai hamara center point. |"
```

The splitter uses this to create individual audio segments:
```python
SENTENCE_SEPARATOR = "|"
sentences = text.split(SENTENCE_SEPARATOR)
```

## 10.2 Zero-Loss Grouping

Grouper uses INDICES only, never modifies text:
```python
# Input sentences: [{"index": 0, "text": "..."}, {"index": 1, "text": "..."}, ...]
# Output scenes: [{"scene_id": 1, "indices": [0, 1, 2]}, ...]
# 
# Original text is NEVER touched - only indices are grouped
```

## 10.3 Windows Console Unicode Fix

```python
# FIX: Windows console encoding issue with Unicode from PDFs
import io
if sys.platform == 'win32':
    sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8', errors='replace')
    sys.stderr = io.TextIOWrapper(sys.stderr.buffer, encoding='utf-8', errors='replace')
```

## 10.4 Absolute Audio Paths for Manim

```python
# Manim runs from different working directory, so paths MUST be absolute
abs_path = os.path.abspath(output_path).replace("\\", "/")
```

## 10.5 Cancellation Checkpoints

Video generation has checkpoints to respect user cancellation:
```python
def generate_videos_async(session_id, topic_name):
    # ...
    # CHECKPOINT: Check cancellation
    if is_video_canceled(session_id, topic_slug):
        print(f"[Pipeline] Canceled after splitting")
        return
    
    # Continue processing...
    
    # CHECKPOINT: Check again before rendering (longest step)
    if is_video_canceled(session_id, topic_slug):
        return
```

---

# 11. ERROR HANDLING & AUTO-HEALING

## 11.1 Common Manim Errors & Fixes

| Error | Pattern | Fix |
|-------|---------|-----|
| NameError: FRAME_WIDTH | `\bFRAME_WIDTH\b` | Replace with `14` |
| NameError: BROWN | `color\s*=\s*BROWN` | Replace with `"#8B4513"` |
| AttributeError: to_center | `\.to_center\(\)` | Replace with `.center()` |
| No Triangle class | `Triangle\s*\(` | Replace with `RegularPolygon(n=3)` |
| wait(0) ignored | `wait\s*\(\s*0\s*\)` | Replace with `wait(0.1)` |
| Invalid rate_func | `rate_func\s*=\s*ease_in` | Replace with `rate_func=smooth` |
| MathTex indexing | `formula[0]` | Create separate MathTex objects |
| numpy import | `import numpy` / `np.` | Use Python lists and `PI` constant |

## 11.2 AI-Based Code Fix

When auto-healer fails, ask AI to fix:
```python
def fix_code_with_ai(code, error_message, scene_id):
    prompt = f"""Fix this Manim code that has an error.

===FAILED CODE===
{code}
===END CODE===

===ERROR MESSAGE===
{error_message[:500]}
===END ERROR===

===CRITICAL RULES===
1. Fix ONLY the error - keep rest same
2. Class name MUST be Scene_{scene_id}
3. ONLY use `from manim import *` and `import random`
4. NO numpy
5. Return ONLY Python code
"""
    # Call Gemini API...
```

---

# 12. DEPLOYMENT

## 12.1 Local Development

```bash
# Install dependencies
pip install flask flask-cors PyMuPDF google-genai edge-tts mutagen manim ffmpeg-python

# Make sure FFmpeg is installed and in PATH
ffmpeg -version

# Set API key
set GOOGLE_API_KEY=your_key_here
# OR create file: c:\ai teacher\apikey

# Run server
cd "c:\ai teacher\backend"
python api_server.py

# Server runs on http://localhost:5000
```

## 12.2 Google Cloud Deployment

```python
# Gunicorn compatible
# Use: gunicorn -w 4 -b 0.0.0.0:8080 api_server:app

@app.route('/health', methods=['GET'])
def health_check():
    return jsonify({"status": "healthy", "service": "concept-craft-api"})
```

## 12.3 Environment Variables

```
GOOGLE_API_KEY=your_gemini_api_key
```

---

# 📝 SUMMARY CHECKLIST

To recreate this system, you need:

- [ ] **Engine 1**: PDF handler (PyMuPDF), chunker, Gemini structurer, output cleaner
- [ ] **Engine 2**: Content transformer with 5-stage teaching flows, multi-language support
- [ ] **Engine 3**: Pipe splitter, AI grouper, edge-tts audio generator
- [ ] **Engine 4**: Manim coder, validator, auto-healer, FFmpeg renderer
- [ ] **API Server**: Flask with session management, threading, progress callbacks
- [ ] **Frontend**: Multi-page flow with real-time status polling
- [ ] **Config**: API keys, paths, quality settings

---

# 🚀 FINAL NOTES

1. **The pipe separator `|` is CRITICAL** - without it, audio-video sync breaks
2. **Always use raw strings `r"..."` for MathTex** - LaTeX backslashes cause issues
3. **Never index MathTex parts** - create separate objects instead
4. **Parallel processing everywhere** - but respect rate limits (MAX_WORKERS=5)
5. **Auto-healer runs BEFORE rendering** - most errors are caught automatically
6. **Absolute paths for audio** - Manim runs from different directory
7. **Session isolation** - each user's files go in `output/{session_id}/{topic_slug}/`

---

> **This prompt contains EVERYTHING needed to build AI Teacher from scratch.**
> **Give this to any AI and it should be able to recreate the entire system.**

---

*Created by AI Teacher Team - ConceptCraft AI*
