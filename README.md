<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CodeSense AI</title>
<style>
  /* Dark theme & modern styling */
  body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background-color: #121212;
    color: #e0e0e0;
  }
  header {
    padding: 1rem;
    text-align: center;
    background-color: #1f1f1f;
    font-size: 2rem;
    font-weight: bold;
    letter-spacing: 1px;
  }
  main {
    padding: 2rem;
    max-width: 800px;
    margin: auto;
  }
  button {
    background-color: #6200ee;
    color: #fff;
    border: none;
    padding: 0.8rem 1.5rem;
    font-size: 1rem;
    cursor: pointer;
    border-radius: 5px;
    margin-top: 1rem;
  }
  button:hover {
    background-color: #3700b3;
  }
  textarea {
    width: 100%;
    height: 250px;
    background-color: #1f1f1f;
    color: #e0e0e0;
    border: 1px solid #333;
    border-radius: 5px;
    padding: 1rem;
    font-family: monospace;
    font-size: 1rem;
  }
  select {
    margin-top: 1rem;
    padding: 0.5rem;
    background-color: #1f1f1f;
    color: #e0e0e0;
    border: 1px solid #333;
    border-radius: 5px;
  }
  .page {
    display: none;
  }
  .visible {
    display: block;
  }
  .issue {
    background-color: #2a2a2a;
    border-left: 5px solid #ff5252;
    padding: 1rem;
    margin: 0.5rem 0;
  }
  .suggestion {
    background-color: #2a2a2a;
    border-left: 5px solid #03dac6;
    padding: 1rem;
    margin: 0.5rem 0;
    white-space: pre-wrap;
    font-family: monospace;
  }
</style>
</head>
<body>

<header>CodeSense AI</header>

<main>
  <!-- Welcome Page -->
  <div id="welcome" class="page visible">
    <h2>Welcome to CodeSense AI</h2>
    <p>Your AI-powered code review assistant. Analyze security, performance, and style of your code instantly.</p>
    <button onclick="showPage('input')">Start</button>
  </div>

  <!-- Code Input Page -->
  <div id="input" class="page">
    <h2>Enter Your Code</h2>
    <textarea id="codeInput" placeholder="Paste your code here..."></textarea>
    <br>
    <label for="language">Select language:</label>
    <select id="language">
      <option value="python">Python</option>
      <option value="javascript">JavaScript</option>
      <option value="java">Java</option>
      <option value="csharp">C#</option>
      <option value="cpp">C++</option>
      <option value="go">Go</option>
      <option value="ruby">Ruby</option>
      <option value="php">PHP</option>
    </select>
    <br>
    <button onclick="showPreview()">Preview Code</button>
  </div>

  <!-- Code Preview Page -->
  <div id="preview" class="page">
    <h2>Code Preview</h2>
    <pre id="codeDisplay"></pre>
    <button onclick="analyzeCode()">Analyze with AI</button>
  </div>

  <!-- AI Analysis Page -->
  <div id="analysis" class="page">
    <h2>AI Analysis</h2>
    <h3>Security Issues</h3>
    <div id="securityIssues"></div>
    <h3>Performance Issues</h3>
    <div id="performanceIssues"></div>
    <h3>Code Style Suggestions</h3>
    <div id="styleSuggestions"></div>
    <button onclick="showSuggestions()">View Improved Code</button>
  </div>

  <!-- Suggestions Page -->
  <div id="suggestions" class="page">
    <h2>Improved Code Suggestions</h2>
    <div id="improvedCode" class="suggestion"></div>
    <button onclick="showPage('about')">About CodeSense AI</button>
  </div>

  <!-- About Page -->
  <div id="about" class="page">
    <h2>About CodeSense AI</h2>
    <p>CodeSense AI is an AI-powered code review assistant designed to detect security flaws, performance bottlenecks, and style inconsistencies. It accelerates code reviews and helps improve software quality.</p>
    <button onclick="showPage('welcome')">Back to Welcome</button>
  </div>
</main>

<script>
  function showPage(pageId) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('visible'));
    document.getElementById(pageId).classList.add('visible');
  }

  function showPreview() {
    const code = document.getElementById('codeInput').value;
    if (!code.trim()) {
      alert('Please enter some code first!');
      return;
    }
    document.getElementById('codeDisplay').textContent = code;
    showPage('preview');
  }

  function analyzeCode() {
    const code = document.getElementById('codeInput').value;
    const language = document.getElementById('language').value;

    // Simulated AI analysis (replace with API call)
    const security = [
      "Potential SQL injection detected.",
      "Use parameterized queries to prevent attacks."
    ];
    const performance = [
      "Nested loops detected; may impact performance on large data.",
      "Consider using built-in functions for optimization."
    ];
    const style = [
      "Inconsistent indentation detected.",
      "Variable names should be in camelCase."
    ];
    const improved = `// Improved code example in ${language}\n` + code.split('\n').map(line => line.trim()).join('\n');

    document.getElementById('securityIssues').innerHTML = security.map(i => `<div class="issue">${i}</div>`).join('');
    document.getElementById('performanceIssues').innerHTML = performance.map(i => `<div class="issue">${i}</div>`).join('');
    document.getElementById('styleSuggestions').innerHTML = style.map(i => `<div class="issue">${i}</div>`).join('');
    document.getElementById('improvedCode').textContent = improved;

    showPage('analysis');
  }

  function showSuggestions() {
    showPage('suggestions');
  }
</script>

</body>
</html>
