REPO_ROOT := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/../..)
COMPOSE = docker compose -f $(REPO_ROOT)/test-integration/fixtures/docker-compose.yaml

install-mineflayer-chatgpt:
	cd $(REPO_ROOT) && \
		npm install && \
		npm link . && \
		npm link mineflayer-chatgpt

# Wait for the server image's health check, so that the bot can connect straight away
start-minecraft-server:
	$(COMPOSE) up --detach --wait --wait-timeout 300

stop-minecraft-server:
	$(COMPOSE) down --volumes

# The example bot exits with an error by itself, because its API keys are invalid
run-bot:
	@HOST=localhost node $(REPO_ROOT)/examples/mineflayer-chatgpt-bot.js

.PHONY: install-mineflayer-chatgpt start-minecraft-server stop-minecraft-server run-bot
