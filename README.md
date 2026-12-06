<p align="center">
  <img src="labs/lab-memes/how-bad-can-it-be.jpg" width="400" />
</p>

## CS440LX: effectively using LLMs for low-level systems

More detailed overview slides:
 - [440lx-intro.pdf](./440lx-intro.pdf).

This is an exploratory lab class (variable units: 1-3).  
 - Meet MW 5:30-?.
 - Grading would be based on the the labs (10-18 labs depending 
   on how structure goes) with a mid-term and a final project.  
 - Some number of labs will be student led.  
 - Better food. Better hardware.   No staff b/c we are that.

Demographic:
 - All the staff OGs in one room before everyone graduation-scatters
   (including Akshay!).
 - Plus some crazy new entrants (Jack, Tianle).

Mission:
 1. Use/develop methods that make LLMs produce non-bullshit
    results for low-level hardware;
 2. Do as many astonishing things with (1) as possible.

The question:
 1. IF: you have top tier builders that are obsessed with LLMs.
 2. THEN: how crazy can your results be?

Session context:
  1. We've all been using LLMs 20-60 hours a week on
     our own time for this type of work.
  2. The class is a social machine to synthesize this ad hoc
     knowledge into something durable and legible.
  3. Selfish goal I have a lot of stuff buried in 1000s of turns,
     this is a forcing function to pull them out into something external

Hoped-for results:
  1. Figure out cool bare-metal stuff, spin it into 240lx labs for
     this spring.
  2. Figure out cool LLM stuff, spin out into labs for a LLM bare-metal
     class autumn.
  3. Publish a few papers.
  4. Do some massive WTF hacks.    Repeat until no tokens.
  5. Deep understanding of epistimology as programs:
    - a meta-understanding that can autonomously, meta-circularly 
      build stuff you don't understand;
    - in a way that doesn't give up.
    - in a way that doesn't break.
    - Puzzle: how can you think so clearly that your thoughts can 
      build new thoughts, that can build new ones, that...

Ideally:
 - Everyone does crazy stuff.
 - The water flows downhill and smashes what it smashes.
 - This class is a forcing function to make legible.

### General themes

  1. The art of closing the loop in hardware systems.  Heuristic:
     The more you validate LLMs the smarter they get.  So we would build
     our own oscilloscopes to get very lightweight, nanosecond resolution
     insight into digital protocols and device drivers.  Build our
     own low-level OS kernel dynamic analysis tools to (for example)
     detect when their concurrent code gives incoherent results or use
     equivalence hashing to detect when the side-effects of a simple
     routine A() differ from an allegedly equivalent LLM version B().
     Various other hacks.
  2. Getting humans out of the loop.  Using SWD / JTAG to control machines
     without human intervention so we can use LLMs to boot up many new
     boards (I have 30+ in a box at home all ready to go).
  3. Using LLMs to do crazy hacks outside our expertise yet validate
     that the results are solid. For example mapping rooms with reverse
     engineered WiFi drivers, using lasers to read voice off windows.
     Stuff that is startling.
  4. Building out our own infrastructure so these systems are not
     black boxes (more below).


### Tentative schedule by week

The following is the tentative schedule that was in the course proposal.
I don't expect that what we do in the end looks anything like this layout.

  - Week 1: Closed-loop over-clocking.  We'll use LLMs to do over-clocking
    much higher than a human can do --- it turns out if you take an odd
    irregular walk up different clock rates you can hit rates beyond
    the maximum you can get with naive human methods.  We would use a
    trick from 140e --- single-step equivalence hashing --- to detect
    if even a single bit differs in a single register.

    This is a cute, easy to understand application that will make sure
    their infrastructure is setup --- the models, API keys, programatic
    USB etc.
  - Week 2: Re-purpose custom logic analyzer code we built in 340lx to
    do nanosecond accurate timing analysis and using this to build
    as many digital protocols as possible, validating they work using
    loop back.  
  - Week 3: Use-debugging hardware to do deep checking of concurrency.
    This uses tricks we've built in 140e that can systematically switch
    threads on an instruction by instruction basis.  Part of this lab
    will be building out their own model swarm code to automatically find
    and extract 10s (100s?)  of concurrency algorithms and shoving them
    through our system, looking for errors.  I think there is some 
    publishable work here.
  - Week 4: Use the LLMs to abuse digital pins as analog to digital
    converters by operating in the meta-stability realm and exploiting
    parasitic capacitance.   This shows how to use LLMs to discover
    new phenoma at scale.  One use we hope to do: use these to detect
    counterfeit hardware in-situ by detecting timing, capacitance and
    inductive differences compared to authentic hardware.
  - Week 5:  Midterm projects.
  - Week 6: develop our own "CLI" interface for API agents.  Build out
    the tooling for audit swarms, ingestion swarms, making API only models
    tool using, councils, voting, context management.   Doing this on
    your own leads to many ah-ha moments.  I also expect that we
    have more insight into our domain than commercial companies so perhaps
    we can do something novel.
  - Week 7: automatically constructing datasheets for undocumented hardware.
    This is a multi-week march.
  - Week 8: doing multiple SBC boards.  It's very painful to boot up a
    new board.  We would extend the system they build in week 6,7 to do
    the same for new boards, not just single devices. I've used this
    for 4 new boards.  Having them build their own JTAG and SWD should
    make it possible to do this at scale.
  - Student labs will be mixed in the different weeks depending on what
    we find.  
  - Final projects.

There will be a ton of stuff what comes out was we go through the quarter,
so I expect many other avenues.  


<p align="center">
  <img src="labs/lab-memes/thinking-too-hard-or-nah.jpg" width="400" />
</p>
