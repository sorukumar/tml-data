# TML-Data: Tennis Analytics Data Pipeline

**Pre-aggregated ATP tennis statistics (1968–2026) with a Parquet base-metrics warehouse & Match Charting Project integration**  
*Powers [Tennis Analytics](https://sorukumar.github.io/tennis-analytics/) visualizations & [`sorukumar/tennis-mcp`](https://github.com/sorukumar/tennis-mcp)*

[![Update Data](https://github.com/sorukumar/tml-data/actions/workflows/update_data.yml/badge.svg)](https://github.com/sorukumar/tml-data/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🎯 What This Is

Automated tennis data pipeline that fetches, processes, and aggregates ATP match data from the [TML-Database](https://github.com/Tennismylife/TML-Database) and point-by-point statistics from Jeff Sackmann's [Match Charting Project](https://github.com/JeffSackmann/tennis_MatchChartingProject). Generates analytics-ready Parquet tables and Tier-3 JSON/CSV datasets for visualizations, research, and LLM MCP servers.

**Key Features**:
- 📊 **200,105 ATP matches** (1968–2026) across **7,622 unique players** and **113,744 H2H matchups**
- 🎯 **7,663 charted matches** (475 players) from the Match Charting Project (`mcp_*.parquet`)
- 🤖 **Zero-clone AI / MCP access** via standalone [`sorukumar/tennis-mcp`](https://github.com/sorukumar/tennis-mcp) (`uvx`) or direct DuckDB HTTPS queries
- ⚡ **Base metrics layer** - Pre-calculated player/match statistics in zstd Parquet
- 🔄 **Monthly updates** - Automated via GitHub Actions (1st of month)
- 📈 **9 analysis modules** - NBI, GSDI, Greatness Race, Young Guns, Network Graphs, and more
- 🌐 **Direct integration** - [Tennis Analytics](https://sorukumar.github.io/tennis-analytics/) fetches via GitHub raw URLs

---

## 📊 Key Outputs

### **Base Metrics Tables** (`data/base/`, Parquet + zstd)
| File | Description | Size |
|------|-------------|------|
| `atp_matches_raw.parquet` | 200,105 raw ATP matches (50 columns) | ~5.5 MB |
| `player_metrics.parquet` | 7,622 players × 58 career stats | ~0.3 MB |
| `matches_enriched.parquet` | 200,105 matches × 75 cols with parsed scores | ~7.3 MB |
| `head_to_head.parquet` | 113,744 H2H matchup records | ~0.7 MB |
| `mcp_player_metrics.parquet` | 475 charted players × 30 shot/rally metrics | ~0.06 MB |
| `mcp_matches_enriched.parquet` | 7,663 charted matches joined to TML | ~0.5 MB |
| `mcp_player_crosswalk.parquet` | 1,003 MCP-to-TML player name mappings | ~0.02 MB |

### **Analysis Datasets** (JSON/CSV for visualizations)
- **NBI** (Nailbiter Index) - 687 dramatic GS Finals/SF ranked by drama
- **GSDI** (Grand Slam Dominance Index) - 231 most dominant GS campaigns
- **gs-breakthrough** - 59 GS champions' breakthrough analysis
- **Network Graphs** - 7 player matchup networks with rich metadata
- **Global Evolution** - Geographic diversity trends over time
- **Career Longevity** - Survival analysis of tennis careers
- **Greatness Race** - Career trajectory comparisons (Djoker/Nadal/Fed/Alcaraz/Sinner)
- **Young Guns** - Breakthrough evolution of next-gen stars
- **Indian Players** - India-specific datasets

---

## ⚡ Quick Start

### **Using the Data**

All visualization data files are publicly accessible via GitHub:

```javascript
// Fetch from GitHub in your application
const baseUrl = 'https://raw.githubusercontent.com/sorukumar/tml-data/main/data';

// Example: Load NBI data
fetch(`${baseUrl}/nbi/gs_nailbiters.json`)
  .then(r => r.json())
  .then(matches => console.log(matches));
```

```python
# In Python - load Parquet for analysis
import pandas as pd

# Load player metrics (Parquet - fast!)
players = pd.read_parquet(
    'https://raw.githubusercontent.com/sorukumar/tml-data/main/data/base/player_metrics.parquet'
)

# Or query directly with DuckDB (zero clone, streams only needed Parquet columns over HTTPS)
import duckdb

top_servers = duckdb.sql("""
    SELECT player_name, total_matches, total_wins, gs_titles, grass_win_pct
    FROM 'https://raw.githubusercontent.com/sorukumar/tml-data/main/data/base/player_metrics.parquet'
    WHERE gs_titles >= 3
    ORDER BY gs_titles DESC
""").df()
```

### **Use With Claude, Cursor, Antigravity, or VS Code (MCP)**

Use the standalone zero-clone MCP server at [`sorukumar/tennis-mcp`](https://github.com/sorukumar/tennis-mcp) (no 265 MB repo clone required). Set `TML_DATA_DIR=/path/to/tml-data/data` if you already cloned `tml-data` locally.

### **Running Locally**

```bash
# Shallow clone recommended (~265 MB full raw+parquet tree; --depth 1 skips git history)
git clone --depth 1 https://github.com/sorukumar/tml-data.git
cd tml-data

# Install dependencies
pip install -r requirements.txt

# Run the complete pipeline
python scripts/fetch_2026.py             # Step 1a: Fetch latest CSV (audit log)
python scripts/merge_2026.py             # Step 1b: Merge into Master Parquet database
python scripts/build_base_metrics.py     # Step 2: Build base metrics → Parquet + metadata.json
python scripts/run_aggregations.py       # Step 3: Generate analyses → JSON/CSV
```

---

## 🏗️ Architecture

**3-Tier Pipeline with Parquet Storage**:

```
┌─────────────────────────────────────────────────────────────┐
│ TIER 1: Raw Data Source (Hybrid)                            │
│ • Historical: Sackmann ATP archive (1968-2025)              │
│ • Fresh: Tennismylife Stats Portal (2026+)                  │
│ • Fetched monthly, saved as Parquet (~15 MB)                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ TIER 2: Base Metrics Layer (Parquet)                        │
│ • player_metrics.parquet - 7,622 players × 58 stats         │
│ • matches_enriched.parquet - 200K matches with parsed scores│
│ • head_to_head.parquet - 113K matchup records               │
│ • mcp_*.parquet - 7,663 Match Charting Project records      │
│ • Pre-calculated once, consumed by all analyses & tennis-mcp│
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ TIER 3: Analysis Outputs (JSON/CSV for viz)                 │
│ • NBI, GSDI, gs-breakthrough, Young Guns, Network Graphs    │
│ • Format chosen per visualization needs                      │
└─────────────────────────────────────────────────────────────┘
```

**Why Parquet for Intermediate Files?**
- ✅ **~85% smaller** than CSV+Pickle (~14 MB core base tables vs ~270 MB)
- ✅ **Faster loading & predicate pushdown** with DuckDB / PyArrow
- ✅ **Portable** across Python versions (unlike Pickle)
- ✅ **Compressed** with zstd for optimal size/speed

See [docs/PROCESS_FLOW.md](docs/PROCESS_FLOW.md) and [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) for complete details.

---

## 📁 Data Files

### **Base Metrics** (`data/base/`)
```
data/base/
├── atp_matches_raw.parquet     # Raw fetched data (~15 MB)
├── player_metrics.parquet      # Player career stats (~1 MB)
├── matches_enriched.parquet    # Enriched matches (~20 MB)
├── head_to_head.parquet        # H2H records (~5 MB)
└── metadata.json               # Fetch metadata
```

### **Analysis Outputs** (JSON/CSV)
- `data/nbi/` - Nailbiter Index (3 files)
- `data/gsdi/` - Grand Slam Dominance Index (1 file)
- `data/gs-breakthrough/` - Breakthrough analysis (1 file)
- `data/network/` - Network graphs (7 files)
- `data/globaltop100evolution/` - Global trends (4 files)
- `data/career_longevity/` - Survival analysis (6 files)
- `data/indian/` - India-specific (9 files)

**Total**: 35+ JSON/CSV files, updated monthly

---

## 🔧 Usage Examples

### **Get Grand Slam Champions**

```python
import pandas as pd

# Load player metrics (Parquet)
players = pd.read_parquet("data/base/player_metrics.parquet")

# Filter GS champions
champions = players[players['has_gs_title'] == True]

# Sort by total GS titles
top_players = champions.nlargest(10, 'gs_titles')
print(top_players[['player_name', 'gs_titles', 'career_span_years']])
```

### **Analyze Dramatic Matches**

```python
# Load enriched matches (Parquet)
matches = pd.read_parquet("data/base/matches_enriched.parquet")

# Get GS finals with comebacks from 2 sets down
epic_comebacks = matches[
    (matches['is_grand_slam'] == True) &
    (matches['is_final'] == True) &
    (matches['comeback_score'] >= 2)
]

print(f"Found {len(epic_comebacks)} epic comebacks in GS finals")
```

### **Access H2H Data**

```python
# Load H2H matrix (Parquet)
h2h = pd.read_parquet("data/base/head_to_head.parquet")

# Find Federer-Nadal rivalry
rivalry = h2h[
    ((h2h['player1'] == 'Roger Federer') & (h2h['player2'] == 'Rafael Nadal')) |
    ((h2h['player1'] == 'Rafael Nadal') & (h2h['player2'] == 'Roger Federer'))
]
print(rivalry)
```

---

## 🔄 Automated Updates

GitHub Actions runs on the **1st of every month at 00:00 UTC**:
1. Fetches latest matches from Tennismylife Stats Portal
2. Safely merges them into the master archive
3. Rebuilds base metrics and all analysis products
4. Commits and pushes updates automatically

Manual trigger: **Actions** tab → **Update Tennis Data** → **Run workflow**

---

## 🎯 Integration with Tennis Analytics & `tennis-mcp`

All [Tennis Analytics](https://github.com/sorukumar/tennis-analytics) visualizations fetch data directly from this repository:

```javascript
// Example: gs-breakthrough visualization
d3.csv("https://raw.githubusercontent.com/sorukumar/tml-data/main/data/gs-breakthrough/gs_breakthrough_comparison.csv")
  .then(data => {
    // Render visualization
  });
```

**No local data storage needed** - visualizations and [`sorukumar/tennis-mcp`](https://github.com/sorukumar/tennis-mcp) always use the latest data from GitHub!

---

## 📊 Analysis Modules

| Module | Output | Description |
|--------|--------|-------------|
| **NBI** | `gs_nailbiters.json` | Drama scores for 687 GS Finals/SF |
| **GSDI** | `gs_dominance_rankings.json` | 231 most dominant GS campaigns |
| **gs-breakthrough** | `gs_breakthrough_comparison.csv` | 59 GS champions' paths to first title |
| **Network** | 7 JSON files | Player matchup networks with metadata |
| **Global Evolution** | 4 JSON files | Geographic diversity trends |
| **Career Longevity** | 6 JSON files | Career length survival analysis |
| **Indian Players** | 9 JSON files | India-specific datasets |

Run individual modules:
```bash
python -m aggregations.nbi
python -m aggregations.gsdi
python -m aggregations.gs_breakthrough
```

---

## 🛠️ Requirements

- Python 3.11+
- pandas >= 2.0.0
- numpy >= 1.24.0
- requests >= 2.31.0
- pyarrow >= 12.0.0

---

## 📈 Statistics

- **Data Range**: 1968–2026
- **Total Matches**: 200,105
- **Unique Players**: 7,622
- **H2H Matchups**: 113,744
- **Charted Matches (MCP)**: 7,663 (475 players)
- **Analysis Files**: 35+
- **Pipeline Speed**: ~3-4 minutes (complete)
- **Update Frequency**: Monthly (automated)

---

## 🤝 Contributing

Issues and pull requests welcome! Please:
- Maintain backward compatibility for data schemas
- Update documentation for any changes
- Test with `python scripts/run_aggregations.py`

---

## 📝 Data Attribution

Raw match data sourced from:
- [TML-Database](https://github.com/Tennismylife/TML-Database) (ATP historical & live updates)
- [Tennismylife Stats Portal](http://stats.tennismylife.org/tennis-match-database) (Live updates)
- [Match Charting Project](https://github.com/JeffSackmann/tennis_MatchChartingProject) (Point-by-point charting — CC BY-NC-SA 4.0)

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details.

The source data from TML-Database and the Match Charting Project (`CC BY-NC-SA 4.0`) remain subject to their respective license terms.

---

## 🔗 Links

- **Live Visualizations**: https://sorukumar.github.io/tennis-analytics/
- **Tennis Analytics Repo**: https://github.com/sorukumar/tennis-analytics
- **Tennis MCP Server**: https://github.com/sorukumar/tennis-mcp
- **TML-Database**: https://github.com/Tennismylife/TML-Database
- **Data Files**: https://github.com/sorukumar/tml-data/tree/main/data

---

**Last Updated**: November 2026  
**Architecture Version**: 3.1 (Parquet Warehouse + MCP Charting Layer)  
**Python**: 3.11+
