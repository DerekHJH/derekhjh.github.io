---
permalink: /
title: ""
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hooray~ you caught me! I am Junhao Hu, a fifth-year Ph.D. student at [School of Computer Science, Peking University](https://cs.pku.edu.cn/), advised by Prof. [Tao Xie](https://taoxiease.github.io/).

- **Undergraduate**: I graduated from [Kuang Yaming Honors School, Nanjing University](https://dii.nju.edu.cn/) in 2022, where I was lucky to be advised by Prof. [Yanyan Jiang](https://jyywiki.cn/), known to many students for his popular operating systems course on Bilibili.
- **Ph.D.**: I have spent most of my Ph.D. working with industry on real-world problems, where I was lucky to work with and be advised by Prof. [Chenxi Wang](https://wangchenxi7.github.io/home/), [Yizhou Shan](http://lastweek.io/), [Hailin Zhang](https://hugozhl.github.io/), [Kechi Zhang](https://zkcpku.github.io/), and [Xusheng Chen](https://michaelxschen.github.io/).

My research focuses on **efficient inference for AI agents**. I optimize both factors in the total token bill for completing a task: **cost per token × total tokens used**.

- **Inference infrastructure reduces the cost per token.** Through tiered KV cache storage and position-independent reuse, request scheduling, and sparse attention optimizations, I increase throughput and reduce latency to make each token cheaper to process. Representative work includes **EPIC, RaaS, DeepServe, and RedKnot**.
- **Agent infrastructure reduces the total tokens used.** I combine harness engineering with model training to constrain agents' action spaces, helping them complete tasks accurately with fewer unnecessary steps. For example, **WorkBuddy's Programmatic Tool Call (PTC)** combines multiple tool calls into programs and keeps intermediate results out of the model context. **Lil** stops redundant generation early. **PenguinHarness** supports efficient agent execution, while **GDPevo** studies how agent self-evolution can automatically reduce token use.

For more information, please hang around this website or refer to my [CV](https://derekhjh.com/files/cv.pdf). Feel free to [reach out](mailto:junhaohu@stu.pku.edu.cn) for discussion or collaboration!



<!-- If you get to a point where you've broken something in Jekyll/HTML/CSS beyond repair, your markdown files describing your talks, publications, etc. are safe. You can rollback the changes or even delete the repository and start over -- just be sure to save the markdown files! Finally, you can also write scripts that process the structured data on the site, such as [this one](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb) that analyzes metadata in pages about talks to display [a map of every location you've given a talk](https://academicpages.github.io/talkmap.html). -->

<!-- Create content & metadata
------
For site content, there is one markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory). -->

<!-- **Markdown generator**

I have also created [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual markdown files that will be properly formatted for the academicpages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the markdown files, then commit and push them to the GitHub repository. -->

<!-- For more info
------
The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful. -->
