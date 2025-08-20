<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Horizon Intelligence Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.7.1/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.7.1/dist/leaflet.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #111827; /* Dark Navy Blue */
            color: #e5e7eb; /* Light Gray Text */
        }
        .card {
            background-color: #1f2937; /* Slate Gray */
            border: 1px solid #374151;
            border-radius: 0.75rem;
        }
        .form-input {
            background-color: #374151;
            border: 1px solid #4b5563;
            color: #e5e7eb;
            border-radius: 0.5rem;
        }
        .form-input:focus {
            outline: none;
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.5);
        }
        .btn-primary {
            background-color: #2563eb;
            color: #ffffff;
            transition: background-color 0.3s ease;
            border-radius: 0.5rem;
        }
        .btn-primary:hover {
            background-color: #1d4ed8;
        }
        #map {
            height: 100%;
            min-height: 450px;
        }
        .leaflet-popup-content-wrapper, .leaflet-popup-tip {
            background: #1f2937;
            color: #e5e7eb;
            border: 1px solid #374151;
        }
        .leaflet-control-zoom a {
            background-color: #1f2937 !important;
            color: #e5e7eb !important;
            border-color: #374151 !important;
        }
    </style>
</head>
<body class="text-gray-200">

    <div class="flex h-screen bg-gray-900">
        <!-- Main Content -->
        <div class="flex-1 flex flex-col overflow-hidden">
            <!-- Header -->
            <header class="bg-gray-800 border-b border-gray-700">
                <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="flex items-center justify-between h-16">
                        <div class="flex items-center space-x-3">
                            <svg class="h-8 w-8 text-blue-500" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/><circle cx="12" cy="12" r="3"/></svg>
                            <h1 class="text-xl font-bold text-gray-100">National Security Intelligence Dashboard</h1>
                        </div>
                        <div id="clock" class="text-lg font-medium text-blue-400"></div>
                    </div>
                </div>
            </header>

            <!-- Main Dashboard Area -->
            <main class="flex-1 overflow-x-hidden overflow-y-auto bg-gray-900 p-4 sm:p-6 lg:p-8">
                <!-- KPI Cards -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-6">
                    <div class="card p-5">
                        <div class="flex items-center">
                            <div class="p-3 rounded-full bg-blue-500/20 text-blue-400">
                                <i data-lucide="file-text"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-sm text-gray-400">Total Reports</p>
                                <p id="totalReports" class="text-2xl font-bold">0</p>
                            </div>
                        </div>
                    </div>
                    <div class="card p-5">
                        <div class="flex items-center">
                            <div class="p-3 rounded-full bg-red-500/20 text-red-400">
                                <i data-lucide="alert-triangle"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-sm text-gray-400">High-Severity Alerts</p>
                                <p id="highSeverityAlerts" class="text-2xl font-bold">0</p>
                            </div>
                        </div>
                    </div>
                    <div class="card p-5">
                        <div class="flex items-center">
                            <div class="p-3 rounded-full bg-yellow-500/20 text-yellow-400">
                                <i data-lucide="shield-alert"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-sm text-gray-400">Medium-Severity</p>
                                <p id="mediumSeverityAlerts" class="text-2xl font-bold">0</p>
                            </div>
                        </div>
                    </div>
                    <div class="card p-5">
                        <div class="flex items-center">
                            <div class="p-3 rounded-full bg-green-500/20 text-green-400">
                                <i data-lucide="check-circle"></i>
                            </div>
                            <div class="ml-4">
                                <p class="text-sm text-gray-400">Low-Severity</p>
                                <p id="lowSeverityAlerts" class="text-2xl font-bold">0</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Main Grid -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <!-- Left Column: Map -->
                    <div class="lg:col-span-2 card p-6 flex flex-col">
                        <h2 class="text-xl font-bold mb-4 flex items-center flex-shrink-0"><i data-lucide="map" class="mr-2"></i>Global Incident Map</h2>
                        <div id="map" class="w-full flex-grow rounded-lg overflow-hidden"></div>
                    </div>

                    <!-- Right Column: Form, Chart, List -->
                    <div class="lg:col-span-1 flex flex-col gap-6">
                        <div class="card p-6">
                            <h2 class="text-xl font-bold mb-4 flex items-center"><i data-lucide="plus" class="mr-2"></i>New Report Entry</h2>
                            <form id="reportForm" class="space-y-4">
                                <!-- Form fields -->
                                <div>
                                    <label for="reportTitle" class="block text-sm font-medium text-gray-400 mb-1">Report Title</label>
                                    <input type="text" id="reportTitle" class="form-input w-full py-2 px-3 transition" required>
                                </div>
                                <div>
                                    <label for="latitude" class="block text-sm font-medium text-gray-400 mb-1">Latitude</label>
                                    <input type="number" step="any" id="latitude" class="form-input w-full py-2 px-3 transition" required>
                                </div>
                                <div>
                                    <label for="longitude" class="block text-sm font-medium text-gray-400 mb-1">Longitude</label>
                                    <input type="number" step="any" id="longitude" class="form-input w-full py-2 px-3 transition" required>
                                </div>
                                <div>
                                    <label for="severity" class="block text-sm font-medium text-gray-400 mb-1">Severity</label>
                                    <select id="severity" class="form-input w-full py-2 px-3 transition">
                                        <option>Low</option>
                                        <option>Medium</option>
                                        <option>High</option>
                                    </select>
                                </div>
                                <button type="submit" class="btn-primary w-full font-bold py-2.5 px-4 focus:outline-none focus:shadow-outline flex items-center justify-center">
                                    <i data-lucide="database-zap" class="mr-2"></i>
                                    Submit Report
                                </button>
                            </form>
                        </div>
                        <div class="card p-6">
                            <h2 class="text-xl font-bold mb-4 flex items-center"><i data-lucide="bar-chart-3" class="mr-2"></i>Severity Analysis</h2>
                            <div class="h-48">
                                <canvas id="severityChart"></canvas>
                            </div>
                        </div>
                        <div class="card p-6">
                             <h2 class="text-xl font-bold mb-4 flex items-center"><i data-lucide="list" class="mr-2"></i>Latest Reports</h2>
                             <div id="reportList" class="space-y-3 overflow-y-auto h-48 pr-2">
                                 <p class="text-gray-500">No reports submitted yet.</p>
                             </div>
                        </div>
                    </div>
                </div>
            </main>
        </div>
    </div>

    <script>
        lucide.createIcons();

        // --- CLOCK SCRIPT ---
        function updateClock() {
            const now = new Date();
            const timeZone = 'Asia/Bangkok';
            const options = { timeZone: timeZone, hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false };
            const timeString = now.toLocaleTimeString('en-GB', options);
            const dateString = now.toLocaleDateString('en-US', { timeZone: timeZone, year: 'numeric', month: 'long', day: 'numeric' });
            document.getElementById('clock').innerHTML = `${dateString} | ${timeString} (GMT+7)`;
        }
        setInterval(updateClock, 1000);
        updateClock();

        // --- DASHBOARD SCRIPT ---
        let reports = [];
        const map = L.map('map', { zoomControl: false }).setView([13.7563, 100.5018], 5);
        L.control.zoom({ position: 'bottomright' }).addTo(map);

        L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', {
            attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors &copy; <a href="https://carto.com/attributions">CARTO</a>',
            subdomains: 'abcd',
            maxZoom: 19
        }).addTo(map);

        const ctx = document.getElementById('severityChart').getContext('2d');
        const severityChart = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: ['Low', 'Medium', 'High'],
                datasets: [{
                    label: 'Reports',
                    data: [0, 0, 0],
                    backgroundColor: ['#22c55e', '#f59e0b', '#ef4444'],
                    borderWidth: 0,
                    borderRadius: 4,
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: { legend: { display: false } },
                scales: {
                    y: {
                        beginAtZero: true,
                        grid: { color: 'rgba(255, 255, 255, 0.1)' },
                        ticks: { color: '#9ca3af', font: { size: 12 }, stepSize: 1 }
                    },
                    x: {
                        grid: { display: false },
                        ticks: { color: '#d1d5db', font: { size: 14 } }
                    }
                }
            }
        });

        document.getElementById('reportForm').addEventListener('submit', function(event) {
            event.preventDefault();
            const title = document.getElementById('reportTitle').value;
            const lat = parseFloat(document.getElementById('latitude').value);
            const lon = parseFloat(document.getElementById('longitude').value);
            const severity = document.getElementById('severity').value;

            const newReport = { id: Date.now(), title, lat, lon, severity, timestamp: new Date() };
            reports.unshift(newReport);
            updateDashboard();
            this.reset();
        });

        function updateDashboard() {
            const severityCounts = reports.reduce((acc, report) => {
                acc[report.severity] = (acc[report.severity] || 0) + 1;
                return acc;
            }, { Low: 0, Medium: 0, High: 0 });

            // Update KPI Cards
            document.getElementById('totalReports').textContent = reports.length;
            document.getElementById('highSeverityAlerts').textContent = severityCounts.High;
            document.getElementById('mediumSeverityAlerts').textContent = severityCounts.Medium;
            document.getElementById('lowSeverityAlerts').textContent = severityCounts.Low;

            // Update Chart
            severityChart.data.datasets[0].data = [severityCounts.Low, severityCounts.Medium, severityCounts.High];
            severityChart.update();

            // Update Map
            updateMap();

            // Update Report List
            updateReportList();
        }
        
        function updateMap() {
            map.eachLayer((layer) => {
                if (layer instanceof L.Marker) map.removeLayer(layer);
            });

            reports.forEach(report => {
                let color;
                switch(report.severity) {
                    case 'High': color = '#ef4444'; break;
                    case 'Medium': color = '#f59e0b'; break;
                    default: color = '#22c55e'; break;
                }

                const customIcon = L.divIcon({
                    className: 'custom-div-icon',
                    html: `<div style='background-color:${color};' class='w-3 h-3 rounded-full border-2 border-gray-900 ring-2 ring-white'></div>`,
                    iconSize: [12, 12],
                });

                const marker = L.marker([report.lat, report.lon], { icon: customIcon }).addTo(map);
                marker.bindPopup(`<b>${report.title}</b><br>Severity: ${report.severity}`);
            });
        }

        function updateReportList() {
            const listEl = document.getElementById('reportList');
            if (reports.length === 0) {
                listEl.innerHTML = '<p class="text-gray-500">No reports submitted yet.</p>';
                return;
            }

            listEl.innerHTML = '';
            reports.slice(0, 10).forEach(report => {
                let borderColor;
                switch(report.severity) {
                    case 'High': borderColor = 'border-red-500'; break;
                    case 'Medium': borderColor = 'border-yellow-500'; break;
                    default: borderColor = 'border-green-500'; break;
                }
                const reportElement = document.createElement('div');
                reportElement.className = `p-3 rounded-md border-l-4 ${borderColor} bg-gray-800 hover:bg-gray-700 transition-colors cursor-pointer`;
                reportElement.innerHTML = `
                    <p class="font-semibold text-gray-100 truncate">${report.title}</p>
                    <p class="text-sm text-gray-400">Severity: ${report.severity}</p>
                `;
                reportElement.onclick = () => {
                    map.flyTo([report.lat, report.lon], 10);
                };
                listEl.appendChild(reportElement);
            });
        }
    </script>
</body>
</html>
