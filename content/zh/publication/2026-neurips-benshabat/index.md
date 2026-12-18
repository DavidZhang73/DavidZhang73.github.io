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

abstract: "尽管文本驱动的人体动作生成已日趋成熟，纯手部动作合成仍受数据瓶颈制约。现有数据集往往将手视为刚性末端执行器，缺乏细粒度文本描述，或规模过小，难以支持稳健的泛化。我们提出 RoMo Hands，一个从真实场景视频中构建、与文本配对的数据集，包含约 54.2 万条序列（884 小时，以每秒 30 帧计共 9,550 万帧），规模比已有工作高出一个数量级。为确保高质量监督，我们采用严格的灵巧度筛选，剔除关节活动不足的序列，使数据分布聚焦于复杂的双手动作。每段片段均配有五级文本描述，粒度从全局语义标签逐步细化至原子级手指状态，并按照层级分类体系组织。为弥合人体与手部动作模型架构之间的差距，我们提出一种新的 393 维双手表示，将人体动作的冗余表示范式适配到手部的高自由度运动学结构。对扩散、掩码 token 和自回归生成模型的系统性评测揭示了这些手部专用适配下的不同权衡，其中包括语义对齐与运动学合理性之间的显著分歧。我们的数据集、表示与评测基准为下一代灵巧动作合成奠定了严谨的基础。"

# Summary. An optional shortened abstract.
summary: "RoMo Hands 是一个大规模文本配对手部动作数据集，包含约 54.2 万条双手动作序列，提供五级文本描述与统一的 393 维表示，用于文本到手部动作生成评测。"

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
  caption: "RoMo Hands 数据集概览：层级动作分类与双手动作示例。"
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

