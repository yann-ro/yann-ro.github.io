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


???+ example "PyDeconv"
    ### **PyDeconv**
    <div style="margin-bottom: 12px;">
        <em>Python implementation of bulk RNA-seq deconvolution algorithms</em>
    </div>

    <div style="margin-bottom: 15px; display: flex; flex-wrap: wrap; gap: 6px;">
        <a href="https://github.com/owkin/PyDeconv/stargazers" target="_blank">
            <img src="https://img.shields.io/github/stars/owkin/PyDeconv?style=flat-square&logo=github&color=blue" alt="GitHub Stars">
        </a>
        <a href="https://github.com/owkin/PyDeconv/issues" target="_blank">
            <img src="https://img.shields.io/github/issues/owkin/PyDeconv?style=flat-square" alt="Open Issues">
        </a>
        <a href="https://github.com/owkin/PyDeconv/commits/main/" target="_blank">
            <img src="https://img.shields.io/github/last-commit/owkin/PyDeconv?style=flat-square" alt="Last Commit">
        </a>
    </div>

    <div class="img-text" style="display: flex; align-items: flex-start; gap: 20px; flex-wrap: wrap;">
        <img style="border-radius: 8px; object-fit: contain;" width="220" src="https://github.com/owkin/PyDeconv/raw/main/assets/benchmark_granularities_results_2nd_level_granularity_patients.png" alt="PyDeconv logo">
        <div style="flex: 1; min-width: 240px; text-align: justify;">
            <p style="margin-top: 0;">
                <strong>PyDeconv</strong> is an open-source Python library developed by Owkin for bulk RNA-seq cell-type deconvolution. It provides unified, reproducible implementations of widely used deconvolution algorithms to estimate cell-type proportions from bulk transcriptomic data.
            </p>
            <p>
                <strong>Key highlights:</strong>
                <ul>
                    <li>Standardized Python API for bulk RNA-seq deconvolution workflows</li>
                    <li>Easy integration with scientific Python ecosystems (NumPy, Pandas, SciPy)</li>
                    <li>Open-source under the Owkin GitHub organization</li>
                </ul>
            </p>
        </div>
    </div>

    <div style="display: flex; justify-content: flex-end; gap: 10px; margin-top: 15px;">
        <a href="https://owkin.github.io/PyDeconv/" target="_blank" class="md-button">
            Documentation
        </a>
        <a href="https://github.com/owkin/PyDeconv/" target="_blank" class="md-button md-button--primary">
            View on GitHub
        </a>
    </div>