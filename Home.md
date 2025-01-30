# Hugging Face Upload Node for ComfyUI: A Simplified Approach

**A Note from the Author:**

Hey everyone! I created this node because, like many of you, I'm not a hardcore ComfyUI user. I'm more comfortable with traditional file management, and I found ComfyUI's output system a bit confusing at first. I've been using AI tools to help me navigate ComfyUI and create things that make it more accessible to people who think like me. This node is one of those creations! It's designed to make uploading your generated models to the Hugging Face Hub as straightforward as possible, even if you're not deeply familiar with all of ComfyUI's intricacies.

## Overview

This custom node for ComfyUI provides a user-friendly way to upload models (checkpoints or Diffusers models) directly to the Hugging Face Hub from your ComfyUI workflows. It's designed for those who prefer a more direct approach to handling files and might find ComfyUI's default output management a bit unconventional.

**Why This Node Might Be For You:**

*   You like to have more control over where your files are stored.
*   You're used to traditional file management and find ComfyUI's output system a bit indirect.
*   You want a simple, no-fuss way to get your models onto the Hugging Face Hub.
*   You're not necessarily a ComfyUI expert and appreciate tools that simplify the workflow.

## Features

*   **Direct Uploads:** Uploads models directly to the Hugging Face Hub without needing to manually dig through ComfyUI's output directory structure.
*   **Model Type Support:** Supports both checkpoint (`.ckpt`) and Diffusers model formats.
*   **Automatic Repo Creation:** Creates the repository on the Hugging Face Hub for you if it doesn't already exist.
*   **Optional Model Card:** Generates a basic model card to make your model more discoverable on the Hub, and it can even include a preview image if you connect an `IMAGE` tensor.
*   **ComfyUI Output Directory as Default:** If you don't specify a `model_path`, the node intelligently uses the ComfyUI output directory as the source, so it still integrates nicely with your existing workflows.
*   **Clear Error Handling:** Provides informative error messages in the ComfyUI console to help with troubleshooting.

## Installation

**(Important: This node requires a few extra Python libraries that you need to install manually.)**

1. **Clone the Repository:**
    *   Open your terminal or command prompt.
    *   Navigate to the `ComfyUI/custom_nodes` directory:
        ```bash
        cd ComfyUI/custom_nodes
        ```
    *   Clone this node's repository from GitHub:
        ```bash
        git clone <repository_url>  # Replace with the actual URL of the repository
        ```

2. **Install Python Dependencies:**
    *   **Locate ComfyUI's Python Environment:** ComfyUI uses its own isolated Python environment to avoid conflicts with other software on your system. You need to find where this environment is located:
        *   It's often found at `ComfyUI/venv` or `ComfyUI/python_embeded` (especially on Windows).
    *   **Activate the Environment:**  This step is crucial so that you install the packages in the right place. The commands differ slightly between operating systems:
        *   **Windows:**
            ```bash
            ComfyUI\venv\Scripts\activate
            # OR (if that doesn't work)
            ComfyUI\python_embeded\python.exe -m venv .venv 
            .\venv\Scripts\activate
            ```
        *   **macOS/Linux:**
            ```bash
            source ComfyUI/venv/bin/activate
            ```
    *   **Install the Libraries:** Use `pip` (the Python package installer) to install `huggingface_hub` and `Pillow`:
        ```bash
        pip install huggingface_hub Pillow
        ```

3. **Restart ComfyUI:**  Restart your ComfyUI instance to ensure it loads the new custom node and the dependencies you just installed.

## Usage

This node is designed to be as intuitive as possible:

1. **Add the Node:** In the ComfyUI interface, add the "Hugging Face Upload" node to your workflow. You'll find it categorized under "utils."

2. **Connect the Inputs:**
    *   **`hf_token`:** (Required) This is your Hugging Face Hub write access token. You can create one in your [Hugging Face profile settings](https://huggingface.co/settings/tokens). This token allows the node to upload files to your account.
    *   **`repo_id`:** (Required) The identifier of your Hugging Face repository. It usually looks like `your_username/your_repo_name`. If the repository doesn't exist, the node will create it for you.
    *   **`model_path`:** (Optional) The full path to the model file or directory you want to upload. **Here's the handy part:** If you leave this blank, the node will automatically use the ComfyUI output directory as the source. So, if you're saving your models using ComfyUI's `Save Image` node, you don't have to specify a path here.
    *   **`path_in_repo`:** (Optional) If you want to organize things within your Hugging Face repository, you can specify a path here. For example, you could put your model in a folder called "models" within your repo.
    *   **`model_type`:** Choose whether you're uploading a `ckpt` (checkpoint) or a `diffusers` model.
    *   **`commit_message`:** A short description of what you're uploading. This is good practice for keeping track of changes.
    *   **`create_model_card`:** If you check this box, the node will automatically create a basic model card for your model on the Hugging Face Hub.
    *   **`images`:** (Optional but cool!) If you connect an `IMAGE` tensor to this input (for example, from a `Preview Image` node in ComfyUI), the node will use that image as a preview in the model card, making it more visually appealing.

3. **Run Your Workflow:** Execute your ComfyUI workflow as usual. When the "Hugging Face Upload" node runs, it will upload your model to the Hugging Face Hub, using the settings you provided.

## Troubleshooting

*   **"ModuleNotFoundError" Errors:** If you see errors like `ModuleNotFoundError: No module named 'huggingface_hub'`, it means you likely haven't installed the dependencies in the correct Python environment. Double-check the installation steps, especially the environment activation part.
*   **Authentication Errors:** If the node can't upload to the Hub, make sure your Hugging Face token is correct and that it has write access to the repository you specified.
*   **Other Errors:** Check the ComfyUI console for any error messages printed by the node. These messages often provide clues about what went wrong.

## Notes

*   **Large Files:** Uploading very large model files can take a while. Unfortunately, there's no progress bar in the ComfyUI interface to show the upload progress, so you'll need to be patient.
*   **ComfyUI Output Directory:** While this node provides a more direct way to upload files, it's still a good idea to understand how ComfyUI's output directory works. It's where your generated images and other outputs are stored by default.
