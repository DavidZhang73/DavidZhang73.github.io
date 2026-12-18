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

abstract: "三维装配并不只是预测一系列相互独立的零件位姿，而是一个受当前状态约束的长时程决策问题：既要推理下一步装配哪个零件，也要规划如何把零件移到位。现有基准往往只在特定场景下研究六自由度位姿推理或轨迹预测，尚未解决如何跨领域、跨初始构型进行通用的过程级学习。为此，我们提出 AssemblyVerse，一个涵盖多个领域的大规模数据集，用于研究多样物体与复杂装配构型的过程级多模态装配推理与规划。AssemblyVerse 包含五个领域的 10,809 个装配实例和 192,412 个装配步骤。每一步都与渲染的指令图、文字指令、逐步演变的装配状态，以及经过几何验证的无碰撞轨迹对齐。基于 AssemblyVerse，我们提出视觉语言三维装配模型 AssemblyMind。该模型通过辅助的装配顺序定位头确定接下来的装配步骤，并将六自由度轨迹表示为重新排序的离散位姿标记，以自回归方式生成。随机化零件初始摆放的监督微调提高了模型对不同初始构型的鲁棒性；GV-GRPO 则直接优化预测轨迹的几何有效性，同时不牺牲最终位姿的准确性。广泛的跨领域实验表明，在 AssemblyVerse 上表现良好的模型能够迁移其过程级学习能力。与此前的最先进方法相比，AssemblyMind 显著改善了装配顺序定位、最终位姿预测和无碰撞轨迹生成。"

# Summary. An optional shortened abstract.
summary: "AssemblyVerse 覆盖五个领域的 10,809 个装配实例和 192,412 个步骤，将图文指令与逐步装配状态、无碰撞轨迹配对。AssemblyMind 对装配顺序进行定位，并自回归预测六自由度轨迹。"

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
