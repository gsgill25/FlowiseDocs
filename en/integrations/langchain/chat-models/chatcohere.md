---
description: Integrating Cohere with Flowise
---

# ChatCohere

<figure><img src="../../../.gitbook/assets/image (44).png" alt="" width="263"><figcaption><p>ChatCohere Node</p></figcaption></figure>

{% hint style="info" %}
This section is a work in progress. We appreciate any help you can provide in completing this section. Please check our [Contribution Guide](/broken/pages/G48tdmpQ3z4CTWEspqkA) to get started.
{% endhint %}
# Description
Cohere provides AI tools that help businesses understand and use language. Its technology:
- Provides a smarter search that understands the meaning of words.
- Generates human-like text for chatbots and summaries.
- Automatically sort large volumes of documents into categories.

Flowise is a visual, drag-and-drop builder. You can create flows by linking various components like document loaders, text splitters, LLM models, and memory modules.

To use Flowise with Cohere, you can integrate Cohere's models through specific Flowise nodes for Chat Models, Embeddings, and Retrievers.
# Prerequistes
## 1. A running instance of Flowise , either locally or on the cloud. You can follow the official Flowise documentation or tutorials for deployment.
## 2. A Cohere account and an API key, which you can manage in the Cohere dashboard.
# Add Cohere API Key to Flowise.
Flowise uses a central "Credentials" manager to store all your API keys in one place. This way, you only have to enter them once instead of typing them in for every new workflow.
## 1. In the Flowise dashboard, navigate to the **Credentials** section.
## 2. Click **Add New**.
## 3. Select **Cohere API** from the list of integrations.
## 4. Paste your API key in the field and give it a name (example: My Corehere Key)
## 5. Click **Save**.
# Build a Basic Cohere Flow
## 1. Access Flowise.
## 2.From the left pane, click **Chatflows**.
## 3. Click **Add New**.
## 4. Click the Plus **(+)** sign.
## 5. Expand **Chat Models**.
## 6. Select and drag **ChatCohere** to the Flowise canvas.
## 7. In the Chatcore pane, enter these credentials:
###   1.In the **Connect Credential** field enter the Cohere API key you created.
###   2.In the **Model Name** field, select **command-a-03-2025**.
###   3.Adjust the Temperature between 0.5 to 0.7.
# Connect a Chain
## 1. From the left pane, search for and expand **Chains**.
## 2. Search for and select and drag the **LLM Chain** onto the Flowise canvas.
## 3. Connect the Cohere node to the Language Model input of the LLM Chain.
## 4. From the left pane, search for and expand **Prompts**.
## 5. Select and drag the **Prompt Template** to the Flowise canvas.
## 6. Connect the "Prompt Template" to the **Prompt** input of the LLM Chain.
## 7. In the Prompt template, enter this prompt: **You are a creative branding expert. Suggest 10 names for a company that makes nuts and bolts**. **Respond in a list**.
## 7. Click **Save**.
<figure><img src="../../../.gitbook/assets/Cohere/Cohere1.png" alt="Screenshot of a Cohere page."><figcaption><p>Cohere Model Page</p></figcaption></figure>

## Click the "Chat* icon to open the chat.
## In the field, type in **Give me the names of the companies**
## Press **Enter**.
## Confirm name of the 10 companies are displayed in the chat.
<figure><img src="../../../.gitbook/assets/Cohere/Complete.png" alt="Screenshot of a Cohere Complete page."><figcaption><p>Cohere Model Page</p></figcaption></figure>





