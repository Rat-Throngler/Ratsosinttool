# Ratsosinttool
Osint tool for Masquerade 


!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RATS OSINT Tool</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0d0d0d;
      color: #e6e6e6;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    header {
      text-align: center;
      padding: 20px;
    }
    .logo {
      font-size: 60px;
      line-height: 60px;
      margin-bottom: 10px;
    }
    .container {
      width: 90%;
      max-width: 600px;
      background: #1a1a1a;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 0 15px rgba(255,255,255,0.08);
    }
    input {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 8px;
      border: none;
      outline: none;
      background: #333;
      color: #fff;
    }
    button {
      margin-top: 15px;
      width: 100%;
      padding: 10px;
      background: #4d4d4d;
      color: #fff;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    button:hover {
      background: #666;
    }
    .results {
      margin-top: 20px;
      padding: 10px;
      background: #262626;
      border-radius: 10px;
      min-height: 60px;
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">🐀</div>
    <h1>RATS OSINT Tool</h1>
    <p>Basic, safe, publicly-available info lookup demo tool.</p>
  </header>

  <div class="container">
    <label>Enter a username, website, or keyword:</label>
    <input type="text" id="query" placeholder="example: johndoe, example.com" />
    <button onclick="runOSINT()">Search</button>

    <div class="results" id="results">Results will appear here...</div>
  </div>

  <script>
    function runOSINT() {
      const q = document.getElementById('query').value.trim();
      const out = document.getElementById('results');

      if (!q) {
        out.innerHTML = "Please enter something to search.";
        return;
      }

      // SAFE OSINT: Only links to publicly available search endpoints
      out.innerHTML = `
        <p><strong>Public Search Links:</strong></p>
        <ul>
          <li><a href="https://www.google.com/search?q=${encodeURIComponent(q)}" target="_blank">Google Search</a></li>
          <li><a href="https://www.bing.com/search?q=${encodeURIComponent(q)}" target="_blank">Bing Search</a></li>
          <li><a href="https://www.shodan.io/search?query=${encodeURIComponent(q)}" target="_blank">Shodan (Public Device Metadata)</a></li>
          <li><a href="https://www.youtube.com/results?search_query=${encodeURIComponent(q)}" target="_blank">YouTube Search</a></li>
          <li><a href="https://www.twitter.com/search?q=${encodeURIComponent(q)}" target="_blank">Twitter/X Search</a></li>
          <li><a href="https://www.reddit.com/search/?q=${encodeURIComponent(q)}" target="_blank">Reddit Search</a></li>
        </ul>
        <p>These are all safe, publicly accessible tools—no scraping, no private data.</p>
      `;
    }
  </script>
</body>
</html>
made by rat F. and wrath for Masquerade <3  
 
