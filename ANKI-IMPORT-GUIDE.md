# Anki Flashcard Import Guide

This guide covers how to install Anki, import the flashcard decks included in this repository, and configure your study sessions for optimal retention.

---

## What is Anki?

[Anki](https://apps.ankiweb.net/) is a free, open-source flashcard application that uses **spaced repetition** -- an algorithm that schedules card reviews at increasing intervals based on how well you remember each card. Cards you struggle with appear more frequently; cards you know well appear less often. This is one of the most efficient study methods available, backed by decades of cognitive science research.

---

## Step 1: Install Anki

### Desktop (Windows, macOS, Linux)

1. Go to https://apps.ankiweb.net/
2. Download the installer for your operating system
3. Run the installer and follow the prompts

### Mobile

| Platform | App | Cost |
|----------|-----|------|
| Android | [AnkiDroid](https://play.google.com/store/apps/details?id=com.ichi2.anki) | Free |
| iOS | [AnkiMobile Flashcards](https://apps.apple.com/app/ankimobile-flashcards/id373493387) | $24.99 |

### Web (Optional)

Create a free account at https://ankiweb.net/ to sync decks across devices.

---

## Step 2: Import the Decks

This repository includes decks in three formats. Choose the one that matches your file.

### Format A: Anki Package (.apkg)

**Applies to**: `nca-aiio/anki/NCA-AIIO-prep.apkg`

This is the simplest format -- it contains cards, deck structure, and metadata in a single file.

1. Open Anki on your desktop
2. Either:
   - Double-click the `.apkg` file, or
   - Go to **File > Import** and select the `.apkg` file
3. Click **Import**
4. The deck appears in your deck list immediately

### Format B: Tab-Separated Text (.txt)

**Applies to**: `ncp-aii/anki/NCP-AII_v2.0.txt`, `ncp-aii/anki/NCP-AII_v2.1.txt`, `nca-aiio/anki/NCA-AIIO-anki-deck.txt`

These files use Anki's native text import format with metadata headers.

1. Open Anki on your desktop
2. Go to **File > Import**
3. Select the `.txt` file
4. Anki will read the headers automatically. Verify these settings:
   - **Separator**: Tab
   - **Allow HTML in fields**: Checked (critical -- the cards use HTML formatting)
   - **Deck**: Should auto-populate from the `#deck:` header in the file
   - **Note type**: Basic (auto-populated from `#notetype:` header)
   - **Field 1**: Front
   - **Field 2**: Back
   - **Field 3**: Tags (if present)
5. Click **Import**

**If cards appear with raw HTML tags** (`<b>`, `<br>`, `<code>`): you missed the "Allow HTML in fields" checkbox. Delete the imported deck and re-import with HTML enabled.

### Format C: Pipe-Separated CSV (.csv)

**Applies to**: `ncp-aii/anki/ncp_aii_anki_deck.csv`

1. Open Anki on your desktop
2. Go to **File > Import**
3. Select the `.csv` file
4. Configure:
   - **Separator**: Pipe (`|`)
   - **Allow HTML in fields**: Checked
   - **Deck**: Create a new deck named "NCP-AII"
   - **Field 1**: Front
   - **Field 2**: Back
5. Click **Import**

---

## Step 3: Sync to Mobile (Optional)

To study on your phone or tablet:

1. Create a free account at https://ankiweb.net/
2. On desktop: **Tools > Sync** -- log in with your AnkiWeb credentials
3. On mobile: open AnkiDroid or AnkiMobile and log into the same account
4. Tap the sync button -- all decks transfer automatically

Sync before and after every study session on any device.

---

## Study Configuration

### Recommended Deck Settings

On desktop, click the gear icon next to any deck, then select **Options**:

```
New Cards:
  Learning steps:         1m 10m
  New cards per day:      10
  Graduating interval:    1 day
  Easy interval:          4 days

Reviews:
  Maximum reviews per day: 200
  Easy bonus:             130%
  Interval modifier:      100%
  Maximum interval:       365 days

Lapses:
  Relearning steps:       10m
  New interval:           50%
  Minimum interval:       1 day
```

### Daily Study Routine

| Duration | Activity |
|----------|----------|
| 15--30 min/day | Review all due cards, learn 5--10 new cards |
| Best time | Morning, before daily fatigue sets in |
| Frequency | Daily -- consistency is more important than session length |

### Rating Cards Honestly

When Anki shows a card, you rate how well you remembered it:

| Button | Meaning | Effect |
|--------|---------|--------|
| **Again** | Did not remember | Card reappears in 1 minute |
| **Hard** | Struggled to recall | Shorter review interval |
| **Good** | Remembered correctly | Normal review interval |
| **Easy** | Trivially easy | Much longer review interval |

Rate honestly. Marking "Good" when you guessed undermines the algorithm and wastes study time.

---

## Deck Contents Summary

### NCA-AIIO Deck (62 cards)

Covers all NCA-AIIO exam domains:

- GPU architecture (CUDA cores, Tensor cores, memory)
- NVIDIA software stack (AI Enterprise, CUDA, Container Toolkit)
- AI/ML/DL fundamentals and frameworks
- Infrastructure operations (power, cooling, networking)
- Virtualization (vGPU, MIG, Kubernetes)
- Cluster scheduling (Slurm, Kubernetes)
- Industry use cases

### NCP-AII Decks (75 cards each)

Scenario-based questions covering all 5 NCP-AII exam domains:

- **Domain 1 -- Cluster Test and Verification** (33%): HPL, NCCL-Tests, DCGM, firmware validation, burn-in
- **Domain 2 -- System and Server Bring-Up** (31%): Deployment sequence, BMC, Fabric Manager, cabling
- **Domain 3 -- Control Plane Installation** (19%): BCM, OS provisioning, containers, NGC CLI
- **Domain 4 -- Troubleshoot and Optimize** (12%): XID errors, hardware faults, performance tuning
- **Domain 5 -- Physical Layer Management** (5%): MIG, BlueField DPU

Each card presents a realistic scenario with four options, followed by the correct answer and detailed explanations of why each incorrect option fails.

**v2.0 vs v2.1**: Both decks cover the same domains with different question sets. Using both provides 150 unique practice scenarios.

---

## Troubleshooting

**Deck does not appear after import**: Check that you are in the correct Anki profile (File > Switch Profile).

**Cards show raw HTML**: Re-import with "Allow HTML in fields" enabled.

**Too many reviews piling up**: Reduce "New cards per day" to 5. Clear the review backlog before learning new cards.

**Cards appear too frequently or infrequently**: Adjust the "Interval modifier" in deck options. Increase to see cards less often, decrease for more frequent reviews.

**Lost progress after sync**: AnkiWeb keeps the latest sync. On desktop: Tools > Preferences > Backups to restore.

---

## Additional Anki Resources

| Resource | URL |
|----------|-----|
| Anki Manual | https://docs.ankiweb.net/ |
| Spaced Repetition Science | https://www.gwern.net/Spaced-repetition |
| Effective Anki Guide (Video) | https://www.youtube.com/results?search_query=how+to+use+anki+effectively |
