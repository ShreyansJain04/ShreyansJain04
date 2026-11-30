<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Shreyans Jain — I teach machines to read images that are hard to read." src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://shreyansjain04.github.io"><b>Website</b></a> ·
  <a href="https://shreyansjain04.github.io/assets/pdf/CVShreyansJain.pdf"><b>CV</b></a> ·
  <a href="https://scholar.google.com/citations?user=e153ofkAAAAJ"><b>Google Scholar</b></a> ·
  <a href="https://www.linkedin.com/in/shreyans-jain-1b56aa247"><b>LinkedIn</b></a> ·
  <a href="mailto:shreyans.jain@alumni.iitgn.ac.in"><b>Email</b></a>
</p>

Ultrasound scans corrupted by the therapy beam. Satellite scenes you want to question in plain English. Diffusion models that have to forget what they saw. That's the kind of problem I like: **the signal is there, but the model has to work to read it.**

I studied Electrical Engineering (Minor in AI) at **IIT Gandhinagar** ('26) and did research at the MUSE Lab (IITGN), **IISc Bangalore** and **Purdue**.

<table>
  <tr>
    <td align="center"><b>2× Silver</b><br><sub>Inter-IIT Tech Meet, as team lead<br>(Adobe 13.0 · ISRO 14.0)</sub></td>
    <td align="center"><b>TMLR 2026</b><br><sub>journal paper on diffusion unlearning<br>+ 4 conference papers</sub></td>
    <td align="center"><b>2 patents</b><br><sub>published Indian patents<br>in ultrasound imaging</sub></td>
    <td align="center"><b>Top 0.1%</b><br><sub>Amazon ML Challenge 2024<br>rank 52 of ~80k teams</sub></td>
  </tr>
</table>

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://shreyansjain04.github.io/projects/geonli/"><img src="assets/geonli.jpg" alt="GeoNLI interface answering questions about an airport satellite image"></a>
      <h3>GeoNLI</h3>
      Ask a satellite image questions in plain English: find objects, caption scenes, answer yes/no. I led the team to <b>Silver at Inter-IIT 14.0 (ISRO)</b> on a fifth of the compute.<br>
      <a href="https://shreyansjain04.github.io/projects/geonli/">Write-up</a> · <a href="https://github.com/Umang-Shikarvar/GeoNLI">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://shreyansjain04.github.io/projects/vdu/"><img src="assets/vdu.jpg" alt="Variational Diffusion Unlearning method diagram"></a>
      <h3>Variational Diffusion Unlearning</h3>
      Erase a class or a style from a trained diffusion model using only the data you want forgotten, without the original training set. <b>TMLR 2026.</b><br>
      <a href="https://shreyansjain04.github.io/projects/vdu/">Write-up</a> · <a href="https://shreyansjain04.github.io/blog/2026/variational-diffusion-unlearning/">Blog post</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://shreyansjain04.github.io/projects/streak-suppression/"><img src="assets/streak-suppression.jpg" alt="Ultrasound image before and after streak removal"></a>
      <h3>Real-time streak suppression</h3>
      Removes the streaks a therapy beam leaves on guidance ultrasound at <b>440+ FPS</b>, fast enough for live use. Became a <b>patent</b>.<br>
      <a href="https://shreyansjain04.github.io/projects/streak-suppression/">Write-up</a> · <a href="https://github.com/agarwal-mihir/Fourier-StreakNet">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://shreyansjain04.github.io/projects/bubbleseg/"><img src="assets/bubbleseg.jpg" alt="Bubble-cloud segmentation results across pulse counts"></a>
      <h3>BubbleSeg</h3>
      Segments histotripsy bubble clouds in B-mode ultrasound so the ablation can be tracked during treatment. Mean IoU 0.838 with a 7.9M-parameter model, with Prof. Kenneth Bader (UChicago).<br>
      <a href="https://shreyansjain04.github.io/projects/bubbleseg/">Write-up</a> · <a href="https://github.com/ShreyansJain04/BubbleSegmentation">Code</a>
    </td>
  </tr>
</table>

**More:** [AI-generated image detection](https://github.com/ShreyansJain04/AI-Image-Detection-Artifact-Identification) (Silver, Inter-IIT 13.0, Adobe) · [FinDocs](https://github.com/ShreyansJain04/FinDocs) (financial-filings RAG) · [Solar panels from satellite imagery](https://github.com/ShreyansJain04/AI-for-Satellite-Imaging) · [VAE on an FPGA](https://shreyansjain04.github.io/projects/fpga-vae/) · [all projects →](https://shreyansjain04.github.io/projects/)

## Latest writing

<!-- BLOG-POST-LIST:START -->
- [Making a Diffusion Model Forget, Without the Training Data](https://shreyansjain04.github.io/blog/2026/variational-diffusion-unlearning/)
- [How we won silver at Inter-IIT 14.0 with 1/5th the compute](https://shreyansjain04.github.io/blog/2025/geonli-refine-generate-filter-reason/)
- [Mapping Blood Vessels from a Few Hundred Ultrasound Frames](https://shreyansjain04.github.io/blog/2025/vascflexmap-microvascular-ultrasound/)
<!-- BLOG-POST-LIST:END -->

<details>
<summary><b>Publications</b></summary>
<br>

- **Unlearning in Diffusion Models under Data Constraints: A Variational Inference Approach** — *TMLR*, 2026
- **WavShadow: Wavelet Based Shadow Segmentation and Removal** — *ICVGIP*, 2024
- **Suppressing Streak Artifacts in Ultrasound Images during Therapy Guidance by a Hybrid U-Net and Enhanced Masked Autoencoder** — *ISTU*, 2024
- **Suppressing Streak Artifacts Generated by the Interference of Imaging and Therapy Fields** — *IEEE SAUS*, 2024
- **Reconstruction of Ultrasound Super-Resolution Images using a Hybrid Attention-based U-Net applied to Sparse Data** — *ISTU*, 2024

[Full list with links →](https://shreyansjain04.github.io/publications/)
</details>

<details>
<summary><b>Toolbox</b></summary>
<br>

**ML:** PyTorch · Hugging Face · scikit-learn · OpenCV · LoRA/QLoRA · RAG (FAISS, BM25, rerankers)<br>
**Data & quant:** NumPy · pandas · kdb+/q · Streamlit<br>
**Systems:** C/C++ · Verilog/FPGA · STM32 · Docker · Linux
</details>

<sub>Also: HackRush CTF winner · national sailing squad (2021) · swimming and water polo.</sub>
