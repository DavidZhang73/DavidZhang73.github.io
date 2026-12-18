---
title: "AssemblyVerse: Towards Multimodal 3D Assembly Reasoning & Planning"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - "Junwei Zhou"
  - "admin"
  - "Bernhard Egger"
  - "Moitreya Chatterjee"
  - "Suhas Lohit"
  - "Yu-Wing Tai"
  - "Tim K. Marks"
  - "Anoop Cherian"

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

date: "2027-04-26T00:00:00Z"
doi:

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-17T13:29:53Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: In *International Conference on Learning Representations (ICLR 2027)*
publication_short: In *ICLR 2027*

abstract: "The task of 3D assembly is not merely predicting a sequence of independent part poses; it is a long-horizon, state-conditioned decision problem that couples reasoning about what to assemble next with planning how to move each part into place. Existing benchmarks address either 6-DoF pose reasoning or trajectory prediction in specialized regimes, leaving open the general process-level learning across domains and initial configurations. Towards this end, we introduce AssemblyVerse, a large-scale, multi-domain dataset for process-level multimodal assembly reasoning and planning of diverse objects and complex assembly configurations. AssemblyVerse contains 10,809 assemblies spanning five domains and 192,412 assembly steps. Each step is aligned with rendered instruction diagrams, text instructions, evolving assembly states, and geometrically verified collision-free trajectories. Building on AssemblyVerse, we present AssemblyMind, a vision-language 3D assembly model that grounds each subsequent assembly step through an auxiliary order-grounding head and autoregressively generates 6-DoF trajectories as reordered discrete pose tokens. Our staging-randomized supervised fine-tuning improves robustness to diverse initial part configurations, while GV-GRPO directly optimizes geometric validity of predicted trajectories without sacrificing final-pose accuracy. Extensive experiments across domains demonstrate that strong performance on AssemblyVerse enables transferability of process-level learning. Compared to the previous state of the art, AssemblyMind substantially improves order grounding, final-pose prediction, and collision-free trajectory generation."

# Summary. An optional shortened abstract.
summary: "AssemblyVerse covers 10,809 assemblies across five domains and 192,412 steps, pairing diagrams and text with evolving assembly states and collision-free trajectories. AssemblyMind grounds the assembly order and autoregressively predicts 6-DoF trajectories."

tags:
  - "3D Assembly"
  - "Multimodal Reasoning"

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
links:
  - name: OpenReview
    url: https://openreview.net/forum?id=sLG5Quwcrk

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
