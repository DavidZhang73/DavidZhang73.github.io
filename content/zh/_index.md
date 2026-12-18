---
# Leave the homepage title empty to use the site title
title: ""
date: 2024-02-23
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: 简介
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: collection
    id: featured
    content:
      title: 精选文章
      filters:
        folders:
          - publication
        featured_only: true
    design:
      columns: "2"
      view: card
  - block: collection
    id: publications
    content:
      title: 文章
      subtitle:
      text: |-
        {{% callout note %}}
        [查看更多](./publication/).
        {{% /callout %}}
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      columns: "1"
      view: citation
  - block: portfolio
    id: projects
    content:
      title: 项目
      subtitle:
      filters:
        folders:
          - project
      # Default filter index (e.g. 0 corresponds to the first `filter_button` instance below).
      default_button_index: 0
      # Filter toolbar (optional).
      # Add or remove as many filters (`filter_button` instances) as you like.
      # To show all items, set `tag` to "*".
      # To filter by a specific tag, set `tag` to an existing tag name.
      # To remove the toolbar, delete the entire `filter_button` block.
      buttons:
        - name: 所有
          tag: "*"
        - name: 深度学习
          tag: Deep Learning
        - name: 网页开发
          tag: Web Development
        - name: 工具
          tag: Tool
    design:
      # Choose how many columns the section has. Valid values: '1' or '2'.
      columns: "1"
      view: showcase
      # For Showcase view, flip alternate rows?
      flip_alt_rows: true
  - block: experience
    id: experience
    content:
      title: 经历
      subtitle:
      # Date format for experience
      #   Refer to https://docs.hugoblox.com/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: 高级机器学习工程师
          company: Roblox
          company_url: "https://www.roblox.com/"
          company_logo: roblox
          location: 圣马特奥，美国
          date_start: "2026-12-08"
          description: "研究面向游戏的实时交互式人体动作生成。"
        - title: 研究实习生
          company: MetacognitionAI
          company_url: "https://metacognitionai.com/"
          company_logo: metacognitionai
          location: 澳大利亚（远程）
          date_start: "2026-07-20"
          date_end: "2026-11-20"
          description: >-
            研究面向 LLM、Agent 与 VLA 基于 KVCache 的记忆表示，探索其可压缩与可组合性质；负责问题定义、方案设计、实验与原型验证，并实现上下文组合、KVCache 占用测量及可视化。
        - title: 研究实习生
          company: Mitsubishi Electric Research Laboratories (MERL)
          company_url: "https://www.merl.com/"
          company_logo: merl
          location: 波士顿，美国
          date_start: "2025-10-27"
          date_end: "2026-03-20"
          description: >-
            负责 *AssemblyDyno* 的模型实现、训练与实验，融合多模态装配手册与 3D 零件点云，联合预测装配顺序、最终位姿和 6-DoF 装配轨迹；项目构建覆盖 2,789 个工业物体的 *AssemblyBench*，*AssemblyDyno* 将最终位姿预测成功率提升 12%，并在物理仿真中取得约 33% 的成功率（基线约 3%）；合作成果发表于 CVPR 2026。探索自回归装配模型 *StepPA* 的实现、训练与实验，通过逐步组装零件研究并尝试缓解自回归过程中的累计误差。
        - title: 研究实习生
          company: Roblox
          company_url: "https://www.roblox.com/"
          company_logo: roblox
          location: 湾区，美国
          date_start: "2025-07-21"
          date_end: "2025-10-17"
          description: >-
            作为第一作者端到端主导 *RoMo* 项目，从约 14 年时长的原始视频中构建 82 万余条、1,237 余小时的文本到 3D 人体动作生成数据；设计包含 54 个类别和 2,065 个子类别的三级语义体系，成果发表于 CVPR 2026。设计并独立开发跨近百台服务器的分布式任务编排平台 *ProjectMay*，将原预计约 3 个月的数据处理流程缩短至约 2 周，并在公司内部继续支撑后续 *RoMo Hands* 研究。参与开发 *Motion Toolbox*，支持人体动作数据处理、质量评估与可视化，服务 *RoMo* 数据构建、分析与模型评测。

        - title: 教学助理
          company: The Australian National University
          company_url: "https://www.anu.edu.au/"
          company_logo: anu
          location: 堪培拉，澳大利亚
          date_start: "2025-07-21"
          date_end: "2025-10-17"
          description: >-
            我是[COMP8536 - Advanced Topics in Deep Learning for Computer Vision](https://programsandcourses.anu.edu.au/2024/course/comp8536)的助教。

        - title: 教学助理
          company: The Australian National University
          company_url: "https://www.anu.edu.au/"
          company_logo: anu
          location: 堪培拉，澳大利亚
          date_start: "2024-02-19"
          date_end: "2024-05-24"
          description: >-
            我是[COMP4528/COMP6528 - Computer Vision](https://programsandcourses.anu.edu.au/2024/course/COMP4528)的助教。

        - title: 教学助理
          company: The Australian National University
          company_url: "https://www.anu.edu.au/"
          company_logo: anu
          location: 堪培拉，澳大利亚
          date_start: "2023-02-20"
          date_end: "2023-06-01"
          description: >-
            我是[COMP2420/COMP6420 - Introduction to Data Management, Analysis and Security](https://programsandcourses.anu.edu.au/course/comp2420)的助教。

        - title: 教学助理
          company: The Australian National University
          company_url: "https://www.anu.edu.au/"
          company_logo: anu
          location: 堪培拉，澳大利亚
          date_start: "2022-07-11"
          date_end: "2022-11-30"
          description: >-
            我是[COMP3670/COMP6670 - Introduction to Machine Learning](https://programsandcourses.anu.edu.au/2019/course/comp3670)和[COMP4650 - Document Analysis](https://programsandcourses.anu.edu.au/2023/course/COMP4650)的助教。

        - title: 科研助理
          company: The Australian National University
          company_url: "https://www.anu.edu.au/"
          company_logo: anu
          location: 堪培拉，澳大利亚
          date_start: "2022-05-09"
          date_end: "2023-02-20"
          description: >-
            我负责[InfluenceMap](https://influencemap.cmlab.dev/)和[CSMetrics](https://csmetrics.net/)网站的容器化工作。

        - title: 软件开发工程师实习生
          company: 浪潮
          company_url: "https://www.inspur.com/"
          company_logo: inspur
          location: 济南，中国
          date_start: "2019-11-20"
          date_end: "2020-01-31"
          description: >-
            基于 [Cpp Micro Services](http://cppmicroservices.org/) 为服务器集群开发配置驱动的插件管理系统，实现插件定义、依赖解析、按序启动与循环依赖检测。

        - title: 威海机电学院预约系统开发工程师
          company: 山东大学(威海)，机电与信息工程学院
          company_url: "https://ie.wh.sdu.edu.cn/"
          company_logo: sdu
          location: 威海，中国
          date_start: "2019-05-06"
          date_end: "2019-07-01"
          description: >-
            我独立开发了学院的预约系统，该系统旨在简化预约流程。该系统目前仍在使用。

        - title: 威海建筑咨询系统开发工程师
          company: 山东大学(威海)，机电与信息工程学院
          company_url: "https://ie.wh.sdu.edu.cn/"
          company_logo: sdu
          location: 威海，中国
          date_start: "2019-03-18"
          date_end: "2019-07-01"
          description: >-
            我是威海建筑咨询系统的主要开发者之一(六人团队)，该系统是一个企业级的业务项目。

        - title: VJ运行维护
          company: 山东大学(威海)，机电与信息工程学院
          company_url: "https://ie.wh.sdu.edu.cn/"
          company_logo: sdu
          location: 威海，中国
          date_start: "2018-02-01"
          date_end: "2019-07-01"
          description: >-
            我是学院ACM训练用VJ(Virtual Judge)系统的主要维护者之一。该系统自2017年发布以来已经有超过1万次提交。

    design:
      columns: "2"
  - block: accomplishments
    id: accomplishments
    content:
      # Note: `&shy;` is used to add a 'soft' hyphen in a long heading.
      title: "获奖"
      subtitle:
      # Date format: https://docs.hugoblox.com/customization/#date-format
      date_format: Jan 2006
      # Accomplishments.
      #   Add/remove as many `item` blocks below as you like.
      #   `title`, `organization`, and `date_start` are the required parameters.
      #   Leave other parameters empty if not required.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - certificate_url:
          date_end:
          date_start: "2022-03-24"
          description:
          organization: 澳大利亚国立大学
          organization_url: https://www.anu.edu.au/
          title: "博士奖学金（全奖）"
        - certificate_url:
          date_end:
          date_start: "2021-05-04"
          description:
          organization: 澳大利亚国立大学
          organization_url: https://www.anu.edu.au/
          title: 校长表扬信
          url: https://davidz-blog.oss-cn-beijing.aliyuncs.com/asset/Chancellor'sLetterofCommendation.pdf
        - certificate_url:
          date_end:
          date_start: "2020-10-15"
          description:
          organization: 山东大学
          organization_url: https://www.wh.sdu.edu.cn/
          title: 海外留学一等奖学金
          url:
        - certificate_url:
          date_end:
          date_start: "2019-07-02"
          description:
          organization: 山东大学
          organization_url: https://www.wh.sdu.edu.cn/
          title: 海外留学一等奖学金
          url:
        - certificate_url:
          date_end:
          date_start: "2019-07-01"
          description:
          organization: 山东大学
          organization_url: https://www.wh.sdu.edu.cn/
          title: 校学业三等奖学金
          url:
        - certificate_url:
          date_end:
          date_start: "2018-07-02"
          description:
          organization: 山东大学
          organization_url: https://www.wh.sdu.edu.cn/
          title: 校科研创新二等奖学金
          url:
        - certificate_url:
          date_end:
          date_start: "2018-07-01"
          description:
          organization: 山东大学
          organization_url: https://www.wh.sdu.edu.cn/
          title: 校学业三等奖学金
          url:
        - certificate_url:
          date_end:
          date_start: "2018-06-01"
          description:
          organization: 蓝桥杯
          organization_url: http://dasai.lanqiao.cn/
          title: "蓝桥杯省赛二等奖"
          url:
    design:
      columns: "1"
---
