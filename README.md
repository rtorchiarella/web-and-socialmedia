# Milano Cortina 2026 on Bluesky: network and content analysis

Group project for *Web and Social Media Search and Analysis* (Track 1, Social Media Analysis).

**Objective:** describe how the Milano Cortina 2026 Winter Olympics (6 to 22 February 2026) were discussed on Bluesky:
which accounts drove the conversation (network analysis), which communities formed, and how sentiment,
emotions and the entities discussed differ between communities and over time (content analysis).

## Research questions

1. **Who drove the conversation?** Which accounts were most central (athletes, media, official accounts, fans)?
2. **Which communities formed?** Are they split by language (Italian vs English), by sport, or by type of account?
3. **How did people feel?** How did sentiment and emotions change across the Games (opening ceremony, Italian medals, closing ceremony)?
4. **What was talked about?** Which athletes, places and organisations were mentioned most (NER)?
5. **Do communities differ?** Does sentiment or topic differ between the communities found in Q2?

## Plan and methods (all from the course labs)

| Part | Owner | Input | Methods | Output |
|---|---|---|---|---|
| 1. Data collection and cleaning | Dani | Bluesky API | atproto `search_posts` (q / tag, since / until), facets, `get_profiles`, `get_follows` | `data/processed/*.csv`, descriptive charts |
| 2. Network analysis | Roberto | `edges_interactions.csv`, `users.csv`, `edges_follows.csv` | networkx: degree, in/out-degree, closeness, betweenness, PageRank; density, clustering, components, assortativity (by language); communities with greedy modularity and Louvain (compare with Girvan-Newman or fluid communities on the largest component) | top accounts table, community labels per account, network plots |
| 3. Content analysis | Gabriel | `posts_clean.csv`, `hashtags_long.csv` | NLTK preprocessing; sentiment with VADER, AFINN and a Hugging Face BERT model (EN) or multilingual model (IT); emotions with NRCLex; NER with spaCy, entity linking with DBpedia Spotlight | sentiment over time, emotions per event, top entities |
| Joint | All | posts joined with communities (`author_did` = `did`) | compare sentiment, emotions and entities per community | final Results section |

Bots and news feeds are flagged (`author_high_volume`, `high_volume`); every analysis is run with and without them.

## Deliverables

- **Report** with sections Objective, Data, Models, Results (grading: objective 1, data 1, models 2.5, results 2.5, visualisation 1).
- **Data and code**: this repository, with README.
- **Slides** for a ~15 minute presentation; each member presents their part.
- Upload to the Google Drive folder `WSA_surname1_surname2_surname3` at least **7 days before the written exam**.

## Next steps

- [x] Collection pipeline and shared CSV files (Part 1)
- [ ] `02_network_analysis.ipynb` (Part 2, Roberto)
- [ ] `03_content_analysis.ipynb` (Part 3, Gabriel)
- [ ] Joint community x sentiment analysis
- [ ] Figures in `figures/`, then report and slides

Column-by-column descriptions of every file are in [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md).

## Structure

```
notebooks/
  01_data_collection.ipynb   Part 1: Bluesky collection, cleaning, shared CSVs, descriptive charts
  02_network_analysis.ipynb  Part 2 (to do): centrality, communities, assortativity
  03_content_analysis.ipynb  Part 3 (to do): sentiment, emotions, NER
src/wsa/
  bluesky.py                 atproto helpers: login, search, facets, profiles, follows
  processing.py              cleaning, edge/node tables, CSV save/load
data/
  raw/                       API dumps, one file per (day, query); git-ignored
  processed/                 shared tables used by parts 2 and 3
figures/                     charts for the report and slides
```

## Data collection (Part 1)

- `search_posts` (AT Protocol) for 5 keywords (English and Italian) and 5 hashtags, run **day by day**
  from 1 Feb to 1 Mar 2026 with `since`/`until` and cursor pagination, up to 300 posts per query per day.
- Each (day, query) chunk is saved immediately to `data/raw/`, so an interrupted run resumes where it stopped.
- Hashtags, mentions and links come from the post facets; reply and quote targets come from the
  parent/quoted post URIs.
- Cleaning: deduplication by post URI, time-window filter, empty posts removed, relevance filter on
  text and hashtags, `clean_text` for NLP, flag for very high-volume accounts (possible bots).
- Profiles (followers, posts) for up to 10,000 accounts and follows for the 200 most central accounts.

## Shared files (`data/processed/`)

| File | Rows | Key columns |
|---|---|---|
| `posts_clean.csv` | one per post | `uri`, `created_at`, `author_did`, `text`, `clean_text`, `lang`, `hashtags`, `mentions`, `like_count`, `repost_count`, `is_reply`, `is_quote` |
| `hashtags_long.csv` | one per (post, hashtag) | `uri`, `hashtag`, `date`, `lang` |
| `users.csv` | one per account | `did`, `handle`, `n_posts`, `interactions_received`, `followers_count`, `main_lang`, `high_volume` |
| `edges_mentions.csv`, `edges_replies.csv`, `edges_quotes.csv` | one per interaction | `source_did`, `target_did`, `uri`, `created_at` |
| `edges_interactions.csv` | one per directed pair | `source_did`, `target_did`, `n_mention`, `n_reply`, `n_quote`, `weight` |
| `edges_follows.csv` | one per follow | `source_did` follows `target_did`, `target_in_dataset` |
| `collection_summary.json` | | counts for the report's Data section |

List columns are JSON strings; `wsa.processing.load_posts()` parses them.

## Team

| Part | Member |
|---|---|
| 1. Data collection and cleaning | Dani |
| 2. Network analysis | Roberto |
| 3. Content analysis | Gabriel |

## Running the network analysis notebook (in progress)

`notebooks/network_analysis.ipynb` is a first version of Part 2: data validation, graph construction,
network structure, degree distribution and centrality (community detection still to do).

1. Install the dependencies (Python 3.10+):
   ```
   pip install -r requirements.txt
   ```
2. Copy Dani's processed CSVs into `data/processed/` (the `data/` folder is git-ignored and is shared separately).
   The notebook needs `edges_interactions.csv`, `edges_mentions.csv`, `edges_replies.csv`, `edges_quotes.csv`,
   `edges_follows.csv`, `users.csv` and `posts_clean.csv`.
3. Start Jupyter from the repository root and run all cells of `notebooks/network_analysis.ipynb`
   (about 2 minutes):
   ```
   jupyter notebook
   ```
