# Tool Calling LLM Agent

- This model uses a simple agentic loop to repeatedly call tools to agument its context until it is ready to answer a user's prompt.
- It uses a CLIP tool to find images relevant to the prompt. It also uses a BLIP tool to caption images; the captions are added to the context.

## Dataset
The images.zip file contains publicly available images from the web, which are used as the image database for the image retrieval tool.


## How to run

### Option 1: Run Locally
Open the notebook:
    ```bash jupyter notebook Tool-Calling_LLM_Agent.ipynb
    ```
Then run all cells from top to bottom.
All required dependencies are installed within the notebook.

### Option 2: Run on Colab
1. Upload `Tool-Calling_LLM_Agent.ipynb` to Google Colab  
2. Upload `images.zip`  
3. Enable GPU runtime
4. Run all cells
