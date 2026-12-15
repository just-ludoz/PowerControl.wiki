<html>
<body>
<!--StartFragment--><h1 dir="ltr">PowerControl</h1>

<p dir="ltr">Real-time hardware monitor, fan control and GPU/CPU overclocking utility for <strong>Windows</strong>.
Built with Python + Tkinter · MIT License · Built-in EN / IT language toggle.</p>

<blockquote dir="ltr">
<p dir="ltr">⚠️ <strong>Warning:</strong> overclocking can cause instability, crashes or hardware damage. Change values in small increments, keep an eye on temperatures, and use this tool <strong>at your own risk</strong>.</p>

</blockquote>

<hr>
<h2 dir="ltr">Table of contents</h2>

<ol dir="ltr">
<li><a href="#features">Features</a></li>
<li><a href="#requirements">Requirements</a></li>
<li><a href="#installation">Installation</a></li>
<li><a href="#running-as-administrator">Running as Administrator</a></li>
<li><a href="#optional-components">Optional components</a></li>
<li><a href="#overclocking-and-fan-control">Overclocking and fan control</a></li>
<li><a href="#safety-features">Safety features</a></li>
<li><a href="#build-a-standalone-exe">Build a standalone .exe</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
<li><a href="#support-and-bug-reports">Support and bug reports</a></li>
<li><a href="#license">License</a></li>
</ol>

<hr>
<h2 dir="ltr">Features</h2>

<h3 dir="ltr">Hardware monitoring and charts</h3>

<ul dir="ltr">
<li>Circular gauges and live history charts for <strong>CPU, GPU, RAM and VRAM</strong> (load and temperatures, with min / max / avg).</li>
<li>CPU details: per-core usage and temperature, clocks, power, uptime, process count, heaviest CPU and RAM processes.</li>
<li>GPU support:
<ul dir="ltr">
<li><strong>NVIDIA</strong> via <code dir="ltr">nvidia-smi</code> and Windows counters.</li>
<li><strong>AMD / Intel</strong> via Windows PDH counters and sensors.</li>
<li>Core / hotspot / VRAM temperatures, clocks, power, fan RPM and %, and 3D / Compute / Copy / Encode / Decode engine utilization.</li>
</ul>

</li>
<li>Disks, network and battery.</li>
<li>Sensors from <strong>LibreHardwareMonitor / OpenHardwareMonitor</strong>, with an ACPI fallback.</li>
</ul>

<h3 dir="ltr">Overclocking and fan control</h3>

<ul dir="ltr">
<li><strong>NVIDIA</strong> (via NVML, <code dir="ltr">nvml.dll</code>): power limit in W, core and memory clock offsets in MHz, auto / manual / custom fan curves.</li>
<li><strong>AMD Radeon Vega / RDNA</strong> (via ADL Overdrive8, <code dir="ltr">atiadlxx.dll</code>): power limit in %, core and memory offsets, 5-point fan curve written to the firmware.</li>
<li>3 quick profiles stored in <code dir="ltr">settings.json</code>.</li>
<li>CPU maximum processor state limit via <code dir="ltr">powercfg</code>.</li>
</ul>

<h3 dir="ltr">Extra tools and optimization</h3>

<ul dir="ltr">
<li>System optimization tool.</li>
<li>Transparent, always-on-top, draggable <strong>in-game overlay</strong> (FPS, CPU, GPU, RAM).</li>
<li>Optional <strong>Intel PresentMon</strong> integration: average FPS, 1% lows, frame time.</li>
<li><strong>CSV telemetry export</strong> to the <code dir="ltr">logs/</code> folder.</li>
<li>Built-in EN / IT language toggle.</li>
</ul>

<hr>
<h2 dir="ltr">Requirements</h2>

<div dir="ltr">
Item | Details
-- | --
OS | Windows 10 / 11
Python | 3.8 or newer
Python package | psutil
Privileges | Administrator (needed for overclocking and some sensors)

</div>

<p dir="ltr"><code dir="ltr">--onedir</code>, <code dir="ltr">--noupx</code> and the other options above help <strong>reduce Windows Defender false positives</strong>.</p>

<hr>
<h2 dir="ltr">Troubleshooting</h2>

<p dir="ltr"><strong>Some sensors or temperatures are missing</strong>
Run the app as administrator and start LibreHardwareMonitor (as admin) in the same folder. The app falls back to ACPI data when no sensor source is available.</p>

<p dir="ltr"><strong>Overclocking or fan control does nothing</strong>
Check that you are running as administrator and that your GPU is supported (NVIDIA via NVML, AMD Radeon Vega / RDNA via ADL Overdrive8).</p>

<p dir="ltr"><strong>FPS, 1% lows or frame time are not shown</strong>
Make sure a <code dir="ltr">PresentMon*.exe</code> file is in the same folder as the app.</p>

<p dir="ltr"><strong>Windows Defender flags the built <code dir="ltr">.exe</code></strong>
Build it with the PyInstaller command above. If it still happens, you can run the app directly from the Python source.</p>

<hr>
<h2 dir="ltr">Support and bug reports</h2>

<p dir="ltr">Found a bug or have a feature request? Open an issue on this repository.
Please include your <strong>Windows version</strong>, <strong>GPU model</strong> and what you were doing when the problem happened.</p>

<hr>
<h2 dir="ltr">License</h2>

<p dir="ltr">Released under the <strong>MIT License</strong>. See the <code dir="ltr">LICENSE</code> file in the repository.</p><!--EndFragment-->
</body>
</html>PowerControl

Real-time hardware monitor, fan control and GPU/CPU overclocking utility for Windows. Built with Python + Tkinter · MIT License · Built-in EN / IT language toggle.

⚠️ Warning: overclocking can cause instability, crashes or hardware damage. Change values in small increments, keep an eye on temperatures, and use this tool at your own risk.

Table of contents
[Features](https://github.com/just-ludoz/PowerControl/wiki/_new#features)
[Requirements](https://github.com/just-ludoz/PowerControl/wiki/_new#requirements)
[Installation](https://github.com/just-ludoz/PowerControl/wiki/_new#installation)
[Running as Administrator](https://github.com/just-ludoz/PowerControl/wiki/_new#running-as-administrator)
[Optional components](https://github.com/just-ludoz/PowerControl/wiki/_new#optional-components)
[Overclocking and fan control](https://github.com/just-ludoz/PowerControl/wiki/_new#overclocking-and-fan-control)
[Safety features](https://github.com/just-ludoz/PowerControl/wiki/_new#safety-features)
[Build a standalone .exe](https://github.com/just-ludoz/PowerControl/wiki/_new#build-a-standalone-exe)
[Troubleshooting](https://github.com/just-ludoz/PowerControl/wiki/_new#troubleshooting)
[Support and bug reports](https://github.com/just-ludoz/PowerControl/wiki/_new#support-and-bug-reports)
[License](https://github.com/just-ludoz/PowerControl/wiki/_new#license)
Features
Hardware monitoring and charts
Circular gauges and live history charts for CPU, GPU, RAM and VRAM (load and temperatures, with min / max / avg).
CPU details: per-core usage and temperature, clocks, power, uptime, process count, heaviest CPU and RAM processes.
GPU support:
NVIDIA via nvidia-smi and Windows counters.
AMD / Intel via Windows PDH counters and sensors.
Core / hotspot / VRAM temperatures, clocks, power, fan RPM and %, and 3D / Compute / Copy / Encode / Decode engine utilization.
Disks, network and battery.
Sensors from LibreHardwareMonitor / OpenHardwareMonitor, with an ACPI fallback.
Overclocking and fan control
NVIDIA (via NVML, nvml.dll): power limit in W, core and memory clock offsets in MHz, auto / manual / custom fan curves.
AMD Radeon Vega / RDNA (via ADL Overdrive8, atiadlxx.dll): power limit in %, core and memory offsets, 5-point fan curve written to the firmware.
3 quick profiles stored in settings.json.
CPU maximum processor state limit via powercfg.
Extra tools and optimization
System optimization tool.
Transparent, always-on-top, draggable in-game overlay (FPS, CPU, GPU, RAM).
Optional Intel PresentMon integration: average FPS, 1% lows, frame time.
CSV telemetry export to the logs/ folder.
Built-in EN / IT language toggle.
Requirements
Item	Details
OS	Windows 10 / 11
Python	3.8 or newer
Python package	psutil
Privileges	Administrator (needed for overclocking and some sensors)
Installation
bash
pip install psutil
python powercontrol.py

Download or clone the repository, open a terminal in the project folder and run the two commands above.

Running as Administrator

Many features (overclocking, fan control, some sensors) require administrator privileges. You can either start your terminal as Administrator, or use the "Run as admin" button inside the app.

Optional components

Place these in the same folder as powercontrol.py (or the built .exe):

LibreHardwareMonitor (run it as administrator) to expose extra temperature and sensor data.
PresentMon*.exe (Intel PresentMon) to enable average FPS, 1% lows and frame-time readings.
Overclocking and fan control
Open the overclocking / fan control section for your GPU (NVIDIA or AMD).
Adjust the power limit, core offset and memory offset in small steps.
Choose a fan mode: auto, manual or a custom curve (AMD supports a 5-point curve written to the firmware).
Confirm in the dialog that appears before changes are applied.
Watch temperatures and stability, then save the result in one of the 3 quick profiles.

Tip: increase one value at a time, test, and only then continue. If the system becomes unstable, go back to the previous values.

Safety features
Confirmation dialog before any change is applied.
Auto minimum fan speed based on temperature.
Emergency reset to factory defaults when the temperature reaches ≥ 92 °C.
Optional reset on exit.

These features reduce risk but do not remove it. You are responsible for the settings you apply.

Build a standalone .exe
bash
pyinstaller --onedir --windowed --noupx --uac-admin --name PowerControl powercontrol.py
Option	Purpose
--onedir	Output a folder instead of a single packed file
--windowed	No console window
--noupx	Don't compress with UPX
--uac-admin	Ask for administrator rights at launch

--onedir, --noupx and the other options above help reduce Windows Defender false positives.

Troubleshooting

Some sensors or temperatures are missing Run the app as administrator and start LibreHardwareMonitor (as admin) in the same folder. The app falls back to ACPI data when no sensor source is available.

Overclocking or fan control does nothing Check that you are running as administrator and that your GPU is supported (NVIDIA via NVML, AMD Radeon Vega / RDNA via ADL Overdrive8).

FPS, 1% lows or frame time are not shown Make sure a PresentMon*.exe file is in the same folder as the app.

Windows Defender flags the built .exe Build it with the PyInstaller command above. If it still happens, you can run the app directly from the Python source.

Support and bug reports

Found a bug or have a feature request? Open an issue on this repository. Please include your Windows version, GPU model and what you were doing when the problem happened.

License

Released under the MIT License. See the LICENSE file in the repository.
