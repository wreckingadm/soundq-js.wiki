This is still preliminary, as I work through a design and what the priority features are.
* SOUNDQ owns everything
* The Audio object represents a single sound source we can act upon to play
** Maybe rename to Sound?
** TODO: List params
* The Queue object contains Audio objects
** TODO: List params
* The Channel object can have Audio and Queue objects assigned to it
** TODO: List params
* TODO: Other object types we need? (Preloader, Effect, Mix, Bus, etc.)