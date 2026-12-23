include ../../makefile-shared
BASEDIR=~/github/slexil2
LANGUAGE = lushootseed
BASE =  starChild-susieSampsonPeter
SFMT.FILE =  starChild.yaml
HTML.FILE = $(BASE).html
HELP_FILE = help.html
VID = candidate-01.wav
TITLE = "Star Child - Susie Sampson Peter"
PORT =  12340
HELP_BUTTON_LABEL = "Help"
PHOTOS =  Aunt-Susie-Sampson-Peter.jpg

s2hlocal:
	python $(BASEDIR)/utils/sfmt2html.py \
        --sfmt $(SFMT.FILE) \
        --htmlFile $(BASE).html \
        --pageTitle $(TITLE) \
        --helpButtonLabel $(HELP_BUTTON_LABEL) \
        --helpFile $(HELP_FILE) \
        --provideRecording 
s2hv:
	python $(BASEDIR)/utils/sfmt2html.py \
        --sfmt $(SFMT.FILE) \
        --htmlFile $(BASE).html \
        --pageTitle $(TITLE) \
        --verbose \
        --helpButtonLabel $(HELP_BUTTON_LABEL) \
        --helpFile $(HELP_FILE) \
        --provideRecording 



#        --kbFilename kb-raven-daylight.js \

#publish-pshannon:
#	scp starChild-susieSampsonPeter.html paulshannnon@pshannon.net:public_html/pshannon.net/starchild/index.html
#	scp help.html paulshannnon@pshannon.net:public_html/pshannon.net/starchild
#   # scp starchild-ssp.wav paulshannnon@pshannon.net:public_html/pshannon.net/starchild/

#view-pshannon:
#	open https://pshannon.net/starchild/



