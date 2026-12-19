---
title: "Lesson 2: How does open science hardware work?"
teaching: 20
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions 

- Who is making open science hardware and for whom?
- What is shared in open science hardware?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain why different open science hardware projects need different documentation.
- Identify the main elements of an open science hardware project and use them to assess whether a design is reusable.

::::::::::::::::::::::::::::::::::::::::::::::::

## Multiple ways of producing open science hardware

Open science hardware is created through a variety of pathways, reflecting the wide range of people and institutions engaged in science. As a result, documentation can be found in multiple, and often non-academic, publication venues. 

Some designs emerge from DIY (do-it-yourself) or maker communities, where individuals use accessible digital fabrication tools, such as 3D printers or microcontrollers, to develop adaptable solutions. Other hardware originates in academic and research institutions, often in response to specific scientific needs. In these cases, researchers may document and share their work through scholarly publications or institutional repositories. 

There are also collaborative efforts, such as hackathons or international gatherings like GOSH (Gathering for Open Science Hardware), where interdisciplinary teams co-develop tools with input from scientists, engineers, educators, and community members. These communities often run their own forums, where documentation can be found either in repositories or websites/wikis.

Finally, some commercial initiatives have adopted open hardware principles, releasing product designs under open licenses to encourage community engagement and innovation. In these cases, a company website is probably the best source of information on that specific open hardware design.

:::::: challenge 

## Challenge 1: Meeting people where they are

Imagine a researcher at your institution has developed a custom sensor and wants to make it openly available. Based on what you’ve learned about the diversity of OSH practices, list two questions you would ask to better assess their choice.

::::: solution 


## Some possible answers
- Where do you plan to share the documentation? (A lab website, a repository, a wiki, and a journal article each reach different users, so the venue shapes how complete the documentation must be.)
- Who is the intended audience or user community for your sensor? (The audience decides how much background the instructions must assume.)
- What kind of documentation have you prepared? (This shows the gap between what exists and what someone needs to rebuild the sensor.)
- Are you collaborating with any community or platform that supports open science hardware? (Communities often have their own documentation norms and can help close gaps.)
- Have you chosen a license that allows others to freely reuse and adapt your design? (Without an open license, others cannot legally reuse the design, however complete it is.)
- Are you considering publishing your work in a formal or informal venue? (Formal venues expect a written account. Informal ones may only hold files, so the documentation must stand on its own.)
- Are you aiming to make the sensor easy to reproduce using accessible tools? (This decides whether the bill of materials and assembly steps must avoid specialized equipment.)
- Would users need specialized equipment or knowledge to build or use the sensor? (If so, the documentation needs to say what is required and where to get it.)

::::::
:::::: 

:::::: challenge

## Check your understanding: Who documents what?

Match each project origin to the place where you would most likely find its documentation.

1. A design from a maker community that uses 3D printers
2. A design from an academic lab
3. A tool built at a hackathon or a GOSH gathering
4. A design released by a company under an open license

A. A publication or an institutional repository
B. The company's website
C. A community forum, repository, or wiki
D. A project page or repository from the maker community

::::: solution

1 is D, 2 is A, 3 is C, 4 is B. The answers follow the descriptions above. Projects from different origins keep their documentation in different places, which is why a librarian has to ask where a project came from before looking for its files.

:::::

::::::

## From idea to prototypes and more

Open science hardware projects, like other research tools, typically begin with a clear problem or need identified by the researcher or developer. This need is gradually translated into desired features: the specific functions or capabilities the hardware should offer. 

With access to affordable rapid prototyping tools such as Arduino boards, laser cutters, or 3D printers, researchers can now create and test multiple hardware concepts quickly. These early iterations are used to explore technical possibilities and gather feedback from potential users.

For librarians supporting researchers, it’s helpful to recognize that open hardware development is often iterative. A researcher may begin with a simple prototype, functional but rough, that allows them to experiment with certain features. Through multiple cycles of testing and improvement, a more stable version may emerge. 

At this stage, the design may be called a demonstrator: it works and meets the intended need, but may still require manual adjustments, lacks full documentation, or depends on custom parts. Only after thorough refinement, testing, and documentation does the hardware reach the stage of a product: something that others can reliably build or even manufacture.


:::: callout

While most OSH documentation begins once the design reaches the demonstrator stage, open science advocates encourage sharing from the very beginning, even during the problem-definition phase. 

::::

Documenting decisions, trade-offs, and failed experiments can benefit others in the community and support a culture of transparency and learning. Librarians can help by encouraging researchers to share early and by helping them organize and preserve that documentation, which makes hardware development more collaborative, discoverable, and reproducible.

## After the first prototype: life cycle, quality, and safety

The path from prototype to product does not end the work. Someone has to maintain the hardware, repair it, and eventually dispose of it. Open designs can make this easier. The Turing Way chapter on [open source hardware](https://book.the-turing-way.org/reproducible-research/open/open-hardware) notes that users with the full design information can repair and maintain devices locally, which can extend their lifespan and reduce waste. The user-guide chapter of Colomb's [Hardware documentation Guide](https://open-make.github.io/Hardware-template-guide/) lists what documentation for users can cover: safety information, calibration, troubleshooting, maintenance schedules and component lifespan, repair, and disposal.

Quality is a matter of whether the hardware works, and keeps working, for someone other than its author. A device that works in one lab may behave differently in another, or after a year of use. Documentation helps. Colomb's guide suggests testing and calibration instructions, a changelog that records what changed between versions, and notes on design choices, including what did not work. Release notes can also carry test results, which gives readers more confidence in a change. When helping a researcher choose a design, a librarian can ask: Is there a test or calibration procedure? Is there a version history? Who maintains the project?

Safety needs particular care. The Turing Way chapter points out that makers are not always trained engineers and may not tell dangerous steps from safe ones, so documentation should say what is hazardous. Colomb's guide has safety information for both building and using hardware. Librarians are not safety reviewers. Before anyone builds or uses an unfamiliar design, the researcher should check with their lab or institutional safety office.

## What is shared in open science hardware?

In open science, sharing hardware involves more than publishing a paper or uploading a schematic. Librarians can guide researchers toward documentation that lets other people reproduce the hardware.

To be open and reusable, a design must include a full set of materials. The core “source” in open hardware typically consists of what we call design files that describe how the hardware is built. 

Depending on the nature of the hardware, the design files can include circuit diagrams, CAD (computer-aided design) models, layout plans, files for 3D-printing or more. If the project includes programmable elements, source code or firmware should also be shared. 

Open hardware should include a detailed bill of materials (BOM), outlining every component needed, along with technical specifications and sources. Assembly instructions, often with visual aids or videos, guide users through construction and setup. Well-documented projects often include information on testing and calibration, helping users assess the tool’s performance. 

All these elements should be accompanied by clear and open licensing, so that others can legally reuse, adapt, and redistribute the work. 

:::: callout

A README file is a plain-text document that gives an overview of a project and guides users on how to use, build, or contribute to it. In open hardware, it typically includes the project’s purpose, key components, setup instructions, links to design files, and licensing information. It is often the first thing someone reads, so clarity and completeness matter.

::::

## Barriers in open hardware

While efforts to standardize how open science hardware is documented, discovered, and evaluated have grown over the past decade, significant challenges remain, and many of them are directly relevant to librarians supporting researchers. 

Since the OSH definition was first introduced, various initiatives have worked to align practices around openness. In reality, however, implementations across projects and organizations still vary widely. 

One challenge is that people interpret what “open” means in practice differently. It’s not unusual to encounter projects that are technically open-licensed but lack the necessary design files, build instructions, or supporting information to enable real reuse. 

For librarians, this is a concern: a license alone does not guarantee accessibility or usability. Without proper documentation, researchers may struggle to replicate or build upon existing work, limiting the collaborative and inclusive potential of open hardware.

:::: challenge 

## Challenge 2: Reusing existing designs

You’re working with a researcher who wants to reuse an open hardware design for a lab tool. They’ve found a promising project online. What questions would you ask to identify if the project is usable?

:::: solution 

## Possible answers
- Is the documentation complete and clear?
- Is the license open and does it allow reuse and modification?
- Has the hardware been tested or used by others?
- Are the materials and components easy to source?
- Is there community support or a place to ask questions?
- Is the design up to date?
- Is it adaptable to your lab’s specific needs or constraints?
- Was it developed in a reliable context (e.g., research lab, maker community, company)?

::::
::::


:::: keypoints 

- OSH is developed by a wide range of actors, from academic labs and companies to DIY communities and grassroots collaborations.
- Good documentation includes: design files, bill of materials (BOM), source code or firmware (if applicable), assembly instructions, testing/calibration data, and a clear open license.
- Librarians can support researchers by helping assess documentation completeness and encouraging early sharing, even before a design is finalized.
- Not all “open” projects are reusable: many lack the documentation needed for others to replicate or adapt them.
- Hardware has a life after the prototype: maintenance, repair, and disposal. Test procedures and a version history help others trust that a design works over time, and safety information needs particular care.
- Documentation says what can be rebuilt. The next lesson covers the other half of reuse: what the license allows people to do with it.


::::
