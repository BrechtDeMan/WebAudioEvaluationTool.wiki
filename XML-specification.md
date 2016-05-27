Each test is defined by its project XML file. Examples of these can be seen in the `./tests/examples/` directory.

In this XML, several nodes need to be defined: 

* `<waet>`: The root node.
* `<setup>`: The first child node, defines whole-test parameters
* `<page>`: Specifies a test page, attached _after_ the `<setup>` nodes. 
* `<audioelement>`: Specifies an audio element.

The test uses XML validation, so the ordering of nodes is important to pass this validation. Some nodes also have specific attributes which must be set and may even have a certain format to apply them. This is done so error checking can be performed to catch easy to find errors before loading and running a test session. If your project XML fails this validation, all the errors will be listed.

Before identifying any features, this part will walk you through the available nodes, their function and their attributes.

# Root

The root node is `<waet>`. It must have the following attributes: `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="test-schema.xsd"`.
This will ensure it is checked against the XML schema for validation.

# Setup

The first child node, `<setup>`, specifies any one-off and global parameters. It takes the following attributes:

* `interface`: String, mandatory, specifies the interface to load (e.g. `interface="APE"`, see [[Interfaces]])
* `projectReturn`: URL, mandatory, specifies the return point. Can be a 3rd party server or the local server. Set to null to disable automatic saving. Specifying “save.php” will trigger the return if either the PHP or python servers are used. On error, it will always default to presenting the save on page.
20
* `returnURL`: Upon successful completion and submission of the test, this URL will be opened. This can be a presentation of the results thus far, some type of reward, or a page with links to other tests.
* `randomiseOrder`: Boolean, optional, if true it will randomise the order of the test pages. Default is false.
* `poolSize`: non-negative integer, optional. Specifies the number of test pages to actually test with. Combined with randomiseOrder being true will give a random set of test pages per participant from the given pool of <page> nodes. Specifying 0 disables this option, default is 0.
* `loudness`: non-positive integer, optional. Set the default LUFS target value. See Section 6.10 for more.
* `sampleRate`: positive integer, optional. If set, the sample rate reported by the Web Audio API must match this number. See Section 6.4.
* `calibration`: boolean, optional. If true, a simple hearing test is presented to user to gather system frequency response (DAC, listening device and subject hearing). Default is false.
* `crossFade`: decimal greater than or equal to 0.0, optional. Define the crossFade between fragments when clicked in seconds. Default is 0.0s.
* `preSilence`: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the test at the beginning of the buffer in seconds. Default is 0.0s
* `postSilence`: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the test at the end of the buffer in seconds. Default is 0.0s

The `<setup>` node takes the following child nodes, note these must appear in this or- der:
* `<survey>`: Min of 0, max of 2 occurences. See Section 5.4 • <metric>: Must appear only once.
* `<interface>`: Must appear only once.