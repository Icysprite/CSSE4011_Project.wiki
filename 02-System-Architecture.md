<html><body>
<!--StartFragment--><html><head></head><body><p>Perfect. I'll go with a chain-style representation for the mesh. Here's the updated section:</p>
<hr>
<h1>System Architecture</h1>
<h2>System Overview</h2>
<p>The system consists of four main components:</p>
<ol>
<li>Fixed sensor nodes</li>
<li>Mobile node</li>
<li>Base node</li>
<li>PC dashboard</li>
</ol>
<h2>Node Roles</h2>

Node | Planned Hardware | Role
-- | -- | --
Fixed Sensor Node 1 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding
Fixed Sensor Node 2 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding
Fixed Sensor Node 3 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding
Fixed Sensor Node 4 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding
Fixed Sensor Node 5 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding
Mobile Node | nRF52840 | Passively receives flooded mesh data and relays it to the base node via NUS
Base Node | nRF52840 | Bridges NUS link to PC over USB serial; triggers buzzer alert on poor air quality
Dashboard | Laptop / PC | Displays and analyses collected data; issues commands to the network via JSON


<h2>High-Level System Flow</h2>
<pre><code class="language-text">Thingy:52 Sensor Node 1 ←→ Thingy:52 Sensor Node 2
                                    ↕ BLE Flooding
         Thingy:52 Sensor Node 3 ←→ Thingy:52 Sensor Node 4
                                    ↕
              Thingy:52 Sensor Node 5
                        ↓ BLE (passive receive)
              nRF52840 Mobile Node
                        ↕ BLE NUS (permanent)
               nRF52840 Base Node
                        ↕ USB Serial (JSON)
                     PC Dashboard
</code></pre>
<h2>System Block Diagram</h2>
<pre><code class="language-mermaid">flowchart LR
    A1["Thingy:52 Node 1"] --&gt;|flood| A2["Thingy:52 Node 2"]
    A2 --&gt;|flood| A3["Thingy:52 Node 3"]
    A3 --&gt;|flood| A4["Thingy:52 Node 4"]
    A4 --&gt;|flood| A5["Thingy:52 Node 5"]
    A2 --&gt;|flood| A4

    A1 &amp; A2 &amp; A3 &amp; A4 &amp; A5 --&gt;|BLE passive receive| C["nRF52840 Mobile Node\nBLE passive listener\nNUS relay"]

    C &lt;--&gt;|BLE NUS permanent| D["nRF52840 Base Node\nNUS bridge\nBuzzer alert"]
    D &lt;--&gt;|USB Serial JSON| E["PC Dashboard\nVisualisation\nEnvironmental analysis"]
</code></pre>
<h2>Data Flow</h2>
<ol>
<li>Each sensor node wakes periodically on an RTC interrupt and enters a listen window, scanning for a command propagated through the mesh.</li>
<li>On receiving a command, each node acknowledges via the same flooding path. The base node checks received acknowledgements against its node registry. If a node fails to acknowledge within the timeout, an alert is raised and must be acknowledged by management before the system proceeds with available nodes.</li>
<li>Nodes begin sampling environmental data and broadcast their readings into the mesh.</li>
<li>Each node also rebroadcasts readings it receives from neighbouring nodes, propagating data hop-by-hop across the mesh.</li>
<li>The mobile node passively receives flooded data from whichever mesh nodes are in range and forwards it continuously to the base node over a permanent NUS connection.</li>
<li>The base node forwards received data to the PC over USB serial.</li>
<li>The PC processes readings, updates the dashboard, and triggers a buzzer alert via the base node if air quality classification indicates a poor threshold has been crossed.</li>
<li>The PC may also issue commands (e.g. adjust sampling interval) via JSON over serial, which propagate back through the mobile node into the mesh.</li>
</ol>
<h2>Power-Aware Architecture</h2>
<p>The fixed sensor nodes do not continuously sample or transmit. Instead, they:</p>
<ul>
<li>sleep in a low-power state between cycles,</li>
<li>wake on a periodic RTC interrupt,</li>
<li>enter a short listen window to receive commands from the network,</li>
<li>sample and flood data on confirmation,</li>
<li>return to sleep until the next RTC cycle.</li>
</ul>
<p>This approach significantly reduces radio usage and extends battery life compared to continuous transmission. As a practical example, in a sparse indoor environment such as a library, sampling activity could be tied to occupancy patterns — nodes commanded to sample more frequently during busy periods and less so during quiet hours — without any change to the underlying power architecture.</p></body></html><!--EndFragment-->
</body>
</html>