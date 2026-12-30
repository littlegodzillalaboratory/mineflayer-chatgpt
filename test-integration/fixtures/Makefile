REPO_ROOT := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/../..)

install-mineflayer-chatgpt:
	cd $(REPO_ROOT) && \
		npm install && \
		npm link . && \
		npm link mineflayer-chatgpt

start-minecraft-server:
	docker compose -f $(REPO_ROOT)/test-integration/fixtures/docker-compose.yaml run -d minecraft_server

stop-minecraft-server:
	docker rm $$(docker stop $$(docker ps -a | grep itzg/minecraft-server | awk -v i="^$$1.*" '{if($$2~i){print$$1}}'))

get-minecraft-server-ip-address:
	@docker inspect -f '{{ range .NetworkSettings.Networks }}{{ .IPAddress }}{{ end }}' $$(docker ps -a | grep itzg/minecraft-server | awk -v i="^$$1.*" '{if($$2~i){print$$1}}')

.PHONY: install-mineflayer-chatgpt start-minecraft-server stop-minecraft-server get-minecraft-server-ip-address
