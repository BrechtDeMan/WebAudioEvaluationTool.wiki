This section covers the different features implemented in the Web Audio Evaluation Tool, how to use them, and what to know about them.

Unless otherwise specified, each feature described here is optional, i.e. it can be enabled and disabled, or adjusted to some extent.

As the example projects (in `./tests/examples/`) showcase all of these features, please refer to the configuration XML documents for a demonstration of how to enable and adjust them.

See [[XML specification]] for the full specification. 

# Interface options

The interface node has children of interface options which are used to specify modifications to the test environment. These are divided into two catagories: check and show. Check are used to specify conditions which must be met before a page can be completed, these include checking all fragments have been played or checking all fragments have a comment and so on. Show is used to show an optional on page element or control, such as the playhead or master volume.
Check items have the attribute “type” set to “check”. The following list gives the string to give the “name” attribute along with a description of the check.
* `fragmentPlayed`: Checks that all fragments have been at least partially played
* `fragmentFullPlayback`: Checks that all fragments have been fully played. NOTE: This will always clear if the page is looping as it is not possible to know every sample has been played.
* `fragmentMoved`: Checks that all fragments have been moved. This is interface de- pendent, for instance on AB this will always clear as there is no movement.
* `fragmentComments`: Cheks that all fragments have a comment. Will clear if there are no on page comments but with a console warning.
* `scalerange`: Has two extra attributes “min” and “max”. Checks that at least one element is below the min value and one element is above the max value.
Show items have the attribute “type” set to “show”. The following list gives the string to give the “name” attribute along with a description.
* `playhead`: Shows the playhead to the end user indicating where in the file they are currently listening
* `page-count`: Shows the current test page number and the total number of test pages.
* `volume`: Shows a master volume control to the user to manipulate the output gain of the page. This is tracked.

## Multiple scales 
In the case of multiple rating scales, e.g. when the stimuli are to be rated in terms of attributes ‘timbre’ and ‘spatial impression’, multiple interface nodes will have to be added, each specifying the title and annotations.
This is where the interface’s name attribute is particularly important: use this to retrieve the rating values, comments and metrics associated with the specified interface. If none is given, you can still use the automatically given interface-id, which is the interface number starting with 0 and corresponding to the order in which the rating scales appear.

# Randomisation

## Randomisation of configuration XML files

The Python server has a special function to automatically cycle through a list of test pages. Instead of directly requesting an XML, simply setting the url item in the browser URL to `pseudo.xml` will cycle through a list of XMLs. These XMLs must be in the local directory called `./pseudo/`.

## Randomisation of page order

The page order randomisation is set by the <setup> node attribute randomise-order, for example `<setup ... randomise-order="true">...</setup>` will randomise the test page order. When not set, the default is to **not** randomise the test page order. 

## Randomisation of axis order
(TBA)

## Randomisation of fragment order

The audio fragment randomisation is set by the `<audioholder>` node attribute `randomise-order`, for example `<audioholder ... randomise-order="true">...</audioholder>` will randomise the test page order. When not set, the default is to **not** randomise the test page order.

## Randomisation of initial slider position

By default slider values are randomised on start. The MUSHRA interface supports setting the initial values of all sliders throught the `<audioholder>` attribute `initial-position`. This takes an integer between 0 and 100 to specify the relative slider position.


# Looping

Looping enables the fragments to loop until stopped by the user. Looping is synchronous so all fragments start at the same time on each loop. Individual test pages can have their playback looped by the `<page>` attribute loop with a value of "true" or "false". If the fragments are not of equal length initially, they are padded with zeros so that they are equal length, to enable looping without the fragments going out of sync relative to each other.

Note that fragments cannot be played until all page fragments are loaded when in looped mode, as the engine needs to know the length of each fragment to calculate the padding.

# Sample rate
If you require the test to be conducted at a certain sample rate (i.e. you do not tolerate resampling of the elements to correspond with the system's sample rate), add `sampleRate="96000"` - where `"96000"` can be any supported sample rate (in Hz) - so that a warning message is shown alerting the subject that their system's sample rate is different from this enforced sample rate. This is checked immediately after parsing and stops the page loading any other elements if this check has failed.

See [[Sample rate]] for information on how to set the sample rate on a Windows or Mac computer prior to taking a listening test. 

# Metrics

The `<metric>` node, which contains the metrics to be tracked during the complete test, is a child of the `<setup>` node, and it could look as follows.

`<metric>
    <metricEnable>testTimer</metricEnable>
    <metricEnable>elementTimer</metricEnable>
    <metricEnable>elementInitialPosition</metricEnable>
    <metricEnable>elementTracker</metricEnable>
    <metricEnable>elementFlagListenedTo</metricEnable>
    <metricEnable>elementFlagMoved</metricEnable>
    <metricEnable>elementListenTracker</metricEnable>
</metric>`

When in doubt, err on the inclusive side, as one never knows which information is needed in the future. Most of these metrics are necessary for post-processing scripts such as timeline `view_movement.py`.

## Time test duration

`testTimer`

One per test page. Presents the total test time from the first playback on the test page to the submission of the test page (excluding test time of the pre-/post-test surveys). This is presented in the results as `<metricresult id="testTime"> 8.60299319727892 </metricresult>`. The time is in seconds.


## Time fragment playback

`elementTimer`

One per audio fragment per test page. This totals up the entire time the audio fragment has been listened to in this test and presented `<metricresult name="enableElementTimer"> 1.0042630385487428 </metricresult>`. The time is in seconds.

## Initial positions

`elementInitialPosition`

One per audio fragment per test page. Tracks the initial position of the sliders, especially
relevant when these are randomised. Example result `<metricresult name="elementInitialPosition"> 0.8395522388059702 </metricresult>`.

## Track movements

`elementTracker`

One per audio fragment per test page. Tracks the movement of each interface object. Each movement event has the time it occured at and the new value.

## Which fragments listened to

`elementFlagListenedTo`

One per audio fragment per test page. Boolean response, set to true if listened to.

## Which fragments moved

`elementFlagMoved`

One per audio fragment per test page. Binary check whether or not a the marker corresponding with a particular fragment was moved at all throughout the experiment.

## Listening events

`elementListenTracker`

One per audio fragment per test page. Tracks the playback events of each audio element, logging both the time in the test when playback started and stopped (`testtime`), and the corresponding start and stop time of the `audioelement`'s buffer (`buffertime`). 


# References and anchors

The audio elements, `<audioelement>` have the attribute `type`, which defaults to normal. Setting this to one of the following will have the following effects.

## Outside reference
`type="outside-reference"`

This will place the object in a separate playback element clearly labelled as an outside reference. This is exempt of any movement checks but will still be included in any listening checks.

## Hidden reference
`type="reference"`

The element will still be randomised as normal (if selected) and presented to the user. However, the element will have the ‘reference’ type in the results to quickly find it. The reference can be forced to be above a value before completing the test page by setting the attribute 'marker' to be a value between 0 and 100 representing the integer value position it must be equal to or above.

## Hidden anchor
`type="anchor"`

The element will still be randomised as normal (if selected) and presented to the user. However the element will have the 'anchor' type in the results to quickly find it. The anchor can be forced to be below a value before completing the test page by setting the attribute ‘marker’ to be a value between 0 and 100 representing the integer value position it must be equal to or below. 

# Checks
These checks are enabled in the `interface` node, which is a child of the `setup` node.

## Playback checks
Add `<check name="fragmentPlayed"/>` or `<check name="fragmentFullPlayback"/>` to the interface node.

Enforce playing each sample at least once, for at least a little bit (e.g. this test is satisfied even if you only play a tiny portion of the file), by alerting the user to which samples have not been played upon clicking 'Submit'. When enabled, one cannot proceed to the next page, answer a survey question, or finish the test, before clicking each sample at least once. 

Alternatively, one can check whether the _entire_ fragment was listened to at least once. 

## Movement check
Add `<check name="fragmentMoved"/>` to the `interface` node.

Enforce moving each sample at least once, for at least a little bit (e.g. this test is satisfied even if you only play a tiny portion of the file), by alerting the user to which samples have not been played upon clicking 'Submit'. When enabled, one cannot proceed to the next page, answer a survey question, or finish the test, before clicking each sample at least once. If there are several axes, the warning will specify which samples have to be moved on which axis.

## Comment check
Add `<check name="fragmentComments"/>` to the `interface` node.

Enforce commenting, by alerting the user to which samples have not been commented on upon clicking 'Submit'. When enabled, one cannot proceed to the next page, answer a survey question, or finish the test, before putting at least one character in each comment box.
Note that this does not apply to any extra (text, radio button, checkbox) elements, unless these have the 'mandatory' option enabled.

## Scale use check
Add `<check name="scalerange" min="25" max="75"/>` to the `interface` node.

It is possible  to enforce a certain usage of the scale, meaning that at least one slider needs to be below and/or above a certain percentage of the slider.

# Platform information
For troubleshooting and usage statistics purposes, information about the browser and the operating system is logged in the results XML file. This is especially useful in the case of remote tests, when it is not certain which operating system, browser and/or browser were used. Note that this information is not always available and/or accurate, e.g. when the subject has taken steps to be more anonymous, so it should be treated as a guide only.

Example:

`<navigator> <platform>MacIntel</platform>
    <vendor>Google Inc.</vendor>
    <uagent>Mozilla /5.0 . . . </uagent>
    <screen innerHeight=”1900px” innerWidth=”1920px”/>
</navigator>`

# Gain
It is possible to set the gain (in decibel) applied to the different audioelements, as an attribute of the `audioelement` nodes in the configuration XML file:

`<audioElements url="sample-01.wav" gain="-6" id="sample01quieter" />`
Please note, there are no checks on this to detect if accidentaly typed in linear. This gain is applied after any loudness normalisation.

# Loudness

Each audio fragment on loading has its loudness calculated. The tool uses the EBU R 128 recommendation following the ITU-R BS.1770-4 loudness calculations to return the integrated LUFS loudness. The attribute loudness will set the loudness from the scope it is applied in. Applying it in the `<setup>` node will set the loudness for all test pages. Applying it in the `<page>` node will set the loudness for that page. Applying it in the `<audioelement>` node will set the loudness for that fragment. The scope is set locally, so if there is a loudness on both the `<page>` and `<setup>` nodes, that test page will take the value associated with the `<page>`. The loudness attribute is set in LUFS. 

# Comment boxes

There are two types of comment boxes which can be presented, those linked to the audio fragments on the page and those which pose a general question. When enabled, there is a comment box below the main interface for every fragment on the page. There is some customisation around the text that accompanies the box, by default the text will read "Comment on fragment" followed by the fragment identifier (the number / letter shown by the interface). This 'prefix' can be modified using the page node `<commentboxprefix>`. The comment box prefix node takes no attribute and the text contained by the node represents the prefix. For instance, if we have a node `<commentboxprefix> Describe fragment </commentboxprefix>`, then the interface will show "Describe fragment" followed by the identifier (the marker label).

The second type of comment box is slightly more complex because it can handle different types of response data. These are called 'comment questions' because they are located in the comment section of the test but pose a specific question, not related to any individual stimulus.