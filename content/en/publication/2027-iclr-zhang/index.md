---
title: "AssemblyWorld: Rethinking 3D Assembly with General-Purpose Agents"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - admin
  - Yeying Fan
  - Moitreya Chatterjee
  - Suhas Lohit
  - Bernhard Egger
  - Tim K. Marks
  - Anoop Cherian
  - Stephen Gould

# Author notes (optional)
author_notes:
  - "Equal contribution"
  - "Equal contribution"
  - ""
  - ""
  - ""
  - ""
  - ""
  - ""

date: "2027-04-26T00:00:00Z"
doi:

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-17T13:52:48Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: In *International Conference on Learning Representations (ICLR 2027)*
publication_short: In *ICLR 2027*

abstract: "The task of 3D assembly requires translating an understanding of parts and their relationships into precise spatial arrangements. Can pretrained general-purpose agents assemble objects through visual interaction without additional assembly-specific fine-tuning? To investigate this question, we introduce AssemblyWorld, an interactive 3D environment in which agents inspect rendered views and manipulate supplied rigid parts, guided by images or assembly manuals when available. Agents perceive part geometry through 2D views rather than direct access to mesh vertices or faces, while their resulting assemblies are evaluated geometrically. Building on this environment, we construct AssemblyWorldBench, comprising 100 assembly tasks across 80 objects spanning furniture, industrial assembly, and fracture reassembly. Evaluating eight agent systems reveals substantial differences in their capabilities. The strongest system achieves 80.9% part accuracy but 59.4% complete-assembly success. The evaluated open-source systems lag substantially behind their stronger closed-source peers in both execution reliability and assembly accuracy. Analyses of visual references, interaction trajectories, and failures show how agents revise assemblies while leaving residual positioning errors. AssemblyWorld provides a common setting for both assessing the capabilities of interactive assembly agents and characterizing the gap between approximate structure recovery and precise reconstruction."

# Summary. An optional shortened abstract.
summary: "AssemblyWorld evaluates pretrained general-purpose agents on interactive 3D assembly without assembly-specific fine-tuning. AssemblyWorldBench spans 100 tasks across 80 objects in furniture, industrial assembly, and fracture reassembly; the strongest of eight systems achieves 80.9% part accuracy and 59.4% complete-assembly success."

tags:
  - Deep Learning
  - 3D Assembly
  - Multimodal Agents

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
links:
  - name: OpenReview
    url: https://openreview.net/forum?id=UbWa5tcebQ
  - name: ArXiv
    url: https://arxiv.org/abs/2609.40353

url_pdf: https://arxiv.org/pdf/2609.40353
url_project: https://assemblyworld.github.io/
url_code: https://github.com/AssemblyWorld/assembly-world-bench
url_dataset: https://huggingface.co/datasets/AssemblyWorld/AssemblyWorldBench
url_poster: ''
url_slides: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  placement: 2
  caption: "(a) Prior specialized assembly methods across three domains. (b) AssemblyWorld connects a general-purpose model and execution harness to an interactive 3D environment through MCP. Agents inspect views and manipulate supplied parts, using visual references when available. Targets illustrate assembly goals, not agent outputs; reference conditions, layouts, colors, and the manual icon are illustrative."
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
