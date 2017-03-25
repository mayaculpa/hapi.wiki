<h1>System Overview</h1>
<p><a href="http://hapihq.com">The HAPI Project</a></p>  

<ul>
<li><a href="#systemoverview">System Overview Image</a></li>
<li><a href="#smart">Smart Module</a></li>
<li><a href="#dumb">Dumb Module</a></li>
</ul>
<a name="systemoverview" />  

![System Overview](https://raw.githubusercontent.com/PedroSFreitas/hapi/dev/readme/system-overview.png)
<p>Please be advised: This image is representing a previous design of the project. We're currently redesigning it and we'll update the image as soon as possible</p>
<a name="smart" />
<h2>Smart Module</h2>
<p>Smart Modules are devices with a high computational capability that can perform large operations, such as: Raspberry Pi 3 and Raspberry Pi Zero</p>
<p>We call Smart Module not simply because they have more CPU power, but they can exchange functionalities. For example: imagine a situation where the device running MQTT Broker (the server) is out of reach for some reason (configuration problems or hardware failure, for instance), any other Smart Module within the system can step up and take its place. Therefore running a built-in redundancy system.</p>

<a name="dumb" />
<h2>Dumb Module</h2>