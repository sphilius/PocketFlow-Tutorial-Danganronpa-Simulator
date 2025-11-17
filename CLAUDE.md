# AI Assistant Guide: PocketFlow-Tutorial-Danganronpa-Simulator

**Purpose:** This document provides comprehensive guidance for AI assistants (Claude, GPT, Cursor AI, etc.) working on this codebase.

**Last Updated:** 2025-11-17

---

## 📚 Table of Contents

1. [Quick Start](#quick-start)
2. [Project Overview](#project-overview)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Architecture Patterns](#architecture-patterns)
7. [Common Tasks](#common-tasks)
8. [Debugging Guide](#debugging-guide)
9. [Testing Strategy](#testing-strategy)
10. [Important Gotchas](#important-gotchas)

---

## 🚀 Quick Start

### Essential Context
- **What:** AI-powered social deduction game (Danganronpa-style Mafia/Among Us)
- **Framework:** Streamlit (UI) + PocketFlow (agent orchestration) + Google Gemini (LLM)
- **Architecture:** State machine with SQLite database and async LLM calls
- **Design Philosophy:** "Agentic Coding" - humans design, AI implements
- **Error Handling:** Minimal by design ("let it fail" for tutorial clarity)

### Entry Points
1. **User Interface:** `app.py` (1,930 lines) - Streamlit main application
2. **AI Logic:** `nodes.py` (509 lines) - DecisionNode for agent decisions
3. **Orchestration:** `flow.py` (58 lines) - PocketFlow execution patterns
4. **LLM Integration:** `utils/call_llm.py` (65 lines) - Async API calls

### Before Making Changes
1. **Read** `docs/design.md` - Complete technical specification
2. **Check** `UPDATES.md` - Current status and known issues
3. **Review** `.cursorrules` - Coding guidelines (57KB of AI instructions)
4. **Run** `streamlit run app.py` locally to test changes

---

## 📖 Project Overview

### Game Mechanics Summary

**Players:** 12 AI agents with distinct personalities
**Teams:**
- **Hope Team (9):** 7 Students + 1 Truth-Seeker + 1 Guardian
- **Despair Team (3):** 3 Blackened

**Game Loop:**
1. **Night Phase:** Blackened vote to kill, Truth-Seeker investigates, Guardian protects
2. **Morning:** Death announced (if not protected)
3. **Class Trial:** Discussion → Vote → Execution
4. **Win Check:** Hope wins if all Blackened eliminated, Despair wins at parity

### Technical Stack

```
┌─────────────────────────────────────────┐
│         Streamlit Web UI (app.py)       │
├─────────────────────────────────────────┤
│      Game State Machine (22+ states)    │
├─────────────────────────────────────────┤
│   PocketFlow Flows (flow.py)            │
│   ┌───────────────────────────────────┐ │
│   │ DecisionNode (nodes.py)           │ │
│   │  - prep_async()   (context)       │ │
│   │  - exec_async()   (LLM call)      │ │
│   │  - post_async()   (logging)       │ │
│   └───────────────────────────────────┘ │
├─────────────────────────────────────────┤
│   Google Gemini API (call_llm.py)      │
├─────────────────────────────────────────┤
│   SQLite Database (in-memory)          │
│   - roles table   (player roles)       │
│   - actions table (game history)       │
└─────────────────────────────────────────┘
```

### Data Flow

```
User Input / Auto-Advance
    ↓
Streamlit State Update
    ↓
State Machine Transition
    ↓
┌────────────────────────────┐
│ Need AI Decision?          │
│   YES → DecisionNode       │
│    ↓                       │
│   prep_async()             │
│    → Query database        │
│    → Build context         │
│    → Mask history          │
│   exec_async()             │
│    → Construct prompt      │
│    → Call LLM              │
│    → Parse YAML response   │
│   post_async()             │
│    → Log to database       │
│    → Update session state  │
└────────────────────────────┘
    ↓
Display Results (avatars, audio, text)
    ↓
Advance to Next State
```

---

## 📂 Codebase Structure

### Directory Layout

```
PocketFlow-Tutorial-Danganronpa-Simulator/
│
├── app.py                    # MAIN: Streamlit UI + game orchestration
├── flow.py                   # PocketFlow execution flows
├── nodes.py                  # DecisionNode: AI decision-making
├── custom_script.py          # Docker entry point
│
├── utils/
│   ├── __init__.py
│   └── call_llm.py          # LLM API wrapper (async)
│
├── assets/
│   ├── texts.py             # Character profiles, dialogue
│   ├── banner.png           # UI images
│   ├── *.wav                # Sound effects
│   └── [CHARACTER]/         # 12 character folders
│       ├── normal.png       # Emotion sprites (5 per character)
│       ├── think.png
│       ├── worried.png
│       ├── blackened.png
│       ├── death.png
│       └── *.wav            # Voice lines (5 per character)
│
├── docs/
│   └── design.md            # Technical specification (430 lines)
│
├── README.md                # Setup guide
├── UPDATES.md               # Status report (this was just created)
├── CLAUDE.md                # This file
├── requirements.txt         # Python dependencies
├── Dockerfile               # Container configuration
└── .cursorrules             # AI coding guidance (57KB)
```

### File Responsibilities

| File | Primary Purpose | Lines | When to Modify |
|------|----------------|-------|----------------|
| **app.py** | UI rendering, state machine, database ops | 1,930 | UI changes, state transitions, database schema |
| **nodes.py** | AI decision logic, prompt engineering | 509 | AI behavior, decision context, prompt structure |
| **flow.py** | PocketFlow orchestration (seq/parallel) | 58 | Execution patterns, parallelization |
| **utils/call_llm.py** | LLM API calls, logging | 65 | LLM provider changes, retry logic |
| **assets/texts.py** | Character data, dialogue | 501 | Character personalities, game text |
| **docs/design.md** | Technical specification | 430 | Architecture changes (update first!) |

### Critical Constants

```python
# app.py - Key Configuration
DATABASE_FILE = ":memory:"  # SQLite in-memory (NOT persisted)
USER_CHARACTER = "Shuichi"  # Hardcoded player character (lines 150, 458, 513)

# assets/texts.py - Character List
character_names = [
    "Shuichi", "Kaede", "Kaito", "Maki", "Himiko", "Kokichi",
    "Miu", "Gonta", "Ryoma", "Kirumi", "Rantaro", "Kiibo"
]  # MUST be exactly 12 characters

# Role distribution (app.py:assign_roles_and_log)
ROLES = {
    "Blackened": 3,      # Despair team
    "Truth-Seeker": 1,   # Hope team (investigator)
    "Guardian": 1,       # Hope team (protector)
    "Student": 7         # Hope team (vanilla)
}
```

---

## 🔧 Development Workflows

### Adding a New Game State

**Steps:**
1. **Update design.md** - Add state to mermaid diagram
2. **Define state constant** in app.py (e.g., `NEW_STATE = "NEW_STATE"`)
3. **Add transition logic** in main game loop
4. **Implement state handler** (conditional block in app.py)
5. **Test state transitions** manually

**Example:**
```python
# app.py - Add new state
NEW_CUSTOM_STATE = "NEW_CUSTOM_STATE"

# In main game loop
if st.session_state.current_state == NEW_CUSTOM_STATE:
    st.write("## Custom State")

    # Display UI elements
    if st.button("Continue"):
        # Update state
        st.session_state.current_state = NEXT_STATE
        st.rerun()
```

### Modifying AI Behavior

**Steps:**
1. **Locate prompt construction** in `nodes.py:exec_async()`
2. **Identify context section** to modify (personality, history, targets, etc.)
3. **Update prompt template** string
4. **Test with single character** in isolation
5. **Check YAML parsing** still works
6. **Validate across multiple characters**

**Key Prompt Sections (nodes.py:exec_async):**
```python
prompt = f"""You are {character_name}, {character_profiles[character_name]["personality"]}

GAME SITUATION:
- Day: {day}
- Phase: {phase}
- Your role: {role}
- Living Blackened: {blackened_count}
- Living Others: {others_count}

STRATEGIC WARNING:
{strategic_warning}  # ← Add tactical hints here

RECENT HISTORY:
{history_str}  # ← Built in prep_async(), masked by role

YOUR TASK:
{task_specific_instructions}  # ← Changes based on phase

OUTPUT FORMAT (YAML):
thinking: |
  Your internal reasoning here
talking: |  # Only in discussion phases
  Your public statement here
vote_target_index: 3  # Only in voting phases
emotion: normal  # Only in class trial
"""
```

### Adding a New Character

**Steps:**
1. **Create asset folder:** `assets/NEW_CHARACTER/`
2. **Add 5 PNG sprites:** normal.png, think.png, worried.png, blackened.png, death.png
3. **Add 5 WAV audio files:** (matching sprite names)
4. **Update `assets/texts.py`:**
   - Add name to `character_names` list
   - Add entry to `character_intros` dict
   - Add entry to `character_profiles` dict
5. **Ensure total is 12 characters** (or update role distribution logic)

**Character Profile Structure:**
```python
# assets/texts.py
character_profiles["NEW_CHARACTER"] = {
    "backstory": "Detailed background...",
    "personality": "Core traits and behavioral patterns...",
    "examples": {
        "normal": "Example dialogue when calm...",
        "determined": "Example when making accusations...",
        "think": "Example when reasoning...",
        "worried": "Example when defensive..."
    }
}
```

### Switching LLM Providers

**Current:** Google Gemini (AI Studio or Vertex AI)
**Supported:** Any async-compatible LLM

**Steps:**
1. **Modify `utils/call_llm.py`:**
   ```python
   async def call_llm_async(prompt: str) -> str:
       """
       Call your LLM provider here.

       Args:
           prompt: Input prompt string

       Returns:
           LLM response string (should be valid YAML)
       """
       # Example: OpenAI
       from openai import AsyncOpenAI
       client = AsyncOpenAI(api_key=os.getenv("OPENAI_API_KEY"))

       response = await client.chat.completions.create(
           model="gpt-4",
           messages=[{"role": "user", "content": prompt}]
       )

       return response.choices[0].message.content
   ```
2. **Update requirements.txt** with new LLM library
3. **Test with:** `python utils/call_llm.py`
4. **Update README.md** setup instructions

### Database Schema Changes

**Current Schema (app.py:init_db):**
```sql
-- roles table
CREATE TABLE roles (
    id INTEGER PRIMARY KEY,      -- 1-based player order
    name TEXT UNIQUE NOT NULL,   -- Character name
    role TEXT NOT NULL,          -- Blackened, Truth-Seeker, Guardian, Student
    is_alive BOOLEAN NOT NULL    -- Current status
)

-- actions table
CREATE TABLE actions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    day INTEGER NOT NULL,
    phase TEXT NOT NULL,         -- Game state identifier
    actor_name TEXT NOT NULL,    -- Character performing action
    action_type TEXT NOT NULL,   -- thinking, statement, vote, kill, etc.
    content TEXT,                -- Thought or statement text
    target_name TEXT,            -- Target of action (nullable)
    emotion TEXT                 -- Emotional state (nullable)
)
```

**To Add Columns:**
1. **Update `init_db()`** with new column
2. **Update all INSERT statements** to include new column
3. **Update all SELECT queries** that need the column
4. **Test with fresh database** (restart app)

**WARNING:** Database is **in-memory only** - no persistence between runs!

---

## 🎨 Key Conventions

### Code Style

#### Python Conventions
- **PEP 8 compliant** (mostly)
- **4-space indentation**
- **Snake_case** for functions and variables
- **UPPERCASE** for state constants
- **Minimal comments** (code is self-documenting)

#### Streamlit Patterns
```python
# Initialize session state ONCE
if "variable" not in st.session_state:
    st.session_state.variable = initial_value

# Use st.rerun() after state changes
st.session_state.current_state = NEW_STATE
st.rerun()  # ← Forces UI refresh

# Forms for user input
with st.form("form_key"):
    user_input = st.text_area("Label")
    submitted = st.form_submit_button("Submit")
    if submitted:
        # Process input
        st.session_state.user_input = user_input
        st.rerun()
```

#### Async/Await Patterns
```python
# All LLM calls are async
async def my_function():
    response = await call_llm_async(prompt)
    return response

# PocketFlow nodes are async
class MyNode(AsyncNode):
    async def prep_async(self):
        # Prepare context (can query database synchronously)
        pass

    async def exec_async(self):
        # Make LLM calls (must use await)
        response = await call_llm_async(prompt)
        return response

    async def post_async(self):
        # Process results (can update database synchronously)
        pass
```

### Naming Conventions

#### Game States
- **Format:** `PHASE_SUBPHASE_ACTION`
- **Example:** `NIGHT_PHASE_BLACKENED_DISCUSSION`
- **Consistency:** All caps with underscores

#### Database Queries
- **Function prefix:** `get_`, `log_`, `update_`
- **Example:** `get_living_players()`, `log_action()`

#### UI Functions
- **Prefix:** `display_`
- **Example:** `display_interactive_message()`, `display_pre_game_buttons()`

### Error Handling Philosophy

**Design Decision:** Minimal error handling ("let it fail")

**Rationale:**
- Tutorial clarity (avoid cluttering code with try-except)
- Fast feedback (crashes reveal issues immediately)
- Simple debugging (stack traces point to exact problem)

**When to Add Error Handling:**
- **Production-critical paths** (LLM API calls, database writes)
- **User-facing features** (file uploads, configuration)
- **External dependencies** (API calls, file I/O)

**When NOT to Add Error Handling:**
- **Tutorial/example code** (keep it clean)
- **Internal logic** (if it breaks, fix the logic)
- **Asset loading** (missing assets should fail loudly)

### Git Commit Messages

**Format:** Imperative mood, present tense
```
✅ Good:
- Add character selection UI
- Fix vote tallying tie-breaker
- Update Gemini API integration
- Refactor DecisionNode prep_async

❌ Bad:
- Added character selection
- Fixed a bug
- Changes to API
- WIP
```

---

## 🏗️ Architecture Patterns

### State Machine Pattern

**Implementation:** Streamlit session state + conditional rendering

```python
# State constants (app.py)
SHOW_PRE_GAME_OPTIONS = "SHOW_PRE_GAME_OPTIONS"
NIGHT_PHASE_BLACKENED_DISCUSSION = "NIGHT_PHASE_BLACKENED_DISCUSSION"
CLASS_TRIAL_VOTE = "CLASS_TRIAL_VOTE"
# ... 20+ more states

# Main game loop (app.py, bottom of file)
if st.session_state.current_state == SHOW_PRE_GAME_OPTIONS:
    # Render pre-game UI
    if st.button("Start Game"):
        st.session_state.current_state = GAME_START_INFO
        st.rerun()

elif st.session_state.current_state == NIGHT_PHASE_BLACKENED_DISCUSSION:
    # Render night phase
    # ... (complex logic)
    st.session_state.current_state = NEXT_STATE
    st.rerun()

# ... 20+ more state handlers
```

**State Transition Rules:**
- **Linear progression:** Most states have one "next" state
- **Conditional branching:** Win condition checks, user vs AI turns
- **No backwards transitions:** Game never returns to previous state (except game over → restart)

### PocketFlow Integration

**Pattern:** Separate flows for sequential vs parallel execution

```python
# flow.py - Sequential execution
def create_character_decision_flow(shared: dict):
    """Single character makes a decision."""
    return DecisionNode(shared=shared)

# flow.py - Parallel execution
class ParallelCharacterDecisionFlow(AsyncParallelBatchFlow):
    """Multiple characters make decisions simultaneously."""

    async def prep_async(self):
        # Fetch list of acting characters
        self.batch_items = self.shared.get("acting_characters", [])

    def create_instance_node(self, character_name: str):
        # Create DecisionNode for each character
        shared = {**self.shared, "character_name": character_name}
        return DecisionNode(shared=shared)
```

**Usage in app.py:**
```python
# Sequential (one character speaks)
flow_instance = create_character_decision_flow(shared)
await flow_instance.run_async()

# Parallel (all characters vote simultaneously)
flow_instance = ParallelCharacterDecisionFlow(shared=shared)
await flow_instance.run_async()
```

### Database Access Pattern

**Pattern:** Utility functions wrapping SQL queries

```python
# app.py - Database utilities
def get_living_players():
    """Returns list of living player names."""
    cursor.execute("SELECT name FROM roles WHERE is_alive = 1")
    return [row[0] for row in cursor.fetchall()]

def get_role(character_name: str) -> str:
    """Returns role for given character."""
    cursor.execute("SELECT role FROM roles WHERE name = ?", (character_name,))
    row = cursor.fetchone()
    return row[0] if row else None

def log_action(day: int, phase: str, actor: str, action_type: str,
               content: str = None, target: str = None, emotion: str = None):
    """Logs action to database."""
    cursor.execute("""
        INSERT INTO actions (day, phase, actor_name, action_type, content, target_name, emotion)
        VALUES (?, ?, ?, ?, ?, ?, ?)
    """, (day, phase, actor, action_type, content, target, emotion))
    conn.commit()
```

**Always Use Utilities, Never Raw SQL in Business Logic**

### History Masking Pattern

**Purpose:** Filter game history based on character's role/perspective

**Implementation (nodes.py:prep_async):**
```python
# Build history query
cursor.execute("""
    SELECT day, phase, actor_name, action_type, content, target_name, emotion
    FROM actions
    WHERE day <= ?
    ORDER BY id DESC
    LIMIT 100
""", (current_day,))

# Filter based on role
for row in rows:
    action_type = row[3]

    # Always visible: public statements
    if action_type == "statement":
        visible_history.append(row)

    # Role-specific visibility
    elif role == "Blackened":
        if action_type in ["blackened_discussion", "blackened_decision"]:
            visible_history.append(row)  # See Blackened thoughts

    elif role in ["Truth-Seeker", "Guardian", "Student"]:
        if action_type not in ["thinking", "blackened_discussion"]:
            visible_history.append(row)  # Hide private thoughts

# Format for prompt
history_str = "\n".join([format_action(row) for row in visible_history])
```

**Key Principle:** Each character sees only information their role would know

---

## 🛠️ Common Tasks

### Task 1: Add New Action Type

**Example:** Add "whisper" action for private communication

1. **Update action logging** (app.py or nodes.py):
   ```python
   log_action(
       day=current_day,
       phase=current_state,
       actor=character_name,
       action_type="whisper",  # ← New type
       content=whisper_text,
       target=target_character
   )
   ```

2. **Update history masking** (nodes.py:prep_async):
   ```python
   # Add visibility rules
   if action_type == "whisper":
       # Only visible to sender and receiver
       if actor_name == character_name or target_name == character_name:
           visible_history.append(row)
   ```

3. **Update display logic** (app.py):
   ```python
   if action_type == "whisper":
       st.markdown(f"*{actor} whispers to {target}:* {content}")
   ```

### Task 2: Modify Vote Tallying

**Current:** Plurality with random tie-breaking (app.py:tally_votes)

**Example:** Change to require majority (>50%)

```python
def tally_votes(votes: list, living_count: int) -> str:
    """
    Returns player with majority vote, or None if no majority.

    Args:
        votes: List of (voter, target) tuples
        living_count: Number of living players

    Returns:
        Player name with majority, or None
    """
    # Count votes
    vote_counts = {}
    for voter, target in votes:
        if target and target != "Abstain":
            vote_counts[target] = vote_counts.get(target, 0) + 1

    # Find player with majority (>50%)
    majority_threshold = living_count // 2 + 1
    for player, count in vote_counts.items():
        if count >= majority_threshold:
            return player

    return None  # No majority
```

**Update call sites:**
```python
# app.py - CLASS_TRIAL_VOTE_REVEAL state
execution_target = tally_votes(votes, len(living_players))

if execution_target:
    st.write(f"**{execution_target}** has been executed!")
    # ... execution logic
else:
    st.write("No majority vote. No one is executed.")
    # ... no execution logic
```

### Task 3: Add New Game Mode

**Example:** "Speed Mode" with shorter discussions

1. **Add mode selection** (app.py:SHOW_PRE_GAME_OPTIONS):
   ```python
   if "game_mode" not in st.session_state:
       st.session_state.game_mode = "Normal"

   st.radio("Game Mode", ["Normal", "Speed"], key="game_mode")
   ```

2. **Adjust AI prompts** (nodes.py:exec_async):
   ```python
   # In prompt construction
   if shared.get("game_mode") == "Speed":
       constraint = "Keep your statement under 50 words."
   else:
       constraint = "Explain your reasoning thoroughly."

   prompt = f"""...
   {constraint}
   ..."""
   ```

3. **Adjust speaking limits** (app.py state handlers):
   ```python
   # In CLASS_TRIAL_DISCUSSION state
   max_statements = 1 if st.session_state.game_mode == "Speed" else 2
   ```

### Task 4: Export Game Transcript

**Goal:** Save full game history to file

```python
# app.py - Add export function
def export_game_transcript(filename: str = "game_transcript.txt"):
    """Export full game history to text file."""
    cursor.execute("""
        SELECT day, phase, actor_name, action_type, content, target_name
        FROM actions
        ORDER BY id ASC
    """)

    with open(filename, "w") as f:
        f.write("=== GAME TRANSCRIPT ===\n\n")

        for row in cursor.fetchall():
            day, phase, actor, action_type, content, target = row
            f.write(f"[Day {day} - {phase}]\n")
            f.write(f"{actor} ({action_type})")

            if target:
                f.write(f" → {target}")

            f.write(f"\n{content}\n\n")

    st.success(f"Transcript exported to {filename}")

# Add button to UI (app.py - GAME_OVER states)
if st.button("Export Transcript"):
    export_game_transcript()
```

### Task 5: Add Character Customization

**Goal:** Allow users to modify character personalities

1. **Create config file format** (JSON):
   ```json
   {
     "Shuichi": {
       "personality": "Custom personality here...",
       "backstory": "Custom backstory..."
     }
   }
   ```

2. **Add file uploader** (app.py:SHOW_PRE_GAME_OPTIONS):
   ```python
   uploaded_file = st.file_uploader("Upload Character Config (JSON)", type="json")

   if uploaded_file:
       import json
       custom_profiles = json.load(uploaded_file)
       st.session_state.custom_profiles = custom_profiles
   ```

3. **Use custom profiles** (nodes.py:exec_async):
   ```python
   # Check for custom profiles first
   if "custom_profiles" in shared and character_name in shared["custom_profiles"]:
       profile = shared["custom_profiles"][character_name]
   else:
       profile = character_profiles[character_name]

   personality = profile["personality"]
   # ... use in prompt
   ```

---

## 🐛 Debugging Guide

### Common Issues

#### Issue 1: "YAML parsing failed" in DecisionNode

**Symptom:** ValueError exception, game state frozen

**Cause:** LLM returned invalid YAML format

**Diagnosis:**
1. Check log file in `logs/` directory
2. Find most recent LLM response
3. Identify YAML syntax error (missing quotes, wrong indentation, etc.)

**Fix Options:**
- **Temporary:** Add fallback response in nodes.py:exec_async
  ```python
  try:
      response_data = yaml.safe_load(llm_response)
  except yaml.YAMLError as e:
      logging.error(f"YAML parsing failed: {e}")
      response_data = {
          "thinking": "I need more time to think.",
          "talking": "",
          "emotion": "normal"
      }
  ```
- **Permanent:** Improve prompt to enforce YAML format
- **Root cause:** Switch to JSON (easier for LLMs to generate)

#### Issue 2: Database query returns None

**Symptom:** AttributeError when accessing row[0]

**Cause:** Query found no matching rows

**Diagnosis:**
1. Print SQL query and parameters
2. Check database contents with `cursor.execute("SELECT * FROM roles").fetchall()`
3. Verify character names match exactly (case-sensitive)

**Fix:**
```python
# Before
row = cursor.fetchone()
role = row[0]  # ← Crashes if row is None

# After
row = cursor.fetchone()
role = row[0] if row else "Student"  # ← Default value
```

#### Issue 3: Streamlit state not updating

**Symptom:** UI shows old values after button click

**Cause:** Missing `st.rerun()` after state change

**Fix:**
```python
# Before
if st.button("Continue"):
    st.session_state.current_state = NEXT_STATE
    # ← UI doesn't update until next interaction

# After
if st.button("Continue"):
    st.session_state.current_state = NEXT_STATE
    st.rerun()  # ← Forces immediate UI refresh
```

#### Issue 4: LLM calls hang indefinitely

**Symptom:** Application frozen on AI turn

**Cause:** No timeout on LLM API call

**Fix (utils/call_llm.py):**
```python
import asyncio

async def call_llm_async(prompt: str) -> str:
    try:
        # Set 30-second timeout
        response = await asyncio.wait_for(
            _actual_llm_call(prompt),
            timeout=30.0
        )
        return response
    except asyncio.TimeoutError:
        logging.error("LLM call timed out")
        return "thinking: I need more time...\nemotion: worried"
```

#### Issue 5: Character audio not playing

**Symptom:** Silent autoplay, no errors shown

**Cause:** Audio file missing or incorrect path

**Diagnosis:**
1. Check file exists: `ls assets/Shuichi/normal.wav`
2. Verify path in code matches actual file
3. Check browser console for HTML5 audio errors

**Fix:**
```python
# Add validation before autoplay
import os

def get_hidden_autoplay_html(audio_path: str) -> str:
    if not os.path.exists(audio_path):
        logging.warning(f"Audio file not found: {audio_path}")
        return ""  # Return empty HTML (silent)

    # ... rest of function
```

### Debugging Tools

#### 1. LLM Call Logs
**Location:** `logs/` directory
**Format:** `llm_calls_YYYYMMDD_HHMMSS.log`
**Contents:** Full prompts and responses

```bash
# View most recent log
tail -f logs/llm_calls_*.log
```

#### 2. Streamlit Debug Mode
```python
# Add to app.py during debugging
st.write("DEBUG: Current State", st.session_state.current_state)
st.write("DEBUG: Current Day", st.session_state.current_day)
st.json(st.session_state)  # Show all session state
```

#### 3. Database Inspector
```python
# Add to app.py for debugging
with st.expander("Database Inspector"):
    st.write("**Roles:**")
    st.dataframe(pd.read_sql("SELECT * FROM roles", conn))

    st.write("**Actions:**")
    st.dataframe(pd.read_sql("SELECT * FROM actions ORDER BY id DESC LIMIT 20", conn))
```

#### 4. Async Stack Traces
```python
# Enable asyncio debugging
import asyncio
asyncio.get_event_loop().set_debug(True)

# Or run with environment variable
# PYTHONASYNCIO_DEBUG=1 streamlit run app.py
```

---

## 🧪 Testing Strategy

### Current State: No Tests ❌

**Why:** Tutorial prioritizes code clarity over test coverage

**Recommended Test Structure (if adding tests):**

```
tests/
├── __init__.py
├── test_voting.py          # Vote tallying logic
├── test_database.py        # Role assignment, queries
├── test_nodes.py           # DecisionNode logic (mocked LLM)
├── test_flows.py           # PocketFlow execution
└── test_integration.py     # Full game flows
```

### Unit Test Examples

#### Test 1: Vote Tallying
```python
# tests/test_voting.py
import pytest
from app import tally_votes

def test_simple_majority():
    votes = [("A", "B"), ("C", "B"), ("D", "A")]
    result = tally_votes(votes)
    assert result == "B"  # 2 votes

def test_tie_random():
    votes = [("A", "B"), ("B", "A")]
    result = tally_votes(votes)
    assert result in ["A", "B"]

def test_abstain_ignored():
    votes = [("A", "B"), ("C", "Abstain"), ("D", "B")]
    result = tally_votes(votes)
    assert result == "B"

def test_all_different():
    votes = [("A", "B"), ("C", "D"), ("E", "F")]
    result = tally_votes(votes)
    assert result in ["B", "D", "F"]
```

#### Test 2: Role Assignment
```python
# tests/test_database.py
import pytest
from app import assign_roles_and_log, init_db
from assets.texts import character_names

def test_role_distribution():
    conn = init_db()
    cursor = conn.cursor()

    assign_roles_and_log(conn, cursor)

    # Check total count
    cursor.execute("SELECT COUNT(*) FROM roles")
    assert cursor.fetchone()[0] == 12

    # Check role distribution
    cursor.execute("SELECT role, COUNT(*) FROM roles GROUP BY role")
    role_counts = {row[0]: row[1] for row in cursor.fetchall()}

    assert role_counts["Blackened"] == 3
    assert role_counts["Truth-Seeker"] == 1
    assert role_counts["Guardian"] == 1
    assert role_counts["Student"] == 7
```

#### Test 3: DecisionNode (Mocked LLM)
```python
# tests/test_nodes.py
import pytest
from unittest.mock import AsyncMock, patch
from nodes import DecisionNode

@pytest.mark.asyncio
async def test_decision_node_voting():
    # Mock LLM response
    mock_llm = AsyncMock(return_value="""
thinking: |
  Kokichi seems suspicious.
vote_target_index: 2
emotion: determined
""")

    with patch("utils.call_llm.call_llm_async", mock_llm):
        shared = {
            "character_name": "Shuichi",
            "current_day": 1,
            "phase": "CLASS_TRIAL_VOTE",
            "conn": setup_test_db(),
            "cursor": setup_test_db().cursor()
        }

        node = DecisionNode(shared=shared)
        result = await node.run_async()

        # Verify LLM was called
        assert mock_llm.called

        # Verify result structure
        assert "thinking" in result
        assert "vote_target_index" in result
```

### Integration Test Example
```python
# tests/test_integration.py
import pytest
from unittest.mock import patch
import streamlit as st
from app import main

@pytest.mark.asyncio
async def test_full_game_flow():
    """Simulate complete game with mocked LLM."""

    # Mock all LLM calls
    with patch("utils.call_llm.call_llm_async") as mock_llm:
        # Configure mock responses for each phase
        mock_llm.side_effect = [
            "thinking: I'm suspicious\nvote_target_index: 1",  # Blackened vote
            "thinking: Investigating\nvote_target_index: 2",   # Truth-Seeker
            # ... more responses
        ]

        # Initialize session state
        st.session_state.current_state = "GAME_START_INFO"

        # Run game loop until completion
        # ... (complex - would need significant refactoring of app.py)
```

### Test Running
```bash
# Install pytest
pip install pytest pytest-asyncio

# Run all tests
pytest tests/

# Run specific test file
pytest tests/test_voting.py

# Run with coverage
pip install pytest-cov
pytest --cov=. --cov-report=html tests/
```

---

## ⚠️ Important Gotchas

### 1. Database is In-Memory Only

**Problem:** All game state lost when app restarts

**Implication:**
- No persistence between sessions
- Cannot resume games
- No historical data analysis

**Workaround (if needed):**
```python
# app.py - Change to persistent database
DATABASE_FILE = "game_database.db"  # ← Save to file
conn = sqlite3.connect(DATABASE_FILE)
```

### 2. User Character is Hardcoded

**Location:** `app.py:150, 458, 513`

**Problem:** User always plays as "Shuichi"

**Impact:**
- Cannot choose character
- Crashes if "Shuichi" not in character list
- Breaks if "Shuichi" removed from game

**Fix Required:**
- Add character selection UI
- Store in `st.session_state.user_character`
- Replace all hardcoded "Shuichi" references

### 3. Exactly 12 Characters Required

**Location:** `assets/texts.py:character_names`

**Problem:** Role distribution assumes 12 players

**Impact:**
- Adding/removing characters breaks role assignment
- Must update role distribution logic if changing count

**Code:**
```python
# app.py:assign_roles_and_log
roles = ["Blackened"] * 3 + ["Truth-Seeker", "Guardian"] + ["Student"] * 7
# ↑ Hardcoded to 12 total
```

**Fix Required:**
- Make role distribution dynamic
- Calculate ratios based on player count
- Update game balance rules

### 4. YAML Parsing Can Fail Silently

**Location:** `nodes.py:exec_async`

**Problem:** LLM might return invalid YAML

**Impact:**
- Game crashes mid-turn
- No graceful degradation
- User loses progress

**Example Failure:**
```yaml
thinking: He's suspicious...  # ← Missing closing quote
talking: "I suspect Kokichi
```

**Mitigation:**
```python
# Add in nodes.py:exec_async
try:
    response_data = yaml.safe_load(llm_response)
    validate_response(response_data)  # Check required fields
except Exception as e:
    logging.error(f"LLM response parsing failed: {e}")
    response_data = get_default_response()  # Fallback
```

### 5. No Validation of Asset Files

**Location:** Multiple places in `app.py`

**Problem:** Missing PNG/WAV files cause crashes

**Impact:**
- App crashes when trying to display character
- No helpful error message
- Difficult to debug

**Example:**
```python
# app.py - No check if file exists
img_path = f"./assets/{character}/normal.png"
st.image(img_path)  # ← Crashes if file missing
```

**Fix:**
```python
# Add validation at startup
def validate_assets():
    missing = []
    for char in character_names:
        for emotion in ["normal", "think", "worried", "blackened", "death"]:
            img = f"./assets/{char}/{emotion}.png"
            wav = f"./assets/{char}/{emotion}.wav"
            if not os.path.exists(img):
                missing.append(img)
            if not os.path.exists(wav):
                missing.append(wav)

    if missing:
        st.error(f"Missing {len(missing)} asset files!")
        st.write(missing)
        st.stop()

validate_assets()  # Call at startup
```

### 6. Streamlit Reruns Reset Local Variables

**Problem:** Streamlit reruns entire script on state change

**Impact:**
- Local variables reset to initial values
- Must use `st.session_state` for persistence
- Easy to accidentally lose data

**Example:**
```python
# BAD - Resets every rerun
counter = 0

if st.button("Increment"):
    counter += 1  # ← Always resets to 0
    st.write(counter)  # Always shows 1

# GOOD - Persists across reruns
if "counter" not in st.session_state:
    st.session_state.counter = 0

if st.button("Increment"):
    st.session_state.counter += 1
    st.write(st.session_state.counter)  # Shows actual count
```

### 7. Async Code Requires Careful Handling

**Problem:** Streamlit is synchronous, PocketFlow is async

**Impact:**
- Cannot use `await` in main app.py code
- Must use `asyncio.run()` wrapper
- Easy to create event loop conflicts

**Pattern:**
```python
# In app.py (synchronous context)
if need_ai_decision:
    # Create flow
    flow = create_character_decision_flow(shared)

    # Run async code from sync context
    import asyncio
    result = asyncio.run(flow.run_async())

    # Process result
    handle_decision(result)
```

### 8. LLM Costs Can Add Up Quickly

**Problem:** Each AI turn calls LLM (12 characters × multiple turns)

**Typical Game:**
- 5 days × 2 phases × 12 characters = **120 LLM calls**
- Gemini 2.5 Flash: ~$0.00001 per call = **$0.0012 per game**
- With longer prompts: Could be 10x higher

**Mitigation:**
- Use cheapest capable model (Gemini Flash)
- Cache repeated prompts
- Limit history length
- Consider local models for testing

### 9. State Transitions Are Irreversible

**Problem:** Cannot go back to previous state

**Impact:**
- No "undo" functionality
- Must restart game to fix mistakes
- Cannot replay specific moments

**Workaround:**
- Save state snapshots at key points
- Implement state stack for undo
- Add "save/load" functionality

### 10. Parallel Execution Order is Non-Deterministic

**Location:** `flow.py:ParallelCharacterDecisionFlow`

**Problem:** AI decisions run concurrently (order not guaranteed)

**Impact:**
- Results may vary between runs
- Cannot rely on execution order
- Potential race conditions in logging

**Example:**
```python
# Parallel votes
characters = ["A", "B", "C"]
# Might log in order: B, A, C (random)
```

**Mitigation:**
- Sort results before processing
- Use unique IDs instead of order
- Accept non-determinism as feature

---

## 📚 Additional Resources

### Internal Documentation
- **Design Specification:** `docs/design.md`
- **Status Report:** `UPDATES.md`
- **Setup Guide:** `README.md`

### External Resources
- **PocketFlow Docs:** https://github.com/The-Pocket/PocketFlow
- **Streamlit Docs:** https://docs.streamlit.io/
- **Google Gemini API:** https://ai.google.dev/docs
- **YouTube Tutorial:** https://www.youtube.com/watch?v=iViYFOdqd0Y

### Community
- **Discord:** https://discord.gg/hUHHE9Sa6T
- **GitHub Issues:** https://github.com/The-Pocket/PocketFlow-Tutorial-Danganronpa-Simulator/issues

---

## 🎯 Quick Reference

### Essential Commands
```bash
# Run locally
streamlit run app.py

# Test LLM connection
python utils/call_llm.py

# Run in Docker
docker build -t danganronpa .
docker run -p 8080:8080 -e GEMINI_API_KEY=key danganronpa

# Install dependencies
pip install -r requirements.txt
```

### Critical Files (Priority Order)
1. `docs/design.md` - Read this first!
2. `app.py:150-200` - Session state initialization
3. `app.py:bottom` - Main game loop (state machine)
4. `nodes.py:exec_async` - Prompt construction
5. `flow.py` - Execution patterns
6. `assets/texts.py` - Character data

### State Machine Cheat Sheet
```
PRE_GAME → START → NIGHT (Blackened → Truth-Seeker → Guardian) →
MORNING → TRIAL (Discussion → Vote → Execution) → [WIN CHECK] → NIGHT ...
```

### Database Quick Queries
```python
# Get all roles
cursor.execute("SELECT * FROM roles")

# Get recent actions
cursor.execute("SELECT * FROM actions ORDER BY id DESC LIMIT 10")

# Get living players
cursor.execute("SELECT name FROM roles WHERE is_alive = 1")

# Get game history for character
cursor.execute("SELECT * FROM actions WHERE actor_name = ?", ("Shuichi",))
```

---

## 📝 Final Notes for AI Assistants

### When Working on This Codebase:

1. **Always read `docs/design.md` first** - It's the source of truth
2. **Respect the "let it fail" philosophy** - Don't over-engineer error handling
3. **Test changes locally** - Run `streamlit run app.py` before committing
4. **Maintain 12-character requirement** - Or update role distribution logic
5. **Keep prompts in nodes.py** - Don't scatter prompt logic across files
6. **Use session state for persistence** - Local variables reset on rerun
7. **Log LLM calls** - Debugging is easier with logs
8. **Update design.md when changing architecture** - Keep docs in sync
9. **Consider LLM costs** - Each decision calls API
10. **Have fun!** - This is a game, after all 🎮

### Contribution Guidelines

**Before Making Changes:**
- ✅ Read this file (CLAUDE.md)
- ✅ Read `docs/design.md`
- ✅ Check `UPDATES.md` for known issues
- ✅ Test locally

**When Implementing:**
- ✅ Follow existing patterns
- ✅ Keep code simple and readable
- ✅ Add comments for complex logic
- ✅ Update documentation

**Before Committing:**
- ✅ Test manually
- ✅ Check for regressions
- ✅ Update docs if needed
- ✅ Write clear commit message

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** AI Assistant Team
**License:** MIT (same as project)

**Questions?** Join the Discord: https://discord.gg/hUHHE9Sa6T
