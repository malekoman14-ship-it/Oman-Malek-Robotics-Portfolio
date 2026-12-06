# Module 12 · Robot Manipulation and Grasping

**Oman Malek**

## Lab 12 · Natural-language control of PiDog

I tested local Llama models through Ollama and the cloud-based OpenAI GPT-4o mini model. The voice demo separated a spoken reply from an `ACTIONS:` line and passed recognized action names to PiDog functions. The tests recorded standing, tail wagging, and push-ups. I adjusted the parser to handle action lines formatted with asterisks.

[Read the Lab 11 and 12 report](Lab_11_and_12_Report.docx)

## Connection to manipulation

The lab explored how a natural-language request becomes a supported physical action. A future manipulation exercise could apply the same pattern to a gripper with predefined open and close commands, then use feedback to verify whether the intended action succeeded. The lab's physical tests used PiDog body movements.
