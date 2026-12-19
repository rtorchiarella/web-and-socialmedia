# Data dictionary: `data/processed/`

Bluesky posts about the Milano Cortina 2026 Winter Olympics, 1 Feb to 1 Mar 2026.
List columns (`langs`, `hashtags`, `mentions`, `links`, `matched_queries`) are stored as JSON strings: load posts with `load_posts()` from `src/wsa/processing.py`.

| File | Used by | One row per |
|---|---|---|
| `edges_interactions.csv` | Network | directed account pair (weighted) |
| `users.csv` | Network (+ Content for joins) | account |
| `edges_follows.csv` | Network | follow among top 200 accounts |
| `edges_mentions/replies/quotes.csv` | Network | single interaction |
| `posts_clean.csv` | Content | post |
| `hashtags_long.csv` | Content | (post, hashtag) pair |

---

## Roberto (Part 2): Network analysis

### `edges_interactions.csv` (main graph)
| Column | Meaning |
|---|---|
| `source_did` | account that mentioned / replied / quoted |
| `target_did` | account on the receiving end |
| `n_mention`, `n_reply`, `n_quote` | count of each interaction type |
| `weight` | total of the three, edge weight for centrality and community detection |

### `users.csv` (node table)
| Column | Meaning |
|---|---|
| `did` | permanent account ID (join key) |
| `handle`, `display_name` | @name and display name |
| `n_posts`, `n_replies` | posts / replies in the dataset |
| `total_likes`, `total_reposts` | engagement received by its posts |
| `main_lang` | most common post language |
| `high_volume` | possible bot / news feed |
| `interactions_received`, `interactions_sent` | weighted in-degree / out-degree |
| `in_dataset_as_author` | False if the account was only mentioned/replied to/quoted |
| `description` | profile bio |
| `followers_count`, `follows_count`, `posts_count` | profile counts (all-time) |
| `account_created_at` | account creation date |

Profile columns are empty for accounts whose profile was not fetched.

### `edges_follows.csv` (top 200 central accounts)
| Column | Meaning |
|---|---|
| `source_did` | follower |
| `target_did`, `target_handle` | followed account |
| `target_in_dataset` | True if the followed account is also in our data |

### `edges_mentions.csv`, `edges_replies.csv`, `edges_quotes.csv`
| Column | Meaning |
|---|---|
| `source_did`, `target_did` | the two accounts |
| `type` | `mention`, `reply` or `quote` |
| `uri` | post that created the link |
| `created_at` | when |

Self-loops are removed. Useful for comparing networks per interaction type.

---

## Gabriel (Part 3): Content analysis

### `posts_clean.csv`
| Column | Meaning |
|---|---|
| `uri` | unique post ID |
| `cid` | content hash |
| `created_at` | posting time (UTC) |
| `indexed_at` | when Bluesky indexed it |
| `date` | YYYY-MM-DD, for timelines |
| `text` | original text |
| `clean_text` | cleaned text, for sentiment / NER / retrieval |
| `langs` | author-tagged languages (list) |
| `lang` | main language (`en`, `it`, ..., `unknown`) |
| `author_did`, `author_handle`, `author_display_name` | author |
| `reply_count`, `repost_count`, `like_count`, `quote_count` | engagement |
| `engagement` | sum of the four |
| `hashtags` | lowercased hashtags (list) |
| `mentions` | DIDs of mentioned accounts (list) |
| `links` | URLs (list) |
| `is_reply`, `is_quote` | post type flags |
| `reply_parent_uri`, `reply_parent_did` | post / author replied to |
| `reply_root_uri` | first post of the thread |
| `quote_uri`, `quote_did` | quoted post / author |
| `embed_type` | attachment type (images, external link, quote...) |
| `matched_queries` | search terms that found the post (list) |
| `author_high_volume` | author posted above threshold, likely bot / news feed |

### `hashtags_long.csv`
| Column | Meaning |
|---|---|
| `hashtag` | single hashtag |
| `uri`, `author_did`, `created_at`, `date`, `lang` | copied from the post |

---

## Both
- Filter bots with `author_high_volume` (posts) or `high_volume` (users).
- Join posts to users on `posts.author_did = users.did`, e.g. to compare sentiment across detected communities.
