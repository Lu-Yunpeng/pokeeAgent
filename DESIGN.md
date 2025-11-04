```markdown
# Design Document: pokeeAgent

**Version**: 1.0
**Date**: October 26, 2023
**Author**: Pokee

---

## 1. Introduction

`pokeeAgent` is a smart agent framework designed to handle complex user queries by decomposing them into smaller, manageable tasks and delegating them to a network of specialized sub-agents. The core of this project is built using Java and the Spring AI framework, which provides a robust and modular foundation for integrating artificial intelligence capabilities into Spring applications [[Spring AI](https://spring.io/projects/spring-ai)].

The primary goal of `pokeeAgent` is to create an intelligent, extensible system where a central orchestrator can understand a high-level user request, break it down logically, and leverage specialized agents to execute each part of the plan. This approach allows for greater modularity, maintainability, and the ability to solve multifaceted problems that a single monolithic AI model might struggle with.

---

## 2. Project Architecture

The `pokeeAgent` project will be implemented using a **Master Control Program (MCP)** architecture. This design pattern features a central orchestrator (the MCP) that manages the overall workflow and a set of specialized, independent sub-agents that perform specific functions.

### Master Control Program (MCP)

The MCP is the brain of the `pokeeAgent` system. Its key responsibilities include:

- **Receiving and Interpreting User Queries**: The MCP serves as the primary entry point for all user requests. It uses an underlying AI model to understand the intent and scope of the query.
- **Task Decomposition**: Based on the initial query, the MCP formulates a multi-step plan. It breaks down the complex request into a sequence or a graph of smaller, atomic tasks.
- **Sub-Agent Identification and Delegation**: For each decomposed task, the MCP identifies the most suitable sub-agent from its registry. It then delegates the task to that agent, providing it with the necessary context and input.
- **State Management and Aggregation**: The MCP monitors the execution status of all delegated tasks. Once the sub-agents complete their work, the MCP aggregates their outputs, synthesizes a final, coherent response, and presents it to the user.

### Specialized Sub-Agents

Sub-agents are focused, single-purpose components designed to excel at a specific type of task. They are registered with the MCP and are invoked as needed. This modular design allows for easy extension and maintenance. Initial sub-agents will include:

- **`CodeGenerationAgent`**: Specializes in writing, analyzing, or debugging code snippets in various programming languages. It would handle queries like "Write a Python function to sort a list" or "Find the bug in this Java code."
- **`ResearchAgent`**: Responsible for information retrieval. It can browse the web, query databases, or search through document repositories to answer questions like "What were the key findings of the latest Spring AI release?" or "Summarize articles about multi-agent systems."
- **`DataAnalysisAgent`**: Handles tasks related to data processing, analysis, and visualization. It could answer queries like "Analyze this CSV file and show the sales trend for the last quarter."

This architecture is highly extensible, allowing for the future addition of other agents, such as a `FileSystemAgent`, `EmailAgent`, or `CalendarAgent`.

---

## 3. Core Logic - Task Decomposition and Delegation

The workflow from receiving a user query to generating a final response is a multi-step process orchestrated by the MCP.

**Workflow:**

1.  **Query Ingestion**: A user submits a complex query to the MCP, for example: *"Research the key features of Spring AI's integration with OpenAI, and then generate a simple Java code example for a chat client using it."*

2.  **Decomposition Phase**: The MCP sends the query to its underlying Large Language Model (LLM) with a specific prompt instructing it to break the request into a logical sequence of tasks and identify the type of agent required for each. The LLM's response would be a structured plan, such as:
    ```json
    {
      "plan": [
        {
          "step": 1,
          "task": "Research the key features of Spring AI's integration with OpenAI.",
          "agent_type": "ResearchAgent"
        },
        {
          "step": 2,
          "task": "Generate a simple Java code example for a chat client using Spring AI and OpenAI, based on the findings from step 1.",
          "agent_type": "CodeGenerationAgent"
        }
      ]
    }
    ```

3.  **Delegation Phase**: The MCP parses the plan and executes the tasks sequentially (or in parallel, if dependencies allow).
    -   It first invokes the `ResearchAgent` with the task: "Research the key features of Spring AI's integration with OpenAI."
    -   The `ResearchAgent` executes its logic (e.g., web search) and returns a summary of its findings.

4.  **Contextual Execution**: The MCP receives the output from the `ResearchAgent`. It then constructs the prompt for the next step, injecting the context from the previous step.
    -   It invokes the `CodeGenerationAgent` with a prompt like: *"Using the following information: [summary from ResearchAgent], generate a simple Java code example for a chat client using Spring AI and OpenAI."*

5.  **Aggregation and Response Generation**: The `CodeGenerationAgent` returns the generated Java code. The MCP now has the results from all steps. It synthesizes these results into a final, comprehensive response for the user, combining the research summary and the code example in a clear, formatted manner.

---

## 4. AI Service Integration

For the initial implementation of `pokeeAgent`, an AI service is required to power the MCP's core reasoning capabilities and potentially the sub-agents themselves.

### Recommended Service: OpenAI

Based on the research summary, **OpenAI** is the recommended initial AI service for integration.

**Justification**:

-   **Ease of Use**: OpenAI integration with Spring AI is exceptionally straightforward. It requires minimal configuration, primarily just an API key, and benefits from robust auto-configuration provided by the `spring-ai-starter-model-openai` dependency [[OpenAI Chat :: Spring AI Reference](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html)]. This simplicity accelerates initial development.
-   **Rich Feature Set**: The Spring AI integration for OpenAI provides first-class support for advanced features like structured outputs (JSON Schema) and function calling [[OpenAI Chat :: Spring AI Reference](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html)]. The structured output capability is particularly valuable for the MCP's task decomposition phase, as it can enforce that the LLM returns a well-formed plan.
-   **Maturity and Documentation**: As a cornerstone of the Spring AI project, the OpenAI integration is well-documented and widely used, ensuring strong community support.

While other services like AWS Bedrock and Azure OpenAI are also powerful, OpenAI's developer-friendly setup makes it the ideal choice for bootstrapping the `pokeeAgent` project [[OpenAI Chat :: Spring AI Reference](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html)], [[Master Spring AI: LLM Integration for Spring Boot Devs](https://mobisoftinfotech.com/resources/blog/ai-development/spring-ai-llm-integration-spring-boot)].

### Conceptual Code Example

Below is a conceptual Java code example demonstrating how to configure and use the OpenAI Chat Client within a Spring Boot application.

**1. Dependency Management (Maven `pom.xml`)**

First, add the Spring AI OpenAI starter dependency to the project.

```xml
<dependencies>
    <!-- Spring Boot Starter -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring AI OpenAI Starter -->
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>1.0.0-M1</version> <!-- Use the latest appropriate version -->
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**2. Configuration (`application.properties`)**

Configure the OpenAI API key in the application properties file. It is a best practice to use environment variables for sensitive keys [[Spring AI 1.0 GA is Here - Build Java AI Apps End-to-End on Azure Today | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/appsonazureblog/spring-ai-1-0-ga-is-here---build-java-ai-apps-end-to-end-on-azure-today/4414763)].

```properties
# application.properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o
```

**3. Service Implementation (`SimpleChatService.java`)**

Create a simple service that uses the auto-configured `ChatClient` to interact with the OpenAI API.

```java
package com.pokee.agent.service;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class SimpleChatService {

    private final ChatClient chatClient;

    // Spring AI auto-configures the ChatClient bean
    public SimpleChatService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    /**
     * Sends a message to the AI model and gets a simple response.
     * @param message The user's message.
     * @return The AI's response as a String.
     */
    public String getSimpleChatResponse(String message) {
        return this.chatClient.prompt()
                .user(message)
                .call()
                .content();
    }
}
```

This example illustrates the simplicity of getting started with OpenAI and Spring AI. The MCP will build upon this foundation, using more advanced features like prompt templating and structured outputs to manage the agent workflow.

---

## 5. Conclusion

The `pokeeAgent` project, designed with a Master Control Program (MCP) architecture, presents a powerful and scalable approach to building intelligent agents with Java and Spring AI. By decomposing complex queries and delegating tasks to specialized sub-agents, the system can achieve a high degree of modularity and capability.

The initial choice of OpenAI as the backing AI service provides a low-friction, feature-rich starting point, enabling rapid development of the core orchestration logic.

### Next Steps

1.  **Setup Initial Project**: Create a new Spring Boot project with the necessary Spring AI and OpenAI dependencies.
2.  **Implement the MCP Core**: Develop the initial version of the Master Control Program, focusing on the task decomposition logic using structured outputs from the OpenAI model.
3.  **Develop First Sub-Agent**: Implement the `ResearchAgent` as the first specialized sub-agent to validate the delegation and response aggregation workflow.
4.  **Create Agent Registry**: Build a simple mechanism for the MCP to discover and register available sub-agents.
5.  **End-to-End Testing**: Test the full workflow with a sample complex query that requires both research and another skill (e.g., code generation).
```