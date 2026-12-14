# Peer engagement

**Project:** [The Rise of AI Coding Agents](https://github.com/linzilan2010/cep146-ai-current-event-project) · CEP146

**Discussion:** [The Future of Software Development](https://github.com/linzilan2010/cep146-ai-current-event-project/discussions/24)

The group asks which skills developers will need when AI can write, debug and test software.

## Our response

[Wumaier Kutelike (@cedrickutluk) · December 14, 2026](https://github.com/linzilan2010/cep146-ai-current-event-project/discussions/24#discussioncomment-20404803)

> I think developers will still need to understand the basics and know how to choose good test cases. In your C example, if the last score was 93 instead of 92, both versions would print 87.00. We could easily miss the bug. With 92, the average should be 86.75, so we can see why integer division is a problem. As a programming student, I would try to predict the result first and then check the AI’s fix.

## What we checked

The [demo script](https://github.com/linzilan2010/cep146-ai-current-event-project/blob/main/presentation-materials/demo-script.md) describes a C program that averages four scores. The [original code](https://github.com/linzilan2010/cep146-ai-current-event-project/blob/main/code-demos/buggy-code.c) divides two integers. The [fix](https://github.com/linzilan2010/cep146-ai-current-event-project/blob/main/code-demos/fixed-code.c) converts the sum to a double before dividing.

| Four scores | Expected average | Original | Fixed |
| --- | ---: | ---: | ---: |
| 80, 85, 90, 92 | 86.75 | 86.00 | 86.75 |
| 80, 85, 90, 93 | 87.00 | 87.00 | 87.00 |

These are predicted results from the code. The second test alone would miss the bug. This connects to our presentation: explaining why a test works is one way to show independent understanding.

ChatGPT helped draft the example and the reply. Wumaier posted the response in the other group’s GitHub Discussion. [Project issue #23](https://github.com/cedrickutluk/CEP146-AI-Current-Event/issues/23).
