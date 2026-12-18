---
title: "RoMo Hands: A Large Scale Richly Organized Text to Hand Motion Dataset"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - "Yizhak Ben-Shabat"
  - "admin"
  - "Joseph Liu"
  - "Seonghyeon Moon"
  - "Young-Yoon Lee"
  - "Haomiao Jiang"
  - "Oren Jacob"
  - "Mubbasir Kapadia"

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

date: "2026-10-15T00:00:00Z"
doi:

# Schedule page publish date (NOT publication's date).
# publishDate: '2022-10-07T00:00:00Z'

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: In *Conference on Neural Information Processing Systems 2026*
publication_short: In *NeurIPS 2026*

abstract: "While text-driven body motion generation has matured, pure-hand synthesis remains bottlenecked by data. Existing datasets often treat hands as rigid end-effectors, lack fine-grained captions, or are too limited in scale to support robust generalization. We introduce RoMo Hands, an in-the-wild, text-paired dataset of ∼542K sequences (884 hours, 95.5M frames at 30fps) which is an order of magnitude larger than prior work. To ensure high-quality supervision, a stringent dexterity filter discards low-articulation sequences, focusing the distribution on complex bimanual movement. Each clip is paired with five captions at increasing granularities from global semantic tags to atomic finger states, organized under a hierarchical taxonomy. To bridge the gap between body and hand architectures, we propose a novel 393-D bimanual representation that adapts redundant body-motion paradigms to the high-DoF kinematics of hands. Systematic benchmarking of diffusion, masked-token, and autoregressive generators reveals distinct trade-offs under these hand-specific adaptations, including a sharp divergence between semantic alignment and kinematic plausibility. Our dataset, representation, and benchmark establish a rigorous foundation for the next generation of dexterous motion synthesis."

# Summary. An optional shortened abstract.
summary: "RoMo Hands is a large-scale text-paired hand motion dataset with approximately 542K bimanual sequences, five caption granularities, and a unified 393-D representation for evaluating text-to-hand motion generation."

tags:
  - Deep Learning
  - Hand Motion Generation

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
links: []

url_pdf: https://romodataset.github.io/romo-hands/static/paper/RoMo_Hands.pdf
url_project: https://romodataset.github.io/romo-hands/
url_code: ''
url_dataset: https://huggingface.co/datasets/RoMoDataset/RoMo-Hands
url_poster: ''
url_slides: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  placement: 2
  caption: "RoMo Hands dataset overview with hierarchical action categories and bimanual motion examples."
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

