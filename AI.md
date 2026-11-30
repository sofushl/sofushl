# AI tool usage

This was written by hand.

## Tools

### Platforms

- OpenCode with NTNU hosting
- Claude code and web
- Cursor agent
- ChatGPT web
- Duck AI

### Models

Usually latest versions, but as of writing I am using: (depending on context, project and tool)

- GLM-5.3 NVFP4
- Claude Sonnet 5.5
- Claude Haiku 5.5
- Claude Opus 5.5
- Grok 4.6
- Grok 4.7
- GPT-Live-1.1 Quip
- GPT-6.2

The above list contains the models I consciously use on a somewhat regular basis at the time of writing, ranked somewhat by usage amount.
The models I use at any exact moment mostly depend on what the platforms mentioned above provide at said given moment.


## Documentation
The presence of documentation always depends on the project, minor projects may have worse documentation. However, I'm starting to base my documentation on the 0RWX framework for describing AI usage. [See 0rwx.com](https://0rwx.com/)

In my opinion this framework is missing nuance, so I will choose the label I seem most fitting on a per project basis and provide additional details in the comment next to said label.

> [!NOTE]
> | [![AI:0](https://raw.githubusercontent.com/jdonszelmann/0rwx.com/refs/heads/main/static/50x50/AI-0-50x50.png)](http://0rwx.com) | AI:0 If AI is used at all, then it NEVER generates code, and is provided minimal if any project context. I consider this level the "AI does not touch the project"-level. Meaning anything from AI assisted search and tutoring to no AI use at all. |
> | ----------------------- | ------------------------------------------------------------------------------------------------ |

> [!IMPORTANT]
> | [![AI:R](https://raw.githubusercontent.com/jdonszelmann/0rwx.com/refs/heads/main/static/50x50/AI-R-50x50.png)](http://0rwx.com) | AI:R AI has full access to reading the repository, and is frequently used for review, pointers, maybe even carefully evaluated code snippets or boilerplate. This means code is worked through more efficiently, but at this level it is important to not grow too dependent on the AI review. |
> | ----------------------- | ------------------------------------------------------------------------------------------------ |


> [!WARNING]
> | [![AI:W](https://raw.githubusercontent.com/NamtaoProductions/0rwx.com/refs/heads/main/static/50x50/AI-W-50x50.png)](http://0rwx.com) | AI:W AI can do anything really, but every single line still goes through a human. This means the projects is partially coded by an AI or otherwise assisted directly by AI, however everything that gets pushed is still thoroughly tested and understood by the human.   |
> | ----------------------- | ------------------------------------------------------------------------------------------------ |

> [!CAUTION]
> | [![AI:X](https://raw.githubusercontent.com/NamtaoProductions/0rwx.com/refs/heads/main/static/50x50/AI-X-50x50.png)](http://0rwx.com) | AI:X AI does everything, and not all if any code is read or reviewed. This usually means vibe coding, but most agentic workflows also fall into this category. |
> | ----------------------- | ------------------------------------------------------------------------------------------------ |

I like this framework, because it clearly states at a glance how AI is used, while quickly explaining the specifics. In contrast to co-authored commits, which do not really provide any tangible information.

### Mentality/Goal
As a student I want to learn most efficiently, and I believe rampant AI use will halt my functionality as a human. 
Therefore I try to do AI:0 projects, and increase my amount of AI:0 work.

At the same time being efficient means taking shortcuts when necessary, therefore much of my work is AI:R.
For the same reason, I use AI:W coding when I consider my proficiency is high enough that future learning will not be impaired by the increase of AI use.

However I still often do AI:X coding, for inspiration or quick setups when I have deadlines. This is usually followed up with a more AI:W or AI:R workflows to fix, reimplement, update or learn from the AI:X coded project.

Some projects demand AI:X coding, in such cases it is often very obvious. Whether it is a good idea or not, is not my decision in such cases.

On the other hand, some projects demand no AI written commits, meaning anything too far beyond AI:R code will never be merged.
