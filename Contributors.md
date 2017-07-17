# Contributors & History

In December 2013, prior to Soufflé, preliminary work on Datalog translation for static program analysis commenced at Oracle Labs/Brisbane. A source-to-source translator from Datalog to SQL was developed. This pilot project was lead and developed at Oracle Labs by the visiting professor from the University of Sydney [Bernhard Scholz](http://www.it.usyd.edu.au/~scholz) and Oracle Labs research assistant Kostyantyn Voroboyov. Till Westmann (a software architect in the Oracle Labs at that time) provide valuable input on data-base related issues that were relevant for the source-to-source translator. The findings of the source-to-source translator were published in:

 * `Bernhard Scholz, Kostyantyn Vorobyov, Padmanabhan Krishnan, Till Westmann: A Datalog Source-to-Source Translator for Static Program Analysis: An Experience Report. ASWEC 2015: 28-37`

In 2014, after the successful pilot, Soufflé was formally commenced as an Oracle Labs project. Bernhard Scholz was the project lead with assistance from Oracle Labs research interns Paul Subotic, Herbert Jordan, and  visiting student Raihaan Amod. 

Other Oracle Labs employees who contributed to the project include:
 * [Alex Jordan](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2133)  developed an object-oriented interface for C++ programs
 * [Nicholas Allen](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:199) refactored the front-end of the Soufflé compiler in late 2015. 

Feedback was received from:
* Oracle Labs research assistants [Behnaz Hassanshahi](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2193), [Stepan Sindelar](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2231)
* Oracle Labs employees [Francois Gauthier](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:2080), [Paddy Krishnan](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:986), [Raghavendra K. R.](https://labs.oracle.com/pls/apex/f?p=labs:bio:0:1919), and [Yi Lu](https://labs.oracle.com/pls/apex/f?p=labs%3Abio%3A0%3A1625).

The project highlights the international nature of the collaboration with the research assistants and students coming to Oracle Labs, Brisbane from all over the world: Kostyantyn Vorobyov from Bond University, Australia, Paul Subotic from UCL, UK, Herbert Jordan was from University of Innsbruck, Austria, Raihaan Amod from The University of Queensland, Australia, Behnaz Hassanshahi from NUS, Singapore and Stepan Sindelar from The Charles University in the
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
 * `Herbert Jordan, Bernhard Scholz, Pavle Subotic: Soufflé: On Synthesis of Program Analyzers. CAV (2) 2016: 422-430`