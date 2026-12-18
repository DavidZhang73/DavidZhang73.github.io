---
title: "A Surrogate Distribution Perspective on Key-Value Cache Merging"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - "Stephen Gould"
  - "admin"
  - "Gil Avraham"
  - "Anton van den Hengel"

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

date: "2027-04-26T00:00:00Z"
doi:

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-17T13:51:35Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: In *International Conference on Learning Representations (ICLR 2027)*
publication_short: In *ICLR 2027*

abstract: "Merging entries in the key-value (KV) cache of large language models is a promising approach for managing GPU memory and throughput, and hence scaling to larger context windows. However, naively merging entries changes the scaled dot-product attention output at each layer, and if done aggressively seriously degrades accuracy on retrieval and reasoning tasks. In this paper we observe that the exact contribution of a merged cluster to attention is the cumulant generating function of the distribution of its constituent key norms, together with the mean value under the exponential tilting of that distribution induced by the query. Compensating for a merge is therefore a question of which surrogate distribution to substitute for the cluster, and we show that a two-atom surrogate matching the cluster's first two key-norm moments yields closed-form corrections to both the attention score and the merged value, at a cost of two scalars and one vector per merged cache slot. We include in our analysis the Gaussian surrogate implicit in a second-order Taylor expansion of the attention score function. The resulting corrections are exact for two-token merges and for every query, and reduce exactly to standard attention for entries that have never been merged. Moreover, the statistics that our corrections depend on are invariant to the order in which merges are performed, so clusters can grow online as new tokens are processed. Experiments validate our theory by measuring fidelity of the induced corrections and sweeping performance on standard reasoning and retrieval tasks against merge threshold."

# Summary. An optional shortened abstract.
summary: "A two-atom surrogate distribution gives closed-form corrections to attention scores and merged values when merging key-value cache entries. It matches the first two key-norm moments and adds two scalars and one vector per merged slot."

tags:
  - "Large Language Models"
  - "KV Cache"

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
links:
  - name: OpenReview
    url: https://openreview.net/forum?id=ZdNepVDpMe

url_pdf: ''
url_project: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_slides: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  placement: 2
  caption: ''
  focal_point: fit
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides:
---
