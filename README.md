<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Web OS 1.3.1 – a desktop for your Chrome new tab</title>
<meta name="theme-color" content="#0c1426">
<link rel="manifest" href="manifest.json">
<link rel="icon" type="image/svg+xml" href="icons/icon.svg">
<link rel="apple-touch-icon" href="icons/icon-192.png">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main id="desk"><div id="icons"></div></main>
<div id="start"></div>
<nav id="bar"><button id="sb" title="Start" aria-label="Start"></button><div id="tasks"></div><button id="th" title="Switch light / dark" aria-label="Switch light or dark theme">◐</button><div id="clock"></div></nav>
<script src="script.js"></script>
<script>if('serviceWorker' in navigator)addEventListener('load',()=>navigator.serviceWorker.register('sw.js').catch(()=>{}))</script>
</body>
</html>
