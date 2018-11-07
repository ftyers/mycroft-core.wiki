WARNING - Language "cnh-mm" not recognized! Please make sure your language is one of the following: en, es, pt, it, fr, sv, de. 

grep -nHr 'Please make sure your' .

Edit the parse.py file in /mycroft-core/mycroft/util directory to include your language, e.g., search for 'de' and copy and replace with your language code. 

Since the extractnumber_de function was imported from a library, make sure you create format_xx.py and parse_xx.py files for your new language (I cp'ed the en files to newly made new language files for the time being). Make sure you globally replace en_ with xx_ in parse_xx.py file! 


Add this line to the parse.py file:
from mycroft.util.lang.parse_xx import *

Copy en-us vocab from /opt/mycroft/skills/mycroft-weather.mycroftai/vocab/ into a new language directory. 

Will file a bug, because VM will not import multi_key_dict

Turns out I hadn't forked my over version of the skills repo. YOU NEED TO DO THIS OR THINGS WILL BREAK. 
TODO: add more later