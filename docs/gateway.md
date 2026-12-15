# How the gateway works

The gateway is the center of a Modesty installation. Paired applications connect to it, and it holds the conversation history, the tools the agent can use, and any long running tasks the agent is working on.

When a message arrives, the gateway prepares the conversation and sends it to the Barbatos engine, which runs the language model locally. The engine returns the result to the gateway, and the gateway streams it back to the application.

Nothing in that path requires a third party service. The gateway, the engine, and the model all run on hardware the owner controls.
