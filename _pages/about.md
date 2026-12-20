---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<section class="section" id="news" aria-labelledby="news-title">
  <header class="section__head">
    <div class="section__num">01 — Recent</div>
    <h2 class="section__title" id="news-title">News</h2>
  </header>
  <ul class="news">
    <li>
      <span class="news__date">2026 · 12</span>
      <span class="news__text">Our paper <strong>OmniTaskonomy</strong> was accepted to <strong>ICLR&nbsp;2027</strong>.</span>
      <span class="news__tag">Accepted</span>
    </li>
    <li>
      <span class="news__date">2026 · 6</span>
      <span class="news__text">Our <strong>CoVT</strong> is accepted by <strong>ECCV&nbsp;2026</strong> and selected for an <strong>Oral Presentation</strong>.</span>
      <span class="news__tag">Oral</span>
    </li>
    <li>
      <span class="news__date">2025 · 12</span>
      <span class="news__text">Invited talk at <a href="https://event.baai.ac.cn/activities/982" target="_blank" rel="noopener">BAAI</a>.</span>
      <span class="news__tag">Talk</span>
    </li>
    <li>
      <span class="news__date">2025 · 02</span>
      <span class="news__text">Our <strong>HCoG</strong> is accepted by <strong>CVPR&nbsp;2025</strong>.</span>
      <span class="news__tag">Accepted</span>
    </li>
  </ul>
</section>

<section class="section" id="publications" aria-labelledby="pubs-title">
  <header class="section__head">
    <div class="section__num">02 — Research</div>
    <h2 class="section__title" id="pubs-title">Publications</h2>
    <div class="pub-filter" role="radiogroup" aria-label="Publications to show">
      <input type="radio" name="publications" id="pubs-selected" value="selected" aria-controls="pub-list" checked>
      <label for="pubs-selected">Selected</label>
      <input type="radio" name="publications" id="pubs-all" value="all" aria-controls="pub-list">
      <label for="pubs-all">Show All</label>
    </div>
  </header>

  <div class="pubs" id="pub-list">

    <article class="pub">
      <a class="pub__media pub__media--video" href="https://omni-taskonomy.github.io/" target="_blank" rel="noopener" aria-label="OmniTaskonomy project page">
        <span class="pub__badge">ICLR 2027</span>
        <video src="videos/OmniTaskonomy.mp4" poster="images/paper/OmniTaskonomy.jpg" width="560" height="316" muted loop playsinline preload="none" aria-label="OmniTaskonomy overview of transfer between visual generation and visual understanding tasks"></video>
      </a>
      <div class="pub__body">
        <h3 class="pub__title">
          <a href="https://omni-taskonomy.github.io/" target="_blank" rel="noopener">
            OmniTaskonomy: When Does Visual Generation Improve Visual Understanding?
          </a>
        </h3>
        <p class="pub__authors">Jiaxin Ge<sup>*</sup>, <strong>Yiming Qin<sup>*</sup></strong>, Ji Xie, Haozhe Jiang, Xiaochuang Han, Junyi Zhang, Andrew Dai, Yinfei Yang, Jitendra Malik, Ranjay Krishna, Sewon Min, Haiwen Feng<sup>†</sup>, Le Xue<sup>†</sup>, Baifeng Shi<sup>†</sup>, Trevor Darrell<sup>†</sup>, XuDong Wang<sup>†</sup></p>
        <div class="pub__venue">ICLR 2027</div>
        <div class="pub__links">
          <a href="https://omni-taskonomy.github.io/" target="_blank" rel="noopener">Project</a>
          <a href="https://arxiv.org/abs/2609.38079" target="_blank" rel="noopener">arXiv</a>
          <a href="https://github.com/para-lost/OmniTaskonomy/tree/main" target="_blank" rel="noopener">Code</a>
          <a href="https://huggingface.co/collections/Wakals/omnitaskonomy" target="_blank" rel="noopener" aria-label="OmniTaskonomy on Hugging Face">HF</a>
        </div>
      </div>
    </article>

    <article class="pub pub--extra">
      <a class="pub__media pub__media--video" href="https://david-bominwei.github.io/CoMT-Project-Page/" target="_blank" rel="noopener" aria-label="CoMT project page">
        <span class="pub__badge">arXiv 2026</span>
        <video src="videos/CoMT.mp4" poster="images/paper/CoMT.jpg" width="840" height="486" muted loop playsinline preload="none" aria-label="CoMT teaser showing interleaved textual and visual reasoning"></video>
      </a>
      <div class="pub__body">
        <h3 class="pub__title">
          <a href="https://david-bominwei.github.io/CoMT-Project-Page/" target="_blank" rel="noopener">
            Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning
          </a>
        </h3>
        <p class="pub__authors">Bomin Wei, Junwei Yu, <strong>Yiming Qin</strong>, Konstantinos Kallidromitis, Jiaxin Ge, Trevor Darrell, XuDong Wang</p>
        <div class="pub__venue">arXiv 2026</div>
        <div class="pub__links">
          <a href="https://david-bominwei.github.io/CoMT-Project-Page/" target="_blank" rel="noopener">Project</a>
          <a href="https://arxiv.org/abs/2612.04778" target="_blank" rel="noopener">arXiv</a>
          <a href="https://github.com/David-BominWei/CoMT" target="_blank" rel="noopener">Code</a>
          <a href="https://huggingface.co/collections/Deiweiwei/comt" target="_blank" rel="noopener" aria-label="CoMT on Hugging Face">HF</a>
        </div>
      </div>
    </article>

    {% comment %} Temporarily hidden: GReaL {% endcomment %}
    {% comment %}
    <article class="pub">
      <div class="pub__media pub__media--contain">
        <img src="images/paper/GReaL.png" alt="GReaL method overview">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">
          GReaL: Grounded Rendered Latents for Efficient Reasoning
        </h3>
        <p class="pub__authors"><strong>Yiming Qin</strong>, Zhu Xu, Minghang Zheng, Yang Liu</p>
        <div class="pub__venue">Under Review</div>
      </div>
    </article>
    {% endcomment %}

    <article class="pub">
      <a class="pub__media pub__media--video" href="https://wakalsprojectpage.github.io/covt-website/" target="_blank" rel="noopener" aria-label="CoVT project page">
        <span class="pub__badge">ECCV 2026</span>
        <video src="videos/CoVT.mp4" poster="images/paper/CoVT.jpg" width="768" height="432" muted loop playsinline preload="none" aria-label="CoVT counts four clouds using visual tokens for masks, depth and edges"></video>
      </a>
      <div class="pub__body">
        <h3 class="pub__title">
          <a href="https://wakalsprojectpage.github.io/covt-website/" target="_blank" rel="noopener">
            Chain-of-Visual-Thought: Teaching VLMs to See and Think Better with Continuous Visual Tokens
          </a>
        </h3>
        <p class="pub__authors"><strong>Yiming Qin</strong>, Bomin Wei, Jiaxin Ge, Konstantinos Kallidromitis, Stephanie Fu, Trevor Darrell, XuDong Wang</p>
        <div class="pub__venue">ECCV 2026 <strong>(Oral Presentation)</strong></div>
        <div class="pub__links">
          <a href="https://wakalsprojectpage.github.io/covt-website/" target="_blank" rel="noopener">Project</a>
          <a href="https://arxiv.org/abs/2511.19418" target="_blank" rel="noopener">arXiv</a>
          <a href="https://github.com/Wakals/CoVT" target="_blank" rel="noopener">Code</a>
          <a href="https://huggingface.co/collections/Wakals/covt-chain-of-visual-thought" target="_blank" rel="noopener" aria-label="CoVT on Hugging Face">HF</a>
        </div>
      </div>
    </article>

    <article class="pub">
      <a class="pub__media pub__media--video" href="https://hierarchical-chain-of-generation.github.io/" target="_blank" rel="noopener" aria-label="HCoG project page">
        <span class="pub__badge">CVPR 2025</span>
        <video src="videos/HCoG.mp4" poster="images/paper/HCoG.jpg" width="768" height="432" muted loop playsinline preload="none" aria-label="HCoG text-to-3D examples with synchronized color and surface normal views"></video>
      </a>
      <div class="pub__body">
        <h3 class="pub__title">
          <a href="https://hierarchical-chain-of-generation.github.io/" target="_blank" rel="noopener">
            Apply Hierarchical-Chain-of-Generation to Complex Attributes Text-to-3D Generation
          </a>
        </h3>
        <p class="pub__authors"><strong>Yiming Qin</strong>, Zhu Xu, Yang Liu</p>
        <div class="pub__venue">CVPR 2025</div>
        <div class="pub__links">
          <a href="https://hierarchical-chain-of-generation.github.io/" target="_blank" rel="noopener">Project</a>
          <a href="https://arxiv.org/abs/2505.05505" target="_blank" rel="noopener">arXiv</a>
          <a href="https://github.com/Wakals/GASCOL" target="_blank" rel="noopener">Code</a>
        </div>
      </div>
    </article>

    <article class="pub pub--extra">
      <a class="pub__media pub__media--video" href="https://sizhelee.github.io/publication/diffbgm.html" target="_blank" rel="noopener" aria-label="Diff-BGM project page">
        <span class="pub__badge">CVPR 2024</span>
        <video src="videos/Diff-BGM.mp4" poster="images/paper/Diff-BGM.jpg" width="768" height="432" muted loop playsinline preload="none" aria-label="Diff-BGM demo with a waveform of the generated piano accompaniment"></video>
      </a>
      <div class="pub__body">
        <h3 class="pub__title">
          <a href="https://arxiv.org/pdf/2405.11913" target="_blank" rel="noopener">
            Diff-BGM: A Diffusion Model for Video Background Music Generation
          </a>
        </h3>
        <p class="pub__authors">Sizhe Li, <strong>Yiming Qin</strong>, Minghang Zheng, Xin Jin, Yang Liu</p>
        <div class="pub__venue">CVPR 2024</div>
        <div class="pub__links">
          <a href="https://sizhelee.github.io/publication/diffbgm.html" target="_blank" rel="noopener">Project</a>
          <a href="https://arxiv.org/abs/2405.11913" target="_blank" rel="noopener">arXiv</a>
          <a href="https://github.com/sizhelee/Diff-BGM" target="_blank" rel="noopener">Code</a>
          <a href="videos/Diff-BGM.mp4" target="_blank" rel="noopener" aria-label="Listen to the Diff-BGM demo with sound">Listen</a>
        </div>
      </div>
    </article>

  </div>
</section>

<section class="section" id="honors" aria-labelledby="honors-title">
  <header class="section__head">
    <div class="section__num">03 — Recognition</div>
    <h2 class="section__title" id="honors-title">Honors &amp; Awards</h2>
  </header>
  <div class="honors">
    <div class="honor"><span class="honor__year">2025</span><span class="honor__text">Yuanpei College Award for Research Excellence</span></div>
    <div class="honor"><span class="honor__year">2024</span><span class="honor__text">Zhi Class Scholarship</span></div>
    <div class="honor"><span class="honor__year">2023</span><span class="honor__text">Peking University Scholarship</span></div>
    <div class="honor"><span class="honor__year">2022</span><span class="honor__text">Peking University Freshman Scholarship</span></div>
  </div>
</section>

<section class="section" id="education" aria-labelledby="edu-title">
  <header class="section__head">
    <div class="section__num">04 — Trajectory</div>
    <h2 class="section__title" id="edu-title">Education</h2>
  </header>
  <div class="edu">
    <div class="edu__item">
      <div class="edu__logo"><img src="images/Duke.png" alt="Duke University"></div>
      <div class="edu__body">
        <div class="edu__place"><a href="https://www.duke.edu/" target="_blank" rel="noopener">Duke University</a></div>
        <div class="edu__role">
          Ph.D. Student, Electrical and Computer Engineering <em>·</em>
          advised by <a href="https://people.eecs.berkeley.edu/~xdwang/" target="_blank" rel="noopener">Xudong Wang</a>
          and <a href="https://cei.pratt.duke.edu/people/yiran-chen" target="_blank" rel="noopener">Yiran Chen</a>
        </div>
      </div>
      <div class="edu__date">2026.08 — Present</div>
    </div>

    <div class="edu__item">
      <div class="edu__logo"><img src="images/BAIR_Logo.png" alt="BAIR"></div>
      <div class="edu__body">
        <div class="edu__place"><a href="https://bair.berkeley.edu/" target="_blank" rel="noopener">Berkeley AI Research (BAIR)</a></div>
        <div class="edu__role">
          Research Intern <em>·</em>
          advised by <a href="https://people.eecs.berkeley.edu/~xdwang/" target="_blank" rel="noopener">XuDong Wang</a>
          &amp; <a href="https://people.eecs.berkeley.edu/~trevor/" target="_blank" rel="noopener">Trevor Darrell</a>
        </div>
      </div>
      <div class="edu__date">2025.01 — 2026.01</div>
    </div>

    <div class="edu__item">
      <div class="edu__logo"><img src="images/Berkeley.png" alt="UC Berkeley"></div>
      <div class="edu__body">
        <div class="edu__place"><a href="https://www.berkeley.edu/" target="_blank" rel="noopener">University of California, Berkeley</a></div>
        <div class="edu__role">Visiting Student</div>
      </div>
      <div class="edu__date">2025.01 — 2025.06</div>
    </div>

    <div class="edu__item">
      <div class="edu__logo"><img src="images/PKU.png?v=1dc2167a29" alt="Peking University"></div>
      <div class="edu__body">
        <div class="edu__place"><a href="https://english.pku.edu.cn/" target="_blank" rel="noopener">Peking University</a></div>
        <div class="edu__role">
          Bachelor's Degree, Zhi Class <em>·</em>
          advised by <a href="http://www.csyangliu.com/" target="_blank" rel="noopener">Yang Liu</a>
          &amp; <a href="https://baoquanchen.info/" target="_blank" rel="noopener">Baoquan Chen</a>
        </div>
      </div>
      <div class="edu__date">2022.09 — 2026.06</div>
    </div>
  </div>
</section>
