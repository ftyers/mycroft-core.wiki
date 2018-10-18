# Thoughts on mycroft's weather skill:

Code is here:

https://github.com/mycroftai/skill-weather/tree/3889e7aebe84bd3fe4da5ae51162f5ff15079c5a

Differences to how humans interact:

* It always returns a number of degrees for temperature... humans will just say "hot" or "nippy" or "cold"
* It gives all the information all of the time. If you ask a human, the exchange will go something like:

```
A: What's it like out?
B: Overcast
A: Is it hot?
B: Not really
```

Ideas bout how to make it more human:

* Give more variety ... e.g. instead of 3 possible sentence structures, come up with many
  * Maybe using a CFG ?
* Make it more conversational, 
  * Take context into account ... dialogue state
* Think about Gricean maxims:
  * https://en.wikipedia.org/wiki/Cooperative_principle
* Use subtitles ... perhaps OpenSubtitles 
* Becca's peev with Siri: No "feels like" temperature.
* Give option to have different styles, e.g. "conversational", "forecaster", "abbreviated".
* Possibly interesting articles:
  * http://www.justinecassell.com/publications/AAAI.Fall00.BickCass.PDF

**CFG:**

Inspired by Abstract/Concrete syntax in [GF](https://www.grammaticalframework.org/doc/tutorial/gf-tutorial.html)

```
WeatherP -> "it is" Temp "outside" "and" Condition | 
            "it is" Condition "outside" "and" Temp | 
            LocP TimeP "it is" Condition "and" Temp | 
            "it is" Condition LocP TimeP   | 
          ;
LocP -> "in" Place ; 

TimeP -> "right now" | 
         "tomorrow" 
        ;

Condition -> "overcast" ;

Place -> "Bloomington" | "Barcelona" | "Moscow" | "Gotland" ;

```

Swedish:

```

WeatherP -> "det är" Temp "och" Condition | 
            "det är" Condition "and" Temp | 
            LocP "är det" Condition "och" Temp TimeP | 
            "det är" Condition LocP TimeP   | 
          ;
LocP -> "i" Place-I | "på" Place-PÅ ; 

TimeP -> "akkurat nå" | 
         "imorgon" 
        ;

Condition -> "molnig" ;

Place-I -> "Bloomington" | "Barcelona" | "Moscow" ;
Place-PÅ ->  "Gotland" | ";
```

Note how that in Swedish (as in many other languages, locatives can be expressed differently depending on the place). Also in [Finnish](https://people.uta.fi/~km56049/finnish/inessive.html) (see example for Tampere). Issue on this at [mycroft-skills](https://github.com/MycroftAI/mycroft-skills/issues/624).

# Thoughts on feedback for grammaticality/idiomaticity:

How about having a user be able to say "Thanks, mycroft" or "Great job, mycroft" when mycroft generates something particularly idiomatic/useful. This could be used as kind of reinforcement feedback to adjust the weights of the grammar.

