# A2A deep dive - Quarkus Examples

Code shown in Devoxx France 2026 deep dive:
On standards and AI agents: a walkthrough of MCP, A2A, ADK and more

Specifically the A2A demos

## Story

The demo is an agentic based Todo application
that tries to help users by using AI to do the Todos automatically.

It uses A2A agents to add capabilities and the Todo app selects the most appropriate agent for the task.

## Parts

The demos have the following parts

* A Quarkus based Weather agent implement A2A Server
* A JS GenKit based Movie Agent implementing A2A Server (outside this repo)
* A Quarkus based agentic Todo application implementing A2A Client
* A2A Inspector (outside this repo)

### The Quarkus Weather Agent

It's a A2A server.

Located in [0-weather-agent](./0-weather-agent)

You need to set as environment variable `OPEN_AI_KEY`.
For example in a `.env` file.

### The Movie agent app

It's an app from the A2A samples portfolio,
you can find it at `https://github.com/a2aproject/a2a-samples/tree/main/samples/js/src/agents/movie-agent`

`git clone https://github.com/a2aproject/a2a-samples/tree/main/samples/js/src/agents/movie-agent`
And follow their instructions, in particular set as environment variables `GEMINI_API_KEY` and `TMDB_API_KEY`.

### A2A Inspector

It's a nice tool to see how A2A Servers are operating and to debug them.
You can find it at https://github.com/a2aproject/a2a-inspector

Follow the instructions to install them

### The Agentic Todo app

Located in [2-agentic-todo-app](./2-agentic-todo-app).
You need the following environment variables:
* `OPENAI_API_KEY`
* `JAVA_HOME` (Java 21)

Run `mvn quarkus:dev` or `quarkus dev` if you have the Quarkus CLI installed.

Click on one todo to get the detailed screen, click on Do with AI to see whether the task can be done automatically.

Try and enter the following ones to see what is going on

* `Find what the weather is in Houston`
* `Who is playing Sam in that Australian movie`
    * (when required for details), `The movie is Penguin Bloom`

### Content Writer

The Content writer situated in [1-content-writer](1-content-writer) is not used in the demo but it is a Quarkus based A2A server using OpenAI.
It can be used in the [A2A Sample multi agent demo](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/hosts/content_creation).

## License

The code is licensed under the ASL 2.0, see [LICENSE](./LICENSE).

## How to set things up (in Emmanuel setup)

Assumes:
- macOS
- just installed
- asdf install run for .tool-versions incorporation
- Open AI, Gemini and The Movie Database keys
- podman or docker

Steps
- open a terminal for each of these commands in IntelliJ IDEA
- Go to 0-weather-agent
    - run `quarkus dev`
- Go to ../a2a-samples/samples/js/src/agents/movie-agent
    - run `just start` shortcut for `npm run agents:movie-agent`
- Go to 2-agentic-todo-app
    - run `just start-infra`
- Go to 2-agentic-todo-app
    - run `quarkus dev`
- Go to ../a2a-inspector
    - install
        - uv sync
        - cd frontend ; npm install ; cd ..
        - chmod +x scripts/run.sh
    - run
        - bash scripts/run.sh

## 5 mins demo

- Show weather agent call
- Show Movie call
- show applications.properties
    - urls
- show AgentSelector
    - routing
- show