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

abstract: "合并大语言模型键值（KV）缓存中的条目，有望降低 GPU 显存开销、改善吞吐量，并由此支持更长的上下文窗口。然而，直接合并条目会改变每一层的缩放点积注意力输出；合并幅度过大时，检索和推理任务的准确率会显著下降。本文指出，合并簇对注意力的精确贡献由两部分决定：簇内各键向量范数所形成分布的累积量生成函数，以及在查询对该分布施加指数倾斜后对应的值向量均值。因此，补偿合并误差的关键在于选择哪种代理分布来代替原簇。我们证明，匹配簇内键向量范数前两阶矩的双点代理分布，可以同时为注意力分数和合并后的值向量导出闭式修正，每个合并槽位只需额外保存两个标量和一个向量。我们还分析了注意力分数函数的二阶泰勒展开所隐含的高斯代理分布。所得修正对两个标记的合并和任意查询都是精确的；对于从未合并的条目，则严格退化为标准注意力。此外，修正所依赖的统计量不受合并顺序影响，因此可随新标记的处理在线扩展各簇。我们通过衡量修正的保真度，并在不同合并阈值下评估标准推理和检索任务的表现，以验证上述理论。"

# Summary. An optional shortened abstract.
summary: "本文用双点代理分布匹配键向量范数的前两阶矩，为合并 KV 缓存时的注意力分数与合并后的值推导闭式修正。每个合并槽位只需额外保存两个标量和一个向量。"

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
