# Contributors & History

Prior to Soufflé, preliminary work on Datalog translation for static program analysis commenced at Oracle Labs/Brisbane in December 2013. A source-to-source translator from Datalog to SQL was developed. This pilot project was lead and developed by [Bernhard Scholz](http://www.it.usyd.edu.au/~scholz) who was at Oracle Labs/Brisbane as a visiting professor from The University of Sydney with research assistant Kostyantyn Voroboyov. For the source-to-source translator valuable input was given by Till Westmann (a software architect in the Oracle Labs at that time). The findings of the source-to-source translator were published in:

 * `Bernhard Scholz, Kostyantyn Vorobyov, Padmanabhan Krishnan, Till Westmann: A Datalog Source-to-Source Translator for Static Program Analysis: An Experience Report. ASWEC 2015: 28-37`

After completion of the pilot project, project Soufflé formally commenced at Oracle Labs/Brisbane in 2014. Bernhard Scholz was the project lead in his role as visiting professor at Oracle Labs/Brisbane. Other team members were  research interns Paul Subotic, Herbert Jordan, and  visiting student Raihaan Amod. 

Support was received from others at Oracle Labs: [Alex Jordan](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2133)  developed an object-oriented interface for C++ programs and [Nicholas Allen](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:199) refactored the front-end of the Soufflé compiler in late 2015. Numerous inputs was received from the users of Soufflé in Oracle Labs/Brisbane including then research interns [Behnaz Hassanshahi](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2193), [Stepan Sindelar](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2231), and [Francois Gauthier](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2080), [Paddy Krishnan](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:986), [Raghavendra K. R.](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:1919), and [Yi Lu](https://labs.oracle.com/pls/apex/f?p=labs%3Abio%3A0%3A1625).

The project highlights the international nature of the collaboration with the research assistants and students coming to Oracle Labs/Brisbane from all over the world: Kostyantyn Vorobyov from Bond University, Australia, Paul Subotic from UCL, UK, Herbert Jordan was from University of Innsbruck, Austria, Raihaan Amod from The University of Queensland, Australia, Behnaz Hassanshahi from NUS, Singapore and Stepan Sindelar from The Charles University in the
 Czech Republic.


The current contributors with their code contributions are listed below:
 * **Bernhard Scholz**: project lead, design and implementation
 * **Herbert Jordan**: high-performance parallel data-structures, language extensions including records and components, static type system, major refactoring of the system
 * **Paul Subotic**: index selection for relations
 * **Raihaan Amod**: profiler 
 * **Alex Jordan**: support designing/implementing the object-oriented C++ interface for Soufflé
 * **Nicholas Allen**: refactoring of the front-end

## Publications
 * `Bernhard Scholz, Herbert Jordan, Pavle Subotic, Till Westmann: On fast large-scale program analysis in Datalog. CC 2016: 196-206`