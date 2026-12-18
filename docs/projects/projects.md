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


???+ example "ROROAD TRIP"
    ### **🗺️ Roroad Trip**
    <div style="margin-bottom: 12px;">
        <em>1 year travelmap in Latin America</em>
    </div>



    <div class="img-text" style="display: flex; align-items: flex-start; gap: 20px; flex-wrap: wrap;">
        <img style="border-radius: 8px; object-fit: contain;" width="220" src="../../assets/roroadtrip-overview.jpeg" alt="PyDeconv logo">
        <div style="flex: 1; min-width: 240px; text-align: justify;">
            <p style="margin-top: 0;">
                12 months including: transatlantic crossing, 5 volunteerings, 15 countries visited and a lot of memories 🤩.
            </p>
            <p>
                <strong>Key features:</strong>
                <ul>
                    <li>Route history</li>
                    <li>Geotagged photos</li>
                    <li>GPX track support for hiking, kitesurfing, and paragliding</li>
                </ul>
            </p>
        </div>
    </div>

    <br clear="left"/>

    <div style="align-items: center; display: block; text-align: right;">
        <button onclick="window.open('https://yann-ro.github.io/roroad-trip/','_blank')">URL</button>
        <button onclick="window.open('https://github.com/yann-ro/roroad-trip/','_blank')">View on GitHub</button>
    </div>