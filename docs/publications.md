<style>
  :root {
    --contact-icon-color: black;
    --contact-icon-background-color: #FAF8E3;
  }
  [data-md-color-scheme="slate"] {
    --contact-icon-color: black;
    --contact-icon-background-color: rgb(250, 248, 227, 0.7);
  }
  button {
      background-color: var(--contact-icon-background-color);
      border: none;
      color: var(--contact-icon-color);
      border-color: #C32406;
      padding: 10px 20px;
      text-align: center;
      text-decoration: none;
      display: inline-block;
      font-weight: bold;
      border-radius: 8px;
      margin-right: 5px;
  }
  button:hover {
      background-color: #555555; /* Dark grey */
  }
  .img-text {
    display: flex;
  }
  @media screen and (max-width: 600px) {
    .img-text {
      flex-direction: column;
    }
  }
</style>

## **Papers**

---

???+ publication "Joint probabilistic modeling of pseudobulk and single-cell transcriptomics enables accurate estimation of cell type composition"

    ### **Joint probabilistic modeling of pseudobulk and single-cell transcriptomics enables accurate estimation of cell type composition**
    <div style="margin-bottom: 10px;">
        *ICML 2025*
    </div>
    <div class="img-text" style="align-items: center;">
      <img style="float: left; margin-right: 10px" width="250" height="250" src="https://www.biorxiv.org/content/biorxiv/early/2025/06/01/2025.05.28.656123/F4.medium.gif">
      <br clear="left"/>
      <div style="text-align: justify">
        Bulk RNA sequencing provides an averaged gene expression profile of the numerous cells in a tissue sample, obscuring critical information about cellular heterogeneity. Computational deconvolution methods can estimate cell type proportions in bulk samples, but current approaches can lack precision in key scenarios due to simplistic statistical assumptions, limited modeling of cell-type heterogeneity and poor handling of rare populations. We present MixupVI, a deep generative model that learns representations of single-cell transcriptomic data and introduces a mixup-based regularization to enable reference-free deconvolution of bulk samples. Our method creates a latent representation with an additive property, where the representation of a pseudobulk sample corresponds to the weighted sum of its constituent cell types. We demonstrate how MixupVI enables accurate estimation of cell type proportions through benchmarking on pseudobulks simulated from a large immune single-cell atlas. To support reproducibility and foster progress in the field, we also release PyDeconv, a Python library that implements multiple state-of-the-art deconvolution algorithms and provides a comprehensive benchmark on simulated pseudobulk datasets.
      </div>
    </div>
    <br clear="left"/>
    <div style="align-items: center; display: block; text-align: right;">
      <button onclick="window.open('https://www.biorxiv.org/content/10.1101/2025.05.28.656123v1','_blank')">URL</button>
    </div>

## **Abstracts**

---

??? publication "Deep learning tertiary lymphoid structures detection on HES/H&E slides and association to survival outcome in sarcoma"

    ### **Deep learning tertiary lymphoid structures detection on HES/H&E slides and association to survival outcome in sarcoma**
    <div style="margin-bottom: 10px;">
      *ESMO 2024*
    </div>
    <div class="img-text" style="align-items: center;">
      <img style="float: left; margin-right: 10px" width="250" height="250" src="../assets/noimage.png">
      <br clear="left"/>
      <div style="text-align: justify">
        Tertiary Lymphoid Structures (TLS) are clusters of immune cells (primarily B cells and T cells) found in the inflamed microenvironment of non-lymphoid tissues. Their presence has been associated with better prognosis and increased responses to immunotherapies in patients with solid tumors. The assessment of TLS by pathologists is time-consuming and often needs immunohistochemistry staining for validation. Hence, we train a deep learning model to automatically contour TLS in HES/H&E slides. Finally, we utilize these identified TLS to assess patient prognosis.
      </div>
    </div>
    <br clear="left"/>
    <div style="align-items: center; display: block; text-align: right;">
      <button onclick="window.open('https://www.annalsofoncology.org/article/S0923-7534(24)03389-1/fulltext','_blank')">URL</button>
    </div>

---

??? publication "A cell-level staining quantification framework for HER2 prediction"

    ### **A cell-level staining quantification framework for HER2 prediction**
    <div style="margin-bottom: 10px;">
      *ESMO 2025*
    </div>
    <div class="img-text" style="align-items: center;">
      <img style="float: left; margin-right: 10px" width="250" height="250" src="../assets/noimage.png">
      <br clear="left"/>
      <div style="text-align: justify">
        HER2 immunohistochemistry (IHC) underpins therapy selection, yet antibody-drug conjugates (ADCs) demand richer readouts than categorical scores. We present an IHC-tuned foundation model (FM) that performs cell-level segmentation and membrane quantification, enabling continuous and spatially aware HER2 metrics pertinent to ADC response. The pipeline adheres to current ASCO/CAP criteria and is readily adaptable to future revisions.
      </div>
    </div>
    <br clear="left"/>
    <div style="align-items: center; display: block; text-align: right;">
      <button onclick="window.open('https://www.esmorwd.org/article/S2949-8201(25)00096-7/fulltext','_blank')">URL</button>
    </div>

---

## **Posters**

---

??? publication "Deep learning tertiary lymphoid structures detection on HES/H&E slides and association to survival outcome in sarcoma"

    ### **Deep learning tertiary lymphoid structures detection on HES/H&E slides and association to survival outcome in sarcoma**
    <div style="margin-bottom: 10px;">
      *ESMO 2024*
    </div>
    <div class="img-text" style="display: flex; gap: 12px; align-items: flex-start;">
      <object
        data="../assets/ressources/esmo_2024_poster.pdf#page=1&toolbar=0&navpanes=0&view=FitH"
        type="application/pdf"
        width="250"
        height="250"
        style="flex: 0 0 250px; border: 1px solid #ddd; border-radius: 4px;">
        <img src="../assets/noimage.png" width="250" height="250" alt="Aperçu indisponible">
      </object>
      <div style="text-align: justify;">
      <ul>
          <li>Sarcomas represent a group of rare and heterogenous cancers presenting significant challenges in diagnosis and treatment.</li>
          <li>Tertiary lymphoid structures (TLS) are organized T and B immune aggregates which have been associated with improved survival, and mature TLS has emerged as predictive biomarker for immunotherapy response in various cancers, including sarcomas.</li>
          <li>Current TLS detection methods vary across centers, employing different techniques such as hematoxylin and eosin (H&amp;E)/hematoxylin-eosin-saffron (HES), immunohistochemistry (IHC) or immunofluorescence.</li>
          <li>Pathological screening is both laborious and time-consuming, and often requires additional paraffin sections, leading to consumption of tumour material.</li>
        </ul>
      </div>
    </div>
    <br clear="left"/>
    <div style="align-items: center; display: block; text-align: right;">
      <button onclick="window.open('../assets/ressources/esmo_2024_poster.pdf','_blank')">PDF</button>
    </div>

---

??? publication "Deep learning tertiary lymphoid structures detection on HES/H&E slides and association to survival outcome in sarcoma"

    ### **Development of TLS Detect, a deep learning tool to predict the presence of tertiary lymphoid structures (TLS) on pan-tumor routine whole slide images**
    <div style="margin-bottom: 10px;">
      *DP&AI 2024*
    </div>
    <div class="img-text" style="display: flex; gap: 12px; align-items: flex-start;">
      <object
        data="../assets/ressources/DP&AI_2024_poster.pdf#page=1&toolbar=0&navpanes=0&view=FitH"
        type="application/pdf"
        width="250"
        height="250"
        style="flex: 0 0 250px; border: 1px solid #ddd; border-radius: 4px;">
        <img src="../assets/noimage.png" width="250" height="250" alt="Aperçu indisponible">
      </object>
      <div style="text-align: justify;">
        Tertiary Lymphoid Structures (TLS) are organised immune cell aggregates comprising B cells, T cells and dendritic cells. In solid tumours, their presence in the tumour microenvironment has been linked to improved survival and mature TLS have been related to increased responses to immunotherapy.
        The assessment of TLS by pathologists is time-consuming and often requires additional sections using immunohistochemistry (IHC) or immunofluorescence stainings.
        To address this challenge, we developed TLS Detect based on a deep-learning model, to automatically predict the presence or absence of TLS in routine hematoxylin-eosin (H&E) ± saffron (HES) stained digital pathology slides.
      </div>
    </div>
    <div style="display: block; text-align: right; margin-top: 8px;">
      <button onclick="window.open('../assets/ressources/DP&AI_2024_poster.pdf','_blank')">PDF</button>
    </div>

  ---