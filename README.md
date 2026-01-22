# GPS-
Free gps no data required No Adds
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Blas GPS — Directions</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg, #0b132b, #1c2541);
        color: white;
        text-align: center;
    }

    header {
        padding: 20px;
        font-size: 26px;
        font-weight: bold;
        letter-spacing: 2px;
    }

    .container {
        padding: 20px;
    }

    input {
        width: 90%;
        padding: 14px;
        border-radius: 25px;
        border: none;
        font-size: 16px;
        margin-top: 10px;
        outline: none;
    }

    button {
        background: linear-gradient(to right, #ff4b2b, #ff416c);
        border: none;
        padding: 14px 28px;
        font-size: 15px;
        color: white;
        border-radius: 30px;
        cursor: pointer;
        margin: 10px 5px;
    }

    button:hover {
        opacity: 0.9;
    }

    iframe {
        width: 100%;
        height: 380px;
        border: none;
        border-radius: 15px;
        margin-top: 20px;
    }

    .info {
        margin-top: 10px;
        font-size: 14px;
        opacity: 0.9;
    }

    footer {
        margin-top: 20px;
        font-size: 12px;
        opacity: 0.7;
    }
</style>
</head>

<body>

<header>📍 BLAS GPS</header>

<div class="container">

    <p>Search an address or get directions</p>

    <input type="text" id="address" placeholder="Enter address (USA)">

    <div>
        <button onclick="searchAddress()">Search Address</button>
        <button onclick="getDirections()">Get Directions</button>
    </div>

    <div class="info" id="status">Map showing United States</div>

    <div id="map">
        <iframe
            src="https://maps.google.com/maps?q=United%20States&z=4&output=embed">
        </iframe>
    </div>

</div>

<footer>Blas GPS • Address Search & Directions</footer>

<script>
function searchAddress() {
    const address = document.getElementById("address").value;
    if (!address) {
        document.getElementById("status").innerHTML = "Please enter an address.";
        return;
    }

    document.getElementById("status").innerHTML = "Showing location for: " + address;

    document.getElementById("map").innerHTML = `
        <iframe
            src="https://maps.google.com/maps?q=${encodeURIComponent(address)}&z=15&output=embed">
        </iframe>
    `;
}

function getDirections() {
    if (!navigator.geolocation) {
        document.getElementById("status").innerHTML = "GPS not supported.";
        return;
    }

    const destination = document.getElementById("address").value;
    if (!destination) {
        document.getElementById("status").innerHTML = "Enter a destination address.";
        return;
    }

    navigator.geolocation.getCurrentPosition(position => {
        const lat = position.coords.latitude;
        const lon = position.coords.longitude;

        document.getElementById("status").innerHTML =
            "Directions to: " + destination;

        document.getElementById("map").innerHTML = `
            <iframe
                src="https://www.google.com/maps/dir/${lat},${lon}/${encodeURIComponent(destination)}/&output=embed">
            </iframe>
        `;
    }, () => {
        document.getElementById("status").innerHTML = "Location access denied.";
    });
}
</script>

</body>
</html>
