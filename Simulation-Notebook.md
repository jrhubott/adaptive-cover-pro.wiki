## Simulation Notebook: Visualize Your Actual Configuration

The **simulation notebook** (`notebooks/simulate_cover.ipynb`) lets you visualize how your covers will behave for **any date or date range** using your real Home Assistant configuration: no guesswork, no manual parameter entry.

### How It Works

**Step 1: Export your cover's configuration from Home Assistant**

1. Go to **Developer Tools → Services**
2. Select **"Adaptive Cover Pro: Export Configuration"**
3. In the **Cover configuration** field, select the cover you want to simulate
4. Click **Call Service**
5. Copy the entire YAML response that appears in the response panel

**Step 2: Open the simulation notebook**

```bash
# From the repository root
jupyter notebook notebooks/simulate_cover.ipynb
```

Or open in VS Code with the Jupyter extension.

**Step 3: Paste your config and set the date**

In **Cell 2**, replace the example YAML with your copied config and set your simulation parameters:

```python
CONFIG_YAML = """
name: Living Room West
cover_type: cover_blind
# ... paste your exported YAML here
"""

START_DATE = "today"   # "today" or "YYYY-MM-DD" e.g. "2026-06-21"
NUM_DAYS = 1           # 1 = single 24-hour day; increase for multi-day range
```

**Step 4: Run all cells (Cell → Run All)**

### What You'll See

**Single day (NUM_DAYS = 1):** A two-subplot figure per day showing:
- **Top:** Sun elevation and azimuth over the full 24-hour period (00:00–24:00)
- **Bottom:** Calculated cover position (%) with gamma angle on secondary axis
- **Red dashed lines:** Sunrise and sunset
- **Yellow dashed lines:** Sun enters/exits the window's sun acceptance angle
- **Shaded region:** Period when the sun is actively in front of your window

**Multi-day range (NUM_DAYS > 1):** An additional overlay plot showing all days on the same 24-hour axis, useful for comparing seasonal behavior, e.g. a week around summer solstice vs. winter solstice.

**Summary table:** Per-day stats including sunrise/sunset times, hours of direct sun exposure, and average/max cover position.

### Example: Simulate Summer Solstice

```python
START_DATE = "2026-06-21"
NUM_DAYS = 1
```

### Example: Compare a Full Week

```python
START_DATE = "2026-06-18"
NUM_DAYS = 7
```

**Perfect for:**
- Validating your window azimuth and sun acceptance angle settings before deploying
- Checking cover behavior on a specific date (e.g., before a holiday)
- Comparing summer vs. winter behavior side-by-side
- Debugging unexpected cover positions by replaying historical dates
