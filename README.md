# Tool Calling LLM Agent

- This model uses a simple agentic loop to repeated call tools to agument its context until it is ready to answer a user's prompt.
- It uses a CLIP tool to find images relevant to the prompt. It also uses a BLIP tool to caption images; the captions are added to the context.

## How to run
- Simply open the ipynb and run the notebook end to end.
- Use a Colab GPU runtime if encountering problems on local.

## Dataset
The images.zip file contains publicly available images from the web, which are used as the image database for the image retrieval tool.
