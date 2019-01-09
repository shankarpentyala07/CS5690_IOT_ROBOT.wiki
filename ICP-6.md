### Team Number: 7
### Team Member: Shankar Pentyala
### Description: Traffic Simulator on Arduino using Node-RED
```
Interfacing Arduino with Node-RED
Make changes to the flow given in-class to simulate traffic signals and control the LEDs using Node-RED Dashboard
```

Source Code:

```
<script type="text/javascript">
    RED.nodes.registerType('celsius_fahrenheit',{
        category: 'function',
        color: '#a6bbcf',
        defaults: {
            name: {value:""}
        },
        inputs:1,
        outputs:1,
        icon: "file.png",
        label: function() {
            return this.name||"celsius_fahrenheit";
        }
    });
</script>

<script type="text/x-red" data-template-name="celsius_fahrenheit">
    <div class="form-row">
        <label for="node-input-name"><i class="icon-tag"></i> Name</label>
        <input type="text" id="node-input-name" placeholder="Name">
    </div>
</script>

<script type="text/x-red" data-help-name="celsius_fahrenheit">
    <p>A simple node that converts the temperature message payloads from celsius to fahrenheit</p>
</script>
<script>
module.exports = function(RED) {
    function TemperatureConverter(config) {
        RED.nodes.createNode(this,config);
        var node = this;
        node.on('input', function(msg) {
            msg.payload = (msg.payload*(9/5))+32;
            node.send(msg);
        });
    }
    RED.nodes.registerType("celsius_fahrenheit",TemperatureConverter);
}

</script>
```

YouTube Video Link:

https://www.youtube.com/watch?v=8ieIUo2GpFs

References:
https://makezine.com
