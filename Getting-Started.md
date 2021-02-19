
## Introduction

Hello! Below is my attempt to condense what a new contributor might need to know about CheriBSD, standing up applications on CheriBSD, and to some extent the broader CHERI (Capability Hardware Enhanced RISC Instructions) project, and its community into something reasonably digestible. It is based on my own experience, far from exhaustive, and at the rate things are moving, likely to be out of date before the metaphorical ink is dry.  If you are interested in the hardware aspect, please get in touch with the team.

Still, I hope it will help you understand a bit more about how the project operates and help you get oriented and comfortably settled into the team. We would like to have an expanded, diverse, and welcoming contributor community. One of the greatest strengths of this project is its people. This has been the most supportive and approachable OSS (Open Source Software) community I have ever worked with, and I hope your experience will mirror mine. 

If you remember nothing else from this post: the researchers are very friendly and when in doubt reach out on [slack](https://cheri-cpu.slack.com/signup), the [mailing list](https://lists.cam.ac.uk/mailman/listinfo/cl-cheri-discuss), or [github](https://github.com/CTSRD-CHERI).  

## Assumptions About You

I assume that you’re already somewhat familiar with the CHERI project. If not, now might be a good time to at least skim through cheri-cpu.org. (For the enthusiastic reader, there are links to additional content later.)

I assume you are reasonably technical, interested in security, software, and/or computer architecture. I assume you largely know how to program and are at least familiar with the C language and pointers. Perhaps you are a motivated student in an undergraduate computer science program, or a software engineer looking for an interesting OSS project or considering work with the upcoming Arm Morello Board , or a graduate student looking for an interesting and novel research substrate.

If you feel you are not quite at that level, it is certainly still possible for you to contribute.  Despite its decade of history, CHERI remains a young project and so has room for everything from documentation through small prototypes of novel system features through porting applications or even entire operating systems.  Please do not look down on or underestimate the value of noncode contributions. Tests and documentation are always in need of more attention and are often more valuable than new feature contributions over a project lifetime. Tutorials would also be extremely helpful at this juncture. 

## Acknowledgements
I would like to thank the CHERI team for their patience and support.  In particular, Dr. Robert Watson & Dr. Alex Richardson deserve extra thanks. Dr. Wes Filardo deserves a medal.  

### Origin Note
The first version of this appeared [on Allison Naaktgeboren's page](https://www.allisonnaaktgeboren.com/planting-your-cheri-tree-advice-for-getting-started-with-cheri-cheribsd/). Blogs do not make good long term homes for documentation, however it was a start ;). 