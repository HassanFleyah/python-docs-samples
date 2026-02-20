# Generative AI Samples on Google Cloud

Welcome to the Python samples folder for Generative AI on Vertex AI! In this directory, you can find Python code samples used in the [Google Cloud Generative AI documentation](https://cloud.google.com/ai/generative-ai?hl=en).

If you are looking for Colab notebooks, please visit this [link](https://github.com/GoogleCloudPlatform/generative-ai/tree/main).

## Getting Started

To run these samples, we recommend using [Cloud Shell](https://cloud.google.com/shell), a local development environment, or [Google Colab](https://colab.research.google.com/).

> **Note:** A Google Cloud Project is a pre-requisite for all samples.

### Security Best Practices
When testing these samples locally, never hardcode your credentials. We recommend using [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/provide-credentials-adc) or [Secret Manager](https://cloud.google.com/secret-manager) to manage sensitive information. Never commit service account keys or `.env` files to your repository.

### Feature Folders

Browse the folders below to find the Generative AI capabilities you're interested in.

<table>
  <tr>
    <td><strong>Python Samples Folder</strong></td>
    <td><strong>Google Cloud Product</strong></td>
    <td><strong>Short Description (Powered by Gemini 3)</strong></td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/context_caching">Context Caching</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/context-cache/context-cache-overview">Documentation</a></td>
    <td>Storing model context to reduce latency and token consumption for recurring prompts.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/controlled_generation">Controlled Generation</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/control-generated-output">Documentation</a></td>
    <td>Enforcing specific response formats (e.g., JSON) through schema definitions.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/count_token">Count Token</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/list-token">Documentation</a></td>
    <td>Calculating token usage in requests for quota and cost management.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/embeddings">Embeddings</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/embeddings">Documentation</a></td>
    <td>Converting text or images into vector representations for semantic search and clustering.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/extensions">Extensions</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/extensions/overview">Documentation</a></td>
    <td>Connecting models to external APIs to perform actions based on model outputs.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/function_calling">Function Calling</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/function-calling">Documentation</a></td>
    <td>Enabling models to generate structured arguments for predefined function signatures.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/grounding">Grounding</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/overview">Documentation</a></td>
    <td>Linking model outputs to specific data sources to improve factual consistency.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/image_generation">Image Generation</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/image/overview">Documentation</a></td>
    <td>Generating and modifying visual content from text prompts using Imagen models.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/model_garden">Model Garden</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/model-garden/explore-models">Documentation</a></td>
    <td>Centralized interface for discovering and deploying foundation models on Vertex AI.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/model_tuning">Model Tuning</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/models/tune-models">Documentation</a></td>
    <td>Procedures for supervised fine-tuning of models on domain-specific datasets.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/rag">RAG</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/rag-api">Documentation</a></td>
    <td>Workflows for retrieving external documents to provide context for generative responses.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/reasoning_engine">Reasoning Engine</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/reasoning-engine">Documentation</a></td>
    <td>Framework for building and deploying generative AI agents and reasoning workflows.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/safety">Safety</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/configure-safety-attributes">Documentation</a></td>
    <td>Configuring thresholds and filters for model output moderation.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/system_instructions">System Instructions</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/system-instructions?hl=en">Documentation</a></td>
    <td>Defining behavioral guidelines and high-level constraints for the model.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/text_generation">Text Generation</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/send-chat-prompts-gemini">Documentation</a></td>
    <td>Sending text-based prompts for chat, creative writing, and structured tasks.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/audio">Understand Audio</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/audio-understanding">Documentation</a></td>
    <td>Processing auditory data for transcription and multimodal analysis.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/GoogleCloudPlatform/python-docs-samples/tree/main/generative_ai/video">Understand Video</a></td>
    <td><a href="https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/video-understanding">Documentation</a></td>
    <td>Analyzing video files for summarization and event detection.</td>
  </tr>
</table>

## Contributing

Contributions welcome! See the [Contributing Guide](https://github.com/GoogleCloudPlatform/python-docs-samples/blob/main/CONTRIBUTING.md).

## Getting help

Please use the [issues page](https://github.com/GoogleCloudPlatform/python-docs-samples/issues) to provide suggestions, feedback or submit a bug report.

## Disclaimer

This repository itself is not an officially supported Google product. The code in this repository is for demonstrative purposes only.
