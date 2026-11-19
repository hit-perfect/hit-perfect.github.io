---
permalink: /
title: ""
excerpt: ""
author_profile: true
math: false
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

<!-- I am now conducting ra work in <img src="images/UST.png" alt="HKUST(gz) Logo" style="height:1.25em; vertical-align:middle;">Hong Kong University of Science and Technology (Guangzhou), following <a href='https://www.yingcong.me/'>Chen Yingcong（陈颖聪）</a>

As a primary learner in the field of AI, I am now engaged in the research direction of video generation, and intend to make further research in the direction of controllable video generation.

I studied in the School of Computer Science and Technology of Harbin Institute of Technology<img src="images/HIT-大蓝.png" alt="HIT-Logo" style="height:1.8em; vertical-align:middle;"> as an undergraduate. I will get my bachelor's degree in Computer Science and technology in July this year(I hope so, this is a damn story). My undergraduate advisor was <a href='https://homepage.hit.edu.cn/liushaohui'>Liu Shaohui（刘绍辉）.</a>

After that, I will be enrolled as a mphil student in hkust in the fall of 2025. under the guidance of <a href='https://www.yingcong.me/'>Chen Yingcong（陈颖聪）</a>, I will continue to study in the field of generation, and I hope to obtain deeper atabilities. -->

<div class="about-intro" markdown="1">

I am currently a second-year M.Phil. student in the AI Thrust at <span class="about-institution"><img src="images/UST.png" alt="HKUST(gz) Logo" class="about-logo">HKUST(GZ)</span>, supervised by <a href='https://www.yingcong.me/'>Prof. Yingcong Chen</a>, a kind and supportive mentor. Before that, I received my bachelor’s degree in Computer Science and Technology from <span class="about-institution"><img src="images/HIT-大蓝.png" alt="HIT-Logo" class="about-logo">Harbin Institute of Technology</span>, under the supervision of <a href='https://homepage.hit.edu.cn/liushaohui'>Prof. Shaohui Liu</a>, who has been tremendously supportive.

My research focuses on controllable video generation and interactive world models, particularly long-horizon consistency and efficient inference. I am interested in building models that maintain a coherent world over time while responding to user interactions with low latency. I am also a **Tencent Project UP (青云计划) Research Intern** at <a href="https://join.qq.com/about.html">Tencent</a>, working on controllable video generation within IEG in Shenzhen. I have been fortunate to collaborate with <a href='https://wileewang.github.io/'>Luozhou Wang</a>, <a href='https://dbbpaul.github.io/'>Guibao Shen</a>, and <a href='https://junchao-cs.github.io/'>Junchao Huang</a>, whose insights and support have been valuable to my research.

</div>

😍😍😍Please feel free to contact with me via *duyihua0130@gmail.com*😍😍😍

<!-- My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# 🔥 News
- *2026.11*: &nbsp;✍️ SolarX-Team published a new technical blog, [SolarWM H3 + Memory](https://solarx-team.github.io/SolarWM-H3-Memory/).
- *2026.10*: &nbsp;✍️ SolarX-team published two technical blogs: [SolarWM H3 Realtime Interaction](https://solarx-team.github.io/SolarWM-H3-Realtime/) and [H3 Streaming VAE Decoder](https://solarx-team.github.io/H3-Streaming-VAE-Decoder/).
- *2026.09*: &nbsp;❤️ We released SolarWM and ReWorld, great works.
<!-- - *2026.08*: &nbsp;❤️ We released the [Project Page](https://zhifeichen097.github.io/ReWorld/), [Code](https://github.com/zhifeichen097/ReWorld), and [Paper](https://arxiv.org/abs/2608.23565) of ReWorld. -->
- *2026.02*: &nbsp;🎉 Our Video-World-Models survey was reported by [JiQiZhiXin（机器之心）](https://mp.weixin.qq.com/s/_FjKtSbdoEUvPQ-FGvlmgQ).
- *2026.01*: &nbsp;❤️ Joined [LIGHTSPEED STUDIOS](https://guangzi.qq.com/), <img src="images/tencent_logo.png" alt="Tencent-Logo" style="height:0.8em; vertical-align:middle;"> as a Researcher.
<!-- - *2026.01*: &nbsp;🔥 We Release the [Project Page](https://github.com/hit-perfect/Awesome-Video-World-Models), [Paper](https://arxiv.org/abs/2601.17067) of our Video-World-Models survey. -->
- *2025.12*: &nbsp;🎉 StereoPilot was reported by [JiQiZhiXin（机器之心）](https://mp.weixin.qq.com/s/uQ9ygMrFVujnkbZbObKHqA).
<!-- - *2025.12*: &nbsp;❤️ We Release [Project Page](https://hit-perfect.github.io/StereoPilot/), [Code](https://github.com/KlingTeam/StereoPilot), [Paper](https://arxiv.org/abs/2512.16915) of StereoPilot. -->
<!-- - *2025.12*: &nbsp;❤️ We Release [Project Page](https://hit-perfect.github.io/VideoMemory/), [Paper](https://arxiv.org/abs/2601.03655) of VideoMemory. -->
- *2025.12*: &nbsp;🏎️ See you at the 2026 Formula 1 Chinese Grand Prix in Shanghai!!!

<div id="more-news" style="display: none;">

- *2025.03*: &nbsp;🎉 One paper on IQA led by senior Li Yu was accepted by ICME.

</div>

<a id="toggle-news" onclick="toggleNews()" style="color: #666; cursor: pointer; font-size: 14px; text-decoration: none; display: inline-block; margin-top: 5px;">
  <span id="toggle-text">Show more news ▼</span>
</a>

<script>
function toggleNews() {
  var moreNews = document.getElementById('more-news');
  var toggleText = document.getElementById('toggle-text');
  
  if (moreNews.style.display === 'none') {
    moreNews.style.display = 'block';
    toggleText.textContent = 'Show less news ▲';
  } else {
    moreNews.style.display = 'none';
    toggleText.textContent = 'Show more news ▼';
  }
}
</script> 

# 📑 Technical Reports

<!-- SolarWM -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2026</div><img src='images/SolarWM/solar_teaser-preview.webp' alt="SolarWM overview" width="1200" height="686" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[SolarWM: Open Data and Scalable Training for Long-Horizon Video World Models](https://arxiv.org/abs/2609.02886)

Junchao Huang, Guian Fang, Shengju Qian, Xianghao Kong, Zhuoran Zhao, Wei Huang, **Yihua Du**, Zixin Zhang, Justin Cui, Yuchao Gu, Yukang Chen, Xinting Hu, Tianyu He, Shaoshuai Shi, Zhuotao Tian, Xin Wang, Mike Zheng Shou, Li Jiang

<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://junchao-cs.github.io/SolarWM-Web/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Project Page</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/Junchao-cs/SolarWM" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>] <a class="github-stars" href="https://github.com/Junchao-cs/SolarWM/stargazers" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/github/stars/Junchao-cs/SolarWM?style=social" alt="SolarWM GitHub stars" width="88" height="20" loading="lazy" decoding="async"></a></span>
<span class="link-block">[<span class="icon">🤗</span> <a href="https://huggingface.co/datasets/junchaoh-cs/SolarWM-Data" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Dataset</span></a>]</span>
<span class="link-block">[<span class="icon">🤗</span> <a href="https://huggingface.co/collections/junchaoh-cs/solarwm" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Models</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="ai ai-arxiv"></i></span> <a href="https://arxiv.org/abs/2609.02886" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>arXiv</span></a>]</span>

- SolarWM provides an open foundation spanning 1.43 million clips from 10 source datasets and a unified three-stage training recipe across four 5B–33B video backbones, enabling real-time interactive rollouts from minutes to hours after training only on 5-second clips.

</div>
</div>

# 📝 Publications

*denotes equal contribution, <sup>†</sup> denotes corresponding author

<!-- StereoPilot -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2025</div><img src='images/StereoPilot/parallel_vs_converged-preview.webp' alt="sym" width="1200" height="543" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[StereoPilot: Learning Unified and Efficient Stereo Conversion via Generative Priors](https://arxiv.org/abs/2512.16915)

Guibao Shen<sup>*</sup>, **Yihua Du**<sup>*</sup>, Wenhang Ge<sup>*</sup>, Jing He, Chirui Chang, Donghao Zhou, Zhen Yang, Luozhou Wang, Xin Tao, Ying-Cong Chen<sup>†</sup>

<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://hit-perfect.github.io/StereoPilot/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Project Page</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/KlingTeam/StereoPilot" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon">🤗</span> <a href="https://huggingface.co/papers/2512.16915" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Daily Paper</span></a>]</span>
<span class="link-block">[<span class="icon">📰</span> <a href="https://mp.weixin.qq.com/s/uQ9ygMrFVujnkbZbObKHqA" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>机器之心</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="ai ai-arxiv"></i></span> <a href="https://arxiv.org/abs/2512.16915" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>arXiv</span></a>]</span>
<!-- <span class="icon"><i class="fas fa-home"></i></span> -->
<!-- </span> -->

- Converting a 5-second monocular video into a stereoscopic video takes only 11 seconds. Built both parallel and converged 3D dataset.
</div>
</div>


<!-- VideoMemory -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2026</div><img src='images/VideoMemory/Teaser-preview.webp' alt="sym" width="1200" height="793" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[VideoMemory: Toward Consistent Video Generation via Memory Integration](https://arxiv.org/abs/2601.03655)

Jinsong Zhou<sup>*</sup>, **Yihua Du**<sup>*</sup>, Xinli Xu<sup>*</sup>, Luozhou Wang, Zijie Zhuang, Yehang Zhang, Shuaibo Li, Xiaojun Hu, Bolan Su, Ying-Cong Chen<sup>†</sup>

<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://hit-perfect.github.io/VideoMemory/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Project Page</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/EnVision-Research/VideoMemory" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="ai ai-arxiv"></i></span> <a href="https://arxiv.org/abs/2601.03655" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>arXiv</span></a>]</span>
<!-- <span class="icon"><i class="fas fa-home"></i></span> -->
<!-- </span> | <span class="link-block">
<span class="icon"><i class="fab fa-github"></i></span>
<a href="https://github.com/KlingTeam/StereoPilot" class="external-link button is-normal is-rounded is-dark" target="_blank">
<span>Code</span>
</a> -->
<!-- </span> | <span class="link-block">
<span class="icon">🤗</span>
<a href="https://huggingface.co/papers/2512.16915" class="external-link button is-normal is-rounded is-dark" target="_blank">
<span>Daily Paper</span>
</a>
</span> | <span class="link-block">
<span class="icon">📰</span>
<a href="https://mp.weixin.qq.com/s/uQ9ygMrFVujnkbZbObKHqA" class="external-link button is-normal is-rounded is-dark" target="_blank">
<span>机器之心</span>
</a> -->
<!-- </span> -->

- Propose an entity-centric, dynamic memory bank framework that enables coherent long-form, multi-shot narrative video generation by retrieving and updating character/prop/background states to preserve identity across temporal gaps.
</div>
</div>

<!-- RAR -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2026</div><img src='images/RAR/stride_rope-preview.webp' alt="RAR Stride-RoPE across multiple rollout rates" width="1200" height="458" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[RAR: Rate-Adaptive Rollout for Time-Consistent Interactive World Models](https://arxiv.org/abs/2610.16302)

Yaoyang Liu<sup>*</sup>, Dongyu Yan<sup>*</sup>, **Yihua Du**, Shengju Qian, Zeke Xie, Xin Wang, Ying-Cong Chen, Long Chen<sup>†</sup>

<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://hkust-longgroup.github.io/RAR/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Project Page</span></a>]</span>
<span class="link-block">[<span class="icon">🤗</span> <a href="https://huggingface.co/papers/2610.16302" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Daily Paper</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="ai ai-arxiv"></i></span> <a href="https://arxiv.org/abs/2610.16302" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>arXiv</span></a>]</span>

- RAR uses Stride-RoPE and synchronized multi-stride video and control sampling to generate at controllable temporal rates, switch rates mid-rollout without resetting history, and extend physical horizons.

</div>
</div>

<!-- Survey -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2026</div><img src='images/VideoWorldModel/VideoWorldModel_codepage-preview.webp' alt="sym" width="1200" height="646" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[A Mechanistic View on Video Generation as World Models: State and Dynamics](https://arxiv.org/abs/2601.17067)

Luozhou Wang<sup>*</sup>, Zhifei Chen<sup>*</sup>, **Yihua Du**, Dongyu Yan, Wenhang Ge, Guibao Shen, Xinli Xu, Leyi Wu, Man Chen, Tianshuo Xu, Peiran Ren, Xin Tao, Pengfei Wan, Ying-Cong Chen<sup>†</sup>

<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/hit-perfect/Awesome-Video-World-Models" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon">🤗</span> <a href="https://huggingface.co/papers/2601.17067" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Daily Paper</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="ai ai-arxiv"></i></span> <a href="https://arxiv.org/abs/2601.17067" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>arXiv</span></a>]</span>
<span class="link-block">[<span class="icon">📰</span> <a href="https://mp.weixin.qq.com/s/_FjKtSbdoEUvPQ-FGvlmgQ" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>机器之心</span></a>]</span>

- Bridge this divide: (1) Taxonomy: Unifying Implicit Context vs. Explicit Latent Compression (2) Evolution: Shifting benchmarks from "Visual Fidelity" to "Physical Persistence" and Causality.
</div>
</div>


<!-- ReWorld -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arxiv 2026</div><img src='images/ReWorld/reworld_framework-preview.webp' alt="ReWorld framework" width="1200" height="595" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[ReWorld: An Interactive World Model with Long-Horizon Memory](https://arxiv.org/abs/2608.23565)

Zhifei Chen<sup>*</sup>, Luozhou Wang<sup>*</sup>, Guibao Shen, Dongyu Yan, Shuai Yang, Tianshuo Xu, **Yihua Du**, Wei Wang, Tianyi Gui, Lianghua Huang, Ying-Cong Chen<sup>†</sup>

<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://zhifeichen097.github.io/ReWorld/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Project Page</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/zhifeichen097/ReWorld" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon">🤗</span> <a href="https://huggingface.co/papers/2608.23565" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Daily Paper</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="ai ai-arxiv"></i></span> <a href="https://arxiv.org/abs/2608.23565" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>arXiv</span></a>]</span>

- ReWorld decouples short-horizon action control from long-horizon memory and combines a fixed-budget KV cache with a pose-indexed landmark bank, enabling real-time 704×1280 interactive video streaming with consistent recall of revisited scenes.

</div>
</div>

<!-- - [There is no Publications now, I hope this day will coming soon~~~](https://hit-perfect.github.io) **CVPR 2026** -->

# ✍️ Blogs
{: id="-blogs"}

<div class='paper-box blog-box'><div class='paper-box-image'><div><div class="badge">Blog</div><a href="https://solarx-team.github.io/SolarWM-H3-Memory/"><img src="images/Blogs/solarwm-h3-memory.gif" alt="Gallery comparison: the portrait is retained on revisit with memory (top); a yellow-and-blue painting changes to a triangular artwork without memory (bottom)" width="720" height="420" loading="lazy" decoding="async"></a></div></div>
<div class='paper-box-text' markdown="1">

[SolarWM H3 + Memory](https://solarx-team.github.io/SolarWM-H3-Memory/)

Zixin Zhang, Junchao Huang, **Yihua Du**, Dongyue Lu, Zhuoran Zhao, Xianghao Kong, Bohong Chen, Guian Fang, Dongyu Yan, Yaoyang Liu, Shengju Qian.

<p class="blog-meta"><img src="images/Blogs/solarx-mark-square.svg" alt="SolarX-Team logo" width="24" height="24"> <span>SolarX-Team</span><span aria-hidden="true">·</span><time datetime="2026-11">2026.11</time></p>

<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/Junchao-cs/SolarWM" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://solarx-team.github.io/SolarWM-H3-Memory/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Blog</span></a>]</span>

</div>
</div>

<div class='paper-box blog-box'><div class='paper-box-image'><div><div class="badge">Blog</div><a href="https://solarx-team.github.io/SolarWM-H3-Realtime/"><img src="images/Blogs/solarwm-h3-speedup.gif" alt="Animated bar chart showing SolarWM H3 DiT acceleration from 7.09 to 31.49 FPS" width="800" height="392" loading="lazy" decoding="async"></a></div></div>
<div class='paper-box-text' markdown="1">

[SolarWM H3 Realtime Interaction](https://solarx-team.github.io/SolarWM-H3-Realtime/)

**Yihua Du**, Junchao Huang, Bohong Chen, Yaoyang Liu, Zixin Zhang, Xianghao Kong, Dongyu Yan, Zhuoran Zhao, Guian Fang, Yajing Chen, Shengju Qian.

<p class="blog-meta"><img src="images/Blogs/solarx-mark-square.svg" alt="SolarX-Team logo" width="24" height="24"> <span>SolarX-Team</span><span aria-hidden="true">·</span><time datetime="2026-10">2026.10</time></p>

<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/Junchao-cs/SolarWM/tree/main/deploy/solar_wm" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://solarx-team.github.io/SolarWM-H3-Realtime/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Blog</span></a>]</span>

</div>
</div>

<div class='paper-box blog-box'><div class='paper-box-image'><div><div class="badge">Blog</div><a href="https://solarx-team.github.io/H3-Streaming-VAE-Decoder/"><img src="images/Blogs/h3-streaming-vae.gif" alt="Animated latent-by-latent streaming decoding compared with the official H3 decoder" width="800" height="301" loading="lazy" decoding="async"></a></div></div>
<div class='paper-box-text' markdown="1">

[H3 Streaming VAE Decoder](https://solarx-team.github.io/H3-Streaming-VAE-Decoder/)

Bohong Chen, Yajing Chen, **Yihua Du**, Junchao Huang, Guian Fang, Shengju Qian.

<p class="blog-meta"><img src="images/Blogs/solarx-mark-square.svg" alt="SolarX-Team logo" width="24" height="24"> <span>SolarX-Team</span><span aria-hidden="true">·</span><time datetime="2026-10">2026.10</time></p>

<span class="link-block">[<span class="icon"><i class="fab fa-github"></i></span> <a href="https://github.com/SolarX-Team/H3-Streaming-VAE-Decoder" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Code</span></a>]</span>
<span class="link-block">[<span class="icon"><i class="fas fa-home"></i></span> <a href="https://solarx-team.github.io/H3-Streaming-VAE-Decoder/" class="external-link button is-normal is-rounded is-dark" target="_blank"><span>Blog</span></a>]</span>

</div>
</div>

# 📖 Educations
- *2021.08 - 2025.09*, <img src="images/HIT-大蓝.png" alt="HIT-Logo" style="height:2.15em; vertical-align:middle;"> Bachelor, Harbin Institute of Technology, Harbin. 
- *2025.09 - (now)*, <img src="images/hkust-logo.png" alt="hkust-Logo" style="height:1.7em; vertical-align:middle;"> M.Phil., The Hong Kong University of Science and Technology (Guangzhou), Guangzhou.

# 💻 Internships
- *2026.01 - now*, [Tencent](https://join.qq.com/about.html)<img src="images/tencent_logo.png" alt="Tencent-Logo" style="height:0.8em; vertical-align:middle;">, IEG, Video Generation, **Tencent Project UP (青云计划) Research Intern** <svg role="img" aria-label="Tencent Project UP Logo" viewBox="92 440 3169 2284" style="width:2.4em; height:1.7em; overflow:hidden; vertical-align:middle;"><image href="images/tencent_project_up.png" width="3353" height="3352" /></svg>, Shenzhen.
- *2024.03 - 2024.07*, [Meituan](https://www.meituan.com)<img src="images/meituan.png" alt="meituan-Logo" style="height:1.2em; vertical-align:middle;">, Algorithm strategy, Beijing.

{% comment %}
- *2025.02 - 2025.08*, [ENVISION Lab, HKUST(GZ)](https://envision-research.hkust-gz.edu.cn)<img src="images/hkust-logo.png" alt="hkust-Logo" style="height:1.7em; vertical-align:middle;">, Research Assistant, Guangzhou.
{% endcomment %}

<!-- # 💬 Invited Talks
- *2025.04*, Sorry, I'm just a little trash at the moment.  -->
<!-- - *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->

# 📄 My Resume
<!-- - [English Resume / 英文简历](../images/Yihua_Du_CV.pdf) | [Chinese Resume / 中文简历](../images/杜壹华_20251216.pdf)  -->
- [English Resume](../images/CV/Yihua_Du_CV_260927.pdf) / [中文简历](../images/CV/杜壹华_20250306.pdf)(Lazy~~ Updated very infrequently. Feel free to check out my English version.)

# 🎖 Honors and Awards
{% comment %}
- *2024.11* HKUST RBM Postgraduate Scholarship. **240000 RMB**.
{% endcomment %}

- *2024.11* - HKUST(GZ) RBM Postgraduate Scholarship. 
- *2022,2023* - Excellent student of the school.
- *2022.09* - HIT third-class name Scholarship.

{% comment %}
- *2024.11* The Sixth Global Campus Artificial Intelligence Algorithm Elite Competition. **The accuracy was second in the whole list and won the second prize in the nation（国家二等奖准确率榜单第二）**
- *2024.09* Virtual authoring Communication Community based on Diffusion Model. **National Innovation and Entrepreneurship（国家级大创）**
- *2024.04* The 17th National College Students Software Innovation Competition. **Second prize in Northeast Regional Competition（东北赛区前 20 名）**.
- *2023.07* American College Student Mathematical Modeling Competition. **H Prize(美赛)**.
- *2022,2023* Excellent student of the school **（校优秀学生）**
- *2022.09* HIT third-class name Scholarship **（三等人民奖学金）**
{% endcomment %}

# 🍭 Habits

- 🏸 Badminton is my absolute favorite! No matter what, I'll be there if you invite me to play!
- 🎮 I'm also a passionate CS:GO/CS2 enthusiast.

---

<p style="text-align: center; color: #888; font-size: 0.9em; margin-top: 2em;">
Last Updated: January 22 2026
</p>
