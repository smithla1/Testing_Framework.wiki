# myList.py

Our script ([available here](https://github.com/smithla1/Testing_Framework/blob/master/myList.py)) is written in Python and functions as directed. Upon being run, the file will construct a html file (contents.html) which contains a list of all files in the top-level directory of our project. To accomplish this, the script will recursively walk through all sub-directories in the top-level directory. Then the script will open the html file in a web browser.

## Example output
Running myList.py will may result in info such as:  
.:  
AUTHORS  
autogen.sh  
bin  
configure.ac  
contents.html  
COPYING  
data  
docs  
extensions  
m4  
MAINTAINERS  
Makefile.am  
myList.py  
myList.py~  
po  
README.md  
README.md~  
src  
tests  
  
./bin:  
Makefile.am  
sugar-backlight-helper  
sugar-backlight-setup  
sugar-control-panel  
sugar-erase-bundle  
sugar.in  
sugar-install-bundle  
sugar-launch  
sugar-serial-number-helper  
  
.  
.  
.  
  
./tests/extensions/webservice/mock/icons:  
mock.svg  
  
./tests/extensions/webservice/mock/mock:  
__init__.py  
mock.py  
  
./tests/views:  
activitieslist.py  
gtk_main.py  
journal_detailstoolbox.py  
webaccount.py  
  