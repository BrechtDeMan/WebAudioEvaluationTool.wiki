# Why browser-based listening tests?

There are many reasons to consider a browser-based test, even if you are not sharing the test online. 

## Remote tests

The first and most obvious reason to use a browser-based listening test platform. If you want to conduct a perceptual evaluation study online, i.e. host a website where participants can take the test, then there are no two ways about it: you need a listening test that works within the browser, i.e. one that is based on HTML and JavaScript. 

A downloadable application is rarely an elegant solution, and only the most determined participants will end up taking the test if they can get it to work. A website, however, amounts to a very low-threshold participation. 

#### Pros
* **Low effort** A remote test means no booking and setting up of a listening room, showing the participant into the building, ... 
* **Scales easily** If you can conduct the test once, you can conduct it a virtually unlimited number of times, as long as you find the participants. Amazon Turk or similar services could be helpful with this. 
* **Different locations/cultures/languages within reach** For some types of research, it is necessary to include (a high number of) participants with certain geographical locations, cultural backgrounds and/or native languages. When these are scarce nearby, and you cannot find the time or funds to fly around the world, a remote listening test can be helpful. 

#### Cons

* **Limited programming languages** For the implementation of the test, you are basically constrained to using web technologies such as JavaScript. For someone used to using e.g. MATLAB or C++, this can be off-putting. This is one of the reasons we aim to offer a tool that doesn't involve any coding for most of the use cases. 
* **Loss of control** A truly remote test means that you are not present to talk to the participant and answer questions, or notice they misunderstand the instructions. You also have little information on their playback system (make and model, how it is set up, ...) and you often know less about their background. 

Depending on the type of test and research, you may or may not want to go 'remote' or 'local'. 
However, it has been shown for certain tasks that there is no significant difference between results from local and remote tests [1-2]. 

Furthermore, a tool like the Web Audio Evaluation Tool has many safeguards to compensate this loss of control. Examples of these features include
* **Extensive metrics** Timestamps corresponding with playback and movement events can be automatically visualised to show when participants auditioned which samples and for how long; when they moved which slider from where to where; and so on. 
* **Post-test checks** Upon submissions, optional dialogs can remind the participant of certain instructions, e.g. to listen to all fragments; to move all sliders at least once; to rate at least one stimulus below 20% or at exactly 100%; ...
* **Audiometric test and calibration of the playback system** An optional series of sliders shown at the start of a test, to be set by the participant so that sine waves an octave apart are all equally loud. 
* **Survey questions** Most relevant background information on the participant's background and playback system can be captured by well-phrased survey questions, which can be incorporated at the start or end of the test. 


[1] M. Cartwright, B. Pardo, G. Mysore and M. Hoffman, “[Fast and Easy Crowdsourced Perceptual Audio Evaluation](http://music.cs.northwestern.edu/publications/cartwright_etal_icassp2016.pdf),” ICASSP, 2016.

[2] M. Schoeffler, F.-R. Stöter, H. Bayerlein, B. Edler and J. Herre, “[An Experiment about Estimating the Number of Instruments in Polyphonic Music: A Comparison Between Internet and Laboratory Results](http://www.ppgia.pucpr.br/ismir2013/wp-content/uploads/2013/09/59_Paper.pdf),” ISMIR, 2013.

* * * 

## Cross-platform, no third-party software needed

<img src="https://github.com/BrechtDeMan/WebAudioEvaluationTool/blob/3157abd3d002304de2ce0a48f6318dc34c045e57/docs/Instructions/img/pcvsmacvslinux.jpg" width="500"><br />
[<sub><i>Source: Sewell Support</i></sub>](http://sewellsupport.com/PC-vs-Mac-vs-Linux.aspx)

Listening test interfaces can be hard to design, with many factors to take into account. On top of that it may not always be possible to use your personal machine for (all) your listening tests, even when all your tests are 'local'. 

When your interface requires a third party, proprietary tool like MATLAB or Max to be set up, this can pose a problem as this may not be available where the test is to take place. Furthermore, upgrades to newer versions of this third party software has been known to 'break' listening test software, meaning many more hours of updating and patching. 

This is a much bigger problem when the test is to take place at different locations, with different computers and potentially different versions of operating systems or other software. 

This has been the single most important driving factor behind the development of the Web Audio Evaluation Tool, even for projects where all tests were controlled, i.e. not hosted on a web server, with 'internet strangers' as participants, but in a dedicated listening room with known, skilled participants. Because these listening rooms can have very different computers, operating systems, and geographical locations, using a standalone test or a third party application such as MATLAB is often very tedious or even impossible. 

In contrast, a browser-based tool typically works on any machine and operating system that supports the browsers it was designed for. In the case of the Web Audio Evaluation Tool, this means Firefox, Chrome, Edge, Safari, ... Essentially [every browser which supports the Web Audio API](http://caniuse.com/#feat=audio-api). 

* * * 

## Multiple machines with centralised results collection

![Central server](http://jaxonraye.com/Images/service/hosting-cloud-computing.jpg)<br />
[<sub><i>Source: jaxonraye.com</i></sub>](http://jaxonraye.com/services/hosting-cloud-server)

Another benefit of a browser-based listening test, again regardless of whether your test takes place 'locally' or 'remotely', is the possibility of easy, centralised collection of results of these tests. Not only is this more elegant than fetching every test result with a USB drive (from any number of computers you are using), but it is also much safer to save the result to your own server straight away. If you are more paranoid (which is encouraged in the case of listening tests), you can then back up this server continually for redundancy. 

In the case of the Web Audio Evaluation Tool, you just put the test on a (local or remote) web server, and the results will be stored to this server by default. 
Others have put the test on a regular file server (not web server) and run the included Python server emulator script `python/pythonServer.py` from the test computer. The results are then stored to the file server, which can be your personal machine on the same network. 
Intermediate versions of the results are stored as well, so that an outage of the test computer means the results are not lost in the event of a computer crash, a human error or a forgotten dentist appointment. The test can be resumed at any point. 

<img src="https://github.com/BrechtDeMan/WebAudioEvaluationTool/blob/3157abd3d002304de2ce0a48f6318dc34c045e57/docs/Instructions/img/mat.JPG" width="500"><br />
<sub><i>Multiple participants using the Web Audio Evaluation Tool at the same time, at Queen Mary University of London.</i></sub>


* * * 

## Leveraging other web technologies

<img src="https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAWHAAAAJDI4YjNkOWM0LTJlNTItNDE4Ni05M2ZlLTQ3NDQ2ZGRkYzU5MA.png" width="500"><br />
[<sub><i>Source: LinkedIn</i></sub>](https://www.linkedin.com/pulse/testing-web-services-api-soapui-part-1-introduction-shirish-kawatkar)

Finally, any listening test which is essentially a website, can be integrated within other sites or enhanced with any kind of web technologies. We have already seen clever use of YouTube videos as instructions or HTML index pages tracking progression through a series of tests. 

The Web Audio Evaluation Tool seeks to facilitate this by providing the optional `returnURL` attribute, which specifies the page the participant is redirected to upon completion of the test. This page can be anything from a Doodle to schedule the next test session, an Amazon voucher, a reward cat video, to a secret Eventbrite page for a test participant party. 


***

Are there any other benefits to using a browser-based tool for your listening tests? Please let us know! 