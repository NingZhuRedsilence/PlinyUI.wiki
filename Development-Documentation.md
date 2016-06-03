##PlinyPad Documentation (05/16/2016 - )

**Background of Pliny (What is Pliny/What does it do)**
From one end, Pliny curates code from the internet (GitHub etc.), analyzes the correctness and features of the curated code, store them in a graph database such that the code are searchable by features. From the other end, a layer of analysis engine can generate queries based on statistical inference to search the code database. The search can be either to find principles of program synthesis to answer scientific questions or to find complete code to complete, verify or fix code snippets entered from interfaces facing end-users who build programs.

**Significance (Why is Pliny important)**
Higher level of purpose: advance understanding of program verification based on large amount of code that are on line. For end-users, Pliny interacts with end-users to iteratively refine query that gives the end-users complete code to fulfill the users' requirements of functionalities; finds errors/violations of correctness and provides probably fixes.

**Architecture (What about Pliny is essential for a dev to develop on top of Pliny)**
[See Google Slide] (https://docs.google.com/presentation/d/1UvjGLKmst-n9VR8ZV2S_y5kxp68HfQdffPIYWxiaeJE/edit?usp=sharing)

**PlinyPad**

    1. Developer's Perspective

        - Problem statement
            Pliny needs to reach as many developers and general users as possible, in order to test functionalities, improve algorithms for program synthesis, produce impact and attract developers to contribute to code base
        - Solution
            - Develop plugins for popular IDEs
            - To prompt the IDE plugins, build a light web user interface as a trial version (Trial meaning? Partial feature or limited accesses in terms of languages or frequency of accessing? No intentional restriction needed if we release a basic yet attractive enough version and can attract devs to develop more and more features)
        - Features 
            - Supports Java code search
            - Show off the unique features Pliny has, which solve some pain of developers (code completion, API prediction, )
            - Definition may need to be more SMART
            - For sample web UI (due in 3 weeks)
            
        - Requirements and specifications
            - Frontend (McVVM)
                - Can take in a code input
                - Can trigger a “Search” action in PDB by the user
                - Can highlight errors
                - Can display search result
                - Can sort search result
                - Can choose and copy one result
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
    
    2. User's Perspective on the Issue that Pliny Wants to Solve

        - Problem statement
            Often when programming a function or a system, the developer (experienced or beginner) has a general idea of what he/she wants to do but need to figure out the exact code to implement the function or the system. This implementation process is time-taking and error-prone. Additionally, often many algorithms have been implemented in many ways, in many programming languages, and been verified. 
        - Solution
            Have something that can tell the users what to do; to boost trust in the result, give explanation of why/how the result can execute what the users are trying to do. The result comes from search using information provided by the users (input: code pieces, keywords in programming languages, names of algorithms)
        - Features 
            - Supports Java code search
            - Show off the unique features Pliny has, which solve some pain of developers
            - Definition may need to be more SMART
            - For sample web UI (due in 3 weeks)
            
        - Requirements and specifications

**Future Extension [Or should be included in MVP??]**

    - Most challenging: Interactive feature where a user can help iteratively refine the search by choosing the most similar/relevant search results
    - Support languages other than Java
    - Optimization
        - Features of TA4 layer & features of the UI that can be grouped into different use cases and affect design of UI
        - Scalability
        - Extensibility in the context of open source project
    - Nice-to-have: highly valued by users, standard techniques, not specific/core to Pliny
        - 3rd-party OAuth
        - Lasting repo that stores personal programs
        - Backend: Pending
        - Features and visuals → better be consistent with those IDE plugin. But I can decide the features & visuals?

**Problems & Questions**

- Confirm requirements, especially for MVP; confirm timeline
- *What kind of transformation/normalization should user input take before being process-able by PDB? Where should the pre-processing happen? Constraints & challenges & corner cases?* 
The grant proposal mentioned that TA2 has normalizers that seem to connect to TA1. Should use them for normalizing user input too

- *What info in result are essential to users?* Code snippet; description of what the user is trying to do or an explanation of what the code does? Have predetermined demo use case (Demo plan) --> only possible for preloaded searches (e.g. binary search)?

- *How is this better than Google?* First, test-case verification

- *The difference b/w Pliny & Eclipse autocompletion?* Code snippets that can compile & pass test cases ← gotta take in user test cases to prove that the code is what the user wants

**Thoughts: **
- The interaction of sending available options to users, and users choose the right move and change the next set of selection is super similar to the game I was supposed to design in 505 <— by the end of summer
- Search code by user-provided test cases?
- Need to find out the history & past of Pliny, what's been done what's failed, how long it’s been
