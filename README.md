
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Browser Security Demo</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #101827;
  color: white;
  padding: 25px;
}
.container {
  max-width: 600px;
  margin: auto;
}
h1 { color: #45d6a5; }
.card {
  background: #1d293b;
  padding: 20px;
  margin: 15px 0;
  border-radius: 12px;
}
p { color: #d1d5db; }
.value { color: #45d6a5; }
</style>
</head>

<body>
<div class="container">
<h1>Browser Security Demo</h1>
<p>This page demonstrates information your browser shares.
No private information is collected or sent.</p>

<div class="card">
<h3>Browser Information</h3>
<p>Browser: <span class="value" id="browser"></span></p>
<p>Language: <span class="value" id="language"></span></p>
<p>Screen: <span class="value" id="screen"></span></p>
<p>Time Zone: <span class="value" id="timezone"></span></p>
<p>Device Platform: <span class="value" id="platform"></span></p>
</div>

<div class="card">
<h3>Privacy Notice</h3>
<p>This demonstration runs locally in your browser.
It does not access your camera, microphone,
messages, photos or passwords.</p>
</div>
</div>

<script>
document.getElementById("browser").textContent =
navigator.userAgent;

document.getElementById("language").textContent =
navigator.language;

document.getElementById("screen").textContent =
screen.width + " x " + screen.height;

document.getElementById("timezone").textContent =
Intl.DateTimeFormat().resolvedOptions().timeZone;

document.getElementById("platform").textContent =
navigator.platform;
</script>
</body>
</html>
