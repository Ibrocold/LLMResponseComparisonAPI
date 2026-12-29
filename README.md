# LLM Response Comparison API

A Spring Boot REST API for sending the same prompt to multiple LLM providers and comparing their responses. The project exposes separate endpoints for OpenAI, Anthropic, and a local Ollama model.

## Features

- OpenAI chat endpoint
- Anthropic chat endpoint
- Ollama chat endpoint for local or self-hosted models
- Plain-text HTTP responses
- CORS enabled for all origins
- Spring AI auto-configured model integrations
- Maven Wrapper included for reproducible builds

## Technology Stack

| Component | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 4.2.1 |
| AI integrations | Spring AI 2.1.1 |
| Providers | OpenAI, Anthropic, Ollama |
| Build tool | Maven |

## API Overview

The API uses `GET` requests. The prompt is supplied as a path variable.

| Provider | Base path | Example |
| --- | --- | --- |
| OpenAI | `/api/openai/{message}` | `http://localhost:8080/api/openai/Explain quantum computing` |
| Anthropic | `/api/anthropic/{message}` | `http://localhost:8080/api/anthropic/Explain quantum computing` |
| Ollama | `/api/ollama/{message}` | `http://localhost:8080/api/ollama/Explain quantum computing` |

The paths above are illustrative. URL-encode spaces and special characters when building a request.

### Response Format

All endpoints return the model response as `text/plain` with HTTP status `200` on success:

```text
Quantum computing is a type of computing that uses quantum-mechanical...
```

Errors are returned by Spring MVC or by the configured provider. Provider authentication and availability failures may cause the request to fail.

## Prerequisites

- JDK 17 or newer
- Maven 3.9+ or the included Maven Wrapper
- An OpenAI API key, an Anthropic API key, or an Ollama installation, depending on the endpoint you intend to use
- An internet connection for OpenAI and Anthropic

## Configuration

Configuration is stored in `src/main/resources/application.properties`.

```properties
spring.application.name=LLMCheck

spring.ai.openai.api-key=${OPENAI_API_KEY:}

spring.ai.anthropic.api-key=${ANTHROPIC_API_KEY:}

spring.ai.ollama.chat.model=medgemma2:latest
```

Set provider credentials as environment variables:

**Linux or macOS**

```bash
export OPENAI_API_KEY="your-openai-api-key"
export ANTHROPIC_API_KEY="your-anthropic-api-key"
```

**Windows PowerShell**

```powershell
$env:OPENAI_API_KEY="your-openai-api-key"
$env:ANTHROPIC_API_KEY="your-anthropic-api-key"
```

The application reads these variables automatically. You can change the Ollama model in `application.properties` or provide an override at startup:

```properties
spring.ai.ollama.chat.model=your-model-name
```

The project does not define custom provider models or base URLs. OpenAI and Anthropic therefore use the default settings and models provided by the configured Spring AI starters. Ollama uses `http://localhost:11434` by default and `medgemma2:latest` as the chat model.

## Ollama Setup

1. Install Ollama from <https://ollama.com/>.
2. Start the Ollama service.
3. Pull the configured model:

   ```bash
   ollama pull medgemma2:latest
   ```

4. Confirm that Ollama is running:

   ```bash
   ollama list
   ```

To use a different model, update `spring.ai.ollama.chat.model` and pull that model first.

## Running the Application

### From the command line

On Linux or macOS:

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
mvnw.cmd spring-boot:run
```

The API starts on `http://localhost:8080` by default.

### Build and run a JAR

```bash
./mvnw clean package
java -jar target/LLMCheck-0.0.1-SNAPSHOT.jar
```

## Example Requests

Use `--get --data-urlencode` so spaces and reserved characters are encoded safely.

### OpenAI

```bash
curl --get --data-urlencode \
  "message=Summarize the benefits of unit testing" \
  http://localhost:8080/api/openai/Summarize%20the%20benefits%20of%20unit%20testing
```

For a one-argument prompt, URL encoding can also be handled with a placeholder or a helper script:

```bash
curl "http://localhost:8080/api/openai/Summarize%20the%20benefits%20of%20unit%20testing"
```

### Anthropic

```bash
curl "http://localhost:8080/api/anthropic/Explain%20dependency%20injection%20in%20three%20points"
```

### Ollama

```bash
curl "http://localhost:8080/api/ollama/Write%20a%20short%20poem%20about%20Spring"
```

The prompt should be kept within the provider's supported input limit. For prompts containing slashes or `#`, encode those characters before placing the text in the URL.

## Comparing Responses

All three endpoints accept a prompt in the same location. A shell script can send the same prompt to every provider and print the results:

```bash
prompt='Explain the difference between REST and GraphQL'
encoded=$(python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1]))' "$prompt")

curl "http://localhost:8080/api/openai/$encoded"
echo
curl "http://localhost:8080/api/anthropic/$encoded"
echo
curl "http://localhost:8080/api/ollama/$encoded"
```

The endpoints are independent, so a provider can be unavailable without preventing use of the others.

## Running Tests

```bash
./mvnw test
```

The current test suite contains a Spring context-load test.

## Project Structure

```text
src/
├── main/
│   ├── java/com/Ibrocold/LLMCheck/
│   │   ├── AnthropicController.java
│   │   ├── LlmCheckApplication.java
│   │   ├── OllamaController.java
│   │   └── OpenAIController.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/Ibrocold/LLMCheck/
        └── LlmCheckApplicationTests.java
```

## Troubleshooting

### Ollama connection refused

- Confirm that Ollama is running.
- Check that it is listening on `http://localhost:11434`.
- Start Ollama and run `ollama list`.

### Ollama model not found

Pull the configured model:

```bash
ollama pull medgemma2:latest
```

### OpenAI or Anthropic authentication errors

- Verify that the matching environment variable is set.
- Restart the application after changing environment variables.
- Confirm that the API key is active and has access to the selected provider/model.

### Long or complex path prompts

The current API accepts prompts through URL path variables. Convert prompts to URL-encoded form, and consider a future `POST` JSON endpoint if the application needs to support large prompts, multiline text, or additional request options.

