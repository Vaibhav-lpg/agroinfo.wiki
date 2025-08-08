 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>AgroInfo Portal</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f5f5f5;
      color: #333;
    }
    header {
      background-color: #2d882d;
      color: white;
      padding: 20px;
      text-align: left;
    }
    header h1 {
      font-size: 34px;
      font-style: italic;
      margin: 0;
      color: red;
    }
    nav {
      background-color: #1f601f;
      padding: 10px;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .tab-buttons {
      text-align: center;
      margin-top: 20px;
    }
    .tab-buttons button {
      padding: 10px 20px;
      margin: 5px;
      border: none;
      background-color: #2d882d;
      color: white;
      font-weight: bold;
      cursor: pointer;
      border-radius: 5px;
    }
    .tab-buttons button:hover {
      background-color: #1f601f;
    }
    .tab-content {
      display: none;
      padding: 20px;
      background-color: white;
      margin: 20px auto;
      max-width: 1000px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      border-radius: 10px;
    }
    .tab-content.active {
      display: block;
    }
    footer {
      background-color: #1f601f;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
    img {
      max-width: 100%;
      border-radius: 10px;
    }
    h2 {
      color: #2d882d;
      border-bottom: 2px solid #ccc;
      padding-bottom: 5px;
    }
    table {
      border-collapse: collapse;
      width: 100%;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 8px;
      text-align: left;
    }
    th {
      background: #4CAF50;
      color: white;
    }
  </style>
</head>
<body>

<header>
  <img src="logo.png" alt="Company Logo" style="width:2cm;height:2cm;vertical-align:middle;margin-right:10px;">
  <span>
    <h1 style="display:inline-block;">AgroInfo Portal</h1>
    <p>All You Need to Know About Agriculture</p>
  </span>
</header>

<div class="tab-buttons">
  <button onclick="openTab('intro')">Introduction</button>
  <button onclick="openTab('types')">Types</button>
  <button onclick="openTab('techniques')">Techniques</button>
  <button onclick="openTab('soil')">Soil & Water</button>
  <button onclick="openTab('organic')">Organic</button>
  <button onclick="openTab('rotation')">Crop Rotation</button>
  <button onclick="openTab('importance')">Importance</button>
  <button onclick="openTab('schemes')">Schemes</button>
  <button onclick="openTab('market')">Market Prices</button>
  <button onclick="openTab('contact')">Contact</button>
</div>

<!-- Existing Tabs -->
<div id="intro" class="tab-content active">
  <h2>Introduction to Agriculture</h2>
  <p>Agriculture is the science and art of cultivating plants and livestock...</p>
</div>

<div id="types" class="tab-content">
  <h2>Types of Agriculture</h2>
  <ul>
    <li>Subsistence Farming</li>
    <li>Commercial Farming</li>
    <li>Shifting Cultivation</li>
    <li>Plantation Agriculture</li>
    <li>Organic Farming</li>
    <li>Mixed Farming</li>
  </ul>
</div>

<!-- ... your other existing sections (techniques, soil, organic, rotation, importance, schemes) -->

<!-- New Market Prices Tab -->
<div id="market" class="tab-content">
  <h2>Latest Market Prices</h2>
  <button onclick="loadData()">Fetch Latest Prices</button>
  <table id="dataTable">
    <thead>
      <tr>
        <th>Commodity</th>
        <th>Market</th>
        <th>Price</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>
</div>

<div id="contact" class="tab-content">
  <h2>Contact Us</h2>
  <p><strong>Email:</strong>V66167143@gmail.com</p>
  <p><strong>Phone:</strong>+91 9403032331</p>
</div>

<footer>
  <p>&copy; 2025 AgroInfo Portal | Designed for Agricultural Awareness</p>
</footer>

<script>
  function openTab(id) {
    const tabs = document.querySelectorAll('.tab-content');
    tabs.forEach(tab => tab.classList.remove('active'));
    const selected = document.getElementById(id);
    if (selected) {
      selected.classList.add('active');
    }
  }

  async function loadData() {
    const apiKey = "YOUR_API_KEY"; // Replace with your real API key from data.gov.in
    const url = `https://api.data.gov.in/resource/9ef84268-d588-465a-a308-a864a43d0070?api-key=${apiKey}&format=json&limit=10`;

    try {
      const response = await fetch(url);
      const json = await response.json();
      const tableBody = document.querySelector("#dataTable tbody");
      tableBody.innerHTML = "";

      json.records.forEach(item => {
        const row = `<tr>
            <td>${item.commodity}</td>
            <td>${item.market}</td>
            <td>${item.modal_price}</td>
          </tr>`;
        tableBody.innerHTML += row;
      });
    } catch (error) {
      console.error("Error fetching data:", error);
    }
  }
</script>

</body>
</html>
