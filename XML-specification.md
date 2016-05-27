Each test is defined by its project XML file. Examples of these can be seen in the `./tests/examples/` directory.

The test uses XML validation, so the ordering of nodes is important to pass this validation. Some nodes also have specific attributes which must be set and may even have a certain format to apply them. This is done so error checking can be performed to catch easy to find errors before loading and running a test session. If your project XML fails this validation, all the errors will be listed.

Before identifying any features, this section will walk you through the available nodes, their function and their attributes.

# Root

The root node is `<waet>`. It must have the following attributes: `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="test-schema.xsd"`.
This will ensure it is checked against the XML schema for validation.

# Setup

The first child node, `<setup>`, specifies any one-off and global parameters. It takes the following attributes:

* `interface`: String, mandatory, specifies the interface to load (e.g. `interface="APE"`, see [[Interfaces]])
* `projectReturn`: URL, mandatory, specifies the return point. Can be a 3rd party server or the local server. Set to "null" to disable automatic saving. Specifying "save.php" will trigger the return if either the PHP or python servers are used. On error, it will always default to presenting the save on page.
20
* `returnURL`: Upon successful completion and submission of the test, this URL will be opened. This can be a presentation of the results thus far, some type of reward, or a page with links to other tests.
* `randomiseOrder`: Boolean, optional, if true it will randomise the order of the test pages. Default is `"false"`.
* `poolSize`: non-negative integer, optional. Specifies the number of test pages to actually include in test. Combined with randomiseOrder being true this will give a random set of test pages per participant from the given pool of <page> nodes. Specifying 0 disables this option, default is 0.
* `loudness`: non-positive integer, optional. Set the default LUFS target value. See Section 6.10 for more.
* `sampleRate`: positive integer, optional. If set, the sample rate reported by the Web Audio API must match this number. See [[Sample rate]].
* `calibration`: boolean, optional. If true, a simple hearing test is presented to user to gather system frequency response (DAC, listening device and subject hearing). Default is `"false"`.
* `crossFade`: decimal greater than or equal to 0.0, optional. Define the crossFade between fragments when clicked in seconds. Default is 0.0s.
* `preSilence`: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the test at the beginning of the buffer in seconds. Default is 0.0s
* `postSilence`: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the test at the end of the buffer in seconds. Default is 0.0s

The `<setup>` node takes the following child nodes, note these must appear in this order:
* `<survey>`: Min of 0, max of 2 occurences. See [Survey](#survey) below. 
* `<metric>`: Must appear only once.
* `<interface>`: Must appear only once.

# Page 

The only other first level child nodes, these specify the test pages. It takes the following attributes:

* id: ID, mandatory. A string which must be unique across the entire XML. It is used to identify the page on test completion as pages are returned in the results in the order they appeared, not specified.
* hostURL: URL, mandatory. Used in conjuction with the <audioelement> url to specify where the audio files are located. For instance if all your files are in the directory ./test/ you can set this attribute to “/test/” and the <audioelement> url attribute only needs to file name. Set to “” if no hostURL prefix desired.
* randomiseOrder: Boolean, optional. If true the audio fragments are presented randomly rather than the order specified. See Section 6.2. Default is false.
* repeatCount: non-negative integer, optional. Specify the number of times to repeat the test page (re-present). Each presentation will appear as an individual page in the results. Default is 0.
* loop: Boolean, optional. If true, the audio elements will loop synchronously with each other. See 6.3. Default is false.
* showElementComments: Boolean, optional. If true then there will be a comment box on the test page for each audio element presented, see Section 6.11.
* loudness: non-positive integer, optional. Set the LUFS target value for this page. Supersedes the <setup> loudness attribute for this page. See Section 6.10 for more.
* label: enumeration, optional. Set the label to one of the following – default: The default by the interface (Default if undefined)
    – none: Show no labels
    – number: Show natural numbers starting at index 1
    – letter: Show letters starting at ‘a’
    – capital: Show letters starting at ‘A’
* poolSize: non-negative integer, optional. Determine the number of <audioelement> nodes to take from those defined. For instance if poolSize=3 and there are 4 audio elements, only 3 will actually be loaded and presented to the user.
* alwaysInclude: boolean, optional. If the parent <setup> node has poolSize set, you can enforce the page to always be selected by setting alwaysInclude to true. Default is false
* preSilence: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the page at the beginning of the buffer in seconds. Supercedes any value set in <setup>. Default is 0.0s
* postSilence: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the test at the end of the buffer in seconds. Supercedes any value set in <setup>. Default is 0.0s
The <page> node takes the following child, nodes note these must appear in this or- der:
* <title>: Appear once or not at all. The text content of this node specifies the title of the test page, for instance <title>John Doe’s Test</title>
* <commentboxprefix: Appear once or not at all. The text content specifies the prefix of the comment boxes, see 6.11.
* <interface>: Must appear only once.
* <audioelement>: Minimum of one. Specifies an audio element, see Section 5.6.
* <commentquestion>: Min of 0, max unlimited occurences. See Section 6.11.
* <survey>: Min of 0, max of 2 occurences. See Section 5.4

# Survey
These nodes have the following attributes, which vary depending on the survey type wanted:
* id: ID, mandatory. Must be unique across the entire XML, used to identify the response in the results.
* type: String, mandatory. Must be one of the following: statement, question, check- box, radio or number. This defines the type to show.
* mandatory: Boolean, optional. Defines if the survey must have a response or not. Does not apply to statements. Default is false.
* min: Number, optional. Only applies when type="number", the minimum valid response.
* max: Number, optional. Only applies when type="number", the maximum valid response.
* boxsize: String, optional. Only applies when type="question" and must be one of the following: normal (default), small, large or huge.

The nodes have the following children, which vary depending on the survey type wanted.
* <statement>: Must appear only once. Its text content specifies the text to appear as the statement or question for the user to respond to.
* <option>: Only valid if the parent node has the attribute type set to checkbox or radio. Has attribute name to identify the selected option in the results. The text content is the text to show next to the radio/checkbox.


# Interface

This node specifies any interface specific options and test parameters. It has an optional name attribute used to set the axis name (where applicable), such as the multi-axis APE interface. Specifying multiple interface nodes in a <page> node will trigger multiple axis where applicable, otherwise only the first node will be used and the rest ignored.
The node has the following children, note the order these must appear in is as follows:
* title: Min 0, max 1 occurence. The text content specifies the name of the axis as shown to the user.
* interfaceoption: Min 0, max unbounded. Specifies the interface options. See 
* scales: Min 0, max 1 occurence. Contains <scalelabel> nodes which define the displayed scales. See 

# Audio Element

Appear as children of the page node. Each of these specify an individual interface fragment to display. Multiple fragments can reference the same file (allowing for repetition with different parameters or blind-doubles). The node has the following attributes:
* id: ID, mandatory. Must be unique across the test page. Used to identify the specific fragment in the results.
* name: String, optional. If you wish to group fragment across pages when performing result analysis, set the group name here.
* url: URL, mandatory. Used with the parent page nodes’ hostURL attribute to get the full url of the audio file to load.
* gain: Float, optional. Specify the gain in decibels to apply to the node after loudness normalisation. Default is 0.
* type: String, optional. Must be one of the following: normal (default when not specified), anchor, reference or outside-reference. Normal, anchor and reference are presented as normal, outside-reference presents the node as a separate interface op- tion.
* marker: Integer between 0 and 100, optional. Only used when type="anchor"|"reference". See Section 6.6.
* loudness: Set the loudness of this element in LUFS. Supercedes all other set values. See Section 6.10.
* alwaysInclude: boolean, optional. If the parent <page> node has poolSize set, you can enforce the element to always be selected by setting alwaysInclude to true. Default is false
* preSilence: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the page at the beginning of the buffer in seconds. Supercedes any other value. Default is 0.0s
* postSilence: decimal greater than or equal to 0.0, optional. Add a portion of silence to all elements in the test at the end of the buffer in seconds. Supercedes any other value. Default is 0.0s