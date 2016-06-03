##PlinyPad Documentation (05/16/2016 - )

**Background of Pliny (What is Pliny/What does it do)**

**Significance (Why is Pliny important)**

**Methods (What about Pliny is essential for a dev to develop on top of Pliny)**

**What is PlinyPad**

    1. Developer's Perspective

        - Problem statement
            Pliny needs to reach as many developers and general users as possible In order to test functionalities, improve algorithms for program synthesis, produce impact and attract developers to contribute
        - Solution
            Develop plugins for popular IDEs
            To prompt the IDE plugins, make a web user interface as a trial version (partial feature or limited accesses in terms of languages or frequency of accessing?)
        - Features 
            - Supports Java code search
            - Show off the unique features Pliny has, which solve some pain of developers
            - Definition may need to be more SMART
            - For sample web UI (due in 3 weeks)
            
        - Requirements and specifications
            - Frontend
                - Has a code input area, supports Java syntax highlighting
                - Has a “Search” button,
            - Backend
                - Connects to TA4 services
            - For interactive searching, we need to pass user input from TA4 to TA2?

        - Minimal Viable Product (MVP) & Timeline
            - June 15th
                - End-to-End connectivity 
                - A frontend that can search for code completion
                - System Design for next iteration
            - End of June
                - something basic
            - Mid July
                - Robust end-to-end system (talking about Pliny, not PlinyPad)
                - Some front end capabilities -- a simple search/synthesis interface (without filtering of search results) and an IDE plugin for what Vijay has done.
            - By the end of summer 
    
    1. User's Perspective on the Issue that Pliny Wants to Solve

        - Problem statement
            Often when programming a function or a system, the developer (experienced or beginner) has a general idea of what he/she wants to do but need to figure out the exact code to implement the function or the system. This implementation process is time-taking and error-prone. Additionally, often many algorithms have been implemented in many ways, in many programming languages, and been verified. 
        - Solution
            Develop plugins for popular IDEs
            To prompt the IDE plugins, make a web user interface as a trial version (partial feature or limited accesses in terms of languages or frequency of accessing?)
        - Features 
            - Supports Java code search
            - Show off the unique features Pliny has, which solve some pain of developers
            - Definition may need to be more SMART
            - For sample web UI (due in 3 weeks)
            
        - Requirements and specifications

**Future Extension [Or should be included in MVP??]**
    - Most challenging: Interactive feature where a user can help iteratively refine the search by choosing the most similar/relevant search results
    - Support languages other than Java
    - Nice-to-have: highly valued by users, standard techniques, not specific/core to Pliny
        - 3rd-party OAuth
        - Lasting repo that stores personal programs
        - Backend: Pending

Problems & Questions

Personal summary
Goal: Make a user interface for Pliny, for Java by the end of summer, that will show off how unique and powerful Pliny is and solve some pain of developers such that they will want to use Pliny plugin & even develop for Pliny → Need to be more SMART
The difference b/w Pliny & Eclipse autocompletion
Code snippets that can compile & pass test cases ← gotta take in user test cases to prove that the code is what the user wants
What I learned from PL ppl & Matt
The problem Pliny is solving? Ask for grant proposal from Pliny project
Pliny
Architecture
features of TA4  layer & features that can be grouped into different use cases and affect design of UI
Extensibility
PPAD
Architecture (need to confirm with Matt)
Features and visuals → better be consistent with those IDE plugin. But I decide the features & visuals 
Sample e2e web connection from Yanxin
Sample IDE connection from Vijay, need to follow up
Questions posted by ppl (who do I report to - weekly report tot Swarat, who I directly work with - some PL ppl not determined yet, how long do I work - don’t know)
Suggestions from ppl
Plugin using web IDEs’ AP would be easier (Vijay), actually more difficult ‘cos the code base is complex and large (Tiago)
Whether to ask TA4 ppl to write RESTful service → what exactly is RESTful service
Ppl mentioned Dr. Java a lot , find out what is Dr. Java like
Problems/my questions
The most I care:
Who do I work with daily
Who can I consult and how much can I say about Pliny: 
In Pliny: Yanxin seems pretty good at production (GrammaTech), Tiago & Vijay are academic, Jisheng is very good at tech details
External: 
Scott for web design
Michael Byrne
Business Marketing: for prompting Pliny through UI
Doc on Google docs ok?
Timeline & Todos (Before the next release (Internal release? To prove the concept of e2e functionality?) → June 3rd Friday guessed from people’s words, need S’s confirmation)
SLB doc may need negotiation
Jun 3rd Release/Demo?: UI supports entering incomplete code to search for code completion
What kind of transformation/normalization should user input take before processable by PDB? Where should the preprocessing happen? Constraints & challenges & corner cases?
What info should be in the Result? Should have a description of what the user is trying to do/explanation of the code 
Have predetermined demo use case (Demo plan) → preloaded searches (e.g. binary search)
How is this better than Google? First, test-case verification
Why is Yanxin’s Web UI not good enough for Demo? Probably just want a separate person on this project
What’s relation b/w Yanxin’s UI & Matt’s?


My own log
My thoughts: 
the interaction of sending available options to users, and users choose the right move and change the next set of selection is super similar to the game I was supposed to design in 505 <— by the end of summer
Search code by user-provided test cases?
Need to find out the history & past of Pliny, what's been done what's failed, how long it’s been
