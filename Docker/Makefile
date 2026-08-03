setup:
	@make build
	@make up
	@echo "Docker containers are up."

magento-download:
	@echo "Downloading Magento 2 Latest Stable into Root Directory..."
	@docker exec -it magento_app bash -c "rm -rf /tmp/magento && composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition /tmp/magento && cp -a /tmp/magento/. /var/www/html/ && rm -rf /tmp/magento"
	@echo "Done."

magento-install:
	@echo "Installing Magento database and base configuration..."
	@docker exec -it magento_app bash -c "php bin/magento setup:install \
		--base-url=http://localhost:8010/ \
		--db-host=db \
		--db-name=ecom \
		--db-user=ecom \
		--db-password=password \
		--admin-firstname=Admin \
		--admin-lastname=User \
		--admin-email=admin@example.com \
		--admin-user=admin \
		--admin-password=Admin123\$$ \
		--language=en_US \
		--currency=USD \
		--timezone=America/New_York \
		--use-rewrites=1 \
		--search-engine=opensearch \
		--opensearch-host=opensearch \
		--opensearch-port=9200 \
		--opensearch-index-prefix=magento2 \
		--opensearch-timeout=15"
	@echo "Magento installation complete."

build:
	docker compose --env-file .env -f docker-compose.yml build --no-cache

up:
	docker compose --env-file .env -f docker-compose.yml up -d
	@echo "Application available at: http://localhost:8010"
	@echo "phpMyAdmin available at:  http://localhost:8011"

down:
	docker compose --env-file .env -f docker-compose.yml down

stop:
	docker compose --env-file .env -f docker-compose.yml stop

sh:
	docker exec -it magento_app bash

logs:
	docker compose --env-file .env -f docker-compose.yml logs -f

start-dev:
	@make down
	@make build
	@make up
