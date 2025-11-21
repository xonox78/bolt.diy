# AI Agents in bolt.diy

This document tracks AI agent implementations, integrations, and agent-related development in the bolt.diy project.

## Overview

bolt.diy is an AI-powered full-stack web development platform that runs in the browser. While the current implementation primarily uses direct LLM API calls, this document serves as a central hub for tracking agent-related features and future developments.

## Current State

### LLM Integration Architecture

The project uses a modular provider system for integrating multiple AI models:

- **Provider Registry**: `app/lib/modules/llm/registry.ts`
- **Base Provider**: `app/lib/modules/llm/base-provider.ts`
- **Manager**: `app/lib/modules/llm/manager.ts`

### Supported LLM Providers

As of the latest update (March 2025), bolt.diy supports the following AI providers:

1. **OpenAI** (`app/lib/modules/llm/providers/openai.ts`)
2. **Anthropic** (`app/lib/modules/llm/providers/anthropic.ts`)
3. **Google Gemini** (`app/lib/modules/llm/providers/google.ts`)
4. **Ollama** (`app/lib/modules/llm/providers/ollama.ts`)
5. **OpenRouter** (`app/lib/modules/llm/providers/open-router.ts`)
6. **Groq** (`app/lib/modules/llm/providers/groq.ts`)
7. **DeepSeek** (`app/lib/modules/llm/providers/deepseek.ts`)
8. **Mistral** (`app/lib/modules/llm/providers/mistral.ts`)
9. **xAI (Grok)** (`app/lib/modules/llm/providers/xai.ts`)
10. **LM Studio** (`app/lib/modules/llm/providers/lmstudio.ts`)
11. **HuggingFace** (`app/lib/modules/llm/providers/huggingface.ts`)
12. **Cohere** (`app/lib/modules/llm/providers/cohere.ts`)
13. **Together AI** (`app/lib/modules/llm/providers/together.ts`)
14. **Perplexity** (`app/lib/modules/llm/providers/perplexity.ts`)
15. **Amazon Bedrock** (`app/lib/modules/llm/providers/amazon-bedrock.ts`)
16. **Hyperbolic** (`app/lib/modules/llm/providers/hyperbolic.ts`)
17. **GitHub Models** (`app/lib/modules/llm/providers/github.ts`)
18. **OpenAI-Like** (`app/lib/modules/llm/providers/openai-like.ts`) - Generic provider for OpenAI-compatible APIs

### Service Status Monitoring

The project includes service status monitoring for providers:

- **Base Provider Status**: `app/components/@settings/tabs/providers/service-status/base-provider.ts`
- **Provider Factory**: `app/components/@settings/tabs/providers/service-status/provider-factory.ts`
- **Individual Provider Status**: Located in `app/components/@settings/tabs/providers/service-status/providers/`

### Server-Side LLM Operations

Key server-side LLM functionality:

- **Stream Text**: `app/lib/.server/llm/stream-text.ts` - Handles streaming responses from LLMs
- **Switchable Stream**: `app/lib/.server/llm/switchable-stream.ts` - Manages dynamic stream switching
- **Create Summary**: `app/lib/.server/llm/create-summary.ts` - Generates summaries using LLMs
- **Context Selection**: `app/lib/.server/llm/select-context.ts` - Intelligent context selection for prompts
- **Utilities**: `app/lib/.server/llm/utils.ts` - Common utilities for LLM operations

## Agent-Related Features

### Runtime Components

- **Message Parser**: `app/lib/runtime/message-parser.ts` - Parses and processes LLM responses
  - Test suite: `app/lib/runtime/message-parser.spec.ts`
  - Snapshots: `app/lib/runtime/__snapshots__/message-parser.spec.ts.snap`
- **Action Runner**: `app/lib/runtime/action-runner.ts` - Executes actions based on LLM output

### Prompt Engineering

The project includes sophisticated prompt engineering:

- **Prompt Library**: `app/lib/common/prompt-library.ts` - Collection of reusable prompts
- **Optimized Prompts**: `app/lib/common/prompts/optimized.ts` - Performance-optimized prompts
- **Core Prompts**: `app/lib/common/prompts/prompts.ts` - Main prompt templates

### Hooks and Utilities

- **Prompt Enhancer**: `app/lib/hooks/usePromptEnhancer.ts` - Enhances user prompts for better results
- **Message Parser Hook**: `app/lib/hooks/useMessageParser.ts` - React hook for message parsing

## Roadmap: Agent Development

The project roadmap includes the following high-priority agent-related items:

### Planned Features

- **Backend Agent Execution**: Run agents in the backend as opposed to a single model call (HIGH PRIORITY)
- **Project Planning**: Have LLM plan the project in a MD file for better results/transparency
- **Document Upload**: Upload documents for knowledge - UI design templates, code base reference, etc.
- **Voice Prompting**: Voice-based interaction with agents

### Recently Completed

- ✅ Prompt caching
- ✅ Better prompt enhancing
- ✅ Prompt Library with different variations for different use cases
- ✅ Detect terminal errors and ask bolt to fix them
- ✅ Detect preview errors and ask bolt to fix them
- ✅ Selection tool to target changes visually
- ✅ Attach images to prompts for better context

## Agent Communication

### API Routes

Agent-related API endpoints:

- **Chat API**: `app/routes/api.chat.ts` - Main chat interface for agent interactions
- **LLM Call API**: `app/routes/api.llmcall.ts` - Direct LLM API calls
- **Enhancer API**: `app/routes/api.enhancer.ts` - Prompt enhancement endpoint
- **Models API**: `app/routes/api.models.ts` - Lists available models
- **Provider Models**: `app/routes/api.models.$provider.ts` - Provider-specific model information

## Context Management

The project handles context in several ways:

- **Context Types**: `app/types/context.ts` - TypeScript definitions for context
- **Context Selection**: `app/lib/.server/llm/select-context.ts` - Intelligent context selection

## Settings and Configuration

Agent settings are managed through:

- **Settings Tab**: `app/components/@settings/tabs/settings/SettingsTab.tsx`
- **Cloud Providers Tab**: `app/components/@settings/tabs/providers/cloud/CloudProvidersTab.tsx`
- **Local Providers Tab**: `app/components/@settings/tabs/providers/local/LocalProvidersTab.tsx`
- **Service Status Tab**: `app/components/@settings/tabs/providers/service-status/ServiceStatusTab.tsx`

## Debugging and Logging

Agent debugging capabilities:

- **Debug Tab**: `app/components/@settings/tabs/debug/DebugTab.tsx` - Comprehensive debugging interface (2,045 lines)
- **Event Logs**: `app/components/@settings/tabs/event-logs/EventLogsTab.tsx` - Event logging system
- **Logger Utility**: `app/utils/logger.ts` - Logging infrastructure
- **Log Store**: `app/lib/stores/logs.ts` - Centralized log storage

## External Agent Integration

### oTTomator Agent Studio

The project mentions integration with the **bolt.diy Expert** agent on the [oTTomator Live Agent Studio](https://studio.ottomator.ai/), which can answer common questions about bolt.diy.

## Contributing to Agent Development

To contribute to agent-related features:

1. Review the [Contributing Guide](CONTRIBUTING.md)
2. Check the [Project Management Guide](PROJECT.md) for current priorities
3. Look for issues labeled with `epic` or features related to agent development
4. Join the [bolt.diy community](https://thinktank.ottomator.ai) for discussions

## Future Directions

### Potential Agent Enhancements

1. **Multi-Agent Systems**: Coordinated agents for different aspects of development
2. **Specialized Agents**: 
   - Code review agent
   - Testing agent
   - Documentation agent
   - Security audit agent
3. **Agent Memory**: Persistent context across sessions
4. **Agent Learning**: Feedback loops to improve agent performance
5. **Collaborative Agents**: Multiple agents working together on complex tasks

## Technical Architecture

### Key Components

```
app/
├── lib/
│   ├── .server/llm/          # Server-side LLM operations
│   ├── modules/llm/          # LLM provider implementations
│   ├── runtime/              # Runtime message parsing and action execution
│   ├── common/prompts/       # Prompt templates and library
│   └── hooks/                # React hooks for agent interaction
├── components/
│   ├── @settings/            # Settings and configuration UI
│   └── chat/                 # Chat interface components
└── routes/
    └── api.*                 # API endpoints for agent communication
```

## Resources

- [Documentation](https://stackblitz-labs.github.io/bolt.diy/)
- [Community Forum](https://thinktank.ottomator.ai)
- [Roadmap](https://roadmap.sh/r/ottodev-roadmap-2ovzo)
- [FAQ](FAQ.md)

---

**Last Updated**: March 7, 2025 (Initial version based on project structure)

**Maintainers**: bolt.diy Community

For updates to this document, please submit a pull request with relevant changes.
