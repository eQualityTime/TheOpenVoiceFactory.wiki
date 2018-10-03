This page shows you how to get the Open Voice Factory server running locally.  You don't need this page if you only want to have a commuication aid running locally. 

This page is for people interested in writing code for the project. 

Commands used by Joe to get the OVF server running on his brand new local machine: 

`git clone https://github.com/eQualityTime/TheOpenVoiceFactory`

`sudo easy_install pip`

`pip install mock --user`

`pip install python-pptx --user`


# Python Tests
To run the tests (takes a while, lots of regression) 

`cd tests `
`python test_grab_text.py`

To generate a communication aid from the command line you want: 

`./localcreate.sh nameoftemplate.pptx 5`

(assuming it's a 5 by 5 template) 

# Javascript Tests 
We're using Karma.  The commands needed to get this working on a fresh clone on Joe's Desktop were: 

cd templates/javascript

`npm install karma --save-dev`

`npm install karma-jasmine`

`npm install karma-firefox-launcher`

`npm install jasmine-core`

...and then to run from the same directory.  

`karma start ovf.conf.js `